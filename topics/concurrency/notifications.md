---
title: "Notifications: Delivery, Isolation, and Lifetime"
---

A notification center decouples event producers from observers. It doesn't remove the need to specify **payload, isolation, delivery timing, capacity, and lifetime**.

The central question is: **what does returning from a post prove?** Accepting an event, returning it from an iterator, running an observer's synchronous work, and finishing its asynchronous work are different milestones.

These notes compare Foundation APIs with an educational isolation-aware prototype. The prototype isn't a Foundation API or a production-ready replacement.

## Choose a delivery contract first

| Design | Isolation and payload | What posting completion establishes |
|---|---|---|
| Legacy block observer, `queue: nil` | Posting thread; arbitrary `object` and `userInfo` | Synchronous callbacks returned |
| Foundation `AsyncMessage` | `Sendable` message; asynchronous observation | Not consumer processing completion |
| Foundation `MainActorMessage` | Typed message and main-actor callbacks | Synchronous callbacks returned when posted through the typed main-actor API |
| Prototype main-actor observer | Typed callback on `MainActor` | Synchronous callbacks returned, in registration order |
| Prototype awaited message | `Sendable` event and captured iterator isolation | Acknowledged delivery, with actor-based ordering that lets isolated consumers run before posting resumes; not arbitrary async handler completion |

Both Foundation typed `post` overloads are synchronous functions. **A synchronous function doesn't necessarily deliver synchronously.** Conversely, an asynchronous post can wait for a useful delivery milestone without blocking a thread.

For a direct request with one required result, an explicit method or dependency is often clearer than a broadcast.

## 1. Traditional notifications: synchronous but not actor-aware

With `queue: nil`, a block observer executes synchronously on the posting thread:

```swift
import Foundation

func demonstrateDelivery() {
    let center = NotificationCenter()
    let name = Notification.Name("example.didChange")

    let token = center.addObserver(
        forName: name,
        object: nil,
        queue: nil
    ) { _ in
        print("Observer")
    }
    defer { center.removeObserver(token) }

    print("Before")
    center.post(name: name, object: nil)
    print("After")
}
```

The order is `Before`, `Observer`, `After`. This doesn't promise a particular order among multiple Foundation observers or wait for tasks they launch.

A thread-safe registry doesn't protect application state captured by callbacks. Posting elsewhere invokes a `queue: nil` observer there; `@Sendable` constrains captures rather than choosing an actor.

Setting `queue: .main` chooses an operation queue, not a statically `@MainActor` closure. `MainActor.assumeIsolated` can check an independently justified execution-context assumption, but doesn't hop or repair an incorrect one.

### Don't call arbitrary observers while holding a lock

```text
session update acquires NSLock
    → changes token
    → posts notification
        → synchronous observer reads session.token
            → getter tries to acquire the same NSLock
```

A nonrecursive lock deadlocks. Queue changes can introduce cross-queue waiting cycles rather than solve the underlying problem.

Update and capture the event under the lock, unlock, then post. Another writer may change state before an observer reads it, so include an immutable snapshot or revision if the event must describe a particular transition.

A recursive lock can hide the immediate deadlock while leaving nested mutation and ordering problems. See [Legacy Locking](legacy-locking.md).

## 2. Foundation typed messages: two deliberate choices

### AsyncMessage

A message type provides a checked payload and conforms to `Sendable`:

```swift
import Foundation

struct CountChanged: NotificationCenter.AsyncMessage {
    final class Subject {}

    let count: Int
}
```

Consumers can use an async sequence:

```swift
for await message in center.messages(
    for: CountChanged.self,
    bufferSize: 100
) {
    print(message.count)
}
```

This fragment assumes a `NotificationCenter` named `center` and an async context. Posting doesn't wait for the body:

```swift
center.post(CountChanged(count: 1))
// The consumer need not have processed it yet.
```

Distinguish registration readiness, buffered delivery, and processing. Starting a task that will eventually register doesn't prove readiness.

A bounded buffer absorbs bursts; it doesn't inherently slow the producer. `.max` doesn't add processing acknowledgements and can greatly increase memory use. Specify overflow behavior rather than treating buffering as backpressure.

### MainActorMessage

This protocol provides a typed main-actor callback and synchronous delivery:

```swift
import Foundation

struct MainActorCountChanged: NotificationCenter.MainActorMessage {
    final class Subject {}

    let count: Int
}
```

```swift
@MainActor
func demonstrateTypedDelivery() {
    let center = NotificationCenter()

    let token = center.addObserver(
        for: MainActorCountChanged.self
    ) { message in
        print("Observer: \(message.count)")
    }
    defer { center.removeObserver(token) }

    print("Before")
    center.post(MainActorCountChanged(count: 1))
    print("After")
}
```

