---
name: reading-network-logs
description: "Turn connection logs into a diagnosis."
---

# Reading Network Logs

Turn connection logs into a diagnosis.

## Workflow

1. Correlate timestamps across client, server, and firewall before theorizing.
2. Group failures by error type, destination, and time window to find the pattern.
3. Look for the first failure, not the loudest; cascades hide the cause.
4. Check whether errors affect one client, one subnet, or everyone.
5. Write down the timeline so the next incident starts from evidence.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
