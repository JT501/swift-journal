---
title: "Different Actors, Shared Serial Executor"
---

Separate actor instances don't necessarily have independent execution lanes. Actors can be configured to use the same serial executor while remaining distinct actors.

## Actor identity and executor are different

| Concept | Responsibility |
|---|---|
| Actor | Defines isolated state and the language-level access boundary |
| Serial executor | Runs jobs with mutual exclusion |
| Thread | Executes instructions; isn't generally owned by one actor |

Default actor instances have their own serial executors and can execute independently. Custom actor executors allow a different arrangement:

```text
Actor A ──┐
          ├── shared serial executor
Actor B ──┘
```

Jobs submitted through that shared executor don't execute simultaneously. This is serialization of jobs, not a promise that entire asynchronous operations run one at a time or in submission order.

## The customization point is unownedExecutor

Merely storing a reference to another actor doesn't change where an actor's methods execute.

Implementing `nonisolated var unownedExecutor: UnownedSerialExecutor` selects the serial executor used for the actor's isolated jobs.

For a small example, an actor can use the main actor's executor without becoming the `MainActor`:

### MainExecutorWorker.swift

```swift
actor MainExecutorWorker {
    nonisolated var unownedExecutor: UnownedSerialExecutor {
        MainActor.sharedUnownedExecutor
    }

    private var count = 0

    func increment() -> Int {
        count += 1
        return count
    }
}
```

Two `MainExecutorWorker` instances and `MainActor` all use the same execution lane. They can't run their isolated synchronous work in parallel.

This demonstrates executor sharing, not a recommendation to place independent background work on the main executor.

## Shared execution doesn't erase actor boundaries

An outside caller still uses actor-isolated APIs normally:

```swift
let first = MainExecutorWorker()
let second = MainExecutorWorker()

let firstCount = await first.increment()
let secondCount = await second.increment()
```

Even a `@MainActor` caller needs `await` for these cross-actor calls. A custom executor implementation doesn't statically establish that one actor is isolated to another.

The runtime may avoid an unnecessary executor switch when it recognizes the shared executor. That optimization doesn't remove language-level access rules, transfer checks, or the fact that an awaited call is a potential suspension point.

**Same executor doesn't mean same actor identity, shared access permissions, or freely transferable state.**

## Runtime isolation checks examine executor protection

Actor assertions and `assumeIsolated` check the actor's expected execution context, not just whether the current code belongs to that specific actor instance.

When actors use the same executor, a check for one can succeed while executing an isolated method of another. This is valid because their jobs have the same mutual-exclusion protection.

`assumeIsolated` can then provide an isolated closure context, but:

- It doesn't hop to the requested executor.
- It fails at runtime if the executor assumption is wrong.
- It doesn't make arbitrary escaped references safe.

Prefer statically expressed isolation where possible. Executor sharing isn't a reason to scatter runtime assumptions through application code.

Also, “both eventually dispatch onto the same thread or queue” isn't automatically equivalent to sharing the same executor identity. Custom executor equality and delegation require their own careful implementation.

## Stability and lifetime are part of correctness

An actor's `unownedExecutor` must consistently identify the same executor throughout that actor's lifetime.

The actor must also keep its executor alive. `UnownedSerialExecutor` doesn't retain its owner; keeping only that unowned handle isn't sufficient for an independently allocated executor.

For a design forwarding to a private isolation actor:

1. Create the isolation actor.
2. Retain it in every actor shell that uses its executor.
3. Return its executor from each shell's `unownedExecutor`.
4. Propagate that same isolation actor to derived shells.

The main-executor example doesn't create an independently allocated executor whose lifetime needs management.

## Shared executors don't provide transactions

Suppose two actor methods run on the same serial executor:

```swift
let firstCount = await first.increment()
let secondCount = await second.increment()
```

Each synchronous increment is protected, but the pair isn't one transaction. Other jobs may run between the calls. Likewise, an asynchronous method can suspend and allow other jobs on the shared executor to execute before it resumes.

Sharing doesn't guarantee FIFO ordering or prevent reentrancy. See [Actor Reentrancy](actor-reentrancy.md) and [Actor Enqueuing](actor-enqueuing.md).

## When sharing is useful

Shared executors can support actor-based interfaces around an existing serialized subsystem, or multiple facades that must preserve a common internal protection boundary.

The tradeoff is reduced parallelism: long synchronous work in one actor delays jobs for every actor using that executor.

Independent roots can use independent executors while related facades share one. For a concrete architectural application, see [Designing a Store for Isolation](../tca/store-isolation.md).

## Exercise

1. Create two `MainExecutorWorker` instances. Why don't separate instances permit parallel execution of their increments?
2. Why does calling either worker from `@MainActor` still require `await`?
3. Would storing `MainActor.shared` without implementing `unownedExecutor` change scheduling?
4. What goes wrong if a shell keeps an unowned executor handle but doesn't retain its executor owner?
5. Why aren't two awaited calls transactional even when both actors share the same executor?

**What I want to remember:** Actors define access boundaries; executors provide execution protection. Sharing the latter doesn't merge the former.

## Version context and references

Custom actor executors were introduced in Swift 5.9. These snippets assume Swift 6 language mode, complete concurrency checking, and nonisolated default isolation. Check deployment availability when using custom executor APIs. The snippets haven't been compiled or run as part of these notes.

- [SE-0392: Custom Actor Executors](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0392-custom-actor-executors.md), especially “Actors with custom SerialExecutors,” “Asserting on executors,” and “Assuming actor executors.”
- [Actor Performance](actor-performance.md)

[Back to Swift concurrency](index.md)
