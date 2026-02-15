# CLAUDE.md

## Project Overview

Magnetite is a minimal Rust library crate (v0.0.1) licensed under MIT/Apache-2.0. The project is currently in its initial stage with placeholder scaffolding and no implemented functionality.

## Repository Structure

```
magnetite/
├── Cargo.toml          # Package manifest (no dependencies)
├── README.md           # Project readme (empty)
├── .gitignore          # Ignores target/, *.rs.bk, Cargo.lock
└── src/
    └── lib.rs          # Library root (placeholder test only)
```

## Build & Development Commands

| Command | Purpose |
|---------|---------|
| `cargo build` | Compile the library |
| `cargo test` | Run all tests |
| `cargo clippy` | Run linter (if clippy is installed) |
| `cargo fmt` | Format code |
| `cargo fmt --check` | Check formatting without modifying files |
| `cargo doc --open` | Generate and open API documentation |

## Dependencies

None. The project currently has no external dependencies.

## Testing

Tests use the built-in Rust test framework. Test modules are placed inline in source files using `#[cfg(test)]`:

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn it_works() {
    }
}
```

Run tests with `cargo test`.

## Code Conventions

- **Rust edition**: Not explicitly set in Cargo.toml (defaults to 2015)
- **Formatting**: Use `cargo fmt` (standard rustfmt defaults, no custom config)
- **Linting**: Use `cargo clippy` (no custom clippy config)
- **Testing**: Place tests in `#[cfg(test)] mod tests` blocks within each source file
- **License**: Dual MIT/Apache-2.0

## CI/CD

No CI/CD pipeline is currently configured.

## Key Notes for AI Assistants

- This is a library crate (`lib.rs`), not a binary — there is no `main.rs`
- `Cargo.lock` is gitignored (standard practice for library crates)
- The project has no external dependencies; add new ones to `[dependencies]` in `Cargo.toml`
- When adding new modules, declare them in `src/lib.rs` with `mod <name>;`
