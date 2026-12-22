---
name: latency-bandwidth-diagnosis
description: "Separate slow because far from slow because full."
---

# Latency and Bandwidth Diagnosis

Separate slow because far from slow because full.

## Workflow

1. Measure round trip time and throughput separately; they fail independently.
2. Use ping for reachability and rough latency, traceroute for the path, iperf for throughput.
3. Check for bufferbloat: latency that explodes only while the link is busy.
4. Compare wired and wireless before blaming the provider.
5. Record baseline numbers when things work so incidents have a reference.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
