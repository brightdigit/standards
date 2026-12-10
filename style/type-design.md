# Designing Types and Files

## Prefer protocols over enums

Do not reach for an `enum` by default. If the set of cases could grow, or each case brings its own behavior, define a protocol and make each case a conforming type.

To keep call sites as short as enum cases, add static members in constrained extensions of the protocol:

```swift
public protocol Authenticator {
  func authenticate(_ request: inout URLRequest) async throws
}

public struct TokenAuthenticator: Authenticator { /* ... */ }

extension Authenticator where Self == TokenAuthenticator {
  public static var token: TokenAuthenticator { .init() }
}

// Call site reads like an enum case:
let client = Client(authenticator: .token)
```

SwiftUI's styles (`ButtonStyle`, `ListStyle`, `LabelStyle`) are the model to follow: `.buttonStyle(.bordered)` looks like an enum case, but anyone can add a new style without editing the original type.

**Why:** an enum is closed. Adding a case means editing the enum and every `switch` over it, and per-case behavior piles up in those switches instead of living with the case. A protocol keeps each case's behavior in its own type and lets other modules add cases.

**Exceptions:** use an enum when the set of cases is truly fixed and the cases are plain data, such as the result of a comparison or a set of wire-format values that a server defines.

**Further reading:** Lucy Galik, ["This Should Have Been a Struct: The Case Against Enums"](https://swiftcraft.uk/2026/session/this-should-have-been-a-struct-the-case-against-enums) (Swift Craft 2026). See also [MistKit #518](https://github.com/brightdigit/MistKit/issues/518), which applies this to `Authenticator`.

## Keep types and files small

Do not write one type that does everything. Split a type's work by concern:

- **Extensions in separate files**, one concern per file, named `Type+Concern.swift` (for example `Foo+Networking.swift`, `Foo+Codable.swift`).
- **Protocols**, with default implementations in protocol extensions, and `where` clauses or constrained extensions so a capability is only available when its requirements are met at compile time.

**Why:** small files are easier to review, to navigate, and to change without merge conflicts. A type split by concern shows its responsibilities in the file list, and a type that keeps growing is a sign it should become several types.

## Don't nest types without a reason

If a type makes sense on its own, declare it at the top level in its own file. Nest a type only when it truly belongs to its parent's namespace, such as a `CodingKeys` enum or a configuration type used by nothing else.

**Why:** nested types make the parent's file balloon and hide the nested type from anyone browsing the file list. A type that is useful on its own will be reached for elsewhere, and then its `Parent.Child` name is noise.
