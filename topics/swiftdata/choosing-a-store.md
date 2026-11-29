---
title: "SwiftData: When to Choose Another Store"
---

SwiftData is a good default for an Apple-platform app with straightforward model fetches and edits, and optionally private iCloud sync. Don't switch just because the dataset might grow. Prototype the feature that actually stretches the persistence layer and measure it on a target device.

| If the app needs… | What to check before choosing SwiftData |
|---|---|
| **A large import or bulk update** | SwiftData can delete by predicate and fetch models in batches, but it doesn't expose equivalents to Core Data's [batch insert](https://developer.apple.com/documentation/coredata/nsbatchinsertrequest) or [batch update](https://developer.apple.com/documentation/coredata/nsbatchupdaterequest). Try chunked saves in short-lived contexts first and measure time and memory. [Apple's guidance on large datasets](https://developer.apple.com/videos/play/wwdc2026/8017/?time=288) |
| **A spending report grouped by category** | `fetchCount` returns a count without loading model objects. For `SUM` or `AVG` grouped by category, look at SQL or an applicable Core Data aggregate fetch. A sectioned query doesn't return those totals. [Apple Group Lab on aggregation](https://developer.apple.com/videos/play/wwdc2026/8017/?time=812) |
| **Ranked search over a notes archive** | A substring filter is enough for simple matching. SwiftData doesn't expose a built-in equivalent to [SQLite FTS5](https://sqlite.org/fts5.html) for tokenization, ranking, and highlighting. Compare a separate search index or a SQLite-backed store if those are core requirements. [Apple's substring search example](https://developer.apple.com/videos/play/wwdc2026/275/) |
| **A grocery list two people can edit** | Test with two iCloud accounts, not two devices signed into the same account. Compare [Core Data with CloudKit sharing](https://developer.apple.com/documentation/coredata/sharing-core-data-objects-between-icloud-users) or a dedicated sync layer. |

## What a report query gives you

This SQL is for a schema you own, **not** SwiftData's backing file. It returns one row per category without creating an app model for every expense. The example assumes all amounts are stored in cents in the same currency.

```sql
SELECT category, SUM(amount_cents) AS total_cents
FROM expense
GROUP BY category
ORDER BY total_cents DESC, category;
```

If most of an existing SwiftData app works well, one missing operation doesn't necessarily require a rewrite. Apple documents [running Core Data and SwiftData against the same compatible store](https://developer.apple.com/documentation/coredata/adopting-swiftdata-for-a-core-data-app). That requires keeping the schemas aligned and enabling persistent history on the Core Data stack. It's not a reason to run raw SQL directly on a SwiftData-owned file.

**What I want to remember:** Choose the store by testing the app's hardest persistence requirement, not by comparing CRUD demos.

[Back to SwiftData](index.md)
