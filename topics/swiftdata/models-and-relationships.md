---
title: "SwiftData: Models and Relationships"
---

Start with the questions the app needs to ask of its store. If a trip list filters by destination or sorts by start date, make those values stored fields. Use a relationship for records with their own identities and lifecycles, like bucket-list items. Use `Codable` for a value you need to round-trip, but don't assume its inner fields will be queryable.

## Three ways to represent data

| Representation | Use it when |
|---|---|
| Stored scalar, such as `String` or `Date` | You need to filter, sort, or index the field directly. |
| `@Relationship` to another model | A record has its own identity or needs to be queried or updated independently. |
| `Codable` value | You want to load and save a value together. SwiftData can map some values into separate fields, but it doesn't do so for every shape. An explicit `@Attribute(.codable)` field is opaque to queries. |

An opaque value can be useful for a third-party type such as `MKMapItem.Identifier`. For a type you own, use a queryable scalar when the app needs to search it. Changing the shape inside a `.codable` value also doesn't trigger a SwiftData schema migration; its decoder has to handle previously stored bytes. [Apple's Codable walkthrough](https://developer.apple.com/videos/play/wwdc2026/274/?time=176)

## Edit a draft, not the live model

A `@Model` instance is a reference tracked by its context. Editing it directly can make draft changes visible elsewhere and lets a save on that context persist them early. A value-type draft leaves the live model alone until the user confirms.

```swift
import Foundation
import SwiftData

@Model
final class Trip {
    var name: String
    var destination: String
    var startDate: Date
    var isArchived: Bool

    init(name: String, destination: String, startDate: Date, isArchived: Bool = false) {
        self.name = name
        self.destination = destination
        self.startDate = startDate
        self.isArchived = isArchived
    }
}
```

```swift
struct TripDraft {
    var name: String
    var destination: String

    init(trip: Trip) {
        name = trip.name
        destination = trip.destination
    }

    func apply(to trip: Trip) {
        trip.name = name
        trip.destination = destination
    }
}
```

Make a new draft when presenting the editor, then bind the fields to that draft. Cancel discards it. On Save, validate the draft, call `apply(to:)`, and save the context. Dismiss only after the save succeeds. If the save throws, the live object already has the applied changes; handle that explicitly rather than treating Cancel as a rollback. A save or rollback on a shared context can also affect unrelated pending changes. [Apple's `ModelContext` documentation](https://developer.apple.com/documentation/swiftdata/modelcontext)

For a fixed set of trip kinds, a domain enum can express “personal with a reason” or “business with a per diem.” An exhaustive `switch` catches new cases that a chain of subclass downcasts would miss. This is a domain-modeling choice, not a promise that SwiftData can query the enum's associated values. Persist the kind and any fields you need to query in a representation the store supports. [Point-Free on inheritance](https://www.pointfree.co/episodes/ep372-wwdc26-swiftdata#inheritance)

## Persist user-defined order explicitly

[Apple's relationships tutorial](https://developer.apple.com/tutorials/develop-in-swift/work-with-relationships) warns that relationship arrays don't have stable order. A playlist entry can carry a `position` that belongs to that playlist, not to the track. This minimal model keeps a track identifier rather than defining a separate track model:

```swift
import Foundation
import SwiftData

@Model
final class Playlist {
    @Relationship(deleteRule: .cascade, inverse: \PlaylistEntry.playlist)
    var entries: [PlaylistEntry] = []

    var orderedEntries: [PlaylistEntry] {
        entries.sorted { $0.position < $1.position }
    }

    init() {}
}
```

```swift
import Foundation
import SwiftData

@Model
final class PlaylistEntry {
    var trackID: UUID
    var position: Int
    var playlist: Playlist?

    init(trackID: UUID, position: Int) {
        self.trackID = trackID
        self.position = position
    }
}
```

On reorder, assign distinct positions within the playlist and save them together. Sorting the relationship in memory is fine for a short list; for a long one, fetch and sort the entries in the store.

**What I want to remember:** An array isn't a persisted order, and a live model isn't a draft.

[Back to SwiftData](index.md)
