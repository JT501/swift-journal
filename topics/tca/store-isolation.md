---
title: "Designing a Store for Isolation"
---

A store holds feature state and provides an entry point for actions. Designing its isolation means deciding who can access that state, where action handling runs, and how asynchronous work returns to it.

This is a small design exercise, not a replacement for a production store or documentation for a released TCA API.

## Start with the ownership boundary

Putting a store on `@MainActor` gives it a clear isolation boundary. That is useful for UI-owned state, but a reusable store doesn't inherently need to be tied to the main actor.

Another starting point is an ordinary mutable, non-`Sendable` class. It can be used synchronously within its owning isolation region without adding a lock to every access.

**`Sendable` means safe to pass across isolation boundaries—not permission for arbitrary concurrent mutation.** A non-`Sendable` object can still be used safely when confined to one isolation domain. Region-based checking can also permit transferring it when the compiler proves that other aliases won't be used unsafely.

Compare [Region-Based Isolation](../concurrency/isolation-regions.md) and [Sending Values](../concurrency/sending-values.md).

## Keep synchronous updates synchronous

Here is a deliberately small store with no observation, effects, or task management.

### CounterStore.swift

```swift
final class CounterStore {
    private(set) var count: Int

    init(count: Int = 0) {
        self.count = count
    }

    func send(_ action: Action) {
        switch action {
        case .increment:
            count += 1

        case .decrement:
            count -= 1
        }
    }

    enum Action {
        case increment
        case decrement
    }
}
```

Within one isolation region, a caller can send an action and immediately read the updated count. No suspension is required merely to run this synchronous mutation.

An actor would instead require asynchronous access from outside its isolation. Neither design is universally better: choose based on the ownership and sharing requirements.

## The difficult part: launching asynchronous work

Suppose action handling needs to load data, wait, or launch another operation. The store now needs a policy for that operation's isolation and lifetime.

Consider this candidate helper:

```swift
func addTask(operation: sending @escaping () async throws -> Void) {
    Task {
        try await operation()
    }
}
```

This is an incomplete design sketch, not a safe effect system. A call that captures the store and then continues using it can conflict with the transfer:

```swift
store.addTask {
    store.state.count -= 1
}
```

The captured store comes along with the closure. Marking the parameter `sending` doesn't make the store `Sendable`, give the task a lock, or prove that caller and task share isolation.

If sending the closure transfers access to that store, continued access through the caller's aliases can be rejected. The important question is **whether the operation stays in the store's isolation or crosses a boundary**, not just whether the closure is asynchronous.

See [Sending Closures](../concurrency/sending-closures.md) for why captures matter.

## MainActor: valid but restrictive

Annotating the entire store with `@MainActor` gives its mutable state a shared isolation boundary. Global-actor-isolated types are implicitly `Sendable`: references can cross boundaries because access to isolated members remains controlled.

That doesn't make their members freely accessible from everywhere. A caller outside the main actor must hop to it to access isolated state.

This is a good fit when main-actor ownership is genuinely part of the type's contract. For a reusable store, the constraint spreads:

- Synchronous feature logic accessing the store must run on the main actor.
- Callers on other actors need a hop to interact with it.
- Tests and non-UI clients inherit that requirement.
- Effect operations still need an explicit isolation policy; annotating the store doesn't automatically isolate every closure to the main actor.

**`@MainActor` is not inherently wrong.** The mistake is treating it as a sendability fix without accepting the ownership policy it imposes.

## Preserve caller isolation for async operations

An asynchronous operation can suspend without needing to leave its caller's isolation. A candidate helper can express that intent with a closure type:

```swift
func addTask(
    operation: nonisolated(nonsending) @escaping () async throws -> Void
)
```

This is a signature sketch, not a complete implementation.

`nonisolated(nonsending)` governs how the async operation runs relative to its caller. It doesn't make the closure `Sendable`, transfer its captures, or prove that a separately created task owns the store's isolation.

There are two boundaries to reason about:

1. The feature passes a closure to the store.
2. The store passes work to a task, which invokes that closure.

Preserving isolation at one boundary doesn't automatically establish safety at the other.

See [Isolated, nonisolated, and nonisolated(nonsending)](../concurrency/isolated-vs-nonisolated.md).

## Immediate execution solves a scheduling problem

An ordinary `Task { ... }` doesn't promise that its body starts before the next statement in the caller.

`Task.immediate` can start the operation synchronously in the current context, running its synchronous prefix before control returns. Consider:

```swift
store.state.count += 1
store.addTask {
    store.state.count -= 1
}
```

