**Version covered:** Router engine v0.4.0 and AI-board scheduler v0.1.0.

## Operating modes

| Mode | Use | Effect |
| --- | --- | --- |
| AUDIT | First deployment and review of proposed changes | Reports drift with no changes to NAT rules. |
| ENFORCE | Maintain a reviewed configuration | Reconciles managed rules and applies the runtime DNAT destination policy. |
| DISABLED | Remove managed rules before stopping or rolling back | Removes owned chains and jumps. Cleanup bypasses WAN and rule-file validation. |

Set DISABLED and verify that cleanup completed before stopping the scheduler. Stopping the container alone leaves installed router rules in place.

## Native ASUS firewall coexistence

ASUS native forwards run before managed DNAT. Check for a native port-forward or a dynamic mapping if traffic reaches a different host than expected. Keep strict conflict handling unless the overlap is intentional and understood. The controller leaves native filter policy in place. After a firewall rebuild, check scheduled ENFORCE recovery and verify both native and managed traffic.

## Runtime destination safety

For an enabled DNAT rule, confirm the destination is a usable host on a directly connected, allowlisted LAN or VLAN. The allowlist works together with route, interface and address checks. These checks apply to proposed mappings under every runtime policy.

| Policy | Installed mapping when runtime destination checks fail |
| --- | --- |
| PRESERVE | Keep the installed mapping. |
| WITHDRAW_UNSAFE | Withdraw mappings with confirmed unsafe destinations. This is the default. |
| WITHDRAW_UNVERIFIED | Also withdraw mappings whose safety cannot be verified. |

Withdrawals in ENFORCE are selective. The controller can reinstate a mapping after route recovery and full validation. Existing connections may retain prior translations in conntrack.

## Hardware acceleration and acceptance

Hardware counters increased for sampled primary-WAN SNAT and TCP DNAT flows on the tested PPPoE system. In the v0.4.0 rebuild test, both managed hooks returned and traffic probes passed. Native FORWARD matched the baseline. The full NAT snapshot differed and no rule-level diff was available. See the [acceptance results](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/acceptance-tests.md#v040-hardware-acceptance-results) for evidence and limits.

## Monitoring and troubleshooting

| What you see | What to check |
| --- | --- |
| SSH failure or timeout | AI-board reachability, pinned router host key, dedicated key permissions, local router username and whether the previous command is still running. |
| WAN mismatch or WAN check failure | Actual primary address, default route and `EXPECTED_WAN_IP`. Confirm your WAN type is in the validated scope. |
| Validation error or drift | The relevant template, reported configuration line, active mode and managed chain or jump. Fix the source configuration and run AUDIT. |
| `DNAT_WITHDRAWN` | Destination route, connected subnet and allowed interface. Review validation before expecting reinstatement. |
| `IN_SYNC` but service unreachable | Check destination service and host firewall, source restrictions, native precedence and upstream routing. Verify using a new connection. |

Keep diagnostic evidence private and sanitize it before sharing. Avoid flushing NAT or conntrack globally.

## Upgrading and rollback

Use the [v0.3.0 to v0.4.0 migration and rollback runbook](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/v0.4.0-migration.md). Back up active files, stop the scheduler and wait for in-flight runs. During rollback, clean up managed rules with v0.4.0 still installed, verify native traffic and restore the previous verified files only after cleanup succeeds. Confirm scheduled reconciliation after reinstating the previous deployment.

[Configuration reference](https://github.com/Ballantin/asus-ai-router-controller/wiki/Configuration-reference) · [Release notes](https://github.com/Ballantin/asus-ai-router-controller/releases/tag/v0.4.0)