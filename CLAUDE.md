# CLAUDE.md

This file provides guidance for AI assistants working with the magnetite codebase.

## Project Overview

Magnetite is a Rust library crate. The project is at an early stage with a minimal scaffold in place.

- **Language**: Rust
- **Crate type**: Library (`src/lib.rs`)
- **License**: MIT/Apache-2.0
- **Author**: Brian Martin

## Repository Structure

```
magnetite/
├── Cargo.toml          # Package manifest and dependency declarations
├── README.md           # Project readme
├── src/
│   └── lib.rs          # Library entry point
└── CLAUDE.md           # This file
```

## Build & Development Commands

```sh
# Build the library
cargo build

# Build in release mode
cargo build --release

# Run all tests
cargo test

# Run a specific test by name
cargo test <test_name>

# Check code without producing binaries (faster feedback)
cargo check

# Format code
cargo fmt

# Run the linter
cargo clippy
```

## Testing

Tests use the standard Rust `#[cfg(test)]` module pattern with `#[test]` attributes. Tests live inline in source files under a `mod tests` block.

Run the full test suite with `cargo test`.

## Dependencies

There are currently no external dependencies. The project builds against the Rust standard library only.

## Code Conventions

- Follow standard Rust idioms and naming conventions (snake_case for functions/variables, CamelCase for types).
- Use `cargo fmt` to format code before committing.
- Use `cargo clippy` to catch common mistakes and improve code quality.
- Keep the `Cargo.lock` out of version control (it is gitignored, standard practice for library crates).
