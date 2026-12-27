---
status: draft
because: [need-one-reading, req-same-everywhere]
---

# One core in Rust reads the shapes

We let one Rust core read shapes, validate and compute node expressions, and use it from Python and, through WebAssembly, from the browser, because separate readers of one standard easily come to differ.

Validation and node expressions belong together: each calls the other.

## Consequences

- Rules, forms and GraphQL are built on the core, and do not read shapes for themselves.
- What goes beyond the standard, such as which GraphQL type inherits from which, stays with them.
- A call hands over a whole model or report, as crossing between languages often is slow.
