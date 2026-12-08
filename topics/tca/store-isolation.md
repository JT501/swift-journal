---
title: "Designing a Store for Isolation"
---

A store holds feature state, processes actions, and coordinates asynchronous operations. Its isolation design must protect that state without forcing every layer of feature logic onto `MainActor`.

The useful pattern is **a nonisolated, non-`Sendable` core protected by isolated shells**. Root and scoped shells that reach the same mutable state share serial-executor protection.

This is an architectural study, not a production store implementation or documentation for released TCA APIs. Code blocks illustrate separate parts of the design; they don't form a standalone program.

## Architecture at a glance

| Component | Responsibility |
|---|---|
| `Feature` | Handle an action synchronously, mutate state, and request operations |
| `Core` protocol | Common state, action, and operation interface |
| `RootCore` | Own state and feature logic, queue operations, and launch them |
| `ScopedCore` | Forward a smaller state domain and actions to a base core |
| `@MainActor Store` | Protect a core for UI-facing access |
| `StoreActor` | Protect a core using an independently chosen serial executor |

```text
UI-facing root and scopes
    @MainActor shells → root/scoped cores → root state
    All protected by MainActor

Actor-backed root and scopes
    Actor shells → root/scoped cores → root state
    All use one retained isolation actor's serial executor

Independent actor-backed roots use separate isolation actors.
```

The core is mutable, not a pure functional core. “Nonisolated” describes its declarations; it doesn't mean concurrent access is safe.

## 1. Keep feature logic synchronous inside the boundary

An ordinary non-`Sendable` class can hold mutable state and expose synchronous operations when its references remain confined to one isolation domain. Feature logic can then mutate state without a lock or an `await` at every access.

**`Sendable` means safe to pass across isolation boundaries—not permission for arbitrary concurrent mutation.** A non-`Sendable` object can still be safe when confined. Region-based checking can also permit transferring it when unsafe continued use of aliases is ruled out.

The shell supplies the confinement that the core doesn't express on its own:

- UI-facing entry points run on `MainActor`.
- Actor-backed entry points run on their configured executor.
- Core references don't escape to unrelated callers.
- Asynchronous operations accessing the core retain the same actor protection.

Synchronous feature updates finish their mutations before returning. The actor boundary belongs at the shell, rather than between every internal feature operation.

Compare [Region-Based Isolation](../concurrency/isolation-regions.md) and [Sending Values](../concurrency/sending-values.md).

## 2. Choose the shell without changing feature logic

### Main-actor shell

A `@MainActor` store class is a natural fit for SwiftUI. Its root and scoped instances all use the same global actor.

Annotating the shell doesn't require globally main-actor-isolating the core or feature protocol. Their synchronous code executes within the caller's protected context.

### Actor-backed shell

A `StoreActor` supports independent non-UI features and test fixtures. Each independent root creates a private isolation actor, retains it, and uses its serial executor.

The isolation actor is created **before** the root core and shell. They receive it during initialization; the final design doesn't need an initially unbound core, an implicitly unwrapped actor property, or a later `setIsolation` call.

Storing the isolation actor isn't enough by itself. The shell's custom `unownedExecutor` forwards to that actor's executor, so the shell's isolated methods actually run under the intended protection.

Independent roots can execute concurrently. Scopes of one root serialize access to shared state. Actors don't reserve dedicated threads, and independent execution doesn't guarantee a speedup; see [Actor Performance](../concurrency/actor-performance.md).

## 3. Queue operations until the action update finishes

Starting an immediate task inside feature logic can let it call back before the current action handler has finished.

For example:

```swift
defer { core.state.fact = nil }

core.addTask {
    let fact = try await loadFact()
    core.send(.factResponse(fact))
}
```

This fragment assumes a feature with fact state and a response action. With eager task creation, an immediately returning loader can send the response, install the new fact, and then have the original handler's `defer` erase it.

A genuinely suspending loader can hide that bug. This is synchronous nested action handling, not simultaneous access or actor reentrancy across a suspension.

The final design makes `addTask` record work instead of starting it:

