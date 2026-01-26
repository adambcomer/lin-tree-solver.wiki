# Development Guide

## Prerequisites

- Node.js 24 or higher
- pnpm 9.3.0 or higher (managed via corepack)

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
The SQLite database will be created automatically when you first run the application. The schema is defined in `schema.sql`.

## Available Scripts

- `pnpm dev` - Start the development server with hot module replacement
- `pnpm build` - Build the application for production
- `pnpm preview` - Build and run the production server locally
- `pnpm lint:check` - Check code style with ESLint
- `pnpm lint` - Fix code style issues automatically
- `pnpm format:check` - Check code formatting with Prettier
- `pnpm format` - Format code automatically
- `pnpm proto` - Regenerate Protocol Buffer definitions
- `pnpm analyze` - Analyze bundle size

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

## Technology Stack

- **Frontend**: React 19 + Vite 7 + TailwindCSS 4
- **Backend**: Express 5 + Node.js 24
- **Database**: SQLite (better-sqlite3)
- **UI Components**: HeroUI
- **Parser**: Nearley
- **Package Manager**: pnpm

## Project Structure

- `pages/` - React pages and components (Vike framework)
- `server/` - Express server implementation
- `repo/` - Core parsing logic and syntax rules
- `public/` - Static assets
- `dist/` - Build output directory

## Database Schema

The application uses SQLite with the following schema:

```sql
CREATE TABLE workspaces (
  id TEXT PRIMARY KEY,
  sentence TEXT NOT NULL,
  ruleset TEXT NOT NULL,
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL
);
```

## Protocol Buffers

The project uses Protocol Buffers for serializing syntax rules and sentences. To regenerate the Protocol Buffer definitions after modifying `.proto` files:

```bash
pnpm proto
```

This generates `repo/proto/bundle.js` and `repo/proto/bundle.d.ts`.

## Code Quality

The project uses ESLint and Prettier for code quality:

- ESLint configuration: `eslint.config.mjs`
- Prettier configuration: `.prettierrc.json`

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
