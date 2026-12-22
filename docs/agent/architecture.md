# Architecture, routes and schema

Moved out of the always-loaded instruction file on 2026-12-22, unchanged.

## Architecture

**Monorepo** with npm workspaces:

- `apps/web` — React 19 SPA (Vite, Tailwind CSS v4, vanilla CSS design system)
- `apps/api` — Express 5 backend (TypeScript, `pg`, `bcryptjs`, `jsonwebtoken`, `zod`)

### Data Flow

```
React SPA (apps/web)
  └── fetch / api client
        └── Express API (apps/api)
              ├── requireAuth middleware (JWT)
              └── DAL modules (apps/api/src/db/*.ts)
                    └── PostgreSQL (via pg pool)
```

### Key Conventions

| Convention | Rule |
|-----------|------|
| Table names | Singular, snake_case (`order_request`, `stock_movement`) |
| Primary keys | `{table}_id` — UUID for `account`, BIGINT GENERATED ALWAYS AS IDENTITY for everything else |
| Foreign keys | Match PK name exactly (`account_id`, `category_id`) |
| Booleans | `is_` prefix (`is_active`, `is_featured`, `is_addon_requested`) |
| Timestamps | `created_at`, `updated_at` (TIMESTAMPTZ, DEFAULT now()) |
| Soft deletes | `is_active` boolean (no `deleted_at` pattern) |
| DB access | Always through `apps/api/src/db/` DAL modules — no raw SQL in routes |
| Auth | Custom JWT — `requireAuth` middleware in routes |
| Validation | Zod schemas in route files via `validate()` middleware |
| Enums | PostgreSQL custom types (`order_status`, `booking_status`, `portfolio_type`, `stock_direction`, `platform_role`) |

## Environment Variables

### `apps/api/.env`

```env
DATABASE_URL=postgresql://localhost:5432/dajcreative
JWT_SECRET=change-this-to-a-random-string
JWT_EXPIRES_IN=7d
PORT=3001
CORS_ORIGIN=http://localhost:5173
NODE_ENV=development
UPLOAD_DIR=./uploads
```

## API Routes

### Public (no auth — customer-facing)

| Method | Route | Purpose |
|--------|-------|---------|
| GET | `/api/health` | Health check |
| GET | `/api/categories` | List active categories |
| GET | `/api/categories/:slug` | Category + products + photos |
| GET | `/api/products/:slug` | Product detail + photos |
| GET | `/api/portfolio` | Portfolio items (filterable by `?type=`) |
| GET | `/api/portfolio/featured` | Featured portfolio items only |
| GET | `/api/portfolio/:slug` | Portfolio item detail + photos |
| POST | `/api/orders` | Submit order request (customer form) |
| POST | `/api/orders/:id/attachments` | Upload design files |
| POST | `/api/bookings` | Submit booking request (customer form) |

### Internal (JWT auth — Daj's dashboard)

| Method | Route | Purpose |
|--------|-------|---------|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/refresh` | Refresh token |
| GET | `/api/auth/me` | Current account |
| GET | `/api/admin/dashboard/stats` | Dashboard overview counts |
| GET/PATCH | `/api/orders/:id` | View/update order status + quote |
| GET/PATCH | `/api/bookings/:id` | View/update booking status + quote |
| CRUD | `/api/categories` | Manage categories (POST/PATCH/DELETE need auth) |
| CRUD | `/api/products` | Manage products + photos |
| CRUD | `/api/portfolio` | Manage portfolio + photos |
| CRUD | `/api/admin/materials` | Inventory management |
| GET | `/api/admin/materials/low-stock` | Low stock alerts |
| POST | `/api/admin/materials/movements` | Record stock in/out |

## Backend Patterns

### DAL Module (Data Access Layer)

```typescript
// apps/api/src/db/example.ts
import { query } from '../utils/db.js';

export interface ExampleRow {
  example_id: number;
  name: string;
  created_at: string;
}

export async function findById(example_id: number) {
  const result = await query<ExampleRow>(
    'SELECT * FROM example WHERE example_id = $1',
    [example_id],
  );
  return result.rows[0] ?? null;
}
```

### Route Handler

```typescript
// apps/api/src/routes/example.ts
import { Router } from 'express';
import { z } from 'zod';
import { examples } from '../db/index.js';
import { validate } from '../utils/validate.js';
import { requireAuth } from '../middleware/auth.js';

const router = Router();

router.get('/:id', async (req, res) => {
  const row = await examples.findById(Number(req.params.id));
  if (!row) { res.status(404).json({ error: 'Not found' }); return; }
  res.json(row);
});

router.post('/', requireAuth, validate(schema), async (req, res) => {
  const row = await examples.create(req.body);
  res.status(201).json(row);
});
```

## Database Schema

### Entity Relationships

```
account (staff)
  ├── category → product → product_photo
  ├── portfolio_item → portfolio_photo
  ├── order_request → order_attachment
  │     └── links to booking_request (upsell)
  ├── booking_request
  └── material → stock_movement
```

### Enums

| Type | Values |
|------|--------|
| `order_status` | new, quoted, approved, in_progress, completed, delivered, cancelled |
| `booking_status` | new, quoted, confirmed, completed, cancelled |
| `portfolio_type` | photography, video, crochet, engraving, sticker, embroidery |
| `stock_direction` | in, out |
| `platform_role` | owner, staff |

### Migration Files

| Migration | Purpose |
|-----------|---------|
| `001_initial_schema.sql` | All tables, enums, indexes, triggers |

## Important Notes

- No ORM — direct parameterized SQL via `pg`
- No Supabase, no Firebase — fully custom backend
- All DB access through DAL modules — never raw SQL in route handlers
- The `seed.sql` password hash is a placeholder — generate a real bcrypt hash before first use
- Frontend CSS uses class names, not Tailwind utilities, for design-critical styles (preserves exact spacing/typography from the original design)
- The mobile nav overlay clip-path origin is calculated from the gutter + hamburger center: `calc(100% - clamp(24px, 5vw, 80px) - 17px)`