```swift
var operations: [nonisolated(nonsending) () async throws -> Void] = []

func addTask(
    operation: nonisolated(nonsending) @escaping () async throws -> Void
) {
    operations.append(operation)
}
```

### The send pipeline

1. Run the synchronous feature update to completion, including its `defer` blocks.
2. Snapshot queued operations and clear the root's queue.
3. Start the batch's operations inside the recorded actor's isolated context.
4. Return a completion handle that waits for those operations.

Clear the queue **before** launching: an operation can synchronously send another action, whose operations must not reuse the outer batch.

Start all operations in the batch before awaiting their handles when their asynchronous lifetimes are intended to overlap.

“Lazy” describes task creation delayed until after the update. Sending still starts the work; awaiting the returned handle isn't what starts it. Operations that never suspend can finish before `send` returns.

## 4. Establish task isolation explicitly

Running on an actor's executor isn't the same as forming a closure in a statically actor-isolated context.

A `nonisolated(nonsending)` async operation runs in its caller's isolation, but doesn't make a task created around it automatically inherit that actor.

The root uses its recorded actor to recover an isolated context **before task creation**. For each operation, the essential launch boundary is:

```swift
// Fragment inside the queued-operation launch phase.
nonisolated(unsafe) let operation = operation

let task = isolation.assumeIsolated { _ in
    Task.immediate {
        try await operation()
    }
}
```

This fragment illustrates a checked boundary plus an unsafe capture opt-out, not a complete task runner.

- `assumeIsolated` checks that execution already has the recorded actor's executor protection. It doesn't hop there; a failed assumption traps.
- Its closure provides actor isolation where the immediate operation is formed.
- `Task.immediate` uses `@_inheritActorContext(always)`, so it inherits that isolation even without explicitly capturing the isolated actor parameter.
- The `nonisolated(nonsending)` operation runs within that task's isolation and returns to it after suspension.
- Immediate execution separately supplies synchronous startup until completion or an actual suspension.

The unsafe binding doesn't create safety. It bypasses checking on the captured operation; confinement and the correctly inherited task isolation must justify that bypass. Any similar opt-out around a batch or scoped core needs the same narrow, documented reasoning.

Actor protection isn't atomicity across an `await`: other work on the same executor can run while an operation is suspended.

For the general rules, see [Task Actor Inheritance and Immediate Execution](../concurrency/task-actor-inheritance.md) and [Actor Reentrancy](../concurrency/actor-reentrancy.md).

## 5. Distinguish sending from operation completion

An actor-backed shell can return `Task<Void, Never>` from `send`:

```swift
let completion = await store.send(action)
await completion.value
```

The first wait enters the actor and gets the handle after synchronous action processing and operation startup. The second waits for the operations represented by that handle.

The handle isn't automatically an entire effect tree:

- Tasks launched by nested actions aren't included unless their completion is explicitly awaited.
- Awaiting unstructured tasks doesn't provide structured cancellation.
- Using `try?` when awaiting throwing operations hides errors unless handled elsewhere.

Define cancellation ownership, error policy, and nested-effect completion deliberately. Tests should await relevant handles, not sleep for a guessed duration.

See [Task Handles, Completion, and Cancellation](../concurrency/task-lifecycle.md).

## 6. Scope state without creating another owner

The class-bound protocol lets a shell hold either a root or a scoped adapter:

```swift
protocol Core<State, Action>: AnyObject {
    associatedtype State
    associatedtype Action

    var state: State { get set }

    func send(_ action: Action) -> Task<Void, Never>

    func addTask(
        operation: nonisolated(nonsending) @escaping () async throws -> Void
    )
}
```

`ScopedCore` holds a base core reference and a writable key path into its state. It doesn't own a disconnected copy of child state:

```swift
var state: ChildState {
    get { base.state[keyPath: stateKeyPath] }
    set { base.state[keyPath: stateKeyPath] = newValue }
}
```

Actions and queued operations forward to the base. The root remains responsible for feature updates and operation launching.

This minimal scope narrows **state**, not the action type. A distinct child action domain additionally needs a mapping into parent actions.

