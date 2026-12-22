---
name: tcp-vs-udp-choices
description: "Pick the transport that matches the delivery guarantee you need."
---

# TCP vs UDP Choices

Pick the transport that matches the delivery guarantee you need.

## Workflow

1. Use TCP when every byte must arrive in order, like files and web pages.
2. Use UDP when freshness beats completeness, like live media or game state.
3. Remember UDP has no built in retries, ordering, or congestion control; you add them.
4. Watch packet size on UDP to avoid fragmentation surprises.
5. Test under loss and latency, not only on a perfect local network.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
