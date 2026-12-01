# What's Going On in Afukam's Head II

## Connecting the Dots, One Experiment at a Time

This repository is the second chapter of my cybersecurity learning and homelab journal.

I've realized that my approach to learning and building is not always linear. I often start with an idea, explore a technology, encounter a problem, discover something new, and later recognize how it connects to something I was already working on.

Rather than forcing every experiment into a predetermined sequence, I want to document that process.

This journal captures curiosity-driven experiments, technical troubleshooting, independent workstreams, and the connections that gradually turn separate ideas into a broader security environment.

**The idea is simple: connect the dots backwards.** Start with questions, build and test individual pieces, reflect on what they teach me, and connect them when the architecture and learning objectives become clearer.

## Current Workstreams

| Workstream | Current focus | Status |
|---|---|---|
| Network security and firewall lab | Build a virtual firewall and explore AWS-native network controls | Started — planning and compatibility checks |
| AWS Cowrie + Wazuh | Validate telemetry, detection logic, and controlled investigations | Active — detection/validation work |
| SIEM and detection learning | Continue developing platform skills across Elastic, Splunk, and Wazuh | Ongoing |

Workstream status is deliberately conservative: planned work is not described as configured, and configured work is not described as validated until there is evidence.

## Journal Entries

- [December 1, 2026 — Cowrie/Wazuh progress and firewall lab beginnings](./journal/2026-12-01.md)

## Network Security Lab

The first new workstream in this chapter is a firewall lab. The plan is to build and configure a virtual firewall, validate its policies in an isolated environment, and later assess how those controls can complement AWS-native security groups and network controls in the Cowrie/Wazuh environment.

- [Network security and firewall lab notes](./network-security/README.md)

## How This Journal Works

Each entry should capture:
- What I set out to do.
- What I actually configured or tested.
- What worked and what did not.
- Errors, constraints, and troubleshooting decisions.
- Evidence worth preserving.
- How the experiment may connect to another project.
- The next concrete step.

## Documentation Principles

- Be honest about progress; distinguish planned, attempted, configured, and verified work.
- Record technical decisions and why they were made.
- Prefer reproducible steps and sanitized evidence.
- Never publish credentials, tokens, private keys, or sensitive infrastructure details.
- Treat failures and limitations as useful engineering evidence.
- Do not force every experiment into a finished portfolio project.

## Part I — The Beginning

The first journal remains available here: [What-s-going-on-in-Afukam-s-head](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head).

Part I contains the earlier project history, including the original AWS Cowrie/Wazuh build, troubleshooting, detection development, and vulnerability-management notes. Part II continues from that foundation without erasing the earlier record.
