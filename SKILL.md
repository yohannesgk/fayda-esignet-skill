---
name: fayda-esignet
description: Build app integrations with Ethiopia's Fayda Digital ID (VeriFayda 2.0 / eSignet), the national ID system at id.gov.et. Use this whenever the user wants to add "Login with Fayda", "Sign in with VeriFayda", Ethiopian national ID / KYC verification, or eSignet OIDC authentication to a web or mobile app — whether they name Fayda/VeriFayda/eSignet explicitly or just describe wanting Ethiopian national ID login, digital KYC for Ethiopian users, or OTP/biometric identity verification tied to id.gov.et. Covers the full OAuth 2.0 / OpenID Connect (PKCE) flow — authorization requests, JWT-signed client assertions, token exchange, userinfo retrieval, claim decoding (including multi-language Amharic/English claims), and error handling. Also use this if the user has partner.fayda.et credentials (client ID, JWK private key) and wants help wiring them into an app, or is debugging invalid_assertion / invalid_transaction errors from eSignet.
---

# Fayda / VeriFayda 2.0 (eSignet) Integration

Fayda is Ethiopia's national digital ID system. Apps integrate with it the same way they'd integrate with any OIDC identity provider (think "Login with Google," but the provider is Ethiopia's eSignet service) — the twist is eSignet uses a **signed JWT client assertion** instead of a plain `client_secret`, and it returns identity claims KYC-style (name, phone, email, picture, gender, birthdate, address) rather than just a login.

Before writing code, get oriented:

1. **Does the user already have credentials?** They'll need a `client_id` and a base64-encoded JWK private key, obtained by registering an app at [partner.fayda.et](https://partner.fayda.et) (the self-service Partner Portal). If they don't have these yet, tell them to register there first — you can still scaffold the integration with placeholder env vars in the meantime.
2. **Sandbox vs production.** Fayda provides sandbox endpoints for testing before a partner is approved for production. Ask which the user is targeting if it's not obvious, and use env vars for all endpoint URLs so switching is a config change, not a code change — real endpoint values come from the partner portal, not from guessing at a domain pattern.
3. **What kind of auth do they need?** Full profile KYC (`scope=openid profile email`, with a `claims` object) or a simple Yes/No identity check (`scope=openid` only, empty claims)? This changes what you request and what you'll get back.

## The flow, end to end

This is standard OAuth 2.0 Authorization Code Flow with PKCE, layered with OIDC. If you already know OIDC, the only genuinely Fayda-specific parts are **step 3 (client assertion JWT)** and **step 5 (claim shape)** below — skim the rest.

1. **Generate PKCE pair**: a random `code_verifier`, then a `code_challenge` (SHA-256 hash of the verifier, base64url-encoded, `code_challenge_method=S256`).
2. **Redirect to the authorization endpoint** with `client_id`, `response_type=code`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`, and optionally `acr_values` and `claims_locales`. See "Authorization request parameters" below for what each one does and how to build the `claims` object.
3. **Handle the callback**: validate `state`, then take the returned `code` and exchange it for tokens. This exchange requires a **client assertion** — a JWT signed with the app's private key (RS256) — instead of a client secret. See `references/nodejs.md` or `references/python.md` for working signing code.
4. **Token request** (`POST` to the token endpoint, `application/x-www-form-urlencoded`): `grant_type=authorization_code`, `code`, `redirect_uri`, `client_id`, `client_assertion`, `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, `code_verifier`. Returns `access_token` and `id_token`.
5. **Fetch userinfo**: `GET` the userinfo endpoint with `Authorization: Bearer <access_token>`. The response is itself a signed JWT — decode it to get the claims. If the user requested multiple `claims_locales`, field names get a language suffix (e.g. `name#en`, `name#am`) instead of a plain `name` key — see "Multi-language claims" below.
6. **Render/use the claims** in the app (display profile info, mark the user as verified, store what's needed, etc).

Write the integration as: an auth-initiation route that builds the authorization URL, a callback route that does the token exchange + userinfo fetch, and wherever the decoded profile gets used. Reach for `references/nodejs.md` (Express) or `references/python.md` (Flask/Django-style) for the concrete implementation — pick based on the user's stack, or ask if it's not stated in the conversation.

## Authorization request parameters

| Param | Notes |
|---|---|
| `scope` | `openid profile email` for full KYC; just `openid` for a Yes/No identity check with no claims. |
| `acr_values` | Optional. Controls how the user authenticates. `mosip:idp:acr:generated-code` = OTP only. `mosip:idp:acr:generated-code:biometrics` = OTP or biometrics. Omit for the default context. |
| `claims_locales` | Optional. Space-separated language codes for the returned claim values, e.g. `en am` for English + Amharic. Requesting 2+ locales changes the userinfo JSON key shape (see below). |
| `claims` | A JSON object (URL-encoded into the query string) naming which `userinfo` fields to request and whether each is `essential` (mandatory for the user to share). Use this so the user isn't forced to hand-pick every field. For a Yes/No auth flow, leave this out entirely or pass an empty object. |

Example `claims` object (encode with the language's standard JSON + URL-encoding, not string concatenation):

```json
{
  "userinfo": {
    "name": { "essential": true },
    "phone_number": { "essential": true },
    "email": { "essential": true },
    "picture": { "essential": true },
    "gender": { "essential": true },
    "birthdate": { "essential": true },
    "address": { "essential": true }
  },
  "id_token": {}
}
```

## Multi-language claims

If `claims_locales` requests a single language, userinfo keys are plain (`name`, `birthdate`, ...). If it requests two or more, each field gets a `#<lang>` suffix instead: `name#en`, `name#am`. Code that reads userinfo should check how many locales were requested and read keys accordingly — don't assume the plain key always exists.

## Error handling

- **Authorization errors** come back as query params on the callback URL: `?error=<code>&error_description=<text>`. Surface these to the user rather than silently failing.
- **Token endpoint errors** come back as JSON body on the token request:
  - `invalid_request` — the authorization code is invalid or already used.
  - `invalid_transaction` — the auth session was interrupted (e.g. user took too long, or restarted the flow).
  - `invalid_assertion` — something's wrong with the client assertion JWT. Check that `iss`/`sub` (client ID), `aud` (must match the token endpoint exactly), `iat`, and `exp` are all present and that `exp` is in the future; verify the signature at jwt.io if still stuck. This is the error users hit most often, usually from a stale `aud` or a key that wasn't decoded from base64 correctly.

## Security notes worth passing on

- The JWK private key must be stored as a secret (env var / secrets manager), never committed or hardcoded — remind the user of this if you see them about to inline it.
- Keep client-assertion `exp` short-lived (the reference implementation uses 2 hours; shorter is fine and safer).
- Always validate `state` on callback to prevent CSRF, and use `S256` for `code_challenge_method` rather than `plain` unless there's a specific reason not to.
- The `id_token` and userinfo response are JWTs signed by eSignet — decoding without verifying the signature (common in quick integrations) is fine for reading claims but shouldn't be the only check in a security-sensitive flow; verify the signature against eSignet's JWKS when it matters.

## Reference implementations

- `references/nodejs.md` — Express routes + `jose` for JWT signing (matches the official Node.js proof-of-concept).
- `references/python.md` — Flask-style routes + `PyJWT`/`cryptography` for JWT signing.

Both cover: env var setup, PKCE generation, building the authorization URL, the callback/token-exchange route, client assertion signing, and userinfo decoding.

## Where things live

- Partner registration & credentials: [partner.fayda.et](https://partner.fayda.et)
- Official docs: linked from [id.gov.et/api](https://id.gov.et/api)
- Reference apps: [oidc-test-app](https://github.com/National-ID-Program-Ethiopia/oidc-test-app) (React + Express), [oidc-project](https://github.com/National-ID-Program-Ethiopia/oidc-project) (proof of concept)
- Support: api_support@id.et

If the user hits something not covered here — a new endpoint, a portal quirk, a scope this doc doesn't mention — check the current docs linked from id.gov.et/api rather than guessing, since Fayda's rollout has been evolving.
