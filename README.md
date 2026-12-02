<h1 align="center">val</h1>

<p align="center">
  <img alt="Next.js 15 and Express" src="https://img.shields.io/badge/Next.js%2015-Express-f5f5f7?style=for-the-badge&labelColor=1c1c1e">
  <img alt="Vercel and Render" src="https://img.shields.io/badge/hosted%20on-Vercel%20%2B%20Render-f5f5f7?style=for-the-badge&labelColor=1c1c1e">
  <img alt="Superseded by SexyVal" src="https://img.shields.io/badge/status-superseded-f5f5f7?style=for-the-badge&labelColor=1c1c1e">
</p>

<p align="center">
  <a href="https://github.com/yoshik08/sexyval"><b>SexyVal</b></a>
  &nbsp;·&nbsp;
  <a href="#how-auth-works">How auth works</a>
  &nbsp;·&nbsp;
  <a href="#local-dev">Local dev</a>
  &nbsp;·&nbsp;
  <a href="#deploy-all-free-tiers">Deploy</a>
  &nbsp;·&nbsp;
  <a href="#caveats">Caveats</a>
</p>

**val is a personal Valorant companion for the web:** daily store, Night Market (when it's live), VP and Radianite wallet, and your agent-select side and teammates. Sign in with Google, connect your Riot account once, and the API keeps a per-user encrypted Riot cookie jar in MongoDB.

> This is the earlier web-only version. [yoshik.xyz/val](https://yoshik.xyz/val) now serves the web store from [SexyVal](https://github.com/yoshik08/sexyval).

<table>
  <tr><td><b>Web</b></td><td>Next.js 15, TypeScript, Tailwind and Auth.js, on Vercel</td></tr>
  <tr><td><b>API</b></td><td>Express and TypeScript, on a free Render web service</td></tr>
  <tr><td><b>Database</b></td><td>MongoDB Atlas M0: users and encrypted cookie jars</td></tr>
  <tr><td><b>Riot sign-in</b></td><td>Paste your <code>ssid</code> cookie once. Your password never touches the site</td></tr>
</table>

```
apps/web  → Next.js 15 + TypeScript + Tailwind + Auth.js (Vercel)
apps/api  → Express + TypeScript (Render, free web service)
            MongoDB Atlas M0 (users + encrypted cookie jars)
```

## How auth works

1. Sign in with Google (Auth.js) on the web app.
2. Paste your Riot `ssid` cookie on `/connect` (guide in the UI — your
   password never touches this site).
3. The API reauthenticates with the cookie jar (`GET
   auth.riotgames.com/authorize`, `redirect: manual`), captures **rotated**
   cookies from every `Set-Cookie`, and stores the jar AES-256-GCM encrypted
   per `(user, puuid)`. Token cache is keyed per account — no shared/global
   state, so one user's session can never leak into another's.
4. Riot shard is resolved per account via the geo endpoint
   (`riot-geo.pas.si.riotgames.com`), never hardcoded.

Short-lived HS256 JWTs (`API_JWT_SECRET`, 15 min) bridge web → API.
A local `x-ssid` dev path exists for testing without Google.

## Local dev

```bash
# api (http://localhost:10000)
cd apps/api && npm install
# create .env (see .env.example): API_JWT_SECRET, ENCRYPTION_KEY (openssl rand -hex 32)
# VAL_FIXTURE=true enables fixture mode (ssid = FIXTURE_SSID) — no Riot needed
# without MONGODB_URI an in-memory store is used (dev only)
npm run dev
npm run test:fixture   # smoke test against the fixture data

# web (http://localhost:3000)
cd apps/web && npm install
# create .env (see .env.example). VAL_DEV_AUTH=true gives a fake dev login
# for testing without Google credentials. NEVER enable in production.
npm run dev
```

## Deploy (all free tiers)

1. **Atlas M0** — create cluster, db user, allow `0.0.0.0/0` (needed for
   Vercel/Render). `MONGODB_URI=mongodb+srv://<user>:<pass>@<cluster>/val`.
2. **Google OAuth** — Cloud Console → Credentials → Web client. Authorized
   JavaScript origins: `http://localhost:3000`, `https://<web>.vercel.app`.
   Authorized redirect URIs: `<origin>/api/auth/callback/google`.
3. **Render** — Web Service from `apps/api` (root dir `apps/api`,
   build `npm install && npm run build`, start `npm start`). Env:
   `PORT=10000`, `MONGODB_URI`, `ENCRYPTION_KEY` (64 hex),
   `API_JWT_SECRET` (same as web), `CORS_ORIGIN=https://<web>.vercel.app`, and
   `INTERNAL_SECRET` if a cron calls `POST /internal/refresh-tokens` to keep
   stored Riot tokens fresh. The database name is always `val`.
4. **Vercel** — import repo, root directory `apps/web`. Env: `AUTH_SECRET`,
   `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, `AUTH_URL=https://<web>.vercel.app`,
   `NEXT_PUBLIC_API_URL=https://<api>.onrender.com`, `API_JWT_SECRET`.

## SSID guide (also in /connect)

Riot blocks password logins from websites, so: log into
`auth.riotgames.com` in your own browser → DevTools → Application →
Cookies → copy the `ssid` value → paste it on `/connect`. It stays in
your encrypted server-side jar; the browser never holds it after connect.
If it expires you'll see a clear banner with a re-connect button.

## Caveats

- **ATK/DEF is an estimate.** Riot's remote API exposes no attacking side —
  the pill uses the AllyTeam color heuristic (Red→attack, Blue→defend,
  first-half estimate) and the UI always labels it as such.
- **Night Market** only renders when Riot's `BonusStore` is present.
- Riot may rotate/expire cookies (~7 days for ssid-only); rotation is
  captured automatically, but a fully dead jar needs a fresh paste.
- Unofficial endpoints can change without notice; the API surfaces clear
  error codes (`SSID_EXPIRED`, `TOKEN_EXPIRED`, …) when they do.

## Legal

val isn't endorsed by Riot Games. It uses unofficial endpoints that can change or stop working at any time.
