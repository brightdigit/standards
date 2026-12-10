# Organizing tests with Swift Testing

**Draft.** Proposed in [decision 0002](../decisions/0002-swift-testing-organization.md). It has not been confirmed as final BrightDigit practice yet.

These rules cover how a Swift Testing target is laid out: suite names, file names, test data, helpers, and tests that depend on the OS version. They apply to new test targets and to XCTest targets as they are migrated.

## Use Swift Testing for new tests

**Rule:** Write new tests with Swift Testing (`import Testing`, `@Suite`, `@Test`, `#expect`, `#require`). Keep XCTest only for what Swift Testing can't do yet, such as UI tests and performance metrics.

**Why:** Swift Testing runs tests in parallel by default, supports `async` directly, and gives readable failure messages from plain Swift expressions.

**Exceptions:** UI test targets (`XCUIApplication`) and `measure` performance tests stay on XCTest.

When migrating, replace each XCTest call with its Swift Testing equivalent rather than mixing the two in one file:

| XCTest | Swift Testing |
| --- | --- |
| `class FooTests: XCTestCase` | `@Suite("Foo") struct FooTests` |
| `func testSomething()` | `@Test("Something") func something()` |
| `XCTAssertEqual(a, b)` | `#expect(a == b)` |
| `XCTAssertTrue(x)` / `XCTAssertFalse(x)` | `#expect(x)` / `#expect(!x)` |
| `XCTAssertNil(x)` / `XCTAssertNotNil(x)` | `#expect(x == nil)` / `#expect(x != nil)` |
| `XCTAssertThrowsError` | `#expect(throws:)` |
| `XCTUnwrap(x)` | `try #require(x)` |
| `XCTFail("…")` | `Issue.record("…")` |
| `setUp()` | `init()` |
| Expectations and `wait(for:)` | `async` tests, or `confirmation` for callbacks |

## Pick a simple or a hierarchical suite

**Rule:** A type with a small, focused set of tests (about ten or fewer, with no distinct categories) gets one suite struct in one file. A type whose tests fall into categories (validation, errors, concurrency and so on), or will grow, gets a hierarchical suite: an empty enum as the parent and one struct per category.

**Why:** A single struct is the least ceremony for a small type. Once a type has categories, splitting them keeps each file short and lets each category hold its own test data.

**Example:**

```swift
// File: FieldValueTests.swift
import Testing

@Suite("Field Value")
internal struct FieldValueTests {
  @Test("Create field value from string")
  internal func createFromString() {
    #expect(FieldValue.string("Hello").stringValue == "Hello")
  }
}
```

## Name hierarchical suites `<Type>Tests+<Category>`

**Rule:** The parent enum is the production type's name with `Tests` added. Each category is a struct nested in an extension of that enum, named for the category alone, without `Tests`. Each file is named `<Parent>+<Child>.swift`.

```swift
// File: UserManagerTests.swift
import Testing

@Suite("User Manager")
internal enum UserManagerTests {}
```

```swift
// File: UserManagerTests+Validation.swift
import Testing
@testable import MyLibrary

extension UserManagerTests {
  @Suite("Validation")
  internal struct Validation {
    private static let validUserID = "user123"
    private static let emptyUserID = ""

    @Test("Accept a well-formed user ID")
    internal func acceptWellFormedID() {
      #expect(UserManager.validateUserID(Self.validUserID))
    }

    @Test("Reject an empty user ID")
    internal func rejectEmptyID() {
      #expect(!UserManager.validateUserID(Self.emptyUserID))
    }
  }
}
```

```
Tests/MyLibraryTests/
└── UserManager/
    ├── UserManagerTests.swift              # enum UserManagerTests {}
    ├── UserManagerTests+Basic.swift        # struct Basic
    ├── UserManagerTests+Validation.swift   # struct Validation
    ├── UserManagerTests+Errors.swift       # struct Errors
    └── UserManager+TestHelpers.swift       # helpers on the production type
```

**Why:**

