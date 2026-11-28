# ASUS AI Router Controller

Manage IPv4 NAT rules on a stock Asuswrt router from its ASUS AI board. The AI board schedules reconciliation over a restricted SSH connection and the main router forwards traffic through its native networking path.

**Version covered:** Experimental [v0.4.0](https://github.com/Ballantin/asus-ai-router-controller/releases/tag/v0.4.0), with AI-board scheduler v0.1.0. Hardware acceptance covers the GT-BE19000AI on stock Asuswrt with a PPPoE WAN. Start with AUDIT and consult the hardware results before enabling enforcement.

| Start here | What you’ll find |
| --- | --- |
| [Getting started](https://github.com/Ballantin/asus-ai-router-controller/wiki/Getting-started) | Prerequisites, installation, restricted SSH and first deployment |
| [Architecture](https://github.com/Ballantin/asus-ai-router-controller/wiki/Architecture) | Router and AI-board responsibilities, rule precedence and reconciliation |
| [Configuration reference](https://github.com/Ballantin/asus-ai-router-controller/wiki/Configuration-reference) | General settings, SNAT and DNAT fields, scheduler settings and examples |
| [Administration](https://github.com/Ballantin/asus-ai-router-controller/wiki/Administration) | Modes, firewall coexistence, destination safety, offload, troubleshooting and rollback |
| [Development](https://github.com/Ballantin/asus-ai-router-controller/wiki/Development) | Development principles, hardware acceptance, security assurance and release lifecycle |

## What has been demonstrated

- Ordered outbound SNAT using the primary WAN address.
- Source-aware inbound TCP and UDP DNAT, including disjoint source networks sharing an external endpoint.
- Recovery of managed hooks after the ASUS firewall rebuilt its rules and selective withdrawal of unsafe DNAT mappings.
- Hardware offload observed for sampled primary-WAN SNAT and TCP DNAT flows.

DHCP WAN and additional routed IPv4 addresses are planned for v0.4.5 validation. Full router reboot, offline startup and maximum throughput remain unverified. IPv6 NAT and hairpin NAT are outside the v0.4.0 scope.

[Repository README](https://github.com/Ballantin/asus-ai-router-controller/blob/main/README.md) · [Hardware acceptance results](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/acceptance-tests.md#v040-hardware-acceptance-results) · [Roadmap](https://github.com/Ballantin/asus-ai-router-controller/blob/main/ROADMAP.md)

Independent community project. [License](https://github.com/Ballantin/asus-ai-router-controller/blob/main/LICENSE).