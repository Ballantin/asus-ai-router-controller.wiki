**Version covered:** Router engine v0.4.0 and AI-board scheduler v0.1.0. The links below point to the shipped templates. The [reformatted examples on main](https://github.com/Ballantin/asus-ai-router-controller/tree/main/router) add annotations for the same configuration fields.

Configuration settings are case-sensitive. Use one setting or rule per line, with full-line comments beginning with `#`. Use the template’s exact delimiters and omit whitespace and inline comments in records. Replace a reviewed configuration file by renaming a sibling temporary file on the same filesystem.

## General configuration

| Key | How to use it |
| --- | --- |
| `MODE` | Required. Choose `AUDIT`, `ENFORCE` or `DISABLED`. The shipped example starts in `AUDIT`. |
| `EXPECTED_WAN_IP` | Required. Use the router’s actual primary WAN IPv4 address. A mismatch blocks AUDIT and ENFORCE. |
| `DNAT_ALLOWED_INTERFACES` | Required when DNAT is enabled. Comma-separated list of authorised LAN or VLAN interfaces. Destination route validation still applies. |
| `DNAT_RUNTIME_POLICY` | Optional. Defaults to `WITHDRAW_UNSAFE`. See [runtime destination safety](https://github.com/Ballantin/asus-ai-router-controller/wiki/Administration#runtime-destination-safety). |

[Shipped general template](https://github.com/Ballantin/asus-ai-router-controller/blob/v0.4.0/router/nat-controller.conf.example)

## SNAT rules

`Enabled|Source|Destination|Protocol|DestinationPort|TranslateTo`

| Field | Accepted values and meaning |
| --- | --- |
| Enabled | `0` disabled or `1` enabled. Disabled entries are syntax-checked. |
| Source | IPv4 address or network-aligned CIDR. |
| Destination | `any`, IPv4 address or network-aligned CIDR. |
| Protocol | `any`, `tcp`, `udp` or `icmp`. |
| DestinationPort | `any`, one port from 1 to 65535 or an inclusive colon range. Numeric values require TCP or UDP. |
| TranslateTo | `WAN_IP` for the validated primary WAN address, or an IPv4 address assigned or routed by your ISP. The controller cannot verify ownership of an explicit address. |

Order specific rules before broader ones. The first match wins. This disabled example shows one host using the primary WAN address for HTTPS to a specific destination.

```text
0|192.168.10.25|198.51.100.20|tcp|443|WAN_IP
```

[Shipped SNAT template](https://github.com/Ballantin/asus-ai-router-controller/blob/v0.4.0/router/snat-rules.conf.example)

## DNAT rules

`Enabled|PublicIP|SourceIP|Protocol|ExternalPort|InternalIP|InternalPort|Force`

| Field | Accepted values and meaning |
| --- | --- |
| Enabled | `0` disabled or `1` enabled. Disabled entries are syntax-checked and reserve no endpoint. |
| PublicIP | `WAN_IP` or an IPv4 address assigned or routed by your ISP. |
| SourceIP | `any`, IPv4 address or network-aligned CIDR. |
| Protocol | `tcp`, `udp` or `both`. |
| ExternalPort | One port from 1 to 65535, an inclusive colon range, or a comma-separated list of up to 256 ports or ranges. |
| InternalIP | One IPv4 host on a directly connected, allowlisted LAN or VLAN. Route, address and interface safety checks apply. |
| InternalPort | `same` preserves the incoming port. A numeric target is valid for a single external port only. |
| Force | `0` enforces strict native conflict checking. `1` overrides only native conflict findings. Native rule precedence and all other safety checks still apply. |

The parser rejects overlapping enabled tuples and limits expansion to 4,096 enabled rules. Disjoint source networks can share a public endpoint. This disabled example translates TCP 8443 to 443 for a restricted source network.

```text
0|WAN_IP|198.51.100.0/24|tcp|8443|192.168.10.40|443|0
```

[Shipped DNAT template](https://github.com/Ballantin/asus-ai-router-controller/blob/v0.4.0/router/dnat-rules.conf.example)

## AI-board scheduler

Set `ROUTER_USER` in the local Compose environment. The shipped scheduler uses a 30-second delay after each execution, host networking for the internal link and a pinned host key. The external `router-controller-ssh` volume supplies credentials read-only at runtime. The scheduler deploys separately from the router engine and has its own version.

[Shipped Compose manifest](https://github.com/Ballantin/asus-ai-router-controller/blob/v0.4.0/docker/docker-compose.yml) · [Getting started](https://github.com/Ballantin/asus-ai-router-controller/wiki/Getting-started)