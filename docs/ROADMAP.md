# OnlyOne — Development Roadmap

[English README](../README.md) · [한국어](ko/ROADMAP.md)

| Phase | Outcome |
| --- | --- |
| 0. Design | Confirm philosophy, domain boundaries, standards/threat model, repository conventions |
| 1. Authentication core | Select vetted OIDC implementation, database schema, native WebAuthn, recovery, signing keys/discovery/JWKS |
| 2. Validation demo | RPs A/B, restriction isolation, recovery, pairwise subjects, real browser tests |
| 3. SDK integration | ISA Auth onlyone adapter, server verification, provider regressions, documentation/examples |
| 4. Private testing | Initial test clients, outage/backup/recovery exercises, security review, real UX testing |
| 5. Public readiness | Stable domain/issuer, conformance, operating plan, privacy and incident response, deployment approval |
| 6. Long-term continuity | Expand standards ecosystem, provider portability, operational succession, recovery drills |

## Priorities

**P0:** Independence from external identity providers, persistent identifiers, isolation of individual RP restrictions, safe recovery, and OAuth/OIDC interoperability.

**P1:** ISA Auth integration and practical examples, accessible and trustworthy UI, client management, observability and cost control.

**P2:** Provider/hosting-independent continuity, multiple failure domains, succession, and automated client registration in verified environments.

## Open decisions

- Public issuer domain, durable ownership, and renewal plan.
- Hosting approach, monthly budget, and actual incident response capability.
- OIDC Provider implementation, licensing/support, and security testing standards.
- Account recovery UX, optional contact methods, consent UX, and retention periods.
- Public enrollment/client registration policy, accessibility, and required operations/legal review.
- Sustainability and funding model (do not condition identity access on monetization).
- Exact category and provider API inside ISA Auth's identity taxonomy.

Prove P0 isolation and recovery before expanding the scope. Changes to ISA Auth or other products, remote pushes/npm releases, and production authentication deployment are later steps.