### Shared state requires shared protection

Giving a scoped actor a fresh independent executor would create two independently executing paths into the same mutable root:

```text
Parent executor → root core
Child executor  → scoped core → same root core   ← unsafe sharing
```

Instead, the child shell retains the root's isolation actor and forwards to the **same serial executor**. Every further scope preserves that choice.

Sharing an executor doesn't merge actor identities or waive language-level actor isolation and transfer rules. It provides the common serialization needed by this design's internal core aliases. Cross-actor API calls must still follow Swift's rules.

For the general executor rules and lifetime requirements, see [Different Actors, Shared Serial Executor](../concurrency/shared-executors.md).

Nor does sharing make several separate calls transactional. Another job can run between calls or during suspension.

## Why the simpler approaches fall short

| Approach | What it provides | What remains missing |
|---|---|---|
| Put the entire design on `@MainActor` | A valid common isolation boundary | Independent execution domains and reusable non-main-actor feature logic |
| Pass a `sending` closure capturing the core | Transfer checking for the closure and captures | A safe basis for continued use of the same core by the caller |
| Use only `nonisolated(nonsending)` | Caller-isolation execution for an async operation | Explicit isolation where a surrounding task is formed |
| Use only `Task.immediate` | Immediate startup when compatible; eager inheritance from an isolated context | Protection absent from that context, and ordering after suspension |
| Suppress diagnostics with unsafe annotations | An opt-out from checking | Any runtime synchronization or ownership proof |
| Give each scope a fresh default actor | Independent serialization per shell | Shared protection for the root state reached by all scopes |

These aren't universally bad tools. The issue is mistaking one guarantee for another.

## Safety checklist

- **Confinement:** All paths to a root and its scoped cores remain within their chosen executor protection.
- **Initialization:** Construct a valid root and shell together; don't expose unbound or partially initialized cores.
- **Executor stability:** Each actor shell's selected serial executor remains stable throughout its lifetime.
- **Executor lifetime:** Retain the isolation actor while shells and tasks depend on its executor.
- **Scoping:** Every scope propagates the root's isolation actor instead of creating a new one.
- **Task formation:** Recover the intended isolated context before forming operations that capture the core.
- **Ordering:** Complete updates and drain their operation queue before launching work.
- **Transfer:** Don't return arbitrary non-`Sendable` state references across shell boundaries.
- **Unsafe boundaries:** Document the invariant for each opt-out; a runtime actor check doesn't prove the whole ownership model.
- **Lifecycle:** Specify cancellation, errors, and which operations each completion handle covers.

## Exercises: verify the design

1. **Trace one action.** Follow an external send through shell, root update, queue drain, task startup, and completion. Mark where suspension is possible.
2. **Expose the ordering bug.** Compare an immediately returning loader with a genuinely suspending loader. Explain why queueing fixes the `defer` problem without relying on timing.
3. **Verify task isolation.** Assert the intended actor before launch, at task entry, and after suspension. Retain and await the task handle; don't use a fixed sleep.
4. **Trace a scope.** Follow a child state write and action back to the root. Explain why copying state or assigning a fresh executor changes correctness.
5. **Draw two roots.** Give each two scopes. Identify which work can run concurrently and which shares a serial execution lane.
6. **Audit lifecycle coverage.** An operation sends another action and discards its handle. Does awaiting the original action prove the nested work finished? What happens if the waiter is cancelled?

**What I want to remember:** Confine mutable cores behind isolated shells. Finish updates before launching operations. Scopes share root state and executor protection, while independent roots can execute independently.

## Version and validation context

The sketches assume Swift 6 language mode, complete concurrency checking, and nonisolated default isolation except where explicitly annotated. They use Swift 6.2-era features, including `nonisolated(nonsending)` and `Task.immediate`, plus custom actor executors.

Fragments use generic state/action types and a feature protocol whose complete implementation isn't included. SDK/compiler versions can affect exact syntax and diagnostics around unsafe operations. The snippets haven't been compiled or run as part of these notes.

[Back to TCA](index.md)
