# AGENTS.md: Scalekit Modular SSO for PHP Symfony (scalekit-php-symfony-sso)

PHP Symfony app that signs users in with Scalekit SSO over plain OpenID Connect, with no Scalekit SDK: the home page offers a handshake-only login and a Modular SSO login, and `/profile` shows the verified ID token claims or a local user record. Entry point: `public/index.php` (routes in `src/Controller/AuthController.php`).

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:8000/callback` |
| Login request | `GET http://localhost:8000/login?mode=handshake` |
| Scopes | `openid profile email` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

This is a Modular SSO example: in the dashboard, under Authentication → General, Full-Stack Auth must be off. No extra organization or SSO connection is needed for the test login. Mode B (`GET /login?mode=modular&email=…`, or `organization_id=` / `connection_id=`) routes to one organization or connection. Mode B with no routing value answers 400 on purpose. The scopes are fixed in `ScalekitOidcClient::buildAuthorizationUrl`, which also sends a random `state`.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `SCALEKIT_REDIRECT_URI` | Must match the Redirect URI above, including the port and path. The sample is already that URL; leave it in step 2 | yes |
| `APP_SECRET` | Any long random string. Signs Symfony's session cookie | yes |
| `APP_ENV` | Symfony environment. Sample `dev` | yes |
| `APP_DEBUG` | `1` shows Symfony's debug pages. Sample `1` | yes |

## Setup and run (from this folder)
```bash
composer install
php -S localhost:8000 -t public
```

## Expected output
`PHP … Development Server (http://localhost:8000) started`. Opening http://localhost:8000/login?mode=handshake redirects to `https://<your-env>/oauth/authorize?…`. After the simulator login, the app redirects to `/profile` and shows the name, email, subject and organization from the verified ID token (Mode A), or a local user id with the Scalekit organization and connection (Mode B).

## Scalekit calls
No SDK. `ScalekitOidcClient` reads `{SCALEKIT_ENVIRONMENT_URL}/.well-known/openid-configuration`, redirects to its `authorization_endpoint`, exchanges the code at its `token_endpoint` (client ID and secret in the body), and verifies the `id_token` against its `jwks_uri` with `firebase/php-jwt`.

## How to adapt
- Add a scope: edit the `scope` value in `ScalekitOidcClient::buildAuthorizationUrl`.
- Force an organization or connection: use Mode B, which sends `organization_id`, `connection_id` or `login_hint` on the authorize URL. Scalekit reads them in that order: `connection_id`, then `organization_id`, then `login_hint`.
- Replace `LocalUserStore` (a JSON file in `var/users.json`) with your user table. Don't use Scalekit's `sub` as your primary key.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- Every login first fetches the discovery document from `SCALEKIT_ENVIRONMENT_URL`, so a wrong environment URL fails at `/login`, before any redirect.
- Full-Stack Auth on (SaaSKit mode) in the dashboard: this example expects Modular SSO; turn Full-Stack Auth off under Authentication → General.
- PHP 8.1 or later. `composer.json` sets Composer's platform to PHP 8.1, so `composer.lock` installs on 8.1 and every later version. Keep that setting when you add packages, or the lock can drift past 8.1.
- `composer test` runs the unit tests against a mocked discovery document. They make no network calls.