The order is `Before`, `Observer: 1`, `After`. A caller on another actor must enter `MainActor` to use the typed post.

Unlike `queue: .main`, the observer has a compiler-visible actor contract. `MainActorMessage` requires `SendableMetatype`, not that each message instance be `Sendable`; values can remain within main-actor protection.

Synchronous callback mutations can occur inside a surrounding animation or transaction scope. Later work in a task launched by the callback isn't automatically included.

The tradeoff is restricted isolation: this isn't synchronous broadcast to arbitrary actor instances.

### Subjects and legacy interoperability

The associated `Subject` type supports source filtering. A subject isn't automatically passed to the callback; include it as a message property if needed and safe.

Bridging existing notifications additionally requires payload conversion through `makeMessage(_:)` and `makeNotification(_:)`. A matching name doesn't validate payloads or make old posting sites obey a main-actor contract.

## 3. An isolation-aware prototype

The prototype has separate paths for main-actor callbacks and awaited transferable messages.

| Piece | Responsibility |
|---|---|
| Main-actor observer registry | Store typed callbacks in registration order |
| Observation token | Cancel registration explicitly or on isolated deinitialization |
| `Message: Sendable` | Permit event delivery across isolation domains |
| Mutex-protected waiter registry | Register and snapshot suspended consumers safely |
| Waiter | Hold a delivery continuation and the consumer's optional actor |
| Delivery | Carry the event and an acknowledgement continuation |
| Isolation-aware iterator | Forward the consumer's actor to the center |

The main-actor path snapshots ordered callbacks and invokes them synchronously. This explicitly chosen registration order isn't a guarantee to attribute to Foundation.

The async path removes the currently registered waiters for the event type under a mutex, releases the mutex, then delivers to that snapshot. It doesn't run observer code or await delivery while holding the lock.

### Propagate the consumer's isolation

The iterator uses the isolation-aware overload:

```swift
func next(
    isolation actor: isolated (any Actor)?
) async throws(Never) -> M? {
    await center.next(isolation: actor)
}
```

This is a fragment of the prototype's generic iterator, not an extension to Foundation's sequence.

The center's internal `next` uses `nonisolated(nonsending)`. It registers a continuation together with the supplied actor, suspends for delivery, and returns the message in the caller's isolation.

The older parameterless `next()` forwards with `nil`, so propagating the isolation-aware overload matters. An `any Actor?` stored in a waiter records a reference; an **`isolated` parameter on the delivery helper** is what requires execution in that actor's isolation.

See [Isolated, nonisolated, and nonisolated(nonsending)](isolated-vs-nonisolated.md).

### Acknowledge delivery in the same isolation

For each waiter, the posting path awaits a helper with this shape:

```swift
private static func deliver(
    message: some Message,
    waiter: Waiter,
    isolation: isolated (any Actor)?
) async {
    await withCheckedContinuation { acknowledgement in
        waiter.continuation.resume(
            returning: Delivery(
                message: message,
                acknowledgement: acknowledgement
            )
        )
    }
}
```

`Message`, `Waiter`, and `Delivery` are prototype types described above. The consumer-side `next` resumes the acknowledgement in a `defer` as it returns the message.

The coordination is:

1. Enter the recorded consumer actor's isolation.
2. Resume that consumer's pending delivery continuation.
3. Suspend the delivery helper waiting for acknowledgement.
4. The consumer's `next` receives the event, acknowledges it, and returns into the loop body on the same actor.
5. The helper's resumed work can't execute concurrently with the consumer's currently running synchronous actor work.
6. The helper finishes, allowing posting to continue.

Resuming a continuation alone isn't this ordering proof. The acknowledgement and shared actor execution establish the coordination; this isn't a general claim that actor jobs run FIFO.

### What this proves—and what it doesn't

The acknowledgement is emitted **inside `next`, before the user's loop body completes**. Actor serialization then lets the loop body's uninterrupted synchronous work run before the helper can resume on that actor.

That is enough for an actor-isolated observer doing a synchronous increment, which is what the prototype's count assertions exercise.

It isn't a guarantee that:

- A loop body awaiting a database write has finished that write.
- Tasks launched by the loop body have completed.
- A consumer with `nil` isolation benefits from the same actor-serialization argument.
- Observer state remains unchanged after delivery.

When the body actually suspends, other actor work—including the delivery helper—can run. Waiting for arbitrary async handler completion needs a further acknowledgement after that work or an explicitly awaited handler API.