If the helper uses immediate execution and the decrement runs before any suspension, both mutations can finish before the helper returns.

Now introduce a possible suspension:

```swift
store.state.count += 1
store.addTask {
    await Task.yield()
    store.state.count -= 1
}
```

The synchronous-start guarantee doesn't extend across suspension. The caller cannot assume the decrement has completed when the helper returns. `Task.yield()` also isn't a deterministic test barrier.

**Starting in the current context isn't the same as guaranteeing safe isolation after resumption.** Immediate execution alone doesn't establish that the store remains protected throughout the operation.

## Why an unsafe annotation isn't the solution

One tempting experiment suppresses checking around the captured operation:

```swift
func addTask(
    operation: nonisolated(nonsending) @escaping () async throws -> Void
) {
    nonisolated(unsafe) let operation = operation

    Task.immediate {
        try await operation()
    }
}
```

This is an intentionally incomplete, unsafe sketch—not a recommended helper.

The local `nonisolated(unsafe)` annotation doesn't add synchronization or preserve an executor. It opts out of checking that would otherwise help expose the missing safety argument.

The design would need to guarantee that **every access to the captured store, including after suspension, remains in the same protected isolation domain**. The sketch doesn't establish that invariant.

Use the diagnostic as design feedback rather than silencing it. The next step is to establish the isolation relationship, not ship this helper as written. Ideally that relationship is statically enforced; any remaining unsafe opt-out needs a documented invariant and a narrow boundary.

## Split a nonisolated core from an isolated shell

Instead of making every layer main-actor-isolated, separate two responsibilities:

| Layer | Responsibility |
|---|---|
| Nonisolated, non-`Sendable` core | Hold state, run synchronous feature logic, and coordinate operations |
| Isolated shell | Own the core and constrain access to the actor protecting it |

For a UI-facing store, the shell can be `@MainActor` while the core remains an ordinary class. Feature logic talks to the core without requiring `@MainActor` annotations throughout its implementation.

This isn't permission to use the core anywhere. **The core must remain confined to the shell's actor.** Nonisolated describes the type's declarations; it doesn't mean concurrent access is safe.

The pattern resembles a functional core surrounded by an imperative shell, but the core here is mutable. The split concerns isolation, not purity.

## Record which actor protects the core

An initializer can require actor isolation and retain the actor:

```swift
init(
    initialState: State,
    feature: some Feature<State, Action>,
    isolation: isolated any Actor
) {
    self.state = initialState
    self.feature = feature
    self.isolation = isolation
}
```

The corresponding stored property is `let isolation: any Actor`. The `isolated` parameter requires the initializer to execute in that actor's isolation. A main-actor shell can supply `MainActor.shared`.

But storing an actor reference doesn't automatically isolate the core's other methods to that actor. The shell must still prevent the core from escaping and ensure every entry point respects the same confinement.

## Running on an actor isn't the same as inheriting it lexically

A `nonisolated(nonsending)` async function can execute on its caller's actor. That doesn't mean a `Task { ... }` created inside it automatically inherits that actor.

Task isolation inheritance depends on the statically expressed isolation of the context where its closure is formed—not merely the executor currently running the code.

For the distinction between `@_inheritActorContext` and `@_inheritActorContext(always)`, see [Task Actor Inheritance and Immediate Execution](../concurrency/task-actor-inheritance.md).

That distinction explains why checking the current actor before task creation isn't sufficient to establish the task's isolation after suspension.

## Establish an isolated context before creating the task

The core can use its recorded actor to form an explicitly isolated context:

```swift
func addTask(
    operation: nonisolated(nonsending) @escaping () async throws -> Void
) {
    nonisolated(unsafe) let operation = operation

    isolation.assumeIsolated { _ in
        Task.immediate {
            try await operation()
        }
    }
}
```

This replaces the earlier unsafe helper in the evolving toy design. It is still not a complete production implementation.

- `assumeIsolated` checks that execution is already on the recorded actor and provides an actor-isolated closure context.
- It **doesn't hop** to that actor. Calling it from the wrong isolation fails a runtime check.
- The task is now formed inside that isolated context, so it can inherit the actor.
- The `nonisolated(nonsending)` operation runs in that task's isolation, including when it resumes after suspension.
- `Task.immediate` separately provides synchronous startup; actor inheritance provides the isolation relationship.

The remaining `nonisolated(unsafe)` binding bypasses a static check on moving the operation into the task. It is justified only if the shell confines the core and its captured state to the recorded actor, all calls enter on that actor, and the operation stays in the inherited isolation.

