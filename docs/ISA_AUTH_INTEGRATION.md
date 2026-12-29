# ISA Auth × OnlyOne — Integration and Adoption

[English README](../README.md) · [한국어](ko/ISA_AUTH_INTEGRATION.md)

## 1. Relationship

[ISA Auth](https://github.com/yoonjonglyu/isa-auth) is a framework-agnostic authentication integration SDK. Its README and local project structure show core, isa-auth, server, mcp, and demo packages. The documentation describes social, developer, web3, and identity providers alongside token exchange, session management, and authorization guards. This proposed integration is based on those documented capabilities; it does not imply that OnlyOne has been implemented or security-tested.

- ISA Auth: SDK/adapters that let applications integrate multiple authentication providers.
- OnlyOne: independent provider that issues persistent identities and implements OAuth/OIDC authentication.
- Each RP: owns its app users, data, sessions, permissions, and policies.

Place OnlyOne in ISA Auth's long-term identity category as an independent identity provider (confirm the final categorization against the existing taxonomy). Provider name: `onlyone`. It is an additional provider choice, not a forced replacement for Google or others.

## 2. Proposed SDK changes

1. Add an OnlyOne or generic OIDC discovery adapter to the existing provider interface and taxonomy: issuer, clientId, redirectUri, scopes, type.
2. Implement standard discovery-based authorization code flow with PKCE S256, state/nonce verification, and consistent errors while retaining the existing `IsaAuth` facade and button rendering approach.
3. In `isa-auth-server`, exchange and verify tokens using JWKS, issuer, and audience checks, then issue the app's own JWT or HttpOnly BFF session. RP permissions remain the app's responsibility.
4. Preserve existing OAuth provider integrations. Do not make a separate OnlyOne SDK a mandatory dependency.
5. Provide Vanilla/React/Vue/Svelte and native system browser examples, and an existing-account linking example. CLI and native app examples can follow.
6. Check regression and API compatibility for existing auth providers before package release. OnlyOne connection failures must not prevent other providers from working.

The following is a **proposed API**, not currently available or supported:

```ts
const auth = new IsaAuth({
  storage: 'cookie',
  providers: {
    onlyone: {
      issuer: 'https://auth.example.com',
      clientId: 'app-a',
      callbackUrl: 'https://app-a.example.com/auth/callback',
      scopes: ['openid', 'profile'],
    },
    google: {
      clientId: 'GOOGLE_CLIENT_ID',
      callbackUrl: 'https://app-a.example.com/auth/google/callback',
    },
  },
});

await auth.signIn('onlyone');
```

On the web, `storage: 'cookie'` must be paired with an actual server BFF session adapter. Perform code exchange and token verification according to public-client standards and server configuration; never place client secrets in a browser.

## 3. Adoption strategy

- Add an OnlyOne option to ISA Auth documentation, authentication playground, and installation examples. Connect real registration/testing only once the provider is ready.
- Standard OIDC lets developers integrate directly with existing OIDC clients without using ISA Auth.
- Demonstrate in two test RPs first; optionally introduce OnlyOne into real Ryuislabs services after testing impacts on existing logins and user data.
- Support explicit account linking APIs and UI for existing services. Verify ownership, then link a new `(iss, sub)` to the app's existing user ID. Never automatically delete providers or merge accounts against user choice.
- New services can offer independent authentication alongside familiar sign-in options. Avoid forced migration, bypassing other services' restrictions, mass account creation incentives, or disparaging other authentication methods.

Maintain ISA Auth and OnlyOne separately. No existing ISA Auth public package changes or npm publication have been made as part of this design.
