# What's Going On in Afukam's Head II

## Connecting the Dots, One Experiment at a Time

This repository is the second chapter of my learning and homelab journal, focused on **network security experimentation and firewall development**.

The aim is to document the actual engineering process: selecting a compatible platform, configuring network interfaces, testing traffic policy, investigating failures, and preserving evidence. Planned work, configured state, and verified outcomes are kept separate.

## Main Workstream — IPFire Network Security Lab

The lab uses IPFire 2.29 (aarch64, Core Update 206) in VirtualBox on an Apple Silicon Mac.

Recorded initial configuration:
- RED interface: DHCP (observed address 10.0.2.15 in the NAT setup).
- GREEN interface: 192.168.10.1/24.
- GREEN DHCP pool: 192.168.10.100–192.168.10.200.
- Local search domain: nsalab.local.

The firewall and basic interfaces/DHCP settings have been configured. **End-to-end client connectivity and firewall policy behavior still require validation.** The earlier VirtualBox host-only adapter issue remains relevant; confirm the live adapter/network mapping before treating the recorded interface addresses as currently reachable.

- [Network security lab notes](./network-security/README.md)
- [December 1, 2026 — Initial lab journal](./journal/2026-12-01.md)

## How This Connects to Part I

The AWS Cowrie honeypot + Wazuh SIEM project is complete and documented separately in [Part I](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head).

The firewall lab is an independent workstream. It has not been integrated with AWS, and no claim is made that it protects the Cowrie/Wazuh environment.

## Next steps

1. Recheck the VirtualBox VM state and RED/GREEN adapter mappings.
2. Attach an isolated test client to GREEN.
3. Validate DHCP lease, default gateway, and DNS resolution.
4. Inspect and document the actual IPFire firewall policy.
5. Run controlled allowed/denied traffic tests and retain sanitized logs/screenshots.
6. Record any policy changes and retest before considering the lab complete.

## Documentation principles

- Be honest about progress; distinguish planned, attempted, configured, and verified work.
- Record technical decisions, errors, constraints, and troubleshooting.
- Prefer reproducible steps and sanitized evidence.
- Never publish credentials, tokens, private keys, or sensitive network details.
- Do not claim AWS integration or firewall protection without direct validation.
