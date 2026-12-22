---
name: tls-certificates-basics
description: "Understand what a certificate proves and why browsers reject it."
---

# TLS Certificates Basics

Understand what a certificate proves and why browsers reject it.

## Workflow

1. Check the certificate names cover the exact hostname, including www variants.
2. Verify expiry dates and automate renewal well before the deadline.
3. Confirm the full chain is served, not just the leaf certificate.
4. Match the private key to the certificate; a mismatch fails the handshake.
5. Never train users to click through certificate warnings on real services.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.
- Document what was actually done, with dates and versions, so results stay reproducible.
