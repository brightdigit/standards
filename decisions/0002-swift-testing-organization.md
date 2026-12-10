# 0002. Name hierarchical Swift Testing suites `<Type>Tests+<Category>`

- **Status:** proposed
- **Date:** 2026-12-10

## Context

Swift Testing lets suites nest, so a type's tests can be split into an empty parent enum and one struct per category, each in its own file. That leaves the question of where the word `Tests` goes. Two layouts have been used:

- **Pattern A:** the parent carries it. `enum UserManagerTests`, with `struct Validation`, in `UserManagerTests+Validation.swift`.
- **Pattern B:** the child carries it. `enum UserManager`, with `struct ValidationTests`, in `UserManager+ValidationTests.swift`.

Both avoid the redundant `UserManagerTests.ValidationTests`. Earlier guidance treated them as equally valid and asked each project to pick one.

Pattern B gives the test-target enum the production type's exact name. In the test target that enum shadows the imported type, so inside the suite `UserManager.validateUserID(_:)` resolves to the empty enum and fails with "type 'UserManager' has no member 'validateUserID'". Working around it means qualifying every call with the module name (`MyLibrary.UserManager`).

## Decision

Use Pattern A everywhere: the parent enum is `<Type>Tests`, each category struct is named for the category alone, and each file is `<Type>Tests+<Category>.swift`. Test helpers go in an extension of the production type, in `<Type>+TestHelpers.swift`. The full standard is in [testing/swift-testing.md](../testing/swift-testing.md).

## Consequences

- Production types can be used inside suites without module qualification.
- Every BrightDigit package lays out tests the same way, so a test can be found from its name in the results.
- Test names in results read `UserManagerTests/Validation/rejectEmptyID`, which is short and still says what is tested.
- Existing targets that use Pattern B need renaming when they are next reorganized.
