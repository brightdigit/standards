# Architecture

**Draft.** Fill in each rule with its reason and a public example.

## Topics to cover

- Package structure: library target, executable target, test target layout
- Platform support: minimum OS versions and Swift language mode
- Concurrency: Swift 6 strict concurrency, actors, `Sendable`, avoiding unchecked escapes
- Dependencies: when to add one, how to pin versions, preferring few and well-maintained
- Server-side Swift: Vapor conventions and deployment targets
- Modularity: splitting targets, keeping platform-specific code isolated
- Public API design: stability, deprecation policy, semantic versioning
- SwiftUI state: move a view's state into an observable model past three `@State` properties; see [swiftui-state.md](swiftui-state.md).
