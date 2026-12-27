---
status: draft
because: [need-one-reading, need-derive-from-shapes]
---

# Sophia and R2C2 for RDF

We build on [Sophia](https://github.com/pchampin/sophia_rs), on the common API of the W3C community group [R2C2](https://github.com/w3c-cg/r2c2), or on both, because they describe RDF as traits: the engine then works on any graph that offers them, and does not tie its users to one store.

## Alternatives

**Oxigraph's crates**, on which several other engines build. Their SPARQL covers more, so we may still need parts of them.

## Consequences

As of December 2026, R2C2 has crates for statements only, and has not published them, while a crate on crates.io can only depend on published ones. So we start with Sophia.

To try before we rely on it: whether Sophia's SPARQL is complete enough, which it calls partial, and how fast it is in the browser.
