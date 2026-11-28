**Version covered:** Router engine v0.4.0 and AI-board scheduler v0.1.0.

## Where the work happens

| Component | Responsibility |
| --- | --- |
| ASUS AI board | Runs the scheduler container and invokes the router controller over the internal management link using restricted SSH. |
| Main router | Validates local configuration, WAN and destination state, and reconciles the managed IPv4 NAT rules. Packet forwarding stays on the router. |
| Stock Asuswrt firewall | Owns the native rule set and forwarding policy. The controller uses dedicated NAT chains and leaves the filter table alone. |

## Packet path and precedence

| Direction | Managed chain | Placement and effect |
| --- | --- | --- |
| Outbound | AI_NAT_SNAT | First in POSTROUTING. The first matching configured SNAT rule applies. Unmatched traffic continues to native rules. |
| Inbound | AI_NAT_DNAT | Last in PREROUTING. Native forwards have precedence. An explicit per-rule Force setting only overrides the controller’s native conflict finding. |

## Reconciliation cycle

1. Take an exclusive controller lock and validate the selected operating mode.
2. In AUDIT or ENFORCE, validate the expected primary WAN, parse configuration, and evaluate DNAT destinations and native conflicts.
3. Compare desired and installed rules. AUDIT reports drift. ENFORCE validates and applies drifted chains through a no-flush NAT transaction and verifies the result. Independently identified unsafe installed destinations may be withdrawn according to policy.
4. The scheduler logs the result and waits before the next cycle. After an ASUS firewall rebuild, a later successful ENFORCE cycle can restore missing managed hooks.

The lock serialises controller runs. Native firmware can rebuild its rules independently, so recovery and the checks around a transaction matter. DISABLED removes the controller’s managed chains and jumps without requiring WAN validation.

[Architectural decisions](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/DECISIONS.md) · [DNAT design history](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/v0.4.0-design.md) · [Administration](https://github.com/Ballantin/asus-ai-router-controller/wiki/Administration)