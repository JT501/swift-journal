---
title: "SwiftData: Queries and Observation"
---

A predicate has to pass two checks: Swift must be able to compile it, and the store must be able to execute it. Test the second part with representative data in an on-disk store, not just by looking at the macro or compiling the view.

## Start with a fetch descriptor

These examples use `Trip` from [Models and Relationships](models-and-relationships.md#edit-a-draft-not-the-live-model). This descriptor selects upcoming, unarchived trips and puts the earliest first. The caller supplies `startDate`, so the same query can use a fixed date in a test.

```swift
import Foundation
import SwiftData

func upcomingTrips(since startDate: Date) -> FetchDescriptor<Trip> {
    FetchDescriptor(
        predicate: #Predicate<Trip> { trip in
            !trip.isArchived &&
                trip.startDate >= startDate
        },
        sortBy: [
            SortDescriptor(\Trip.startDate)
        ]
    )
}
```

Run the descriptor with `try context.fetch(upcomingTrips(since: startDate))`, or use `fetchCount` to count matches without loading model objects. A plain fetch isn't a subscription. For large lists use a fetch limit or [batched fetching](https://developer.apple.com/documentation/swiftdata/modelcontext/fetch(_:batchsize:)); this is separate from the lack of store-level batch **writes**.

## Choose who owns the observation

**`@Query` in a SwiftUI view (iOS 17/macOS 14+).** Give the view a model container that includes `Trip`. The query keeps the view's model results in sync.

```swift
import Foundation
import SwiftData
import SwiftUI

struct UpcomingTripsView: View {
    @Query private var trips: [Trip]

    init(since startDate: Date) {
        _trips = Query(upcomingTrips(since: startDate))
    }

    var body: some View {
        List(trips) { trip in
            Text(trip.name)
        }
    }
}
```

**`ResultsObserver` outside a view (iOS 27/macOS 27+).** Keep the observer alive and read its `results` through Swift Observation. This example derives a value on read; it doesn't install a callback. If you need to run work in response to changes, see [Apple's continuous observation example](https://developer.apple.com/videos/play/wwdc2026/274/?time=500).

```swift
import Foundation
import SwiftData

@available(iOS 27, macOS 27, *)
@MainActor
final class UpcomingTripResults {
    private let observer: ResultsObserver<Trip, Never>

    init(since startDate: Date, context: ModelContext) throws {
        observer = try ResultsObserver(
            fetchDescriptor: upcomingTrips(since: startDate),
            modelContext: context
        )
    }

    var nextDestination: String? {
        observer.results.first?.destination
    }
}
```

`ResultsObserver` tracks the query's results, not a promise to refetch only when a property you read changes. In [Point-Free's map demo](https://www.pointfree.co/episodes/ep372-wwdc26-swiftdata#queries-outside-of-views), changing a trip's end date triggered a refetch even though the map only needed its location. That's an observation from the demo, not a guarantee about every fetch or OS version. For consumers of store transactions rather than query results, see [`HistoryObserver`](https://developer.apple.com/videos/play/wwdc2026/274/?time=581).

## Sectioning isn't aggregation

On iOS 27/macOS 27, `@Query` can section by a stored `String` or `String?` key path. With the Xcode 27.2 SDK, the sectioned declaration below returns `SectionedResults` directly rather than the array and underscored wrapper shown in the episode. Apple documents that a missing optional key value goes into the empty-string section. [Apple's sectioning documentation](https://developer.apple.com/documentation/swiftdata/query/sections)

```swift
import SwiftData
import SwiftUI

@available(iOS 27, macOS 27, *)
struct SectionedTripsView: View {
    @Query(sort: \Trip.destination, sectionBy: \Trip.destination)
    private var sections: SectionedResults<Trip, String>

    var body: some View {
        List {
            ForEach(sections) { section in
                Section(section.title) {
                    ForEach(section) { trip in
                        Text(trip.name)
                    }
                }
            }
        }
    }
}
```

Don't assume a computed first letter or a related model's name can serve as a section key. In the episode, compound section key paths failed at runtime. Group a small result in memory, or store a section key and keep it up to date. Even when sectioning works, it returns groups of models, not `SUM` or `AVG` per group. [Apple Group Lab on aggregation](https://developer.apple.com/videos/play/wwdc2026/8017/?time=812)

## A predicate that compiles but isn't supported

**Intentional failure (iOS 27/macOS 27+):** Swift accepts the predicate below, but SwiftData documents that `.codable` contents are opaque to the store. On macOS 27.2.1, an unfiltered fetch returned the saved trip with `startsInNorth` set to `true`; the unsupported predicate returned no rows. Don't use this fetch in app code. Store `startsInNorth` as a separate queryable field and keep it in sync with the metadata instead.

```swift
import Foundation
import SwiftData

@available(iOS 27, macOS 27, *)
@Model
final class ImportedTrip {
    struct Metadata: Codable {
        var startsInNorth: Bool
    }

    @Attribute(.codable) var metadata: Metadata

    init(metadata: Metadata) {
        self.metadata = metadata
    }
}
```

```swift
import Foundation
import SwiftData

@available(iOS 27, macOS 27, *)
func unsupportedNorthTrips(in context: ModelContext) throws -> [ImportedTrip] {
    let descriptor = FetchDescriptor<ImportedTrip>(
        predicate: #Predicate<ImportedTrip> { trip in
            trip.metadata.startsInNorth == true
        }
    )

    return try context.fetch(descriptor)
}
```

[Apple on what `.codable` can and can't do](https://developer.apple.com/videos/play/wwdc2026/274/?time=299)

**What I want to remember:** Prototype the hardest fetch against the store and OS I plan to ship before settling on the schema.

[Back to SwiftData](index.md)
