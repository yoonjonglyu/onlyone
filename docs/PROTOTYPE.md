# OnlyOne — Prototype Concept

[English README](../README.md) · [한국어](ko/PROTOTYPE.md)

## 1. Purpose of the first demo

Demonstrate the philosophy in one experiment: "Even if app A restricts a user, the OnlyOne identity and app B authentication remain unaffected."

### User-facing screens

- Landing: "One identity, countless connections." Small, clear sign-in choices, start with a passkey, and learn more rather than excessive explanations.
- Registration: account name (no legal name needed), passkey creation, offline recovery code confirmation, and encouragement to register a second method.
- Consent: display the requesting app, verified domain and disclosure scope, allow or deny. openid by default; profile/email optional.
- Personal console: user-facing identifier, separate A/B connected grants and disconnect buttons, credentials, active sessions, recovery guide. Do not expose raw internal UUIDs or global tracking IDs to apps.
- Developer console: register test OAuth clients, show issuer/discovery/redirect instructions, copy SDK examples.
- Appearance: calm Hanji/Najeon-inspired Asharyu design, generous space and clear status. Prioritize trust, avoiding excessive marketing, infinite scroll, and advertising. Korean and English first; accessible keyboard operation and mobile support.

## 2. Demonstration

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Register OnlyOne and retain recovery codes | Independent identity and passkey created |
| 2 | Sign into demo apps A and B with the same account | Different pairwise subjects, separate app user mappings |
| 3 | Apply a local usage restriction using A's test admin | Only A denies access |
| 4 | Sign into B again and open OnlyOne console | Success, B data and mapping persist |
| 5 | Revoke A's OAuth connection | A grant revoked; B login/refresh succeeds |
| 6 | Remove one credential and use another method or recovery code | Original OnlyOne ID and B mapping preserved |
| 7 | Restore server from a test backup | Same issuer and subject/grant records verified |

The A/B restriction exists explicitly on the local demonstration server only. Do not demonstrate bypassing restrictions in real services.

## 3. Technical MVP

- Local Docker Compose: PostgreSQL, issuer (a fixed trusted dev HTTPS hostname preferred), account UI, and demo RPs A/B. Use a trustworthy local origin that supports actual WebAuthn.
- Use test data rather than real personal information in public test sign-ins.
- OIDC discovery/JWKS, PKCE code flow, userinfo, revocation, refresh rotation, connection management, passkeys, and recovery.
- Two manually registered clients with separate redirect URIs, independent RP storage, and pairwise subjects.
- Initial ISA Auth integration in one test client after confirming package compatibility. Use a standard OIDC library for the second RP to prove SDK independence.

## 4. Acceptance criteria

- [ ] New user registration followed by actual OIDC login to A/B.
- [ ] B and OnlyOne independent authentication persist after A restriction, grant revocation, and refresh token reuse handling.
- [ ] No external account required; retain account after credential replacement and reject recovery code reuse.
- [ ] Reject incorrect redirect, PKCE, nonce, issuer, audience, signature, expiry, and CSRF requests.
- [ ] Per-service subject separation, minimal scopes, consent withdrawal.
- [ ] Check logs for tokens/recovery codes/personal data leakage; atomically handle retries and concurrent code consumption.
- [ ] Actual browser and mobile compatibility, keyboard and screen-reader operation, database+key restore rehearsal.
- [ ] ISA Auth provider regressions pass and interoperate with a separate standards-based OIDC client.
- [ ] OIDC conformance testing, dependency/threat review, privacy and operations policy review before public launch.

All items are planned, not implemented. Do not provide production services or issue real-user tokens before meeting the acceptance criteria.
