# Network Security Lab — IPFire Firewall Foundation

_Status: Firewall installed and basic interface/DHCP configuration completed; policy validation remains in progress._

## Purpose

Build and configure a firewall in an isolated virtual lab, understand network boundaries and traffic policy, and later assess how validated controls can be applied to a separate cloud environment. This lab is not connected to the AWS Cowrie/Wazuh environment.

## Host and virtualization environment

- Host: Apple M1 Max, ARM64, 64 GB memory.
- VirtualBox: 7.2.x ARM64.
- VirtualBox host-only adapter creation through the legacy `/dev/vboxnetctl` path failed; `vboxnet0` was not available at the time of troubleshooting.
- IPFire 2.29, aarch64, Core Update 206 was configured in the virtual lab.

## Recorded IPFire interface configuration

| Interface | Role | Recorded configuration |
|---|---|---|
| RED | WAN/uplink | DHCP; received 10.0.2.15 in the observed NAT setup |
| GREEN | LAN | 192.168.10.1/24 |
| GREEN DHCP | Client address pool | 192.168.10.100–192.168.10.200 |
| Local search domain | Lab DNS suffix | nsalab.local |

These are historical lab configuration values, not a claim that the VM is currently running or reachable. Re-check the live VirtualBox and IPFire state before relying on them.

## What has been configured

- Selected an ARM64-compatible IPFire image.
- Configured RED for DHCP.
- Configured GREEN with 192.168.10.1/24.
- Configured a GREEN DHCP pool of 192.168.10.100–192.168.10.200.
- Set the lab search domain to nsalab.local.

## What still needs validation

- Confirm the VM's current power state and adapter attachment in VirtualBox.
- Resolve/verify host-only networking and the intended isolated client-to-GREEN path.
- Connect a test client to GREEN and confirm DHCP lease, gateway, and DNS behavior.
- Record the active firewall policy and confirm default inbound/forwarding behavior from the actual IPFire configuration.
- Test permitted and denied traffic from isolated clients and preserve sanitized evidence.
- Review logs and confirm that the observed traffic matches the intended policy.
- Document any limitations before considering additional network segments or integrations.

## Planned topology

The intended design separates the RED uplink from the GREEN lab network. The exact adapter-to-VirtualBox-network mapping must be rechecked before further testing. Do not bridge test clients into a trusted home or campus network without a deliberate reason and safeguards.

## Safety and evidence

- Keep firewall experiments isolated from trusted networks.
- Do not publish credentials, private keys, or sensitive network details.
- Distinguish configured interfaces from tested policy behavior.
- A configured firewall is not evidence that a particular traffic policy works; record the test traffic and resulting logs.
- No AWS security groups, network ACLs, or host firewall rules have been changed as part of this Part II lab.
- Do not claim that this firewall protects the AWS honeypot; no integration is established.

## Next milestone

Validate a client on GREEN, capture DHCP/DNS/gateway evidence, inspect the actual IPFire policy, and run controlled allow/deny tests.
