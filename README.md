# What's Going On in Afukam's Head II

## Connecting the Dots, One Experiment at a Time

This repository is the second chapter of my learning and homelab journal, dedicated to **network security experimentation and firewall development**.

I've realized that my approach to learning and building is not always linear. I often start with an idea, explore a technology, encounter a problem, discover something new, and later recognize how it connects to something I was already working on.

Rather than forcing every experiment into a predetermined sequence, I want to document that process.

**The idea is simple: connect the dots backwards.** Start with questions, build and test individual pieces, reflect on what they teach me, and connect them when the architecture and learning objectives become clearer.

## Main Workstream — Network Security and Firewall Lab

The focus of Part II is to build and configure a firewall in an isolated virtual environment, understand network boundaries and traffic policy, and later assess how validated controls can complement the AWS environment.

- [Network security and firewall lab notes](./network-security/README.md)
- [December 1, 2026 — Network security lab beginnings](./journal/2026-12-01.md)

**Current status:** Started — host compatibility and VirtualBox networking investigation. No virtual firewall has been installed or configured yet, and no AWS network controls have been changed as part of this lab.

## How This Connects to Part I

The AWS Cowrie honeypot + Wazuh SIEM project, including SIEM telemetry, detection engineering, investigation, controlled exposure, evidence sanitization, and final AWS shutdown, is **complete and documented in Part I**:

[What-s-going-on-in-Afukam-s-head](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head)

For the completed project's final results, see the [AWS Cowrie + Wazuh report](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head/blob/main/AWS-Cowrie-Wazuh-SIEM-Lab.md), [Phase 4 sanitized evidence](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head/tree/main/evidence/phase-4), and [finalization journal](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head/blob/main/journal/2026-12-19-finalization.md). These links provide project context only: the firewall lab has not been integrated with AWS, and no firewall protection claim is being made.

The firewall lab is a separate workstream for now. If and when the firewall is integrated with the AWS Cowrie/Wazuh architecture, that connection will be documented in both repositories with evidence.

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
- Never publish credentials, tokens, private keys, or sensitive network details.
- Treat failures and limitations as useful engineering evidence.
- Do not force every experiment into a finished portfolio project.

## Part I — SIEM and Detection Work

The first journal remains available here: [What-s-going-on-in-Afukam-s-head](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head). Part I contains the completed AWS Cowrie/Wazuh SIEM build, detection development, telemetry validation, vulnerability-management notes, Phase 4 evidence, and final shutdown record.
