# Rust-specific guidelines

See also `common.md` for common guidelines.

- Do not change upstream import blocks. Instead, use our own downstream additional imports, wrapped with `// SC start`, `// SC end` comments in the lines above and below it.
- When adding a feature-gated field initializer, put the trailing `// SC` on the initializer itself (`field: value, // SC`). The `#[cfg(...)]` above it needs no separate marker.
