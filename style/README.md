# Style

**Draft.** Fill in each rule with its reason and a public example.

## Topics to cover

- Formatting: tool choice (swift-format or SwiftFormat), configuration, line length
- Linting: SwiftLint configuration, which rules are enabled and why
- Naming: types, protocols, generics, acronyms, file names
- Access control: default to the narrowest scope; what is `public` and why
- Documentation comments: when required, format
- File organization: one primary type per file, extensions, MARK usage
- Type design: prefer protocols over enums, keep types and files small, avoid unneeded nesting; see [type-design.md](type-design.md).
- Error handling: typed errors vs. generic, when to throw
- Imports: ordering, and avoiding unnecessary imports