This refines “all observers have been notified”: specify the exact milestone rather than treating it as completion of an unlimited effect tree.

## 4. Capacity, membership, and lifetime are part of the API

The prototype delivers to **currently waiting iterators**, not a durable subscription log. It has no per-observer backlog: an event posted when an observer hasn't registered its next wait can be missed. Concurrent posts and suspending loop bodies need particular care.

Delivery to the captured waiters is sequential. It doesn't promise deterministic order among independently registered async observers, and a stalled waiter can delay later delivery.

Awaiting delivery can slow one producer, but doesn't impose a global capacity limit on many producers.

The teaching implementation also leaves important work unfinished:

- Pending checked continuations aren't integrated with cancellation.
- Cancelling a consumer task doesn't automatically remove its waiter or resume it.
- Acknowledgements and delivery continuations must be resumed exactly once on every supported exit path.
- Removal, concurrent posting, stalled consumers, and nested posts need explicit policies.
- Handler dependency cycles can still deadlock logically, even without blocking a thread.

Don't present the prototype as cancellation-safe, buffered, or a complete backpressure implementation.

### Observation ownership differs by API

| Observation style | Lifetime rule |
|---|---|
| Legacy block observer | Keep its opaque token and explicitly remove it |
| Foundation typed observer | Retain `ObservationToken`; releasing its last retained copy deregisters it |
| Prototype main-actor observer | Retain its cancellation token; explicit cancellation or isolated deinitialization removes it |
| Task consuming a sequence | Own and cancel the task; the transport must also handle cancelled waits correctly |

A weak capture doesn't remove an observer. Automatic token cleanup doesn't break a retention cycle that prevents token release. Dropping a task handle doesn't cancel the task.

Avoid upgrading a weak owner to a strong reference spanning an indefinitely running loop. See [Task Handles, Completion, and Cancellation](task-lifecycle.md).

## Safety and testing checklist

- **Readiness:** Establish observation before posting; don't rely on task scheduling luck. Immediate startup can help reach the first registered wait in a controlled setup, but isn't a universal readiness handshake.
- **Payload:** Capture the event's meaning as typed data; don't assume reading the sender later yields the triggering state.
- **Isolation:** Test the intended actor at registration, delivery, and after suspension.
- **Completion:** Assert only the milestone the API guarantees; no fixed sleeps or repeated yields as proof.
- **Locking:** Release registry and application locks before invoking callbacks or awaiting delivery.
- **Capacity:** Test bursts, slow consumers, missing waits, and concurrent producers.
- **Lifetime:** Remove observers and resolve cancelled deliveries without orphaning continuations.
- **Reentrancy:** Test nested posts and handlers that call back into producers.
- **Test independence:** Use a local center or injected dependency, not shared global registrations.

## Exercises

1. Compare the two Foundation examples. Why do both posts return synchronously while only one typed path guarantees synchronous callbacks?
2. Trace the session deadlock and fix its lock boundary. What payload preserves a transition if state changes again before observation?
3. Trace one prototype event from waiter registration through delivery, acknowledgement, and return to the posting caller.
4. Add an actual suspension before the observer's state mutation. Why is awaiting the prototype's post no longer proof that the mutation finished?
5. Repeat the reasoning with `nil` observer isolation. Which ordering argument is missing?
6. Cancel an observer before delivery. Which continuation remains pending, and what cleanup policy would resolve it?
7. Post again while an observer is still handling the first event. Is it waiting for another event yet, and is there a buffer?

**What I want to remember:** Capture observer isolation and define delivery completion precisely. Same-actor acknowledgement can order synchronous consumer work, but isn't automatic completion of async handlers, cancellation management, or buffering.

## Version, sources, and validation

Foundation's typed message APIs are available on Apple platforms starting with iOS 26 and macOS 26. The isolation-aware prototype uses modern Swift concurrency, including isolation-aware iteration and `nonisolated(nonsending)`.

Interpret examples in Swift 6 language mode with complete concurrency checking and known default actor isolation. Compiler and SDK versions can affect exact signatures and diagnostics.

The prototype mechanism was reviewed against its source and sample assertions, not executed here. Snippets are explanatory fragments; no Swift builds or runtime tests were performed.

- [NotificationCenter](https://developer.apple.com/documentation/foundation/notificationcenter)
- [SF-0011: Concurrency-Safe Notifications](https://github.com/swiftlang/swift-foundation/blob/main/Proposals/0011-concurrency-safe-notifications.md)
- [Actor Reentrancy](actor-reentrancy.md)
- [Task Actor Inheritance and Immediate Execution](task-actor-inheritance.md)

[Back to Swift concurrency](index.md)
