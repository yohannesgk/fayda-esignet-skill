# Python (Flask) implementation

Same flow as the Node version, adapted to Flask. The concepts carry over directly to Django (routes → views, `session` → Django's session framework).

## Dependencies

```bash
pip install flask requests pyjwt cryptography python-dotenv
```

Constructing an RSA private key from raw JWK components (`n`, `e`, `d`, `p`, `q`, `dp`, `dq`, `qi`) by hand is fiddly and easy to get subtly wrong. Prefer `authlib.jose` or `jwcrypto`, which import a JWK dict directly:

```bash
pip install authlib
```

## Environment variables (`.env`)

```
CLIENT_ID=your_esignet_client_id
AUTHORIZATION_ENDPOINT=https://esignet.<env>.fayda.et/authorize
TOKEN_ENDPOINT=https://esignet.<env>.fayda.et/oauth/token
USERINFO_ENDPOINT=https://esignet.<env>.fayda.et/oidc/userinfo
REDIRECT_URI=http://localhost:5000/callback
CLIENT_ASSERTION_TYPE=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
PRIVATE_KEY_BASE64=base64_encoded_jwk_from_partner_portal
```

## PKCE helpers

```python
# pkce.py
import base64
import hashlib
import os

def generate_code_verifier() -> str:
    return base64.urlsafe_b64encode(os.urandom(32)).rstrip(b"=").decode("ascii")

def generate_code_challenge(verifier: str) -> str:
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    return base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
```

## Client assertion JWT

```python
# client_assertion.py
import base64
import json
import time
from authlib.jose import jwt as authlib_jwt

def generate_signed_jwt(client_id: str, token_endpoint: str, private_key_base64: str) -> str:
    jwk = json.loads(base64.b64decode(private_key_base64).decode("utf-8"))

    now = int(time.time())
    payload = {
        "iss": client_id,
        "sub": client_id,
        "aud": token_endpoint,
        "iat": now,
        "exp": now + 7200,  # 2 hours
    }
    header = {"alg": "RS256", "typ": "JWT"}

    signed = authlib_jwt.encode(header, payload, jwk)
    return signed.decode("utf-8") if isinstance(signed, bytes) else signed
```

`aud` must exactly match the token endpoint URL — a trailing slash mismatch is a common cause of `invalid_assertion`.

## Authorization route

```python
# app.py (excerpt)
import json
import secrets
import urllib.parse
from flask import Flask, redirect, request, session, jsonify
import requests

from pkce import generate_code_verifier, generate_code_challenge
from client_assertion import generate_signed_jwt

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET_KEY"]

CLAIMS = {
    "userinfo": {
        "name": {"essential": True},
        "phone_number": {"essential": True},
        "email": {"essential": True},
        "picture": {"essential": True},
        "gender": {"essential": True},
        "birthdate": {"essential": True},
        "address": {"essential": True},
    },
    "id_token": {},
}

@app.route("/login")
def login():
    code_verifier = generate_code_verifier()
    code_challenge = generate_code_challenge(code_verifier)
    state = secrets.token_urlsafe(16)

    # Store server-side, keyed to the session — don't trust the client to echo the verifier back.
    session["pkce_verifier"] = code_verifier
    session["pkce_state"] = state

    params = {
        "client_id": os.environ["CLIENT_ID"],
        "response_type": "code",
        "redirect_uri": os.environ["REDIRECT_URI"],
        "scope": "openid profile email",
        "state": state,
        "code_challenge": code_challenge,
        "code_challenge_method": "S256",
        "claims": json.dumps(CLAIMS),
        "claims_locales": "en am",  # optional — drop if single-language is fine
    }
    url = f"{os.environ['AUTHORIZATION_ENDPOINT']}?{urllib.parse.urlencode(params)}"
    return redirect(url)
```

## Callback + token exchange + userinfo

```python
@app.route("/callback")
def callback():
    code = request.args.get("code")
    state = request.args.get("state")

    if not state or state != session.get("pkce_state"):
        return jsonify({"error": "invalid_state"}), 400

    client_assertion = generate_signed_jwt(
        os.environ["CLIENT_ID"], os.environ["TOKEN_ENDPOINT"], os.environ["PRIVATE_KEY_BASE64"]
    )

    token_resp = requests.post(
        os.environ["TOKEN_ENDPOINT"],
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": os.environ["REDIRECT_URI"],
            "client_id": os.environ["CLIENT_ID"],
            "client_assertion": client_assertion,
            "client_assertion_type": os.environ["CLIENT_ASSERTION_TYPE"],
            "code_verifier": session.get("pkce_verifier"),
        },
        headers={"Content-Type": "application/x-www-form-urlencoded"},
    )

    if token_resp.status_code != 200:
        # distinguish invalid_request / invalid_transaction / invalid_assertion — see SKILL.md
        return jsonify({"error": "token_exchange_failed", "detail": token_resp.json()}), 502

    access_token = token_resp.json()["access_token"]

    userinfo_resp = requests.get(
        os.environ["USERINFO_ENDPOINT"],
        headers={"Authorization": f"Bearer {access_token}"},
    )

    # userinfo response is itself a JWT — decode without verifying to read claims quickly;
    # verify against eSignet's JWKS if this flow is security-sensitive.
    import jwt as pyjwt
    claims = pyjwt.decode(userinfo_resp.text, options={"verify_signature": False})

    # If claims_locales requested 2+ languages, keys are suffixed: name#en, name#am
    name = claims.get("name#en", claims.get("name", "N/A"))

    return jsonify({"name": name, "claims": claims})
```

## Notes

- Use Flask's server-side `session` (or Django's session framework) for `code_verifier` and `state` — never trust a client-echoed value for these.
- Split out `invalid_request` / `invalid_transaction` / `invalid_assertion` in error responses so the user can tell what actually went wrong — see the SKILL.md error table.
- For Django, the same pieces map to: a view for `/login` that builds and redirects to the authorization URL, a view for `/callback` that does the POST + userinfo fetch, and `request.session` in place of Flask's `session`.
