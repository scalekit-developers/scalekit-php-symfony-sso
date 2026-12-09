# Scalekit Modular SSO for PHP Symfony: browser → Scalekit SSO

This sample adds enterprise Single Sign-On (SSO) to a Symfony app by calling Scalekit OpenID Connect (OIDC) endpoints directly. There is no official PHP SDK. Scalekit handles login, so the code never stores a password.

**Apps:** this app · **Scalekit:** Modular SSO over OIDC (discovery, authorize, token, JWKS)

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/scalekit-php-symfony-sso.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/scalekit-php-symfony-sso.git` and `cd scalekit-php-symfony-sso`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** http://localhost:8000/login?mode=handshake redirects to your environment's `/oauth/authorize`. Sign in with any `@example.com` address and complete Scalekit's SSO simulator. The app then shows the verified ID token claims at `/profile`.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

Scalekit provides auth and actions on behalf of users, with 600+ connectors and 35,000+ tools.

The app is Modular SSO, not SaaSKit / Full Stack Auth. Scalekit proves the user's identity. This app owns the session, and in Mode B it also owns the user record.

## Two modes on one home page

Open `http://localhost:8000` and pick a mode.

| Mode | What you send to Scalekit | What the app stores after login | Use this when |
|------|---------------------------|----------------------------------|---------------|
| **A — Handshake only** | Client id, redirect, scope, and `state`. No tenant hint. | Verified `id_token` claims in the session | You want to see the raw OIDC path |
| **B — Modular SSO** | One of `connection_id`, `organization_id`, or `login_hint` | A **local** user row, keyed by email. Session holds that local id, not Scalekit `sub` | Your product already has users and tenants |

Scalekit reads Mode B values in this order: `connection_id` first, then `organization_id`, then `login_hint`.

[Modular SSO guide](https://docs.scalekit.com/authenticate/sso/add-modular-sso/)

## Prerequisites

- PHP 8.1 or later
- [Composer](https://getcomposer.org/)
- A Scalekit workspace with **Full-Stack Auth turned off** (Modular Auth)

## Run it yourself

Clone the repo:

```bash
git clone https://github.com/scalekit-developers/scalekit-php-symfony-sso.git
cd scalekit-php-symfony-sso
```

1. In the [Scalekit dashboard](https://app.scalekit.com), open **Authentication → General** and disable **Full-Stack Auth**. That turns on Modular SSO.
2. Copy **Environment URL**, **Client ID**, and **Client Secret** from **Developers → Settings → API Credentials**.
3. Under **Authentication → Redirect URLs**, add `http://localhost:8000/callback`.
4. Optional, for Mode B: note a test `organization_id` or `connection_id`. Your environment includes a test org with domains like `@example.com`.
5. Copy the env file and paste the three Scalekit values. `SCALEKIT_REDIRECT_URI` is already `http://localhost:8000/callback`, and each variable has a one-line comment:

   ```bash
   cp .env.example .env
   ```

6. Install and run:

   ```bash
   composer install
   php -S localhost:8000 -t public
   ```

7. Open [http://localhost:8000](http://localhost:8000).

## Try Mode A

1. Click **Log in with Scalekit**.
2. Complete SSO in Scalekit (use the IdP simulator if you have no real IdP yet).
3. Land on `/profile`. The page shows claims from the verified `id_token`.

Mode A does not create a local user. The session is the token claims.

## Try Mode B

1. Enter one value: an email such as `dev@example.com`, or an `organization_id`, or a `connection_id`.
2. Click **Continue with Modular SSO**.
3. Complete SSO.
4. Land on `/profile`. The page shows a local user id plus the Scalekit org and connection that signed the user in.

Log in again with the same email. The local id stays the same. That is the point: this app owns the user table.

## How the code works

```
GET /login
  → Scalekit /oauth/authorize
  → customer IdP
  → GET /callback?code=...&state=...
  → POST /oauth/token
  → verify id_token with JWKS
  → Mode A: store claims
    Mode B: find or create local user by email
  → GET /profile
```

| File | Role |
|------|------|
| `src/Service/ScalekitOidcClient.php` | Discovery, authorize URL, code exchange, JWKS verify |
| `src/Service/LocalUserStore.php` | JSON stand-in for your user table (Mode B) |
| `src/Controller/AuthController.php` | Home, login, callback, profile, logout |

Replace `LocalUserStore` with your real user repository. Do not use Scalekit `sub` as your primary key.

## Routes

| Route | Purpose |
|-------|---------|
| `GET /` | Mode picker. Redirects to `/profile` if already signed in |
| `GET /login?mode=handshake` | Mode A |
| `GET /login?mode=modular&email=` | Mode B via `login_hint` |
| `GET /login?mode=modular&organization_id=` | Mode B via organization |
| `GET /login?mode=modular&connection_id=` | Mode B via connection |
| `GET /callback` | Exchanges `code`, verifies token, writes the session |
| `GET /profile` | Shows claims (A) or the local user (B) |
| `GET /logout` | Clears the session |

## Tests

```bash
composer test
```

The tests check authorization-URL building for both modes against a mocked discovery document. They do not run a live token exchange. Use a sandbox environment for a full login.

## Common errors

**Invalid redirect_uri**  
Register `http://localhost:8000/callback` on the Scalekit app. The value must match `.env` exactly.

**Organization not found**  
Mode B needs a real `organization_id`, `connection_id`, or an email whose domain is on a Scalekit organization.

**Mode B asks for a routing value**  
Send one of the three fields. Empty form submits fail on purpose.

**Token verification fails**  
Check `SCALEKIT_ENVIRONMENT_URL`. Discovery and JWKS must come from the same environment as the client.

## This sample does not cover

- SaaSKit / Full Stack Auth (hosted login, Scalekit-owned users). See the [Laravel FSA example](https://github.com/scalekit-inc/scalekit-laravel-auth-example).
- A PHP SDK. Use the OIDC client in this repo.
- Admin portal embedding or SCIM.

## License

MIT. See [LICENSE](LICENSE).
