---
status: active
because: [req-same-everywhere, req-stores-agree]
---

# A case is a folder

Our end-to-end tests are data, next to the W3C suite and run by one runner in each language:

```text
cases/<set>/shapes.ttl            the shapes
cases/<set>/data.ttl              the data
cases/<set>/<case>/case.toml      what it shows, and the document it is about
cases/<set>/<case>/<input>        such as query.graphql
cases/<set>/<case>/<expected>     such as expected.json
```

- Cases of one set share their shapes and data.
- A result is compared by its meaning: graphs as graphs, lists without order unless the order was asked for.
- A folder that no runner picks up is a failure.

## Background

A `case` in `docs/qms/` says in words what one situation should give. The folder is its data, and the test that runs it is named after it.

NOTE: this may turn into a generic approach to running test cases to be taken up into `template`