The runtime check establishes the actor at task creation; it doesn't prove the entire ownership design. In particular, exposing the core to unrelated callers would break the safety argument. A later refinement should aim to express more of that invariant statically and remove the opt-out where possible.

## Verify both sides of a suspension

Checking only the synchronous prefix misses the key failure mode. An isolation-focused experiment should assert the intended actor:

1. Before task creation.
2. At task entry.
3. After an actual suspension.

Use `MainActor.assertIsolated()` or the owning actor's `assertIsolated()` rather than inspecting thread identity. Await a retained task handle to know that the experiment completed; a fixed sleep isn't a completion signal.

Actor isolation prevents concurrent execution of protected code, but it doesn't make an entire async operation atomic. Other actor work can run while it is suspended; see [Actor Reentrancy](../concurrency/actor-reentrancy.md).

## Give each store its own isolated shell

The same core design can sit behind different shells:

| Shell | Isolation | Typical use |
|---|---|---|
| `@MainActor` store class | Shared main actor | SwiftUI-facing state |
| `StoreActor` actor | Its own actor instance | Independent tests or non-UI features |

Each shell owns its own core. This doesn't mean exposing one mutable core through two unrelated actors.

Independent actor-backed stores don't all compete for `MainActor` to run their synchronous work. That allows tests with separate stores to use independent isolation domains. It doesn't guarantee a particular speedup: shared dependencies and executor capacity still matter.

An actor isn't a dedicated thread. Its default executor uses Swift's cooperative pool, while serializing access to that actor's isolated state.

### Bind the core after the shell exists

A core confined to `MainActor` can record `MainActor.shared` during creation. An instance-actor shell instead needs to bind the core to `self`.

One approach is an asynchronous actor initializer that creates the core, then calls a one-time binding method from the actor's isolation:

```swift
func setIsolation(_ isolation: isolated any Actor) {
    precondition(self.isolation == nil)
    self.isolation = isolation
}
```

This is an alternative to the earlier initializer taking `isolation`. The core's actor storage must now represent an initially unbound state.

The invariant becomes: **bind exactly once, before sending actions or starting operations, and never expose the unbound core.** An implicitly unwrapped actor property doesn't enforce that invariant; it can merely turn a missing binding into a crash.

The actor shell keeps the core private and forwards isolated methods to it. Values returned across the shell's boundary also need to satisfy Swift's transfer rules; don't leak arbitrary non-`Sendable` state references.

## Immediate operations can run too early

Starting work immediately inside `addTask` introduces another problem: the feature's current action handler hasn't finished yet.

For example, consider a handler that clears the previous result at the end:

```swift
defer { core.state.fact = nil }

core.addTask {
    let fact = try await loadFact()
    core.send(.factResponse(fact))
}
```

This fragment assumes the feature's fact-loading API and response action.

If the loader completes without actually suspending, an eagerly started immediate task can send the response before the original handler returns. The response sets the new fact, then the original handler's `defer` clears it.

A genuinely suspending loader can hide this bug by letting the original handler finish first. A fast test dependency or cache hit exposes it.

This is synchronous nested action handling, not a data race. Actor isolation serializes execution but doesn't prevent this ordering problem.

## Queue operations, then start them after the update

Change `addTask` from “start a task now” to “record work for this action”:

```swift
var operations: [nonisolated(nonsending) () async throws -> Void] = []

func addTask(
    operation: nonisolated(nonsending) @escaping () async throws -> Void
) {
    operations.append(operation)
}
```

The send pipeline becomes:

1. Run the feature's synchronous update to completion, including its `defer` blocks.
2. Snapshot the queued operations and clear the core's queue.
3. Form immediate tasks inside the recorded actor's isolated context.
4. Return a handle that waits for the launched operations.

Clearing the queue before launching matters because an operation can synchronously send another action. Nested actions need their own queue, not the outer action's batch.

“Lazy” here describes delayed task creation until the update finishes. These aren't tasks that wait for someone to await their handles: sending the action starts the queued work.

The immediate operations can still finish before `send` returns if they don't suspend. The important ordering is **finish the update first, then start its operations**.

## Await action handling and operation completion separately

An actor-backed shell can expose `send` returning `Task<Void, Never>`. A caller outside the actor has two distinct waits:

```swift
let completion = await store.send(action)
await completion.value
```

The first `await` enters the actor and runs `send`; it doesn't automatically await the returned task. The second waits for the operations represented by that handle.

When launching several operations, start them all before awaiting their handles if they are intended to overlap. Awaiting each operation before launching the next would serialize their entire async lifetimes.

