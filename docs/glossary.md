# Glossary

The words that mean something particular in this project, without implementation details. Code, documents and commits use them.

NOTE: preliminary glossary; qms documents are also only first iteration.

**Shape**:
What SHACL says that certain data should look like.
_Avoid_: schema, model

**Core**:
The Rust code that reads **shapes** as the standard says, for all that is built on it.
NOTE: may be composed of multiple crates, split is TBD

**Case**:
Shapes, data and an input, with the result that they should give, kept as files.
_Avoid_: fixture, example

**Store**:
A triple store that answers SPARQL.
_Avoid_: database, backend
