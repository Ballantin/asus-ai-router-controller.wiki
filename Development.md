**Version context:** v0.4.0 is the experimental release covered by this Wiki. The repository’s `main` branch carries the subsequent documentation and security assurance work for v0.4.5 development.

## Development principles

Treat configuration files as an administrator interface. Document each field’s purpose, allowed values, default, constraints and safety implications close to the setting. Use readable sections and disabled examples with synthetic addresses. Review the templates alongside parser, default and behaviour changes. For comment-only changes, verify effective configuration and Compose semantics.

When functionality changes, review the relevant Wiki pages in the same workstream. State the applicable version and link to the release or repository source for exact behaviour. Repository documentation records the versioned design, decisions and acceptance evidence. Private deployment details and raw operational evidence belong in private project records.

[Development principles](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/DEVELOPMENT_PRINCIPLES.md) · [Architectural decisions](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/DECISIONS.md)

## Testing and hardware acceptance

Use automated regressions to verify parsing, rule ordering, drift, transactions and safety behaviour. Use controlled tests on stock hardware to verify effective native coexistence, traffic, recovery, offload and rollback. Document hardware, firmware, WAN type, build and limitations with each result. The v0.4.0 acceptance record distinguishes the tested candidate from the tagged release.

[Acceptance plan and results](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/acceptance-tests.md)

## Security assurance

The current development policy defines required regression, source quality, static security, secrets and container vulnerability checks. Review the published policy for thresholds and scoped exceptions. Report vulnerabilities privately using GitHub’s reporting link in the repository policy.

[Security assurance and current gates](https://github.com/Ballantin/asus-ai-router-controller/blob/main/docs/security-assurance.md) · [Vulnerability reporting](https://github.com/Ballantin/asus-ai-router-controller/blob/main/SECURITY.md)

## Release lifecycle and roadmap

Develop on version-specific branches and follow protected PR review, CI and the applicable hardware acceptance before release. The project’s release notes record supported scope and upgrade guidance. The Wiki is maintained as a documentation milestone independently of controller releases.

The next planned milestone covers DHCP WAN and additional routed IPv4 addresses. Web management is planned in phases, starting with telemetry and an optional read-only dashboard, followed by secure configuration editing and then advanced administration and diagnostics. See the repository roadmap for current milestone versions, scope and outstanding hardware validation.

[Releases](https://github.com/Ballantin/asus-ai-router-controller/releases) · [Changelog](https://github.com/Ballantin/asus-ai-router-controller/blob/main/CHANGELOG.md) · [Roadmap and open validation](https://github.com/Ballantin/asus-ai-router-controller/blob/main/ROADMAP.md)