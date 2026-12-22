---
name: dns-resolution-debugging
description: "Find why a name resolves wrong, slowly, or not at all."
---

# DNS Resolution Debugging

Find why a name resolves wrong, slowly, or not at all.

## Workflow

1. Query the record type you actually need (A, AAAA, CNAME, MX, TXT) instead of guessing.
2. Compare answers from the authoritative server and a public resolver to spot stale caches.
3. Check TTL values before blaming propagation; low TTLs change fast, high ones do not.
4. Verify both IPv4 and IPv6 paths; a broken AAAA record breaks dual stack clients.
5. Confirm the full CNAME chain ends at a host that exists and answers.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
