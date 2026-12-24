# Cast – Task Manager for Social Media Managers

Full-stack task manager built with React, Vite, Tailwind/shadcn-ui, Express and PostgreSQL (Drizzle ORM). Users register, log in, create and import tasks, track stats by priority and category, and export tasks as PDF or DOCX.

## Run locally

Requires Node.js 20+ and PostgreSQL.

```bash
# 1. Start Postgres (skip if you already have one)
docker run -d --name cast-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=cast_db -p 127.0.0.1:5432:5432 postgres:16

# 2. Configure and install
cp .env.example .env        # edit DATABASE_URL if needed
npm ci

# 3. Create the tables and start the dev server
npm run db:push
npm run dev                 # http://localhost:5000
```

## Production

```bash
npm run build
npm start
```

Or run the app and database together with Docker Compose (reads `.env`). Inside Compose the database host is `db`, not `localhost`, so override `DATABASE_URL`:

```bash
DATABASE_URL=postgres://postgres:postgres@db:5432/cast_db docker compose up --build
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server with hot reload (API + client) |
| `npm run build` | Build client and server into `dist/` |
| `npm start` | Run the production build |
| `npm run check` | TypeScript type-check |
| `npm run db:push` | Create/update database tables |

## CI

`.github/workflows/ci.yml` runs on every push and pull request: type-check, build, create the schema in a Postgres service, then start the production server and smoke-test registration and the tasks API.
