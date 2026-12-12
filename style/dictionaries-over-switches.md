# Dictionaries Instead of Large Switches

## The rule

When a `switch` only turns one value into another (a case into a string, a raw value into a case, a version number into a name), do not write the `switch`. Put the mapping in a `static let` dictionary and look the value up.

A lookup can miss, so handle the miss the same way every time:

1. Call `assertionFailure(...)` with a message that names the key and the type. In a debug build this stops the app at the missing entry.
2. Return a safe fallback: an `.unknown(rawValue)` case, a default value, or `nil`. In a release build the assertion is compiled out and the app keeps running.

```swift
guard let value = Self.table[key] else {
  assertionFailure("\(key) is missing from \(Self.self).table.")
  return fallback
}
return value
```

**Why:** a mapping is data, not control flow, and a `switch` hides that.

- **One line per entry.** A 30-case `switch` is 60 lines of `case` and `return`. The same table is 30 lines and reads like a table.
- **Switches come in pairs.** Mapping both ways means a second `switch` that has to stay in step with the first. One dictionary can be reversed (see `BidirectionalMap` below) so there is only one list to keep.
- **A table can be used as a value.** You can list its keys, filter them, merge in overrides, or pass it to a test. A `switch` can only be called.
- **Debug finds the gap; release survives it.** If a value you meant to map is missing from the table, `assertionFailure` stops a debug build at the lookup, and a release build uses the fallback. A `fatalError` or a force-unwrap would crash for your users instead. Values you never knew about, such as a new string from a server, are a separate case: route them to a fallback like `.unknown(rawValue)` before the lookup, without asserting.

## `assertionFailure`, `assert`, `precondition` and `fatalError`

| Call | Debug (`-Onone`) | Release (`-O`) | Use for |
| --- | --- | --- | --- |
| `assert(_:_:)` | Checks, stops on `false` | Removed | A condition that should always hold |
| `assertionFailure(_:)` | Stops | Removed | A branch that should never be reached, followed by a fallback |
| `precondition(_:_:)` | Checks, stops on `false` | Checks, stops on `false` | Caller misuse where continuing would corrupt data |
| `fatalError(_:)` | Stops | Stops | Truly impossible code, never a missing table entry |

- Use `assertionFailure` in a `guard ... else` or a branch you never expect to take, such as the merge closure `BidirectionalMap` uses for duplicates; use `assert` when you have a `Bool` to check.
- Never put work with side effects inside `assert(...)`. It does not run in release.
- Do not swap the assertion for a silent `?? default`. The point is that a missing entry is a bug you hear about in debug.

## Example: SimulatorServices

