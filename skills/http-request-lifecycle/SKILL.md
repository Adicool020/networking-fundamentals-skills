---
name: http-request-lifecycle
description: "Trace a request from URL to response without hand waving."
---

# HTTP Request Lifecycle

Trace a request from URL to response without hand waving.

## Workflow

1. Break the URL into scheme, host, port, path, and query and check each part.
2. Read status codes by class: 3xx redirect, 4xx client problem, 5xx server problem.
3. Inspect headers for caching, content type, and redirects before reading the body.
4. Distinguish connection errors, TLS errors, and HTTP errors; they have different owners.
5. Reproduce with curl -v to see DNS, connect, TLS, and headers in one trace.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
