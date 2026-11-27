# PrintForge

PrintForge is a Next.js site for browsing 3D-printable models by category, searching the catalog, and sorting results.

## Tech stack

- Next.js 15 with the App Router
- React 19 and TypeScript
- SQLite for the model and category catalog

## Run locally

You’ll need Node.js and npm installed.

```bash
git clone <your-github-repository-url>
cd <repository-directory>
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The development command seeds the SQLite database from `lib/data/models.json` and `lib/data/categories.json` before starting Next.js.

## Build and run for production

Seed the database before building:

```bash
npx tsx lib/seeds/seed_categories.ts
npx tsx lib/seeds/seed_models.ts
npm run build
npm run start
```

The app reads `printforge.db` from the process working directory. The JSON files in `lib/data/` are the source data used by the seed scripts.

## Deploy from GitHub

GitHub stores the source code; it does not run this Next.js server. Push the repository to GitHub, then connect it to a hosting provider that supports Node.js and Next.js.

GitHub Pages is not suitable for this app: it only serves static files, while PrintForge uses server-rendered routes and SQLite.

### Important: SQLite storage

The current database is a local SQLite file at `printforge.db`. A production host must make that file available during the build and at runtime. It must also provide persistent storage if database changes need to survive restarts or new deployments.

Use a Node.js host with persistent storage configured for the database, or migrate the app to a managed database before deploying to a serverless host. Platforms with ephemeral or read-only filesystems (including a default serverless deployment) should not be assumed to preserve this SQLite database.

For a compatible host, use:

- **Install command:** `npm ci`
- **Build command:** `npx tsx lib/seeds/seed_categories.ts && npx tsx lib/seeds/seed_models.ts && npm run build`
- **Start command:** `npm run start`

Confirm your host’s build and runtime storage share the required database file; otherwise the build may succeed while the deployed app fails to read its data.
