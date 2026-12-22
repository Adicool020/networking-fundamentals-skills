---
name: vpn-concepts-practice
description: "Know what a VPN does and does not protect."
---

# VPN Concepts in Practice

Know what a VPN does and does not protect.

## Workflow

1. A VPN encrypts traffic to the VPN server; beyond it, normal internet rules apply.
2. Full tunnel routes everything through the VPN, split tunnel only chosen traffic.
3. Check DNS leaks: queries should follow the tunnel if privacy is the goal.
4. Expect some speed loss from encryption and distance; pick nearby servers.
5. A VPN does not make you anonymous or fix a compromised device.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
