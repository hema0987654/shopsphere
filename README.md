# ShopSphere API

An e-commerce backend in Node.js, TypeScript and Express, on PostgreSQL with hand-written SQL (no ORM). It covers sign-up with an email code, products and categories, a cart, orders, payments, reviews and an admin area with a small sales dashboard.

## What's inside

| Area | Routes | Notes |
| --- | --- | --- |
| Users | `/users` | Sign-up is held in a pending state until the emailed one-time code is verified. Login returns a JWT. Password reset by code. |
| Products | `/products` | Public list and detail. |
| Categories | `/categories` | Nested categories (a category can have a parent). |
| Cart | `/cart` | One cart per user. |
| Orders | `/orders` | Creating an order runs in one transaction: it locks the product rows, checks stock, writes the order, its items and a pending payment, lowers stock and clears the cart. Any failure rolls all of it back. |
| Payments | `/payments/:orderId` | Reads the payment row with `SELECT ... FOR UPDATE`, so paying twice at once charges once. The gateway is a simulated one in `src/utils/payment.gateway.ts`. |
| Reviews | `/reviews` | Reviews per product, with average and rating breakdown. |
| Admin | `/admin` | Users, products (bulk edit, stock, price, image upload, CSV export), categories, reviews, and a dashboard: overview, best sellers, products that stopped selling. |

Swagger docs are served at `/api-docs`, and a health check at `/health`.

## Project layout

```
src/
  app.ts            routes, Swagger and the error handler
  configs/DB.ts     PostgreSQL pool (pg)
  <module>/         auth, products, categories, cartItems, order, payments, reviews, admin
    *.routes.ts     Express routes
    *.controller.ts request and response
    *.service.ts    business rules
    data/ or db/    SQL queries
  utils/            AppError, auth middleware, OTP mail, payment gateway
```

## Run it locally

Requirements: Node.js 20 or newer, and PostgreSQL.

1. `npm install`
2. Copy `.env.example` to `.env` and fill in the database, JWT and email values.
3. Create the database tables. The schema isn't in this repository yet, so it has to be created by hand for now.
4. `npm run dev`, then open `http://localhost:3000/api-docs`.

## Scripts

- `npm run dev`: run with `tsx` in watch mode
- `npm run typecheck`: TypeScript check only
- `npm run build`: compile to `dist/`
- `npm start`: run the compiled app
