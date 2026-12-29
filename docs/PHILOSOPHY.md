# OnlyOne — Philosophy and Product Principles

[English README](../README.md) · [한국어](ko/PHILOSOPHY.md)

Status: Design draft v0.1 / 2026-12-29

## 1. What the name means

OnlyOne means one enduring identity. Authentication should be the foundation that lets individuals enter different digital spaces, not a platform that governs their activities.

A person's identity remains continuous, while individual services remain independent. A restriction in service A must not erase that person's identity in services B or C.

## 2. The problem and the solution

- External identity provider suspension, deletion, outages, or device loss can prevent access to connected services.
- An individual service restriction should affect only that service's permissions.
- If an identity provider also manages behavioral scores, advertising, content, and transactions, access to unrelated services may be put at risk.
- The solution: **persistent identity + replaceable credentials + independent service authorization + user-directed recovery**.

External services retain their own policies. OnlyOne does not circumvent lawful third-party restrictions or force restoration of an account. Moving an existing Google-linked account requires the service's cooperation and proof of ownership.

## 3. Invariant principles

1. **Identity is not permission.** Separate proving identity from deciding whether someone may use a service.
2. **No cross-service punishment.** A suspension or permission revocation in service A is its own policy and must not propagate to B. Do not collect or evaluate sanctions, credit scores, or behavioral profiles.
3. **No arbitrary identity suspension.** Do not build features that arbitrarily suspend a person's OnlyOne identity because of inactivity, payment, political opinion, or a restriction imposed by another service. Do not link account existence to debt or product subscriptions.
4. **Authentication methods are replaceable.** Separate internal IDs from email addresses, platform accounts, passkeys, and devices. If a vendor becomes unavailable, the person can access the same ID through independent credentials and recovery.
5. **Recovery before lockout.** When a credential is stolen or a key is compromised, revoke the affected method and restore access through safe recovery. Blocking fraudulent authentication requests is distinct from erasing the user's identity.
6. **User sovereignty.** The user controls connections, disclosed information, authentication methods, recovery, and deletion. No coercive account deletion, reselling personal data, or tracking advertisements.
7. **Minimal trust.** Store only the information required for authentication. Use service-specific pseudonymous identifiers by default and do not force disclosure of a common user identifier.
8. **Continuity by design.** Reduce dependency on a single operator through open standards, portable deployment, backups, operational succession, and a stable issuer.

"Never arbitrarily suspended" is a product principle prohibiting arbitrary identity suspension and cascading restrictions. It does not promise that narrowly scoped safeguards against compromise, user-requested deletion, lawful obligations, or physical service outages can never occur. Unavoidable restrictions should have the narrowest scope and duration, clear reasons, auditability, and a review process.

## 4. Scope

Included: registration, authentication, credential management, account recovery, OAuth/OIDC consent, token issuance and verification metadata, connection history, user-directed deletion, developer client registration, and technical security auditing.

Excluded: social networks, messaging, user reputation or scores, raw biometric or legal identity collection, transactions and payments, content moderation, shared sanction lists, service-specific app permissions and roles, blockchain wallets, and asset custody.

"One" means a persistent account. It does not mean OnlyOne proves that each physical human has exactly one account or verifies legal identity.
