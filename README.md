# fayda-esignet

A [Claude Code](https://code.claude.com) / [Agent Skills](https://agentskills.io) skill for integrating **Fayda Digital ID (VeriFayda 2.0 / eSignet)** — Ethiopia's national ID system — into web and mobile apps.

Drop this into Claude's skills folder and it teaches Claude the full OAuth 2.0 / OpenID Connect (PKCE) flow that eSignet uses, including the parts that are specific to Fayda: JWT-signed client assertions instead of a client secret, KYC-style claim requests, multi-language (English/Amharic) claim decoding, and eSignet's specific error codes.

## What it covers

- **Authorization Code Flow with PKCE** — generating `code_verifier`/`code_challenge`, building the authorization URL, `acr_values` (OTP / biometrics), `claims_locales`, and the `claims` object for requesting specific KYC fields as essential/optional.
- **Client assertion JWTs** — signing a JWT with the app's private key (RS256) for token exchange, since eSignet doesn't use a plain `client_secret`.
- **Token exchange & userinfo retrieval** — the full request/response shape, plus decoding the JWT-encoded userinfo response.
- **Multi-language claims** — why userinfo keys change shape (`name` → `name#en` / `name#am`) when more than one locale is requested.
- **Error handling** — what `invalid_request`, `invalid_transaction`, and `invalid_assertion` actually mean and how to debug each.
- **Working reference code** in both Node.js/Express (`jose`) and Python/Flask (`authlib`).

## Install

### Claude Code CLI

Personal (available in every project):
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/<your-username>/fayda-esignet ~/.claude/skills/fayda-esignet
```

Project-local (travels with a specific repo — commit it):
```bash
mkdir -p .claude/skills
git clone https://github.com/<your-username>/fayda-esignet .claude/skills/fayda-esignet
```

Or download the [`.skill` zip](../../releases) and unzip it into either location:
```bash
unzip fayda-esignet.skill -d ~/.claude/skills/
```

Start (or restart) `claude` and it's available — Claude will reach for it automatically when you ask for things like "add Fayda login" or "integrate VeriFayda," or you can invoke it directly with `/fayda-esignet`.

### Claude.ai / Claude Desktop / Cowork

Package the folder as a ZIP and upload it under **Customize > Skills > + > Create skill**. See [Anthropic's skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for details.

## Structure

```
fayda-esignet/
├── SKILL.md               # Overview, OIDC flow, request params, error handling, security notes
└── references/
    ├── nodejs.md           # Express implementation (PKCE, auth route, callback, jose signing)
    └── python.md           # Flask implementation (PKCE, auth route, callback, authlib signing)
```

`SKILL.md` stays lean and points to whichever reference file matches the user's stack — the code samples only load into context when actually needed.

## Prerequisites for using this integration

You'll need:
- A **client ID** and **base64-encoded JWK private key**, obtained by registering an app at the [Fayda Partner Portal](https://partner.fayda.et).
- Sandbox or production eSignet endpoint URLs (from the partner portal — not guessed).

This skill doesn't provision credentials — it helps you wire ones you already have into your app.

## Resources

- [Fayda API overview](https://id.gov.et/api)
- [Partner Portal](https://partner.fayda.et)
- [Official Node.js reference app](https://github.com/National-ID-Program-Ethiopia/oidc-test-app)
- [Official OIDC proof-of-concept](https://github.com/National-ID-Program-Ethiopia/oidc-project)

## License

MIT.

## Disclaimer

This is an unofficial, community-maintained skill built from Fayda's public documentation. It isn't affiliated with or endorsed by the National ID Program of Ethiopia. Endpoints and flows may change as Fayda's rollout evolves — check [id.gov.et/api](https://id.gov.et/api) if something here seems out of date.
