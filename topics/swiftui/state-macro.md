---
title: "SwiftUI: The @State Macro"
---

## Preserving state isn't the same as avoiding initialization

SwiftUI can initialize a view struct many times without changing its identity. Its state storage survives those initializations.

With the old `@State` property wrapper, an inline expression such as `Model()` was evaluated eagerly each time the view was initialized. SwiftUI kept the existing state for that identity, so newly constructed models could be discarded. Expensive work or side effects in those initializers still happened.

The new macro defers that inline expression when state has a `private` or `fileprivate` getter:

```swift
@State private var model = Model()
```

Wider access retains the eager behavior. Privacy is therefore more than an ownership convention here: it affects initialization cost.

## What the expansion is really doing

Stripping away the generated compatibility machinery reveals three responsibilities:

- Hold lazy storage that captures a closure producing the initial value.
- Expose the stored value through `model`.
- Expose a binding through `$model`.

The underlying type is SwiftUI's public but undocumented `LazyState`. The generated expansion also preserves the old `_model` access path and handles cases such as initial values referring to static members.

The Base64 strings in the expansion communicate code and symbol names between macros; they aren't the mechanism that makes initialization lazy.

**The important distinction:** laziness doesn't inherently require a macro. The macro allows Apple to introduce it while preserving compatibility with existing property-wrapper usage.

Don't copy the expansion or depend on underscored APIs in application code. Use `@State`; the expansion is useful for understanding its behavior.

## Version context

The macro arrives with Xcode 27's SDKs. Its underlying lazy storage is available back to iOS 17 and macOS 14, so this behavior isn't limited to apps targeting iOS 27.

An older compiler using the property-wrapper implementation doesn't gain the lazy behavior merely because the app runs on a newer OS.

The exercise below is intended for Xcode 27 or later, targeting iOS 17 or macOS 14 or later. It hasn't been compiled or run as part of these notes.

## Exercise: recreate the view without replacing its state

Add these three files to a small SwiftUI app, then show `StateMacroExerciseView` from its root.

### LifetimeModel.swift

```swift
import Observation

@Observable
final class LifetimeModel {
    var count = 0

    init() {
        print("LifetimeModel.init")
    }

    deinit {
        print("LifetimeModel.deinit")
    }
}
```

### StateMacroChildView.swift

```swift
import SwiftUI

struct StateMacroChildView: View {
    @State private var model = LifetimeModel()

    init() {
        print("StateMacroChildView.init")
    }

    var body: some View {
        Button("Child count: \(model.count)") {
            model.count += 1
        }
    }
}
```

### StateMacroExerciseView.swift

```swift
import SwiftUI

struct StateMacroExerciseView: View {
    @State private var parentCount = 0
    @State private var childIdentity = 0

    var body: some View {
        VStack {
            Text("Parent count: \(parentCount)")

            StateMacroChildView()
                .id(childIdentity)

            Button("Recompute parent") {
                parentCount += 1
            }

            Button("Replace child identity") {
                childIdentity += 1
            }
        }
    }
}
```

### Try it

1. Increment the child count, then tap **Recompute parent** several times. Predict whether the child count resets and whether another model is initialized.
2. Temporarily remove `private` from the child's `@State` declaration. Repeat the experiment and compare the initialization logs, not just the displayed count.
3. Restore `private`, then tap **Replace child identity**. What happens to both the model and its count?
4. Expand the child's `@State` macro with and without `private`. Identify lazy storage, value access, binding access, and compatibility storage.

### Expected observations

- With private state and a stable identity, the child can be re-initialized without allocating another model. Its count survives.
- With wider-access state, child initialization can construct throwaway models even though the displayed count survives in SwiftUI's existing storage.
- Changing `.id` starts a new state lifetime: a fresh model is created and the child count resets. Don't rely on exact log ordering or immediate deallocation.

Changing identity is deliberate in this experiment, not a general fix for state initialization.

## What this doesn't solve

The inline initialization improvement doesn't solve lazy initialization of a view-owned model that needs arguments from the parent.

Also, seeding state from a parent isn't ongoing synchronization: changing a parent argument doesn't automatically replace state for the same view identity. Distinguish an intentional one-time seed from a live input.

Continue with [Lazy State from Parent Inputs](lazy-state.md) for that initialization pattern.

## References

- [Apple TN3211: Resolving SwiftUI source incompatibilities for State and ContentBuilder](https://developer.apple.com/documentation/technotes/tn3211-resolving-swiftui-source-incompatibilities-for-state-and-contentbuilder)

**What I want to remember:** State lifetime follows view identity; private inline `@State` now also avoids eagerly constructing discarded initial values.

[Back to SwiftUI](index.md)