[SimulatorServices](https://github.com/brightdigit/SimulatorServices) decodes `simctl` JSON into enums such as `DeviceState`. Each enum has a closed set of known strings and an `.unknown(String)` case for anything new.

Without a table, each enum needs a `switch` to turn a raw option into a case, and another to turn it back:

```swift
extension DeviceState {
  init(rawOption: RawAvailableOptions) {
    switch rawOption {
    case .booted: self = .booted
    case .booting: self = .booting
    case .creating: self = .creating
    case .shuttingDown: self = .shuttingDown
    case .shutdown: self = .shutdown
    }
  }
}

extension DeviceState.RawAvailableOptions {
  init?(option: DeviceState) {
    switch option {
    case .booted: self = .booted
    case .booting: self = .booting
    // ...the same list again
    case .unknown: return nil
    }
  }
}
```

Instead, each enum lists its pairs once, in a [`BidirectionalMap`](https://github.com/brightdigit/SimulatorServices/blob/main/Sources/SimulatorServices/Support/BidirectionalMap.swift).

```swift
// DeviceState.swift
public static let rawOptions: BidirectionalMap<RawAvailableOptions, Self> = [
  .booted: .booted,
  .booting: .booting,
  .creating: .creating,
  .shuttingDown: .shuttingDown,
  .shutdown: .shutdown,
]
```

The lookup, the assertion and the fallback are written once, in a protocol extension that every enum shares ([`RawMapped.swift`](https://github.com/brightdigit/SimulatorServices/blob/main/Sources/SimulatorServices/Support/RawMapped.swift)):

```swift
extension RawMapped {
  public init(rawOption: RawAvailableOptions) {
    guard let value = Self.rawOptions[left: rawOption] else {
      assertionFailure("\(rawOption) is missing from \(Self.self).rawOptions.")
      self = .unknown(rawOption.rawValue)
      return
    }
    self = value
  }
}
```

`BidirectionalMap` builds the reverse dictionary itself, so there is only one list to maintain. Values must be unique: if two keys map to the same value, a debug build stops, and a release build keeps only one of the keys in the reverse table, so a round trip may not return the key you started with. [`DeviceState`](https://github.com/brightdigit/SimulatorServices/blob/main/Sources/SimulatorServices/Components/DeviceState.swift), [`Platform`](https://github.com/brightdigit/SimulatorServices/blob/main/Sources/SimulatorServices/Components/Platform.swift), `PairState`, `ProductFamily`, `RuntimeImageKind` and `RuntimeImageState` all use it, and none of them has a `switch` of its own.

### Only list the exceptions

When most values map to themselves, the table only needs the ones that don't. `simctl` still calls visionOS `xrOS`, so `Platform` keeps one entry and falls back to the raw value:

```swift
public static let displayNames: [Platform: String] = [.xrOS: "visionOS"]

public var displayName: String {
  Self.displayNames[self] ?? underlyingValue
}
```

Here a miss is expected, so there is no assertion.

## Raw values

Give a type a raw value only when the type really is that value: the string a server sends, the code in a file format, an identifier. Then `RawRepresentable` describes what the type is, and the compiler writes the mapping (`case shuttingDown = "Shutting Down"`).

Do not use a raw value to attach data to a case. A display name, an image name, a localized label or a sort order is not what the case *is*; it is something you look up for the case. Put it in a dictionary keyed by the case, like `Platform.displayNames`. Two signs a raw value is being misused:

- Changing the text a user sees would change what is encoded or stored.
- A case needs a second string, and the only way to add it is a `switch`.

When a raw value is real but the set can grow, such as data from a server or a command-line tool, keep the raw-value enum for the known options and map it to a public enum with an `.unknown(RawValue)` case through a `BidirectionalMap`, as SimulatorServices does. A raw-value enum cannot have associated values, so it has no other way to keep a value it does not recognize.

## Example: BushelKit macOS code names

[BushelKit](https://github.com/brightdigit/BushelKit) keeps macOS release names in a table ([`OSVer.swift`](https://github.com/brightdigit/BushelKit/blob/main/Sources/BushelUtilities/Extensions/OSVer.swift)):

```swift
private static let codeNames: [Int: String] = [
  11: "Big Sur",
  12: "Monterey",
  13: "Ventura",
  14: "Sonoma",
  15: "Sequoia",
  26: "Tahoe",
]
```

Adding a release is one line. Because it is a dictionary, `availableMajorVersions(onlyVirtualizationSupported:)` is just `codeNames.keys`, filtered; a `switch` could not list its own cases.

Callers choose how to handle a miss ([`MacOSVirtualization.swift`](https://github.com/brightdigit/BushelKit/blob/main/Sources/BushelMacOSCore/MacOSVirtualization.swift)):

```swift
public static func imageName(forMajorVersion majorVersion: Int) -> String? {
  guard let codeName = codeNameFor(majorVersion: majorVersion) else {
    assertionFailure("Missing Code Name for v\(majorVersion)")
    return nil
  }
  return "OSVersions/\(codeName)"
}

public static func codeNameFor(majorVersion: Int, withDefault defaultName: String) -> String {
  OSVer.macOSReleaseName(majorVersion: majorVersion) ?? defaultName
}
```

There are two paths. `imageName(forMajorVersion:)` treats a missing code name as a bug: a debug build stops at the assertion, and a release build gets `nil`. `codeNameFor(majorVersion:withDefault:)` (and `imageNameWithDefault`, which uses it) treats a missing name as expected and returns the version number without asserting. Use the first where every version should be in the table, and the second for display, where a new macOS should still show something.

## Getting exhaustiveness back with a test

A `switch` over an enum is checked by the compiler: add a case and every `switch` stops compiling until it handles it. A dictionary is not checked. Put the check in a test instead. Make the key type `CaseIterable` and test that every case has an entry:

```swift
@Test(arguments: DeviceState.RawAvailableOptions.allCases)
func everyRawOptionIsMapped(_ option: DeviceState.RawAvailableOptions) {
  #expect(DeviceState.rawOptions[left: option] != nil)
}
```

The test catches the missing entry on CI. The assertion is a second line of defense for known cases the test does not cover, and it is compiled out of release builds. A raw string that is not one of the known options never reaches the table: `RawDefined.init(rawValue:)` turns it into `.unknown` directly. See [Swift Testing](../testing/swift-testing.md) for how tests are organized.

## How this relates to protocols instead of enums

Both rules are about large `switch` statements, and they split by what each case carries:

- **Each case maps to data** (a string, a number, another case): use a dictionary.
- **Each case has its own behavior** (different code to run): use a protocol with a type per case; see [protocols instead of enums](protocols-over-enums.md).

A `switch` that does both is a sign to split it: move the data into a table and the behavior into conforming types.

## When to keep the switch

- **It is short.** Three or four cases in one place read fine as a `switch`.
- **It matches patterns.** Associated values, ranges, tuples and `where` clauses do not fit in a dictionary key.
- **The branches run different code.** That is control flow; see the protocol rule above if it grows.
- **You want the compiler to stop you.** State machines, `Result`, errors and other closed sets where a new case must be handled everywhere, now, are better as an exhaustive `switch` than as a table and a test.

**Quick test:** if every `case` in the `switch` is a single `return` or assignment of a constant, it should probably be a dictionary.
