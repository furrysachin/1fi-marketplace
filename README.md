# 1Fi Marketplace

A self-contained marketplace experience for browsing smartphones, selecting product variants, comparing mutual-fund-backed EMI plans, and placing an order. This repository recreates the Marketplace section of a Shop experience; it is not the production 1Fi application.

## Features

- Smartphone product catalogue served through backend APIs.
- Product detail pages with unique product slugs.
- Variant selection for attributes such as colour, storage, and finish.
- EMI plan selection with tenure, interest rate, monthly payment, total amount, cashback information, and associated fund name.
- Checkout summary and order placement through the backend.
- Client-side loading, error, and not-found states.

The SQLite schema defines products, variants, EMI plans, and related order data. Product and plan data are served by the API rather than being embedded as static UI data.

## Architecture

```text
React + Vite client
       |
       | HTTP requests
       v
Express API
       |
       v
SQLite database (Node.js built-in node:sqlite)
       |
       +--> Products
       +--> Variants
       +--> EMI plans
       +--> Orders
```

## Tech stack

- **Frontend:** React 18, Vite, React Router, Tailwind CSS, Lucide React
- **Backend:** Node.js, Express
- **Database:** SQLite using Node's built-in `node:sqlite` module
- **Development:** concurrently, npm scripts

Node.js **22.11.0** is specified in the root package manifest.

## Project structure

```text
.
├── client/                 # React storefront
├── server/
│   └── src/
│       ├── schema.sql      # SQLite schema
│       ├── seed/           # Seed data
│       └── ...             # API, database and order logic
├── package.json            # Root scripts
└── README.md
```

## Setup and run

Install the root and workspace dependencies:

```bash
npm run setup
```

Seed the local database:

```bash
npm run seed
```

Run the client and server together:

```bash
npm run dev
```

Build the client:

```bash
npm run build
```

Start the backend:

```bash
npm start
```

The root scripts delegate installation, development, build, and start commands to the `server` and `client` directories.

## Data model

The SQL schema includes:

- `products`: catalogue identity, slug, descriptive content, and featured image.
- `variants`: product-specific colour/storage/finish and pricing.
- `emi_plans`: tenure, interest rate, monthly and total amount, cashback, and fund association.

Refer to `server/src/schema.sql` for the complete schema and constraints.

## Scope note

The application is an implementation of a marketplace assignment using sample product and EMI data. It should not be interpreted as a live financial product or an actual credit/loan offer.

## Author

**Sachin Kumar** · [GitHub](https://github.com/furrysachin) · [LinkedIn](https://www.linkedin.com/in/sachin-kumar-3476aa24a/)
