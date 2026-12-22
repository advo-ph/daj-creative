# Daj Creative - Project Instructions

## Overview

Daj Creative is a portfolio, photography booking, and personalized items shop for a solo creative based in BGC, Manila. The site combines an autobiography/portfolio, a photography booking intake, and a B2C personalized items shop (crochet, laser engraving, stickers, embroidery) — all with a "premium editorial minimalism" aesthetic.

There is no cart or checkout. All orders and bookings are intake forms — Daj follows up manually and sends GCash QR for payment.

## Read before you touch the area

- `docs/agent/architecture.md` — before adding a route, DAL module, enum or migration
- `docs/agent/design.md` — before any visual change: palette, type, spacing, motion

## Architecture

npm workspaces: `apps/web` (React 19, Vite) and `apps/api` (Express 5, `pg`). No ORM, no Supabase, no Firebase.

- All SQL is parameterised and lives in the DAL modules, `apps/api/src/db/*.ts`. Routes hold none.
- Routes validate with Zod through `validate()`, and protected ones use `requireAuth`.
- Tables are singular snake_case. The key is `{table}_id`: UUID for `account`, BIGINT identity elsewhere. Foreign keys carry the same name. Booleans start with `is_`. Soft delete is `is_active`.

## Commands

```bash
npm install --legacy-peer-deps    # Install all dependencies (needed for tailwind/vite peer dep)
npm run dev:web                   # Start frontend on :5173
npm run dev:api                   # Start API on :3001 (tsx watch)
npm run build:web                 # Build frontend
npm run build:api                 # TypeScript compile API
npm -w @dajcreative/api run migrate   # Run database migrations
npm -w @dajcreative/api run seed      # Seed initial data
```

## Design System

All styles are in `apps/web/src/index.css`, built on the custom properties in its `@theme {}` block. Components use its class names, not inline Tailwind utilities, so the page stays faithful to the design.

## Business Logic

- **No cart/checkout** — orders and bookings are intake forms. Daj follows up manually with pricing and GCash QR.
- **Order flow**: new → quoted (Daj sends price) → approved (customer confirms) → in_progress → completed → delivered
- **Booking flow**: new → quoted → confirmed (date locked) → completed
- **Upsell**: booking_request can link to order_requests for personalized item add-ons
- **Stock tracking**: `material.current_stock` is denormalized; `stock_movement` is the audit trail. Stock adjusts automatically on movement creation via `materials.adjustStock()`.
- **No customer accounts** — customers submit name + phone. No login required.

## Important Notes

The `seed.sql` password hash is a placeholder: generate a real bcrypt hash before first use.
