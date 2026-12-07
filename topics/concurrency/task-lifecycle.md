---
title: "Task Handles, Completion, and Cancellation"
---

Receiving a task handle, waiting for its result, and cancelling its work are separate operations.

## A function can return before its task finishes

An actor method can create an unstructured task and return its handle.

### ReportWorker.swift

```swift
actor ReportWorker {
    func start() -> Task<String, Never> {
        Task {
            await Task.yield()
            return "Report ready"
        }
    }
}
```

This uses a placeholder operation, not real report generation. `Task.yield()` doesn't guarantee suspension or a particular execution order.

An outside caller has two separate waits:

```swift
let worker = ReportWorker()
let task = await worker.start()
let report = await task.value
```

| Expression | What it waits for |
|---|---|
| `await worker.start()` | Access to the actor and the method returning a task handle |
| `await task.value` | Completion of the operation represented by that handle |

`start()` itself is synchronous within the actor. The outside call needs `await` because it crosses actor isolation.

The task may already have finished by the time the caller receives its handle, but the caller can't assume that. Awaiting `value` works in either case.

If the task can throw, use `try await task.value` to observe its result or error. Reading a handle doesn't automatically observe a failure.

## Wait for the work you actually care about

In a test, awaiting a start method isn't enough to establish that its asynchronous state changes have happened.

Await the relevant completion handle before asserting those changes. Don't substitute a fixed sleep: elapsed time isn't proof of completion.

A handle covers only the work its operation actually waits for. If that operation launches another unstructured task and discards its handle, the outer task can finish while the nested work is still running.

## Awaiting doesn't establish structured ownership

`Task { ... }` and `Task.immediate { ... }` create unstructured tasks. Awaiting one doesn't turn it into a structured child task.

If the task waiting on `task.value` is cancelled, that cancellation doesn't automatically cancel the awaited task. If ownership requires cancellation propagation, design that explicitly.

```swift
task.cancel()
```

Calling `cancel()` requests cancellation; it doesn't forcibly stop the operation. The operation must cooperate, for example by checking cancellation or calling APIs that respond to it. Cancelling also doesn't wait for completion.

Prefer structured concurrency, such as `async let` or a task group, when the work should naturally belong to the current scope. Use unstructured tasks when their independent lifetime is intentional.

## Exercise

1. Identify the separate completions in the `ReportWorker` example. Could the report be ready before `start()` returns?
2. If the caller is cancelled while awaiting `task.value`, what cancels the report operation?
3. If the report task launches another task without awaiting it, what does its own completion prove?
4. Why is `Task.yield()` not a reliable replacement for awaiting the report handle?

**What I want to remember:** A method returning a task hasn't necessarily completed that task's work. Waiting and cancellation each need an explicit ownership story.

## Version context

The example assumes Swift 6 language mode, complete concurrency checking, and nonisolated default isolation. It hasn't been compiled or run as part of these notes.

[Back to Swift concurrency](index.md)
