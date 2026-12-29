# OnlyOne

> One enduring identity. Independent services. Freedom to connect.

[한국어](README.ko.md)

OnlyOne is an **independent, authentication-only OAuth 2.0 / OpenID Connect identity provider**. ISA Auth brings authentication providers together in one SDK; OnlyOne is the independent identity provider that the ISA Auth ecosystem aims to offer over the long term.

## Why OnlyOne?

When every service is linked to a single social login, losing access to that provider through suspension, account deletion, or an outage can also lock you out of other services. The external accounts may not themselves be suspended or deleted, but a single login method becomes a point of cascading failure. OnlyOne separates identity, authentication methods, and service-specific access rights.

- A restriction on one service does not affect your OnlyOne identity or access to other connected services.
- Register, authenticate, and recover independently of external identity providers such as Google.
- Your identity persists when you change your email, password, device, or external provider.
- Manage connections, consent, revocation, recovery, and account deletion yourself.
- OnlyOne does not expand into social networking, content, payments, reputation scoring, or application authorization.

**Design stage (v0.1).** This is not yet an operational service, implemented system, security certification, or availability guarantee.

## Documentation

1. [Philosophy and product principles](docs/PHILOSOPHY.md) · [한국어](docs/ko/PHILOSOPHY.md)
2. [System architecture and data model](docs/ARCHITECTURE.md) · [한국어](docs/ko/ARCHITECTURE.md)
3. [Security and continuity](docs/SECURITY_AND_CONTINUITY.md) · [한국어](docs/ko/SECURITY_AND_CONTINUITY.md)
4. [ISA Auth integration and adoption](docs/ISA_AUTH_INTEGRATION.md) · [한국어](docs/ko/ISA_AUTH_INTEGRATION.md)
5. [Prototype and validation plan](docs/PROTOTYPE.md) · [한국어](docs/ko/PROTOTYPE.md)
6. [Roadmap and open decisions](docs/ROADMAP.md) · [한국어](docs/ko/ROADMAP.md)

English is the default documentation language. Korean editions are maintained alongside it.

The repository retains its existing [Apache-2.0 license](LICENSE). Implementation, production deployment, and collection of real credentials are separate future decisions.
