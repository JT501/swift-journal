---
title: "SwiftData: Migrations and iCloud Sync"
---

The first launch of a new app only tests creation of an empty store. An upgrade has to open real data written by an older schema and leave it usable by the new one. Treat those as separate tests.

## Use an intermediate schema for a type change

Suppose an early version stored a workout's duration as text and the new version needs an integer for numeric sorting and filtering. Custom stages see the source schema in `willMigrate` and the destination schema in `didMigrate`. Keep both fields in V2 so you can read the old value and write the new one in a single context. Then remove the legacy field in V3. The example keeps the new field optional; making it required would be a separate step to verify.

Each schema below keeps the model name `Workout` stable. The example assumes the old strings hold nonnegative integer minutes. If that assumption is wrong, the migration throws instead of silently converting bad values to zero. A shipping app also needs a recovery policy for that error.

```swift
import SwiftData

enum WorkoutV1: VersionedSchema {
    static let versionIdentifier = Schema.Version(1, 0, 0)
    static var models: [any PersistentModel.Type] { [Workout.self] }

    @Model
    final class Workout {
        var legacyMinutes: String

        init(legacyMinutes: String) {
            self.legacyMinutes = legacyMinutes
        }
    }
}
```

```swift
import SwiftData

enum WorkoutV2: VersionedSchema {
    static let versionIdentifier = Schema.Version(2, 0, 0)
    static var models: [any PersistentModel.Type] { [Workout.self] }

    @Model
    final class Workout {
        var legacyMinutes: String
        var durationMinutes: Int?

        init(legacyMinutes: String) {
            self.legacyMinutes = legacyMinutes
        }
    }
}
```

```swift
import SwiftData

enum WorkoutV3: VersionedSchema {
    static let versionIdentifier = Schema.Version(3, 0, 0)
    static var models: [any PersistentModel.Type] { [Workout.self] }

    @Model
    final class Workout {
        var durationMinutes: Int?

        init(durationMinutes: Int) {
            self.durationMinutes = durationMinutes
        }
    }
}
```

```swift
import SwiftData

enum WorkoutMigrationPlan: SchemaMigrationPlan {
    enum BackfillError: Error {
        case invalidLegacyDuration(String)
    }

    static var schemas: [any VersionedSchema.Type] {
        [WorkoutV1.self, WorkoutV2.self, WorkoutV3.self]
    }

    static var stages: [MigrationStage] {
        [
            .custom(
                fromVersion: WorkoutV1.self,
                toVersion: WorkoutV2.self,
                willMigrate: nil,
                didMigrate: { context in
                    let workouts = try context.fetch(FetchDescriptor<WorkoutV2.Workout>())

                    for workout in workouts {
                        guard let minutes = Int(workout.legacyMinutes), minutes >= 0 else {
                            throw BackfillError.invalidLegacyDuration(workout.legacyMinutes)
                        }

                        workout.durationMinutes = minutes
                    }

                    try context.save()
                }
            ),
            .lightweight(fromVersion: WorkoutV2.self, toVersion: WorkoutV3.self)
        ]
    }
}
```

This small example fetches all rows for readability. Use a memory-bounded backfill if a real store can hold a large number of workouts. See [Apple's migration walkthrough](https://developer.apple.com/videos/play/wwdc2025/291/?time=459) and [Donny Wals on intermediate schemas](https://www.donnywals.com/a-deep-dive-into-swiftdata-migrations/).

## Test an on-disk upgrade

Put this Swift Testing example in a test target with access to the schema types above. The test writes V1 records to a unique file, closes the old store, then reopens that same file with V3 and the full plan. CloudKit is off; this verifies the local migration only.

```swift
import Foundation
import SwiftData
import Testing

@Test("A V1 store upgrades to V3 with integer durations")
@MainActor
func migratesWorkoutDurations() throws {
    let directory = FileManager.default.temporaryDirectory
        .appendingPathComponent(UUID().uuidString, isDirectory: true)
    try FileManager.default.createDirectory(at: directory, withIntermediateDirectories: true)

    defer { try? FileManager.default.removeItem(at: directory) }

    let configuration = ModelConfiguration(
        url: directory.appendingPathComponent("workouts.store"),
        cloudKitDatabase: .none
    )

    do {
        let old = try ModelContainer(
            for: Schema(versionedSchema: WorkoutV1.self),
            configurations: configuration
        )
        old.mainContext.insert(WorkoutV1.Workout(legacyMinutes: "45"))
        old.mainContext.insert(WorkoutV1.Workout(legacyMinutes: "9"))
        try old.mainContext.save()
    }

    let current = try ModelContainer(
        for: Schema(versionedSchema: WorkoutV3.self),
        migrationPlan: WorkoutMigrationPlan.self,
        configurations: configuration
    )
    let workouts = try current.mainContext.fetch(FetchDescriptor<WorkoutV3.Workout>())

    #expect(workouts.count == 2)
    #expect(workouts.compactMap(\.durationMinutes).sorted() == [9, 45])
}
```

In production, also keep store fixtures from versions you actually shipped. Test skipped releases, edge-case values, and whether relationships survive. If a widget or intent shares the file, [Apple recommends](https://developer.apple.com/videos/play/wwdc2026/8017/?time=173) making the main app responsible for migrating it rather than racing the extension.

## Decide what iCloud sync means

- **Same account, many devices:** SwiftData's built-in CloudKit sync fits this use case. Sync is asynchronous; a successful local save isn't confirmation that a second device has received it.
- **Different accounts editing the same data:** SwiftData's managed sync doesn't expose shared or public database scopes or `CKShare` invitations. For sharing, compare [Core Data's CloudKit sharing APIs](https://developer.apple.com/documentation/coredata/sharing-core-data-objects-between-icloud-users) or a separate sync layer.
- **Schema constraints:** Built-in sync requires optional relationships and doesn't support unique constraints or the `.deny` delete rule. For example, a child record may sync before its parent, so the app needs to handle the relationship being absent. A local schema that works without CloudKit isn't automatically a valid syncing schema.

Sources: [Apple's SwiftData CloudKit setup and schema requirements](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices) · [CloudKit configuration options](https://developer.apple.com/documentation/swiftdata/modelconfiguration/cloudkitdatabase-swift.struct)

**What I want to remember:** Test upgrades from a file, and don't confuse a local save with completed sync.

[Back to SwiftData](index.md)
