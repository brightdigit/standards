# Protocols Instead of Enums

## The rule

Do not reach for an `enum` by default. When the set of options will grow, when each option brings its own behavior, or when someone outside the module should be able to add one, use a protocol with one conforming type per option. Then add static members in constrained extensions so call sites still read like enum cases.

SwiftUI's styles are the model: `.buttonStyle(.bordered)` reads like an enum case, but `ButtonStyle` is a protocol and anyone can add a style.

**Why:** an enum is a closed list. Only the module that declares it can add a case, and every behavior is another `switch` over all of the cases. As the list grows:

- **Switch sprawl.** One option's logic is spread across every `switch` in the file. Adding an option means editing all of them.
- **Nobody else can add a case.** An app using a library's enum has to fork it or wrap it.
- **Adding a case breaks clients.** A new case in a public enum breaks every exhaustive `switch` written against it. [`@frozen` and `@unknown default` (SE-0192)](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0192-non-exhaustive-enums.md) exist because of this.
- **"Bags of data."** Associated values pile up, followed by computed properties that only make sense for some cases and return `nil` for the rest. An enum is also as large as its largest case.

## How SwiftUI styles work

1. **A protocol with one requirement.** [`ButtonStyle`](https://developer.apple.com/documentation/swiftui/buttonstyle) asks for `makeBody(configuration:)`.
2. **A configuration value.** [`ButtonStyleConfiguration`](https://developer.apple.com/documentation/swiftui/buttonstyleconfiguration) carries what the control knows (`label`, `role`, `isPressed`); the style decides how to draw it.
3. **One struct per style.** `BorderedButtonStyle`, `PlainButtonStyle` and your own styles sit side by side, and none of them knows about the others.
4. **The environment.** `.buttonStyle(_:)` stores the style so every button below that view uses it.

The same shape repeats in `ToggleStyle`, `LabelStyle`, `ProgressViewStyle`, `ListStyle` and `ShapeStyle` (see Apple's [Styling views](https://developer.apple.com/documentation/swiftui/view-styles)). It is the [strategy pattern](https://refactoring.guru/design-patterns/strategy): the control stays the same, and the style is swapped in.

## Static members with `where Self ==` (SE-0299)

[SE-0299](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0299-extend-generic-static-member-lookup.md) (Swift 5.5) lets Swift resolve a leading-dot member against static members declared in a protocol extension constrained with `Self ==`:

```swift
extension ButtonStyle where Self == PillButtonStyle {
  static var pill: PillButtonStyle { .init() }
  static func pill(tint: Color) -> PillButtonStyle { .init(tint: tint) }
}

Button("Subscribe") { ... }
  .buttonStyle(.pill(tint: .orange))
```

- Use a **static property** for an option with no arguments and a **static func** for an option that takes arguments, like an enum case with associated values.
- If the initializer throws, the member must be a throwing **static func**, and call sites need `try`.
- **The parameter must be generic** (`some ShareTarget` or `T: ShareTarget`). Leading-dot lookup does not work against `any ShareTarget`. Give public entry points a `some` overload if they currently take `any`. Changing a protocol requirement's parameter type is a breaking change for conformers.
- Put each option's extension in its own file, next to its type (see [small types](small-types.md)).

## Example

Before: an enum with a `switch` for every behavior.

```swift
enum ShareTarget {
  case clipboard
  case email(to: String)

  var title: String {
    switch self {
    case .clipboard: "Copy"
    case .email: "Email"
    }
  }

  func share(_ text: String) async throws {
    switch self {
    case .clipboard: ...
    case .email(let to): ...
    }
  }
}
```

After: a protocol, one struct per target, and static members.

```swift
protocol ShareTarget: Sendable {
  var title: String { get }
  func share(_ text: String) async throws
}

struct EmailTarget: ShareTarget {
  let recipient: String
  var title: String { "Email" }
  func share(_ text: String) async throws { ... }
}

extension ShareTarget where Self == EmailTarget {
  static func email(to recipient: String) -> EmailTarget { .init(recipient: recipient) }
}

func post(_ text: String, to target: some ShareTarget) async throws {
  try await target.share(text)
}

try await post("New episode is up", to: .email(to: "team@example.com"))
```

Call sites look the same as with the enum. When an app adds Bluesky, it writes `BlueskyTarget` and `static func bluesky(handle:)` in its own module, and nothing in the original code changes.

**In MistKit:** [#298](https://github.com/brightdigit/MistKit/pull/298) replaced the `AuthenticationMethod` enum, which had a `switch` per field and returned `nil` for most cases, with the [`Authenticator`](https://github.com/brightdigit/MistKit/blob/main/Sources/MistKit/Authentication/Authenticator.swift) protocol and three conforming structs. Each authenticator validates itself when it is created and signs its own requests, `TokenStorage` stores any of them without changing, and apps can add their own. [#518](https://github.com/brightdigit/MistKit/issues/518) adds the static members (`.apiToken(...)`, `.webAuthToken(...)`, `.serverToServer(...)`) to bring back the enum-style call sites.

The same pattern works well for test doubles and Swift Testing traits (`extension Trait where Self == ConditionTrait`).

## When to keep the enum

Keep an enum when the list is truly fixed and your code needs to handle every case: states, modes, results, wire formats and errors, such as `Result`, a network state, or a fixed set of HTTP methods. Use a protocol for looks, strategies, formatters, renderers, storage back ends and authentication methods.

| Need | Enum | Protocol + static members |
| --- | --- | --- |
| Add an option from another module | No | Yes |
| Add an option without breaking clients | Only with `@unknown default` | Yes |
| Exhaustive `switch` checked by the compiler | Yes | No |
| List every option (`CaseIterable`), such as for a picker | Yes | No |
| `Equatable` / `Hashable` for free | Yes | Per type, then type erasure to compare |
| Store mixed values in one array or property | Yes | Needs `any` or a wrapper like `AnyButtonStyle` |
| Each option's logic in one place | No | Yes |
| Code to write | One line per case | A struct and an extension per option |

**Quick test:** if adding an option means editing more than one `switch`, or a library user would want to add one, it should probably be a protocol.

If a `switch` only maps each case to a value, such as a string or another case, it does not need a protocol: use a dictionary instead. See [dictionaries instead of large switches](dictionaries-over-switches.md).

## Further reading

- Lucy Galik, ["This Should Have Been a Struct: The Case Against Enums"](https://swiftcraft.uk/2026/session/this-should-have-been-a-struct-the-case-against-enums), Swift Craft 2026
- [SE-0299: Extending Static Member Lookup in Generic Contexts](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0299-extend-generic-static-member-lookup.md)
- [SE-0192: Handling Future Enum Cases](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0192-non-exhaustive-enums.md)
- [SE-0335: Introduce existential `any`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0335-existential-any.md) and [SE-0352: Implicitly Opened Existentials](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0352-implicit-open-existentials.md)
