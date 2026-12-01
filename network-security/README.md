# Network Security Lab — Firewall Foundation

_Status: Started · Last updated: 2026-12-01_

## Purpose

Build and configure a firewall in an isolated virtual lab, learn how network policies work, and later assess how the validated controls can be applied to the wider AWS Cowrie/Wazuh environment.

This workstream is intentionally separate at first. The virtual firewall and AWS-native controls will be explored independently before integration is considered.

## Chosen direction

The lab will explore both:

1. **Virtual firewall:** build a firewall appliance in VirtualBox, configure interfaces and policies, and test traffic in an isolated topology.
2. **AWS-native network controls:** review security groups, network ACLs, and host-level firewall controls for the Cowrie/Wazuh environment.

No AWS firewall changes have been made as part of starting this lab.

## Host environment and compatibility findings

- Host: Apple M1 Max, ARM64.
- Memory: 64 GB.
- Free disk space reported during setup: approximately 315 GB.
- VirtualBox: 7.2.8.
- VirtualBox recognizes the ARM64 host.
- Standard pfSense and OPNsense images are generally x86-64, so compatibility with this ARM host is a constraint.
- IPFire was identified as a possible ARM64 candidate for further investigation; it has not been installed or tested yet.

## VirtualBox networking progress

- The Mac Wi-Fi interface `en0` was visible as an available bridged interface.
- Creating a Host-Only network through the legacy `/dev/vboxnetctl` path failed.
- The next route is to inspect Host-Only networking through VirtualBox Network Manager.
- Existing NAT Network settings still need inspection.

## Planned topology

The exact topology and addressing plan will be recorded before implementation. The initial concept is an isolated test network with separate WAN-side and LAN-side virtual interfaces. Test machines should not be bridged into a trusted home or campus network without a deliberate reason and safeguards.

## Milestones

- [x] Start a dedicated network security workstream.
- [x] Confirm host architecture, available memory/storage, and VirtualBox version.
- [x] Identify the firewall-image architecture compatibility issue.
- [ ] Create or verify a Host-Only network through VirtualBox Network Manager.
- [ ] Inspect NAT Network configuration.
- [ ] Select and verify a firewall distribution/image compatible with the host.
- [ ] Document the topology, interfaces, and IP addressing.
- [ ] Install and configure the virtual firewall.
- [ ] Implement a baseline policy with least-privilege traffic access.
- [ ] Test allowed and denied traffic and retain sanitized evidence.
- [ ] Review AWS security groups, network ACLs, and host firewall controls.
- [ ] Plan and validate integration with the Cowrie/Wazuh environment.

## Safety and evidence

- Keep early firewall experiments isolated.
- Preserve a recovery path before changing network settings.
- Do not publish credentials, private keys, public IPs, or sensitive network details.
- Distinguish a planned rule from a configured rule and a configured rule from a tested rule.
- Do not claim that the firewall protects the AWS honeypot until integration and validation are complete.

## Latest journal entry

See [December 1, 2026 — Connecting the Dots](../journal/2026-12-01.md).
