---
title: SwiftData
---

SwiftData is a good fit when a SwiftUI app mostly needs to save and fetch its own models. The harder questions are what the store can query, how the schema can change after release, and whether sync means your own devices or collaboration with other people.

## Reading order

1. [Models and Relationships](models-and-relationships.md) — store queryable fields, preserve user-defined order, and keep drafts separate from live models.
2. [Queries and Observation](queries-and-observation.md) — fetch models, observe changes, and recognize queries that compile but fail against the store.
3. [Migrations and iCloud Sync](migrations-and-sync.md) — backfill a new field, test a real upgrade, and plan around CloudKit constraints.
4. [When to Choose Another Store](choosing-a-store.md) — weigh bulk writes, reports, ranked search, and shared editing.

## Version context

The basic examples use SwiftData APIs available on iOS 17 and macOS 14. Sectioning, `ResultsObserver`, `HistoryObserver`, and `@Attribute(.codable)` require iOS 27 or macOS 27. The migration test also requires Swift Testing. The examples were compiled with Xcode 27.2, and the fetch, observer's initial results, and migration were checked against local stores on macOS 27.2.1. SwiftUI rendering and CloudKit sync weren't tested.

Start with [Point-Free #372: WWDC26: SwiftData](https://www.pointfree.co/episodes/ep372-wwdc26-swiftdata). For Apple's perspective and topics the episode didn't cover, see [What's new in SwiftData](https://developer.apple.com/videos/play/wwdc2026/274/) and the [SwiftData Group Lab](https://developer.apple.com/videos/play/wwdc2026/8017/).

[Back to the home page](../../index.md)
