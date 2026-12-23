# vendure-ecommerce

A full-stack e-commerce application built with [Vendure](https://www.vendure.io/) and [Next.js](https://nextjs.org/).

## Screenshots

### Storefront Home

![Storefront Home](docs/screenshots/home.png)

### Storefront Sign In

![Storefront Sign In](docs/screenshots/sign-in.png)

### Vendure Admin Dashboard

![Vendure Admin Dashboard](docs/screenshots/dashboard.png)

## Project Structure

This is a monorepo using npm workspaces:

```
vendure-ecommerce/
├── apps/
│   ├── server/       # Vendure backend (GraphQL API, Admin Dashboard)
│   └── storefront/   # Next.js frontend
└── package.json      # Root workspace configuration
```

## Getting Started

### Prerequisites & Environment

1. Install dependencies from the repository root:

```bash
npm install
```

2. Create `apps/server/.env` with your local server and database configuration (matching `apps/server/docker-compose.yml` defaults):

```env
APP_ENV=dev
PORT=3000
COOKIE_SECRET=change-me
SUPERADMIN_USERNAME=superadmin
SUPERADMIN_PASSWORD=superadmin
DB_HOST=localhost
DB_PORT=6543
DB_NAME=vendure
DB_USERNAME=vendure
DB_PASSWORD=q2MHZQIpi4O2bT3Rxi4ZNw
DB_SCHEMA=public
```

3. Create `apps/storefront/.env` from `apps/storefront/.env.example`:

```bash
cp apps/storefront/.env.example apps/storefront/.env
```

4. Start PostgreSQL (using Docker Compose or Kiri Compose):

```bash
docker compose -f apps/server/docker-compose.yml up -d postgres_db
# or with Kiri:
kiri compose -f apps/server/docker-compose.yml up -d postgres_db
```

### Development

Start both the server and storefront in development mode:

```bash
npm run dev
```

Or run them individually:

```bash
# Start only the server
npm run dev:server

# Start only the storefront
npm run dev:storefront
```

### Access Points

- **Vendure Dashboard**: http://localhost:3000/dashboard
- **Shop GraphQL API**: http://localhost:3000/shop-api
- **Admin GraphQL API**: http://localhost:3000/admin-api
- **Storefront**: http://localhost:3001

### Admin Credentials

Use these credentials to log in to the Vendure Dashboard:

- **Username**: superadmin
- **Password**: superadmin

## Production Build

> Make sure `apps/storefront/.env` is configured and the Vendure Shop API is reachable when building the storefront (Next.js prerenders pages against the Shop API).

Build all packages:

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

## Learn More

- [Vendure Documentation](https://docs.vendure.io)
- [Next.js Documentation](https://nextjs.org/docs)
- [Vendure Discord Community](https://vendure.io/community)
