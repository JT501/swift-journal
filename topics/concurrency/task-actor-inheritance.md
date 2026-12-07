---
title: "Task Actor Inheritance and Immediate Execution"
---

Creating a task involves two separate questions:

1. **Isolation:** which actor, if any, is the task's operation isolated to?
2. **Scheduling:** does the operation start now or get scheduled for later?

`Task { ... }` and `Task.immediate { ... }` differ in both respects.

## What @_inheritActorContext means

`@_inheritActorContext` is an underscored compiler attribute used on closure parameters, including the operation parameter of `Task.init`. It allows the closure to inherit actor isolation from the context where it is formed.

It isn't an annotation you normally need to add to application code. Reading it in an SDK declaration helps explain how the API behaves.

For ordinary `Task { ... }`:

- In a global-actor-isolated context, such as `@MainActor`, the operation inherits that actor.
- In an instance-actor-isolated context, inheritance depends on capturing the isolated actor, such as `self`.
- Without an actor-isolated context, there is no actor isolation to inherit.

The second rule is easy to miss. Merely placing a task inside an actor method doesn't guarantee actor inheritance if the closure doesn't capture that actor.

For example, compare these two closures inside the same actor method:

```swift
actor Counter {
    var count = 0

    func start() {
        Task {
            // No self capture: this operation isn't isolated to Counter.
            print("Started")
        }

        Task {
            // Accessing count captures isolated self.
            // This operation inherits Counter's isolation.
            self.count += 1
            self.assertIsolated()
        }
    }
}
```

The second task can mutate `count` without `await` because it inherits the actor's isolation. The first task has no isolated actor capture, so it doesn't inherit that isolation just from being written inside `start()`.

## What the always variant changes

`Task.immediate` uses `@_inheritActorContext(always)`. It inherits the surrounding actor isolation even when its operation doesn't otherwise capture the isolated actor.

| Where the closure is formed | `Task { ... }` | `Task.immediate { ... }` |
|---|---|---|
| `@MainActor` context | Inherits `MainActor` | Inherits `MainActor` |
| Instance actor, capturing isolated `self` | Inherits that actor | Inherits that actor |
| Instance actor, without capturing isolated `self` | Doesn't inherit that actor | Inherits that actor |
| No statically expressed actor isolation | No actor to inherit | No actor to inherit |

**“Always” doesn't mean discovering whichever actor happens to be executing the code.** It changes inheritance from the surrounding isolation context, not runtime detection of an arbitrary actor.

### Worker.swift

```swift
actor Worker {
    private var count = 0

    func demonstrate() {
        Task {
            // No isolated self capture: doesn't inherit Worker.
            print("Independent operation")
        }

        Task {
            // Capturing isolated self establishes inheritance.
            self.count += 1
            self.assertIsolated()
        }

        Task.immediate {
            // Inherits Worker even without a self capture.
            print("Operation isolated to Worker")
        }
    }
}
```

The print statements illustrate closure formation; their text doesn't verify isolation. Use compiler checks and actor assertions for verification.

## Immediate execution is a separate guarantee

An ordinary task is scheduled; its body isn't guaranteed to run before the caller's next statement.

An immediate task starts synchronously on the caller's execution context when that context is compatible with the operation's isolation. It continues until it completes or actually suspends.

**An `await` is a potential suspension point, not proof that suspension happened.** If an awaited call completes without suspending, immediate execution can continue before the task-creation call returns.

### StartupExample.swift

```swift
@MainActor
final class StartupExample {
    private var scheduledCount = 0
    private var immediateCount = 0

    func demonstrate() {
        Task {
            scheduledCount += 1
        }

        Task.immediate {
            immediateCount += 1
        }

        print(scheduledCount, immediateCount)
    }
}
```

On the first call, this prints `0 1`: both operations inherit `MainActor`, but the ordinary task can't execute on that actor until the synchronous method yields it. The immediate operation finishes its increment before task creation returns.

This isn't a general claim that ordinary tasks can never start before their creator's next statement. A task running on a different executor may execute concurrently. The example's ordering relies on both operations being isolated to the same actor as the synchronous caller.

## Actor isolation doesn't prevent synchronous ordering bugs

An immediate task can finish its work before the function creating it has returned—even before that function's `defer` blocks run.

### ResultExample.swift

```swift
@MainActor
final class ResultExample {
    private(set) var result: String?

    func load() {
        defer {
            result = nil
        }

        Task.immediate {
            result = "New result"
        }
    }
}
```

The task inherits `MainActor` and doesn't suspend. The order is:

