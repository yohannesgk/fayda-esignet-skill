# Node.js / Express implementation

Mirrors the structure of the official [oidc-test-app](https://github.com/National-ID-Program-Ethiopia/oidc-test-app) reference: a React (or any) frontend, an Express backend holding the private key and doing the token exchange.

## Dependencies

```bash
npm install express axios jose dotenv cookie-session
```

`jose` handles JWK import and JWT signing. Don't use `jsonwebtoken` for the client assertion — it doesn't import JWK sets as cleanly as `jose`.

## Environment variables (`server/.env`)

```
CLIENT_ID=your_esignet_client_id
AUTHORIZATION_ENDPOINT=https://esignet.<env>.fayda.et/authorize
TOKEN_ENDPOINT=https://esignet.<env>.fayda.et/oauth/token
USERINFO_ENDPOINT=https://esignet.<env>.fayda.et/oidc/userinfo
REDIRECT_URI=http://localhost:3000/callback
CLIENT_ASSERTION_TYPE=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
PRIVATE_KEY_BASE64=base64_encoded_jwk_from_partner_portal
```

Replace the `<env>` placeholder endpoints with the actual sandbox/production URLs from the partner portal — don't hardcode a guessed domain.

## PKCE helpers

```javascript
// utils/pkce.js
import crypto from 'crypto';

export function generateCodeVerifier() {
  return crypto.randomBytes(32).toString('base64url');
}

export function generateCodeChallenge(verifier) {
  return crypto.createHash('sha256').update(verifier).digest('base64url');
}
```

## Building the authorization URL

```javascript
// routes/auth.js
import { generateCodeVerifier, generateCodeChallenge } from '../utils/pkce.js';

const CLAIMS = {
  userinfo: {
    name: { essential: true },
    phone_number: { essential: true },
    email: { essential: true },
    picture: { essential: true },
    gender: { essential: true },
    birthdate: { essential: true },
    address: { essential: true },
  },
  id_token: {},
};

router.get('/login', (req, res) => {
  const codeVerifier = generateCodeVerifier();
  const codeChallenge = generateCodeChallenge(codeVerifier);
  const state = crypto.randomUUID();

  // Store verifier + state server-side (session/cookie) keyed by state,
  // so the callback can retrieve them — don't trust the client to echo the verifier back.
  req.session.pkce = { codeVerifier, state };

  const params = new URLSearchParams({
    client_id: process.env.CLIENT_ID,
    response_type: 'code',
    redirect_uri: process.env.REDIRECT_URI,
    scope: 'openid profile email',
    state,
    code_challenge: codeChallenge,
    code_challenge_method: 'S256',
    claims: JSON.stringify(CLAIMS),
    claims_locales: 'en am', // optional — drop if single-language is fine
  });

  res.redirect(`${process.env.AUTHORIZATION_ENDPOINT}?${params.toString()}`);
});
```

## Client assertion JWT

```javascript
// utils/clientAssertion.js
import { SignJWT, importJWK } from 'jose';

export async function generateSignedJwt() {
  const { CLIENT_ID, TOKEN_ENDPOINT, PRIVATE_KEY_BASE64 } = process.env;

  const jwk = JSON.parse(Buffer.from(PRIVATE_KEY_BASE64, 'base64').toString('utf8'));
  const privateKey = await importJWK(jwk, 'RS256');

  return new SignJWT({ iss: CLIENT_ID, sub: CLIENT_ID, aud: TOKEN_ENDPOINT })
    .setProtectedHeader({ alg: 'RS256', typ: 'JWT' })
    .setIssuedAt()
    .setExpirationTime('2h')
    .sign(privateKey);
}
```

`aud` must exactly match the token endpoint URL eSignet expects — a trailing slash mismatch is a common cause of `invalid_assertion`.

## Callback + token exchange + userinfo

```javascript
// routes/callback.js
import axios from 'axios';
import { generateSignedJwt } from '../utils/clientAssertion.js';

router.get('/callback', async (req, res) => {
  const { code, state } = req.query;
  const { codeVerifier, state: expectedState } = req.session.pkce || {};

  if (!state || state !== expectedState) {
    return res.status(400).send('Invalid state — possible CSRF, restart login.');
  }

  try {
    const clientAssertion = await generateSignedJwt();

    const tokenResp = await axios.post(
      process.env.TOKEN_ENDPOINT,
      new URLSearchParams({
        grant_type: 'authorization_code',
        code,
        redirect_uri: process.env.REDIRECT_URI,
        client_id: process.env.CLIENT_ID,
        client_assertion: clientAssertion,
        client_assertion_type: process.env.CLIENT_ASSERTION_TYPE,
        code_verifier: codeVerifier,
      }),
      { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
    );

    const { access_token } = tokenResp.data;

    const userinfoResp = await axios.get(process.env.USERINFO_ENDPOINT, {
      headers: { Authorization: `Bearer ${access_token}` },
    });

    // userinfo response is itself a JWT — decode without verifying to read claims quickly;
    // verify against eSignet's JWKS if this flow is security-sensitive.
    const [, payloadB64] = userinfoResp.data.split('.');
    const claims = JSON.parse(Buffer.from(payloadB64, 'base64url').toString('utf8'));

    // If claims_locales requested 2+ languages, keys are suffixed: name#en, name#am
    const name = claims['name#en'] ?? claims.name;

    res.json({ name, claims });
  } catch (err) {
    const errBody = err.response?.data;
    console.error('eSignet token/userinfo error:', errBody || err.message);
    res.status(500).json({ error: errBody?.error || 'integration_error', detail: errBody });
  }
});
```

## Notes

- Use server-side session storage (not a client-echoed cookie) for `code_verifier` and `state` — the callback must not trust values the browser sends back for these.
- Wrap the token/userinfo calls in try/catch and surface `invalid_request` / `invalid_transaction` / `invalid_assertion` distinctly — see the SKILL.md error table for what each means.