The handle isn't automatically a complete effect-management system:

- Unstructured child tasks don't gain structured cancellation merely because another task awaits them.
- A `Task<Void, Never>` that uses `try?` to await throwing operations hides failures unless they're handled elsewhere.
- Awaiting one action's handle doesn't automatically include tasks launched by nested actions if their handles are discarded.

Define cancellation, error propagation, and nested-effect completion explicitly. Tests should await the relevant handles instead of sleeping for a guessed duration.

## Separate the questions

| Question | What it controls |
|---|---|
| Who owns the store? | Where synchronous state access is allowed |
| Where does the operation execute? | Whether captures cross isolation boundaries |
| What happens across an `await`? | Whether other work can change state before resumption |
| Who owns the task? | Cancellation, lifetime, and error handling |
| When can a test assert? | Whether state changes are synchronous or require explicit waiting |

Fewer unnecessary suspension points can make ordering easier to reason about. That isn't a guarantee of determinism: external results, task scheduling, cancellation, and reentrancy still need explicit handling.

A production task helper also needs a deliberate error policy and cancellation ownership. Dropping a throwing task's handle makes its failures and lifetime harder to manage.

## Exercise: separate ownership, scheduling, and isolation

1. Create `CounterStore`, send `.increment`, and read `count` on the next line. Why is no `await` needed?
2. Keep a store inside a `@MainActor` function. Does that make the store's class globally main-actor-isolated, or only constrain how that instance is currently used?
3. Sketch a task capturing the store while the caller continues using it. Identify the aliases and explain what would have to be proved for that access to be safe.
4. For each variation below, ask: can it start before the helper returns, has its final mutation completed by then, and what protects the store after suspension?
5. Explain why an expected printed count is weaker evidence than proving isolation. What would be lost by silencing a diagnostic with `nonisolated(unsafe)` or `@unchecked Sendable`?
6. Draw the core/shell ownership boundary. Which APIs would let the core escape, and why would that invalidate the safety argument?
7. Explain the difference between hopping to an actor and using `assumeIsolated`. Where should a call from another actor enter this design?
8. Compare a task created directly inside a `nonisolated(nonsending)` function with one formed inside the recorded actor's `assumeIsolated` closure. Check isolation again after suspension, not just at entry.
9. Trace the fact handler with a loader that returns immediately and one that suspends. Why does queueing operations until after the update fix the `defer` ordering?
10. Explain the two waits in `let completion = await store.send(action)` followed by `await completion.value`. Which one establishes operation completion?

| Variation | Reasoning |
|---|---|
| Main-actor store with a task explicitly isolated to `MainActor` | Actor isolation protects access; ordinary task scheduling still doesn't guarantee immediate completion |
| Non-`Sendable` store captured by an ordinary task | Captures and continued caller access need a confinement or transfer proof |
| Immediate task with no suspension before mutation | Synchronous start can provide immediate mutation, but isn't a general isolation proof |
| Immediate task that suspends before mutation | Completion isn't guaranteed before return; safe resumption still needs a defined isolation boundary |
| Unsafe annotation suppressing a capture diagnostic | Compiler silence adds no runtime protection |
| Confined core with task creation inside its recorded actor's isolated closure | Actor inheritance supplies the missing relationship, provided the shell maintains confinement |

**Expected reasoning:** Synchronous calls finish their mutations before returning. An instance can be confined to an actor without its type being globally actor-isolated. Unstructured tasks introduce scheduling and lifetime questions, and non-`Sendable` captures require confinement or a safe transfer—not an unchecked promise.

## Version context

Use Swift 6 language mode with complete concurrency checking and nonisolated default isolation when exploring the plain-class example. A target defaulting to `MainActor` changes what an unannotated class means.

The async discussion uses Swift 6.2-era features, including `nonisolated(nonsending)` and `Task.immediate`. Check the target's default isolation and upcoming-feature settings before comparing diagnostics.

The async and core fragments assume generic `State` and `Action` types, a `Feature` protocol, and a core with `state`, `feature`, `isolation`, and `addTask`. They aren't additions to the minimal `CounterStore` as written or a standalone program. Later sections refine earlier sketches: one-time actor binding replaces constructor binding, and queued operations replace eager task creation. The design still needs a complete shell API, cancellation ownership, and error handling. The snippets haven't been compiled or run as part of these notes.

**What I want to remember:** Keep synchronous logic in a confined non-`Sendable` core and establish isolation at the shell. Finish each update before starting its operations, and distinguish sending an action from awaiting its asynchronous completion.

[Back to TCA](index.md)
