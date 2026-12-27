---
status: active
---

# Shapes mean the same everywhere

As a developer who describes data in SHACL, I want a form, an API and a validator to read my shapes in the same way, so that what one of them accepts the others do not refuse or show differently.

## Background

Separate tools each read SHACL for themselves, and disagree in the details, such as what `sh:node` or `sh:deactivated` does.
