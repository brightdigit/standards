# SwiftUI View State

## Limit `@State` in a view

A view with more than three `@State` properties should probably move that state into its own observable model: an `@Observable` class (or `ObservableObject` before iOS 17 / macOS 14), owned by the view with a single `@State` property.

```swift
@Observable
final class SignInModel {
  var email = ""
  var password = ""
  var isSubmitting = false
  var errorMessage: String?

  func submit() async { /* ... */ }
}

struct SignInView: View {
  @State private var model = SignInModel()
  // ...
}
```

**Why:** state spread across many `@State` properties usually comes with logic that reads and writes them together, and that logic ends up in the view body and its closures. A model gives the state and its logic one home that can be tested without rendering a view, and keeps the view focused on layout.

**Exceptions:** purely presentational state that never interacts with other state, such as whether a disclosure group is expanded, can stay in the view.
