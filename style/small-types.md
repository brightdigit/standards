# Small Types and Files

## Split large types by role

Do not write one type that does everything. Moving a large type's code into extensions across files is a start, but the type still owns everything. Go further and split it by role:

1. **A tiny core protocol** that asks only for what cannot be derived.
2. **A plain protocol extension** that builds every feature it can from those requirements. Every conforming type gets them for free.
3. **A separate protocol for each separate job.**
4. **Constrained extensions** (`where Self: OtherProtocol`) for features that need two roles at once. Those methods only exist on a type that conforms to both, and the compiler checks it.

**Why:** a conforming type implements a few requirements and inherits the rest. A method that needs two capabilities does not exist without them, so there are no `as?` casts and no `fatalError("not supported")`. Each role protocol is small enough to mock in a test, and each file is small enough to review.

### Example: MistKit's record management

```swift
// RecordManaging.swift: the core requirements, nothing else
public protocol RecordManaging {
  func executeBatchOperations(_ operations: [RecordOperation]) async throws
  func queryAllRecords(recordType: String) async throws -> [RecordInfo]
}

// RecordManaging+Generic.swift: built only on the core requirements
extension RecordManaging {
  public func sync<T: CloudKitRecord>(_ records: [T]) async throws { ... }
  public func list<T: CloudKitRecord>(_ type: T.Type) async throws { ... }
}

// CloudKitRecordCollection.swift: a second role that knows nothing about CloudKit calls
public protocol CloudKitRecordCollection {
  associatedtype RecordTypeSetType: RecordTypeIterating
  static var recordTypes: RecordTypeSetType { get }
}

// RecordManaging+RecordCollection.swift: only for types that are both
extension RecordManaging where Self: CloudKitRecordCollection {
  public func listAllRecords() async throws { ... }
  public func deleteAllRecords() async throws { ... }
}
```

A concrete service implements two methods and gets six. `recordTypes` is a parameter pack (`RecordTypeSet<each RecordType>`), so the list of record types is part of the type instead of something registered at launch. See [MistKit's `RecordManagement` folder](https://github.com/brightdigit/MistKit/tree/main/Sources/MistKit/RecordManagement).

### Other uses of constrained extensions

- **Satisfy a requirement from another protocol:** `extension ServerEnvironment where Self: Loggable { var logger: LoggerType { Self.logger } }`.
- **Pick defaults from what the type already is:** `extension EnvironmentValue where Self: LosslessStringConvertible { ... }` and `extension EnvironmentValue where Self: RawRepresentable, RawValue == String { ... }`.
- **Static factories with `where Self ==`:** see [protocols instead of enums](protocols-over-enums.md).

### Watch for

- **Static dispatch.** A method that is only in an extension, and not declared in the protocol, cannot be customized by a conforming type. If it should be customizable, declare it as a requirement and give it a default in the extension.
- **Discoverability.** Autocomplete only shows constrained methods once a type conforms to every protocol they need. The file names help.
- **Too many tiny protocols.** Split by role, not by method. If two protocols are always adopted together, merge them.
- **Availability.** Parameter packs need macOS 14, iOS 17, tvOS 17 or watchOS 10 or later, so code that uses them carries an `@available` annotation.

## One concern per file

Name files after what they hold:

| File | Holds |
| --- | --- |
| `Type.swift` | The type or protocol and its core requirements |
| `Type+Concern.swift` | One concern, such as `Foo+Networking.swift` or `Foo+Codable.swift` |
| `Type+Generic.swift` | What every conforming type gets for free |
| `TypeA+TypeB.swift` | What a type gets when it conforms to both |

**Why:** the file list shows what a type does, and to find what a combination of protocols can do you open the file named after it. Small files are also easier to review and cause fewer merge conflicts.

## Don't nest types without a reason

If a type makes sense on its own, declare it at the top level in its own file. Nest a type only when it truly belongs to its parent's namespace.

**Why:** nested types make the parent's file balloon and hide the nested type from anyone reading the file list.

**Exceptions:** types that only mean something inside their parent, such as a `CodingKeys` enum.
