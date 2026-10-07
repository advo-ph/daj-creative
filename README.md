<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8">
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/PostgreSQL-15%2B-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 15+">
  <img src="https://img.shields.io/badge/status-private-lightgrey" alt="status: private">
</p>

# Daj Creative

**Portfolio, photography booking and personalized-items shop for Daj Creative, a solo creative studio in BGC, Manila.**

One site tells Daj's story and shows the work, takes photography bookings, and
sells personalized pieces — crochet, laser engraving, stickers and embroidery —
all in a quiet, editorial look.

There is no cart and no checkout. Every order and booking is a short intake
form; Daj follows up personally and sends payment details. Behind the site sits
a small admin area for managing products, portfolio, stock, orders and bookings.

## Quick start

You need Node.js 20+, npm 10+ and PostgreSQL 15+.

```bash
npm install --legacy-peer-deps
createdb dajcreative
cp apps/api/.env.example apps/api/.env   # then set JWT_SECRET
npm -w @dajcreative/api run migrate
npm -w @dajcreative/api run seed
npm run dev                              # site + API together
```

`npm run dev:web` and `npm run dev:api` start either half on its own;
`npm run build:web` and `npm run build:api` build them. The full walkthrough
(including setting the admin password before seeding) is in
[docs/SETUP.md](docs/SETUP.md).

## Configuration

The API reads `apps/api/.env` (template: `apps/api/.env.example`):

| Key | Purpose |
|-----|---------|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Signs admin sessions — set a long random value |
| `JWT_EXPIRES_IN` | How long an admin session lasts |
| `PORT` | Port the API listens on |
| `CORS_ORIGIN` | The web app's origin, allowed to call the API |
| `NODE_ENV` | `development` or `production` |
| `UPLOAD_DIR` | Where uploaded photos are stored |

The web app reads `VITE_API_URL` — the API's base URL.

## How it works

```
apps/web  (React 19 + Vite + Tailwind CSS v4)
   │  fetch
   ▼
apps/api  (Express 5 + TypeScript, JWT-protected admin routes)
   │  pg
   ▼
PostgreSQL
```

An npm-workspaces monorepo: the public site and admin live in `apps/web`, the
API in `apps/api`, and the database schema in `apps/api/migrations`.

## Docs

- [docs/README.md](docs/README.md) — index
- [docs/SETUP.md](docs/SETUP.md) — local setup
- [docs/API.md](docs/API.md) — API reference
- [docs/DATABASE.md](docs/DATABASE.md) — schema
- [docs/BUSINESS_LOGIC.md](docs/BUSINESS_LOGIC.md) — order, booking and stock flows
- [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) — colours, type, components
- [CLAUDE.md](CLAUDE.md) — notes for coding agents
