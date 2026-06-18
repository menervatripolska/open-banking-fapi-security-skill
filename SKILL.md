---
name: open-banking-fapi-security
description: Review open banking and high-value OAuth/OIDC API security against OpenID FAPI 2.0 concepts. Use when Codex needs to assess consent, authorization servers, confidential clients, sender-constrained tokens, PAR, PKCE, DPoP, MTLS, private_key_jwt, JWKS, redirect URI safety, and resource server token validation.
---

# Open Banking FAPI Security

## Purpose

Use this skill for open banking, open finance, and high-value OAuth/OIDC flows. Anchor reviews in FAPI-style controls for APIs that expose sensitive data or initiate money movement.

## Review Areas

- Confidential client model.
- Authorization Code flow with PKCE.
- Pushed Authorization Requests when applicable.
- Sender-constrained access tokens via MTLS or DPoP.
- Client authentication using MTLS or `private_key_jwt`.
- Strict redirect URI validation.
- Issuer and audience validation.
- JWKS rotation and duplicate `kid` handling.
- Short authorization code lifetime.
- Resource server token binding and scope checks.
- Consent integrity and transaction authorization.

## Common Gaps

- Bearer tokens accepted without sender constraint for high-risk APIs.
- Weak client secrets instead of private key authentication.
- Redirect URI wildcards or open redirectors.
- Missing `aud`, `iss`, `exp`, `iat`, `nbf`, or nonce checks.
- Resource server trusts token claims without issuer/JWKS validation.
- Consent screen parameters can be tampered with.
- Refresh token and session logic creates recovery or replay risk.

## Output

Use:

`flow | requirement | current behavior | risk | evidence | remediation | owner`

## Rules

- Do not invent compliance status; state whether evidence is present.
- Browse official OpenID/FAPI specs when exact version wording matters.
- Route API object access issues to `$fintech-api-security`.
- Route certificates and key handling to `$fintech-secrets-key-management`.
