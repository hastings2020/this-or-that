# This or That

Loud sticker-board this-or-that: pick a side, stamp the tally, share a team pack vs. the world. Nickname voting works; sign-in is optional.

![Sticker Shop landing — colliding THIS / THAT stickers and “Start picking” CTA](docs/images/sticker-shop-landing.png)

*Sticker Shop look: chunky outlines, hard shadows, tomato THIS + sky THAT.*

## Stack

- **Next.js** (App Router) + React + TypeScript + Tailwind CSS
- **better-sqlite3** (`data/this-or-that.sqlite`)
- **Auth.js (next-auth v5)** — email/password credentials locally; optional GitHub or Google OAuth

## Quick start

```bash
cp .env.example .env.local
# set AUTH_SECRET (required), optionally GitHub and/or Google OAuth vars
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Generate a secret:

```bash
openssl rand -base64 32
```

## Auth

- **Register / sign in** at `/register` and `/signin` (email + password, 8+ chars)
- Display name on the account is used for votes and team packs when signed in
- Anonymous nickname voting still works via `localStorage` until you sign in
- **Optional GitHub OAuth**: set `AUTH_GITHUB_ID` and `AUTH_GITHUB_SECRET`, callback `http://localhost:3000/api/auth/callback/github`
- **Optional Google OAuth**: set `AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`, callback `http://localhost:3000/api/auth/callback/google`

Env vars (see `.env.example`):

| Variable | Required | Notes |
|---|---|---|
| `AUTH_SECRET` | yes | Session signing secret |
| `AUTH_URL` | recommended | e.g. `http://localhost:3000` |
| `AUTH_GITHUB_ID` | no | Enables GitHub button when both GitHub vars set |
| `AUTH_GITHUB_SECRET` | no | GitHub OAuth client secret |
| `AUTH_GOOGLE_ID` | no | Enables Google button when both Google vars set |
| `AUTH_GOOGLE_SECRET` | no | Google OAuth client secret |

## Features

- ~100 seeded playful questions + create your own (2–6 options)
- Vote counts front-and-center on browse
- Team packs at `/teams/new` → share `/t/<code>`
- Group dashboard `/t/<code>/results` (group vs world)

## Deploy on AWS

See **[docs/DEPLOY_AWS.md](docs/DEPLOY_AWS.md)** for Lightsail (Path A) and App Runner + Docker (Path B).

Production env (same as local, with a public `AUTH_URL`):

| Variable | Required | Notes |
|---|---|---|
| `AUTH_SECRET` | yes | `openssl rand -base64 32` |
| `AUTH_URL` | yes in prod | Public site origin, e.g. `https://your-domain.com` |
| `AUTH_GITHUB_ID` | no | Optional GitHub OAuth |
| `AUTH_GITHUB_SECRET` | no | Optional GitHub OAuth |
| `AUTH_GOOGLE_ID` | no | Optional Google OAuth |
| `AUTH_GOOGLE_SECRET` | no | Optional Google OAuth |

GitHub OAuth callback: `https://<your-domain>/api/auth/callback/github`.  
Google OAuth callback: `https://<your-domain>/api/auth/callback/google`.

```bash
docker build -t this-or-that .
docker run --rm -p 3000:3000 \
  -e AUTH_SECRET="$(openssl rand -base64 32)" \
  -e AUTH_URL=http://localhost:3000 \
  this-or-that
```

## Reset demo data

Stop the server and delete `data/this-or-that.sqlite` (plus `-wal` / `-shm` if present).