- `Tests` appears once. `UserManagerTests.ValidationTests` says "tests" twice and adds nothing.
- The parent must not reuse the production type's name. A test-target enum named `UserManager` shadows the real `UserManager`, so `UserManager.validateUserID(_:)` stops compiling inside the suite. (The alternative layout, `enum UserManager` with `struct ValidationTests`, fails this way. See [decision 0002](../decisions/0002-swift-testing-organization.md).)
- File names match type names, so a file can be found from a test's name in the results.

**Example:** [MistKit](https://github.com/brightdigit/MistKit) organizes its test target this way.

**Exceptions:** None for new targets. An existing target that already uses another consistent layout can keep it until it is next reorganized.

### Category names

Use these names where they fit, so the same category reads the same across packages: `Basic`, `Initialization`, `Validation`, `Errors`, `Concurrent`, `Integration`, `Performance`.

### One category per file

**Rule:** Each `<Parent>+<Category>.swift` file holds one category struct. Keep the hierarchy to two levels, or three at most.

**Why:** One file per category keeps diffs and merge conflicts local, and deep nesting makes test names hard to read in the results.

## Keep test data in `private static let`

**Rule:** Test data lives in the suite struct as `private static let` constants with descriptive names, read through `Self.`. Don't share mutable state between tests.

**Why:** Swift Testing runs tests in parallel and creates a new suite instance for each test, so instance state can't carry between tests, and shared mutable state would race. Static constants are immutable, so any test can read them at any time.

## Put helpers on the production type

**Rule:** Test-only helpers (factory methods, async wrappers) go in an extension of the production type, in the test target, in a file named `<Type>+TestHelpers.swift`. Don't put helpers on the test enum.

**Why:** Helpers on the production type read naturally at the call site (`UserManager.testInstance()`) and can be used from every category. Keeping the file in the test target keeps them out of the shipped product.

## Order a suite's sections

**Rule:** Within a suite, group tests with `// MARK: -` sections in this order, skipping any that don't apply:

1. Test Data Setup
2. Initialization Tests
3. Functional Tests
4. Error Handling Tests
5. Concurrent Tests
6. Edge Cases
7. Performance Tests
8. Integration Tests

**Why:** Data first, then the happy path, then the cases that build on it. A reader finds the same section in the same place in every file.

## Gate OS-dependent tests with a `Platform` helper

**Rule:** When tests need an OS version or an API that isn't on every platform the package supports, put the check in one `internal enum Platform` in the test target, and apply it with `.enabled(if:)` on the suite (or test) that needs it. Inside the test body, use the `#available` guard the compiler asks for. Record an issue in its `else` branch rather than returning silently.

```swift
// File: Platform.swift
internal enum Platform {
  /// CryptoKit signing: macOS 11, iOS 14, tvOS 14, watchOS 7.
  internal static let isCryptoAvailable: Bool = {
    if #available(macOS 11.0, iOS 14.0, tvOS 14.0, watchOS 7.0, *) {
      return true
    }
    return false
  }()
}
```

```swift
@Suite("Request Signing", .enabled(if: Platform.isCryptoAvailable))
internal struct Signing {
  @Test("Sign a request with a P-256 key")
  internal func signRequest() throws {
    guard #available(macOS 11.0, iOS 14.0, tvOS 14.0, watchOS 7.0, *) else {
      Issue.record("Ran on an OS without CryptoKit signing.")
      return
    }
    // ...
  }
}
```

**Why:** One place lists each requirement and its versions, and the trait shows a skipped test as skipped in the results instead of as a silent pass. A trait on the suite covers every test in it; don't repeat it on each test.

**Exceptions:** For a whole platform rather than an OS version, use `#if os(…)` around the suite. `os()` works only in compile-time conditions, not in `.enabled(if:)`.

Use `.disabled("reason")` to skip a test temporarily, and always give the reason. Prefer `.bug(…)` alongside it when there is an issue to link.

## Further reading

- [Swift Testing documentation](https://developer.apple.com/documentation/testing)
- [Migrating a test from XCTest](https://developer.apple.com/documentation/testing/migratingfromxctest)
