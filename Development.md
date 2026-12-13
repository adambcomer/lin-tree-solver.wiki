# Development Guide

## Prerequisites

- Node.js 26
- pnpm 12 (pinned in `package.json` via `packageManager` and managed through corepack)

## Initial Setup

1. Clone the repository:
```bash
git clone https://github.com/adambcomer/lin-tree-solver.git
cd lin-tree-solver
```

2. Enable corepack (if not already enabled):
```bash
corepack enable
```

3. Install dependencies:
```bash
pnpm install
```

4. Initialize the database:
The SQLite database is created automatically at `./database.sqlite` when you first run `pnpm dev` or `pnpm preview`. The schema is defined in `repo/db.sql`.

## Available Scripts

- `pnpm dev` - Start the development server on port 3000 with hot module replacement
- `pnpm build` - Generate route types, typecheck and build the application for production
- `pnpm preview` - Build and run the production server locally
- `pnpm lint:check` - Check code with oxlint
- `pnpm lint` - Fix lint issues automatically
- `pnpm format:check` - Check code formatting with oxfmt
- `pnpm format` - Format code automatically
- `pnpm proto` - Regenerate Protocol Buffer definitions

## Development Workflow

1. Start the development server:
```bash
pnpm dev
```

2. Make your changes and test locally

3. Before committing, run linting and formatting:
```bash
pnpm lint
pnpm format
```

4. Build to verify production compatibility:
```bash
pnpm build
```

There is no test suite. CI runs `pnpm lint:check`, `pnpm format:check` and `pnpm build` on every push, and `pnpm build` typechecks the project.

## Technology Stack

- **Frontend**: React 19 + React Router 8 (framework mode, server-side rendering) + Vite 8 + Tailwind CSS 4
- **Backend**: Express 5 + Node.js 26
- **Database**: SQLite (better-sqlite3)
- **UI Components**: HeroUI
- **Parser**: Nearley
- **Package Manager**: pnpm

## Project Structure

- `pages/` - React Router routes and components (`pages/routes.ts` defines the routes)
- `pages/builder/` - Tree builder, including the grammar builder and the Nearley parser Web Worker
- `server/` - Express app and the `/api` handlers
- `repo/` - SQLite database access, Protocol Buffer definitions and the preset rule sets
- `public/` - Static assets
- `dist/` - Build output directory

## Database Schema

The application uses SQLite with the following schema (`repo/db.sql`):

```sql
CREATE TABLE IF NOT EXISTS workspaces (
  id TEXT PRIMARY KEY,
  sentence BLOB NOT NULL,
  ruleset BLOB NOT NULL,
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL
);
```

`sentence` and `ruleset` are stored as Protocol Buffer encoded blobs.

## Protocol Buffers

The project uses Protocol Buffers for serializing syntax rules and sentences. To regenerate the Protocol Buffer definitions after modifying `.proto` files:

```bash
pnpm proto
```

This generates `repo/proto/bundle.js` and `repo/proto/bundle.d.ts`.

## Code Quality

The project uses oxlint and oxfmt for code quality:

- oxlint configuration: `.oxlintrc.json`
- oxfmt configuration: `.oxfmtrc.json`

Run checks before committing:
```bash
pnpm lint:check
pnpm format:check
```

Auto-fix issues:
```bash
pnpm lint
pnpm format
```
