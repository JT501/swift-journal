---
title: "SwiftUI: Lazy State from Parent Inputs"
---

An inline `@State` initializer works well when a view can create its model without outside data. A different problem appears when the model needs an argument from its parent.

## Eager means now; lazy means when needed

This initializer creates a model immediately each time the view is initialized:

```swift
init(initialCount: Int) {
    _model = State(wrappedValue: CounterModel(count: initialCount))
}
```

Even with private state, moving construction into this initializer loses the inline `@State` macro's lazy behavior. SwiftUI preserves existing state for the same identity, but the new model has already been created and can be discarded.

A lazy initializer instead captures a closure:

```swift
_model = SwiftUI.LazyState {
    CounterModel(count: initialCount)
}
```

Creating the closure doesn't create the model. Lazy storage delays that work, avoiding throwaway models when the view is re-initialized with the same identity.

## Native storage and the convenience macro

SwiftUI's `LazyState` is a public but undocumented `DynamicProperty`, not a property wrapper. It provides the storage used by the new `@State` macro. A view can also store it directly and expose its wrapped value through a computed property.

The separate `LazyState` library provides an `@LazyState` macro that generates the accessors, including `$model` for bindings:

```swift
import LazyState
import SwiftUI

struct SeededCounterView: View {
    @LazyState private var model: CounterModel

    init(initialCount: Int) {
        _model = SwiftUI.LazyState {
            CounterModel(count: initialCount)
        }
    }

    var body: some View {
        Stepper("Count: \(model.count)", value: $model.count)
    }
}
```

`@LazyState` here is a third-party macro; `SwiftUI.LazyState` is Apple's storage type. The macro requires adding the library to the app. The exercise below uses native storage directly, without that dependency.

Because the native type is undocumented, weigh the maintenance risk before depending on it directly. Don't confuse public availability with a documented recommendation.

## Why not an optional and onAppear?

Making the model optional and creating it in `.onAppear` or `.task` can defer creation, but changes the shape of the view:

- The body must handle a model that doesn't exist yet.
- Optional chaining and fallback values can hide that initialization phase.
- Binding access becomes less straightforward.
- Appearance and task callbacks can run again; unguarded assignment can replace an existing model.

If using this approach for one-time initialization, guard against replacing an existing model. Don't use an implicitly unwrapped optional to avoid handling absence: the body can access it before the callback runs.

This approach also doesn't automatically synchronize the model with later parent inputs.

## A seed isn't a live connection

| Requirement | Appropriate data flow |
|---|---|
| Child owns editable state initialized from a starting value | One-time seed in owned state |
| Child displays the parent's current value | Plain input property |
| Child edits the parent's value | `@Binding` |
| Child uses an existing parent-owned observable model | Pass that model; use `@Bindable` when bindings are needed |
| A different entity should start a fresh editing session | Deliberately change identity using a stable entity ID |

Lazy initialization changes **when construction happens**, not **who owns the state**. A later `initialCount` doesn't overwrite the child's existing count.

Changing `.id` discards the entire old state lifetime, not just one field. Don't use it as a general synchronization mechanism.

## Exercise: seed once, edit independently

Add these files to a SwiftUI app. This uses Xcode 27's SDKs and targets iOS 17 or macOS 14 or later. The snippets haven't been compiled or run as part of these notes.

### CounterModel.swift

```swift
import Observation

@Observable
final class CounterModel {
    var count: Int

    init(count: Int) {
        self.count = count

        print("CounterModel.init: \(count)")
    }
}
```

### SeededCounterView.swift

Use this native-storage version instead of the macro version above:

```swift
import SwiftUI

struct SeededCounterView: View {
    private let modelStorage: SwiftUI.LazyState<CounterModel>

    private var model: CounterModel {
        modelStorage.wrappedValue
    }

    init(initialCount: Int) {
        modelStorage = SwiftUI.LazyState {
            CounterModel(count: initialCount)
        }
    }

    var body: some View {
        @Bindable var model = model

        Stepper("Child count: \(model.count)", value: $model.count)
    }
}
```

### LazyStateExerciseView.swift

```swift
import SwiftUI

struct LazyStateExerciseView: View {
    @State private var seed = 10
    @State private var session = 0

    var body: some View {
        VStack {
            Stepper("Parent seed: \(seed)", value: $seed)

            SeededCounterView(initialCount: seed)
                .id(session)

            Button("Start new child session") {
                session += 1
            }
        }
    }
}
```

1. Show `LazyStateExerciseView` and increment the child's count.
2. Change the parent's seed. Predict the child's count and whether another model is constructed.
3. Start a new child session. Predict which seed the new model receives.
4. If using the macro library, replace the native-storage child with the macro version and compare behavior.

**Expected:** The child keeps its own edits while its identity stays the same, without creating throwaway models on parent updates. Starting a new session creates a model using the current seed.

**What I want to remember:** Capture the initial value lazily, but keep ownership explicit. A seed starts local state; a binding connects state.

[Back to SwiftUI](index.md)
