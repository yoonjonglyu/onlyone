# OnlyOne — Security and Continuity

[English README](../README.md) · [한국어](ko/SECURITY_AND_CONTINUITY.md)

## 1. Independent authentication

Google, Apple, GitHub, email, and phone numbers are not mandatory providers for registration, authentication, or recovery. The MVP prioritizes WebAuthn passkey enrollment and authentication under its own domain. During credential creation, the server generates and temporarily stores a challenge, and verifies the signature, origin, RP ID, and user verification. OnlyOne does not collect raw biometric data; the operating system or security key authenticates the user.

Encourage a second independent passkey (e.g. a separate hardware security key) and offline one-time recovery codes. Synced passkeys can depend on a platform cloud account, so never rely on them as the sole recovery method. External social account links are optional future methods for convenience, rather than the owner or identifier of an identity.

## 2. Account recovery

- Verify the user through an intact alternative method, revoke compromised credentials, register a replacement, revoke existing sessions/token families when needed, and preserve the same identity_id.
- Generate high-entropy, CSPRNG-based single-use recovery codes. Store hashes, display once, explain secure storage, limit online attempts, atomically consume on use, and use verified recovery to enroll a new passkey. Invalidate old codes upon regeneration.
- Adding passkeys or external account links, regenerating recovery codes, global sign-out, and deletion require recent authentication or step-up verification.
- If all authentication and recovery methods are lost, ownership cannot be securely proven. Do not enable an operator to seize an identity through a manual email change or bypass. Guide users toward recovery preparedness during registration.
- Linking authentication methods requires proof of the signed-in user's identity and control of the external account. Never merge by matching email alone.

## 3. Threat controls

| Threat | Control |
| --- | --- |
| Login CSRF / replay | state, nonce, PKCE S256, one-time codes, short expiry |
| Redirect interception | Exact pre-registered URIs, no wildcard/open redirects, HTTPS |
| Phishing and password theft | WebAuthn RP binding, user verification, independent methods |
| Token leakage | Short access TTL, audience restrictions, RT rotation/reuse detection and family revocation; BFF HttpOnly/Secure/SameSite cookies |
| Attacks on authentication server | Rate limits, distributed defense, anti-enumeration, narrowly restrict risky requests and retain safe recovery |
| Browser attacks | CSP, strict CORS, CSRF protection, security headers, no sensitive tokens in localStorage |
| Key compromise | Separate key store, least privilege, kid rotation, emergency revocation and reauthentication |
| Operator abuse | No raw passwords/biometrics, sensitive actions approved/audited, prohibition on arbitrary suspension and impersonation |
| Cascading suspensions | Separate grants, subjects and permissions per service; no collection/sharing of sanctions |

Suggested MVP defaults (subject to tuning and validation): authorization code up to 2 minutes, access token 5–10 minutes, ID Token 5 minutes, refresh token idle 30 days / maximum 90 days with rotation. Consume and revoke sessions, codes, and refresh state atomically. Do not implement implicit grant or resource owner password grant. Confidential clients authenticate securely on the server; public clients contain no secret.

## 4. Distinguish sanctions from security incidents

| Event | OnlyOne response |
| --- | --- |
| Service A suspends a user | None. A restricts its app's own permissions |
| A disconnected | Revoke A grant/refresh tokens; preserve B/C and identity |
| Google or other linked method suspended | Optional method fails; recover same ID with independent native methods |
| Credential/session stolen | Revoke affected credential/session/family; retain safe authentication |
| Malicious OAuth client | Disable affected client and grant; preserve other apps and user identities |
| Mandatory restriction | Narrow scope and duration; review, appeal, audit and notice when appropriate |
| User requests deletion | Revoke consent and sessions; delete personal data and manage only minimal records required by applicable obligations |

The goal is not to enable attacks or circumvent legitimate service access restrictions. It is to prevent arbitrary deprivation of a user's underlying identity.

## 5. Service continuity

Manage identity continuity separately from uptime objectives. Real infrastructure can fail; no 100% SLA is promised.

- Before launch: stable issuer/RP ID, domain renewal and ownership recovery, certificate renewal, expiry/cost alerts, and verified provider-independent Docker/Postgres restoration. Maintain separate encrypted database/key backups and recovery procedures.
- Stabilization: backups and PITR across failure domains, restore drills, safe deployments and rollback, a status page, health checks, availability records. Proposed objectives: 99.9% monthly availability, RPO 15 minutes, RTO 60 minutes. These are goals, not promises, until validated through funded infrastructure and recovery drills.
- Long term: open standards, publishable server and deployment specifications, protected operational handover, DNS/database/key migration runbooks, user notification of material changes.
- Existing RP sessions may have a limited, risk-appropriate grace period during issuer outages; cache JWKS public keys for a bounded duration. Fail new authentication with a clear message; never bypass signature verification.
- Back up and restore identity and subject mappings. Moving to a different public issuer domain creates RP `(iss, sub)` mapping and WebAuthn RP ID challenges. Domain continuity and a service migration agreement are critical. Seamless migration to a new issuer cannot be guaranteed without RP cooperation and verified ownership.

## 6. Data and operations

Minimize personal data: optional account/display name, optional email, public keys, consent and security records. Never log raw tokens, recovery secrets, or API payloads containing such secrets. Do not expose cross-service login tracking. Isolate through per-service subjects, scopes, and user consent. Before public launch, review the privacy policy, retention/deletion periods, operating jurisdiction and responsibilities, and any cross-border data transfers against applicable law and the actual deployment.

References: [OAuth 2.0 Security BCP](https://www.rfc-editor.org/rfc/rfc9700), [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/), [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html).
