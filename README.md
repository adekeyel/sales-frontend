# ShopSphere — Full-Stack E-commerce Store

A complete e-commerce application built with **React (Vite)**, **Express**, **PostgreSQL (via Prisma ORM)**, and **JWT authentication**.

## Features

- Product catalog with search, category filtering, and pagination
- Product detail pages with stock-aware quantity selection
- Shopping cart (persisted in localStorage)
- Checkout flow that creates a validated order inside a database transaction (server re-checks price & stock, decrements inventory atomically)
- JWT-based auth: register, login, protected routes
- Customer order history and order detail views
- Admin dashboard: manage products (CRUD) and orders (status updates), plus stats overview
- Centralized error handling (Prisma-aware), input validation, and security middleware (helmet, cors)

## Project structure

```
ecommerce-app/
├── backend/            Express + PostgreSQL/Prisma API
│   ├── prisma/
│   │   ├── schema.prisma   Data model (User, Category, Product, Order, OrderItem)
│   │   └── seed.js         Sample data + admin account
│   ├── lib/prisma.js       Shared Prisma client instance
│   ├── controllers/        Route handler logic
│   ├── middleware/         Auth guard, admin guard, error handler
│   ├── routes/              Express routers
│   ├── utils/generateToken.js
│   └── server.js            App entry point
└── frontend/           React + Vite SPA
    └── src/
        ├── api/           Axios instance with auth interceptor
        ├── components/    Navbar, ProductCard, route guards, etc.
        ├── context/       AuthContext, CartContext
        └── pages/         Home, Product, Cart, Checkout, Orders, Admin/*
```

## Getting started

### 1. Database (PostgreSQL)

Use a local Postgres instance, or a free hosted one (Railway, Supabase, Neon). You just need a `DATABASE_URL` connection string like:
```
postgresql://user:password@host:5432/ecommerce?schema=public
```

### 2. Backend

```bash
cd backend
cp .env.example .env      # paste your DATABASE_URL and a JWT_SECRET
npm install                # also runs `prisma generate` automatically
npm run migrate             # creates the database tables (prisma migrate dev)
npm run seed                 # optional: seeds sample categories/products + admin user
npm run dev                   # starts on http://localhost:5000
```

Seeded admin login: `admin@example.com` / `admin123`

### 3. Frontend

```bash
cd frontend
cp .env.example .env      # VITE_API_URL, defaults to http://localhost:5000/api
npm install
npm run dev                 # starts on http://localhost:5173
```

The Vite dev server also proxies `/api` to `http://localhost:5000`, so the app works even without `.env` during local development.

## Environment variables

**backend/.env**
| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret used to sign JWTs (use a long random string) |
| `JWT_EXPIRES_IN` | Token lifetime, e.g. `30d` |
| `CLIENT_URL` | Frontend origin, used for CORS |
| `PORT` | API port (default 5000) |

**frontend/.env**
| Variable | Description |
|---|---|
| `VITE_API_URL` | Base URL of the API, e.g. `http://localhost:5000/api` |

## Deploying on Railway

1. Add a **PostgreSQL** service to your Railway project — Railway gives you a `DATABASE_URL` automatically.
2. Add a second service from your backend repo (root = `backend/`).
   - Build command: `npm install` (runs `prisma generate` via `postinstall`)
   - Start command: `npm run migrate:deploy && npm start` (applies migrations, then boots the server)
   - Environment variables: `DATABASE_URL` (copy from the Postgres service), `JWT_SECRET`, `JWT_EXPIRES_IN`, `CLIENT_URL`, `NODE_ENV=production`
3. Once live, note the backend's public URL and set it as `VITE_API_URL` in the frontend before building/deploying it (e.g. to GitHub Pages, Vercel, or Netlify).

## Prisma scripts

| Command | Purpose |
|---|---|
| `npm run migrate` | Create/apply migrations in development (`prisma migrate dev`) |
| `npm run migrate:deploy` | Apply existing migrations in production (`prisma migrate deploy`) |
| `npm run seed` | Populate sample data (`prisma db seed`) |
| `npm run seed:destroy` | Wipe all tables |
| `npm run studio` | Open Prisma Studio, a GUI for browsing/editing your data |

## API overview

| Method | Route | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create account |
| POST | `/api/auth/login` | Public | Login, returns JWT |
| GET | `/api/auth/profile` | Private | Current user profile |
| GET | `/api/products` | Public | List products (`keyword`, `category`, `page`, `limit`) |
| GET | `/api/products/:id` | Public | Product detail |
| POST | `/api/products` | Admin | Create product |
| PUT | `/api/products/:id` | Admin | Update product |
| DELETE | `/api/products/:id` | Admin | Delete product |
| GET | `/api/categories` | Public | List categories |
| POST | `/api/categories` | Admin | Create category |
| DELETE | `/api/categories/:id` | Admin | Delete category |
| POST | `/api/orders` | Private | Place an order |
| GET | `/api/orders/my-orders` | Private | Current user's orders |
| GET | `/api/orders/:id` | Private (owner/admin) | Order detail |
| GET | `/api/orders` | Admin | All orders |
| PUT | `/api/orders/:id/status` | Admin | Update order status |

## Security & standards applied

- Passwords hashed with bcrypt, never returned in API responses
- JWT auth via `Authorization: Bearer <token>` header
- Order creation runs inside a Prisma `$transaction`: stock and pricing are re-verified server-side and inventory is decremented atomically, so concurrent checkouts can't oversell stock
- Centralized, Prisma-aware error handling (unique constraint, not-found, foreign key errors mapped to clean HTTP responses)
- `helmet` for HTTP security headers, scoped `cors`
- Environment-based configuration via `.env` (not committed — see `.env.example`)
- Modular MVC-style backend (routes → controllers → Prisma client)
- Reusable React context for auth/cart state, protected route wrappers, consistent design system (CSS variables)

## Notes

- Uploaded product images use external URLs (`imageUrl` field) rather than file uploads, to keep the stack dependency-free. Swap in a service like Cloudinary/S3 if file uploads are needed.
- No payment gateway is integrated; `paymentMethod` is stored as a label (Cash on Delivery, Bank Transfer, etc.) to keep the project runnable without third-party API keys. Stripe/PayPal can be added in `orderController.js` and `Checkout.jsx`.
- IDs are UUID strings (Postgres/Prisma convention), exposed to the frontend as `id` (not Mongo's `_id`).
