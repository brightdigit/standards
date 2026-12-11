# Style

**Draft.** Fill in each rule with its reason and a public example.

## Topics to cover

- Formatting: tool choice (swift-format or SwiftFormat), configuration, line length
- Linting: SwiftLint configuration, which rules are enabled and why
- Naming: types, protocols, generics, acronyms, file names
- Access control: default to the narrowest scope; what is `public` and why
- Documentation comments: when required, format
- File organization: one primary type per file, extensions, MARK usage
- Protocols instead of enums, with SE-0299 static members; see [protocols-over-enums.md](protocols-over-enums.md).
- Dictionaries instead of large switches, with `assertionFailure` and a fallback on a missing key; see [dictionaries-over-switches.md](dictionaries-over-switches.md).
- Small types and files: split by role with constrained extensions, one concern per file, no needless nesting; see [small-types.md](small-types.md).
- Error handling: typed errors vs. generic, when to throw
- Imports: ordering, and avoiding unnecessary imports
