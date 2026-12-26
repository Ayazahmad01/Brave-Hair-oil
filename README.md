<div align="center">
  <img src="docs/project-cover.svg" alt="Brave Hair Oil project cover" width="100%">
</div>

# Brave Hair Oil | MERN Commerce Prototype

A full-stack e-commerce prototype for an oil and shampoo product catalog, with authenticated ordering, a cash-on-delivery checkout flow, order history and downloadable PDF invoices. Intended for local development and demonstration, not production use.

## Architecture

```mermaid
flowchart LR
  UI[React and Vite storefront] --> API[Express REST API]
  API --> DB[(MongoDB via Mongoose)]
  API --> PDF[PDFKit invoices]
  API -. optional order alerts .-> WA[WhatsApp Cloud API]
```

| Component | Implementation |
|---|---|
| Storefront | React, Vite, React Router, cart context |
| API | Node.js, Express, JWT authentication, bcrypt password hashing |
| Persistence | MongoDB, Mongoose user/product/order models |
| Invoices | PDFKit; invoice ownership checked by the API |
| Notifications | Optional WhatsApp order alerts; skipped if unconfigured |

## Project structure

- `frontend/src/pages/`: catalog, authentication, cart, checkout, order history and UI prototypes for administration and tracking.
- `backend/routes/`: authentication, product catalog and order endpoints.
- `backend/models/`: MongoDB schemas.
- `backend/utils/`: invoice and token generation, optional notification integration.
- `backend/seed/`: sample product catalog seeder.

## Local development

Use a supported Node.js LTS release, npm and an isolated local/development MongoDB database. **Complete a credential and repository hygiene review before using or publishing a checkout.** Use a clean checkout without committed credentials or bundled dependencies; never reuse or commit real tokens, database connection strings or signing secrets. Restrict database access to the required IP/network instead of allowing all addresses.

In the backend directory, create a fresh local `.env` from the example on a sanitized checkout. Set your own development `MONGO_URI` and random `JWT_SECRET`; optionally set `PORT` (default 5000) and `CLIENT_URL` (default `http://localhost:5173`). Keep WhatsApp credentials unset for local tests to prevent external messages.

```sh
cd backend
npm ci
npm run dev
```

**Optional sample catalog:** `npm run seed` deletes all existing product records before inserting the demo catalog. Run it only against an empty or disposable development database, never a shared or live database.

In a separate terminal:

```sh
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. The frontend defaults to `http://localhost:5000/api`; set a local `VITE_API_URL` only if the development API uses a different address. Production-style frontend build: `npm run build`.

## Verification checklist

Use fictional test data in an isolated database: open the catalog, register and sign in, add an item, submit a test COD order, check the order history and download the invoice for that account. The backend exposes a root health response. These checks and the frontend build are documented from the code, not presented as executed or passing automated tests; no test script exists in the current package manifests.

## Known limitations

- Administration and delivery-tracking screens are prototypes; the backend does not provide complete administrative order/status management.
- Online payment integration is not implemented. The promotional spin-wheel is an experimental front-end interaction, not a verified prize or redemption system.
- Before production, review server-side order validation, authorization, secret handling, data minimization, rate limiting and deployment configuration. Do not use real customer information in demo testing.
