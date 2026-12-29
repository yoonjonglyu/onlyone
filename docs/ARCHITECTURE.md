# OnlyOne — System Architecture

[English README](../README.md) · [한국어](ko/ARCHITECTURE.md)

## 1. Roles

OnlyOne is an OAuth 2.0 Authorization Server and an OIDC OpenID Provider (OP). OAuth delegates access; OIDC ID Tokens communicate authentication. Each connected service (Relying Party, RP) independently manages its app sessions, data, permissions, and moderation decisions.

```mermaid
flowchart LR
 U[User] --> L[OnlyOne sign-in and consent UI]
 L --> OP[OAuth / OIDC Provider]
 OP --> I[Identity and credential store]
 OP --> K[Signing key store]
 A[Service A] -->|ISA Auth / OIDC| OP
 B[Service B] -->|ISA Auth / OIDC| OP
 C[Service C] -->|Standard OIDC| OP
 A --> AP[A independent account and permissions]
 B --> BP[B independent account and permissions]
 C --> CP[C independent account and permissions]
```

A service A ban is stored only in AP. There is no interface that propagates it to OP, BP, or CP.

## 2. Recommended stack

- TypeScript/Node.js and a vetted OIDC server implementation (e.g. oidc-provider; verify version, support policy, and conformance during implementation). Do not implement OAuth, JWTs, or cryptography from scratch.
- React/TypeScript + Asharyu Design System: sign-in, recovery, consent, security, and developer management UI.
- PostgreSQL: atomically manage persistent IDs, credentials, connections, grants, and short-lived authentication state. Start with a single database and transactions; introduce Redis only when justified by load measurements.
- Standard WebAuthn server library, TLS, KMS/secrets storage. Keep production signing keys separate from code, containers, and the general database.
- OCI/Docker, migrations, and environment configuration for deployment portability. Start with a modular monolith rather than a fleet of microservices.
- Example domain: `https://auth.example.com` (not selected). Finalize the production issuer and WebAuthn RP ID before launch.

## 3. Data model

| Entity | Key fields and rules |
| --- | --- |
| identities | id (cryptographically random UUID), created_at, deletion_requested_at. Independent of external IDs and email |
| credentials | credential_id, identity_id, type, public_key, metadata, last_used_at, revoked_at. Multiple allowed |
| recovery_credentials | identity_id, secret_hash, used_at. No plaintext secrets; single-use |
| federated_links | identity_id, provider_issuer, provider_sub, verified_at. Unique (issuer, sub) |
| clients | client_id, owner, redirect_uris, type, token_auth_method, enabled |
| subjects | identity_id, sector/client_id, opaque_sub. Stable for the same connection, minimal cross-service correlation |
| grants | identity_id, client_id, allowed_scopes, granted_at, revoked_at |
| auth_sessions | session_id_hash, identity_id, expires_at, security_state |
| authorization_codes | code_hash, client_id, redirect_uri, PKCE challenge, expiry, consumed_at |
| refresh_families | family_id, client_id, grant_id, token_hash, rotation/reuse state |
| audit_events | event_type, target_id, timestamp, actor, minimal security data. Separate retention period |

Do not create a global user ban table, service reputation records, or an app role/subscription status table. RPs use `(iss, sub)` as the stable account mapping key and never automatically merge accounts by email. Shared subjects across clients are allowed only when genuinely necessary within the same verified sector.

## 4. Protocol surface

- GET `/.well-known/openid-configuration`: issuer, endpoints, supported grants/scopes/algorithms.
- GET `/jwks.json`: public keys for signature verification.
- GET/POST `/authorize`: authentication, consent, and authorization code issuance.
- POST `/token`: process authorization_code and refresh_token.
- POST `/revoke`: revoke the relevant token or grant.
- GET `/userinfo`: minimal requested and consented claims.
- Optional standard end-session and introspection when needed.
- Account management: passkeys/recovery codes, connected services, active sessions, disconnect, deletion.
- Developer registration: validate redirect URIs and client type. Manually register approved test clients for the MVP; assess public dynamic registration later.

Standard scopes: openid by default, profile/email separately optional. offline_access needs separate consent for long-lived access. Use ID Tokens for RP authentication decisions, and access tokens for APIs within their declared audience; do not confuse these purposes.

## 5. Authentication flow

1. RP creates the `client_id`, exactly registered `redirect_uri`, `state`, `nonce`, and PKCE S256 challenge and sends them to `/authorize`.
2. OnlyOne verifies the user through its own passkey or another enrolled method, and displays the requesting domain and information to be shared.
3. After authentication, return a one-time code within the consented scope.
4. RP (prefer a BFF for web apps) exchanges the code and verifier for tokens. Validate signature, issuer, audience, nonce, expiry, and azp when applicable; then issue the app session.
5. App A handles its own sign-out and usage restrictions. Disconnecting OnlyOne revokes only A's grant and refresh tokens, preserving B and C.
6. Global sign-out and account deletion are explicit user actions. Offline JWTs already issued may remain valid until expiry.

Native apps use a system browser and PKCE, a verified HTTPS App/Universal Link, or a standards-compliant native redirect. Do not collect external authentication credentials in embedded WebViews.

## 6. Proposed repository structure

```text
onlyone/
  README.md
  LICENSE
  docs/                 # Philosophy, security, development specifications
  apps/
    issuer/             # OIDC server + account API
    account-web/        # Register, consent, recover, manage connections
    demo-relying-app/   # Independent A/B clients
  packages/
    domain/             # Independent identity, grants, recovery
    config/             # Validated environment configuration
    testing/            # Protocol conformance and failure isolation regression
  infra/                # Containers, database, migrations, backups
```

This is a proposal; do not create empty app folders or unimplemented code at this stage. The ISA Auth SDK remains in its own repository.

## 7. Standards

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth 2.0 Security BCP — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- [OAuth 2.0 for Native Apps — RFC 8252](https://www.rfc-editor.org/rfc/rfc8252)
- [WebAuthn Level 2 — W3C Recommendation](https://www.w3.org/TR/webauthn-2/)
