---
status: active
because: [need-validate-anywhere, need-one-reading]
severity: high
likelihood: high
---

# Something unsupported is skipped in silence

When a shape uses a part of SHACL that the engine does not support, and nobody hears of it, wrong data passes as valid, which harms whoever relies on that data.
