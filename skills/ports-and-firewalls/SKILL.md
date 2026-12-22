---
name: ports-and-firewalls
description: "Reason about which traffic is allowed where, and prove it."
---

# Ports and Firewalls

Reason about which traffic is allowed where, and prove it.

## Workflow

1. List listening sockets on the host before blaming the network.
2. Test reachability from the actual client network, not only from localhost.
3. Remember firewalls filter by direction, protocol, port, and source together.
4. Distinguish refused (host reachable, nothing listening) from timeout (filtered or down).
5. Open the smallest port range that works and document why each rule exists.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
