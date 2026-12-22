# networking-fundamentals-skills

Practical networking fundamentals: DNS, HTTP, TLS, ports, and diagnosing why a connection fails layer by layer. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [dns-resolution-debugging](skills/dns-resolution-debugging/SKILL.md) | Find why a name resolves wrong, slowly, or not at all. |
| [http-request-lifecycle](skills/http-request-lifecycle/SKILL.md) | Trace a request from URL to response without hand waving. |
| [tls-certificates-basics](skills/tls-certificates-basics/SKILL.md) | Understand what a certificate proves and why browsers reject it. |
| [ports-and-firewalls](skills/ports-and-firewalls/SKILL.md) | Reason about which traffic is allowed where, and prove it. |
| [tcp-vs-udp-choices](skills/tcp-vs-udp-choices/SKILL.md) | Pick the transport that matches the delivery guarantee you need. |
| [latency-bandwidth-diagnosis](skills/latency-bandwidth-diagnosis/SKILL.md) | Separate slow because far from slow because full. |
| [home-network-troubleshooting](skills/home-network-troubleshooting/SKILL.md) | Fix home network problems in order instead of rebooting everything. |
| [vpn-concepts-practice](skills/vpn-concepts-practice/SKILL.md) | Know what a VPN does and does not protect. |
| [reading-network-logs](skills/reading-network-logs/SKILL.md) | Turn connection logs into a diagnosis. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Only probe networks and hosts you own or are explicitly authorized to test; diagnostics on other people's systems need permission first.

## License

MIT. See [LICENSE](LICENSE).