1. `load()` starts.
2. The task sets `result` to `"New result"` and finishes.
3. `load()` exits and its `defer` clears the result.

The final value is `nil`. Nothing accessed state simultaneously; the ordering is simply wrong.

If the task instead awaits a loader, a genuine suspension can let `load()` finish before the new result arrives. A cache hit or test stub that returns without suspending can expose the original bug. **Correctness shouldn't depend on whether an awaited operation actually suspends.**

This differs from actor reentrancy: reentrancy allows other actor work during suspension, while this example needs no suspension at all. Work runs synchronously inside an unfinished function.

For this example, clear the previous result before starting the task, rather than in `defer`. For a general action-processing system, collect requested operations and launch them only after the current handler has finished, including its cleanup.

**Serialized access doesn't automatically mean correct ordering.**

## What happens after suspension?

After an immediate task suspends, the creator can continue. When the task resumes, its **operation's isolation** determines where it runs.

- An actor-isolated operation resumes on its actor.
- A nonisolated operation doesn't acquire actor isolation just because it started on an actor's executor.
- The original synchronous-start ordering no longer protects against interleaving.

For example, an immediate task that awaits `Task.yield()` before decrementing a count doesn't guarantee the decrement has finished when task creation returns. `Task.yield()` isn't a reliable completion signal.

Retain the task handle and await its value when completion matters; see [Task Handles, Completion, and Cancellation](task-lifecycle.md). Actor isolation also doesn't make an entire async operation atomic; see [Actor Reentrancy](actor-reentrancy.md).

## Explicit isolation can require scheduling instead

An immediate task can explicitly request an actor:

```swift
Task.immediate { @MainActor in
    updateInterface()
}
```

This is a sketch assuming `updateInterface()` is a main-actor function.

If the caller is already executing on the main actor, the operation can run immediately there. If the caller is on another actor, it must enqueue on the main actor instead. “Immediate” doesn't allow bypassing the requested isolation.

## Caller isolation isn't automatically task inheritance

A `nonisolated(nonsending)` async function runs in its caller's isolation, but its body doesn't thereby become statically isolated to a particular actor.

Consequently, creating a task there doesn't automatically preserve that actor for the task's entire lifetime—even with the `always` variant. Runtime execution context and statically expressed isolation are different.

When an API has a justified runtime invariant, `assumeIsolated` can recover an actor-isolated closure context:

```swift
MainActor.assumeIsolated {
    Task.immediate {
        MainActor.assertIsolated()

        await Task.yield()

        MainActor.assertIsolated()
    }
}
```

This fragment must be called from a synchronous context already executing on `MainActor`. `assumeIsolated` checks that condition; it **doesn't hop** to the actor and fails if the assumption is wrong.

Inside that closure, the immediate task inherits `MainActor` and remains isolated to it after suspension. For ordinary UI code, prefer expressing `@MainActor` directly instead of relying on a runtime assumption.

The same pattern can use an instance actor's `assumeIsolated`. Here the `always` variant matters: the immediate operation can inherit that instance actor without explicitly referencing its isolated parameter.

For an application of this distinction, see [Designing a Store for Isolation](../tca/store-isolation.md).

## Exercise: predict isolation and ordering independently

1. In `Worker`, remove `self.count += 1` but keep `self.assertIsolated()`. Does that remove the isolated actor capture? Why not?
2. Compare a closure with no `self` references under `Task` and `Task.immediate`.
3. Add a possible suspension before the immediate increment in `StartupExample`. Can the caller still assume the increment finished?
4. Request `@MainActor` explicitly from a different actor. Why must even an immediate task enqueue?
5. Explain why a passing actor assertion before task creation doesn't prove actor isolation after the task suspends.

**What I want to remember:** Inheritance determines the operation's actor; immediate execution determines startup ordering. Neither means an async operation runs atomically.

## Version context and references

`Task.immediate` and its `@_inheritActorContext(always)` behavior were introduced in Swift 6.2. These examples assume Swift 6 language mode, complete concurrency checking, and nonisolated default isolation except where explicitly annotated.

Compiler and target defaults affect unannotated code. The underscored attributes are implementation-facing tools, not a recommendation to annotate application APIs with them. The snippets haven't been compiled or run as part of these notes.

- [SE-0472: Starting tasks synchronously from caller context](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0472-task-start-synchronously-on-caller-context.md), especially “Isolation rules” and “Interaction with Actor/assumeIsolated.”
- [Isolated, nonisolated, and nonisolated(nonsending)](isolated-vs-nonisolated.md)

[Back to Swift concurrency](index.md)
