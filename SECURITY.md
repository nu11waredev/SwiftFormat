# Security review notes

See the [upstream security information](https://github.com/nicklockwood/SwiftFormat/security) for nicklockwood/SwiftFormat.

- For file discovery or output changes, verify that the configured exclusion and symlink policy still controls which source files can be written. Check that lint and dry-run leave source files untouched. See the [CLI implementation](Sources/CommandLine.swift) and [CLI tests](Tests/CommandLineTests.swift).
- For tokenization changes, check that malformed source reports a controlled error and terminates without rewriting the input. See the [tokenizer tests](Tests/TokenizerTests.swift) and [CLI implementation](Sources/CommandLine.swift).
