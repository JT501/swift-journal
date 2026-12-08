---
title: Swift Concurrency
---

1. [Swift Concurrency Foundations](foundations.md) — four questions about sharing mutable state safely.
2. [Legacy Locking](legacy-locking.md) — `NSLock`, deadlocks, and why recursive locks deserve a closer look.
3. [Keeping State Inside the Lock](keeping-state-inside-the-lock.md) — `OSAllocatedUnfairLock`, `Sendable`, and why a locked lookup can still leak mutable state.
4. [Mutex: Sharing Versus Transferring State](mutex.md) — non-`Sendable` state, `sending`, and a compiler bug to watch for.
5. [Actors: Where `await` Belongs](actors.md) — synchronous work inside an actor and asynchronous access from outside.
6. [Actor Enqueuing: One Hop, Several Operations](actor-enqueuing.md) — batch synchronous actor work and understand what `await` says about scheduling.
7. [Actors vs. Locks: When to Use Each](actors-vs-locks.md) — choose based on how callers need to access shared state.
8. [Actor Reentrancy: What Can Change Across `await`?](actor-reentrancy.md) — avoid acting on stale state after a suspension.
9. [Actor Performance: Measure the Work, Not Just the Hop](actor-performance.md) — batch related work and compare equivalent workloads.
10. [Isolated, nonisolated, and nonisolated(nonsending)](isolated-vs-nonisolated.md) — where isolation comes from and when an async function inherits it.
11. [Region-Based Isolation: Safe Transfer Without Sendable](isolation-regions.md) — how Swift tracks aliases and proves a non-`Sendable` handoff safe.
12. [Sending Values: Making a Handoff Explicit](sending-values.md) — disconnected parameters and results, without making the type `Sendable`.
13. [Sending Closures: The Captures Go Too](sending-closures.md) — closure transfers, nested captures, and the handoffs in `Mutex.withLock`.
14. [MainActor by Default: A Default, Not a Guarantee](mainactor-default.md) — target settings, opt-outs, and protocol-driven inference.
15. [Task Actor Inheritance and Immediate Execution](task-actor-inheritance.md) — `@_inheritActorContext`, its `always` variant, and why isolation differs from startup ordering.
16. [Task Handles, Completion, and Cancellation](task-lifecycle.md) — distinguish returning a handle, finishing its work, and requesting cancellation.
17. [Different Actors, Shared Serial Executor](shared-executors.md) — distinguish actor identity from executor protection, preserve executor lifetime, and understand shared serialization.
18. [Designing a Store for Isolation](../tca/store-isolation.md) — apply isolation concepts to an experimental store design.
19. [Notifications: Delivery, Isolation, and Lifetime](notifications.md) — compare Foundation APIs with isolation-aware acknowledgement, its ordering guarantees, and its buffering and lifecycle limits.

[Back to the home page](../../index.md)
