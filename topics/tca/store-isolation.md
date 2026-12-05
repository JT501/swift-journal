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

## Async doesn't automatically mean background work

An asynchronous operation can suspend without requiring its entire implementation to run in a different isolation domain.

`nonisolated(nonsending)` allows an async function to run in the caller's isolation rather than forcing a hop away. That can be useful when an operation needs to preserve access to non-`Sendable` state.

But annotating a data-loading function this way doesn't automatically make an enclosing `Task` safe. The closure passed to the task must also have the right isolation relationship to the store.

Likewise, creating a `Task` doesn't promise that its body runs before the caller's next statement. Avoid assuming an immediately launched decrement has already happened when synchronous action handling returns.

See [Isolated, nonisolated, and nonisolated(nonsending)](../concurrency/isolated-vs-nonisolated.md).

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

## Exercise: draw the boundary before adding annotations

1. Create `CounterStore`, send `.increment`, and read `count` on the next line. Why is no `await` needed?
2. Keep a store inside a `@MainActor` function. Does that make the store's class globally main-actor-isolated, or only constrain how that instance is currently used?
3. Sketch an action that increments synchronously and schedules a decrement in a task. Can the caller assume the count has returned to its original value immediately after `send`?
4. Sketch a task capturing the store while the caller continues using it. Identify the aliases and explain what would have to be proved for that access to be safe.
5. List what would be lost by silencing the problem with `@unchecked Sendable` instead of defining an isolation policy.

**Expected reasoning:** Synchronous calls finish their mutations before returning. An instance can be confined to an actor without its type being globally actor-isolated. Unstructured tasks introduce scheduling and lifetime questions, and non-`Sendable` captures require confinement or a safe transfer—not an unchecked promise.

## Version context

Use Swift 6 language mode with complete concurrency checking and nonisolated default isolation when exploring the plain-class example. A target defaulting to `MainActor` changes what an unannotated class means.

The async discussion includes `nonisolated(nonsending)`, available in Swift 6.2 and later. Check the target's default isolation and upcoming-feature settings before comparing diagnostics. The snippets haven't been compiled or run as part of these notes; the task sketches intentionally leave the isolation problem unresolved.

**What I want to remember:** Start with synchronous access inside one ownership boundary. When async work appears, design its isolation explicitly instead of making the store universally shareable.

[Back to TCA](index.md)
