# Task 2: Configure Database and ORM

## Background

Task 2 establishes the persistence foundation for the travel website described in `docs/requirements.md` and `docs/design.md`. The repository-level design specifies **SQLite** as the database engine and **Drizzle ORM** as the type-safe access layer for the full-stack Next.js application under `travel-website/`.

Later tasks depend on this layer in different ways:

1. Task 3 defines the `users`, `destinations`, `trips`, and `trip_stops` tables.
2. Tasks 4, 7, and 9 require reliable read/write access from API routes and authentication logic.
3. Task 6 needs a stable database target for seed data and local image filename storage.

Because the application is being developed inside a Next.js 15 project rather than as a separate backend service, this task must define a database setup that is simple for local development, deterministic in CI, and safe for reuse across all server-side modules.

## Goal

Set up a stable database and ORM foundation inside `travel-website/` so future tasks can define schema, run migrations, seed data, and access persisted records through a single shared server-side database module.

This task should:

1. Add the SQLite + Drizzle dependency set required by the repository-wide design.
2. Define the database file location and connection strategy for local development and automated execution.
3. Establish a migration workflow that fits Drizzle's schema-first model and can be used consistently by later tasks.
4. Provide a clear file/module structure for database access under `travel-website/`.

## Non-Goals

- Defining the actual application tables or relationships; that belongs to Task 3.
- Implementing authentication, API endpoints, or seed data workflows.
- Introducing a remote database service, connection pooling layer, or production-specific deployment architecture beyond the local SQLite design already chosen in `docs/design.md`.
- Building admin tooling or a custom migration runner UI.
- Replacing SQLite with Postgres, Turso, Prisma, or any alternative persistence stack.

## Current State

The `travel-website/` app scaffold already exists from Task 1 and includes the expected Next.js, TypeScript, Tailwind CSS, and Vitest setup. However, the application currently has **no persistence layer**:

- `travel-website/package.json` does not include `better-sqlite3`, `drizzle-orm`, or `drizzle-kit`.
- `travel-website/src/` currently contains `app/`, `components/`, and `lib/`, but no `db/` directory.
- There is no `drizzle.config.ts`, no migrations output directory, and no database file location convention yet.

As a result, future backend tasks cannot yet store users, destinations, trips, or trip stops, and there is no agreed workflow for generating or applying schema changes.

## Proposed Design

### 1. Database Technology and Scope

Use the stack already mandated by `docs/design.md`:

- **Database engine:** SQLite
- **Driver:** `better-sqlite3`
- **ORM:** `drizzle-orm`
- **Migration/tooling CLI:** `drizzle-kit`

This choice keeps the persistence layer local, lightweight, and file-based, which matches the project's small-to-medium application scope and supports easy setup in development and CI without external infrastructure.

### 2. Persistence Layout

The application should store its local SQLite database file inside the app workspace rather than under `src/`.

Recommended layout:

- Database file: `travel-website/data/travel.db`
- Generated migrations: `travel-website/drizzle/`
- Database access modules: `travel-website/src/db/`

Rationale:

- `data/` keeps mutable runtime data separate from source code.
- `drizzle/` follows common Drizzle conventions for generated SQL and metadata that should be committed.
- `src/db/` provides a clear home for the shared connection module, schema definitions, and future seed helpers.

The database file itself should be treated as a local runtime artifact, while migration files should be treated as source-controlled artifacts.

### 3. Connection Configuration

The database connection should be configured through a single server-only module at:

- `travel-website/src/db/index.ts`

That module should:

1. Read the SQLite path from `process.env.DATABASE_URL`.
2. Fall back to `./data/travel.db` when the environment variable is not explicitly provided.
3. Create a single shared `better-sqlite3` connection and wrap it with Drizzle.
4. Export the Drizzle database instance for reuse by API routes, auth modules, and future server-side utilities.

This keeps database access centralized and prevents each feature module from creating its own connection configuration.

#### 3.1 Environment Variable Contract

Use the following environment variable contract:

- `DATABASE_URL=./data/travel.db`

For this SQLite-based project, `DATABASE_URL` should be interpreted as a filesystem path, not a network DSN. Using the familiar `DATABASE_URL` name keeps the configuration conventional while remaining compatible with Drizzle tooling.

#### 3.2 Runtime Constraints

Because `better-sqlite3` is a Node.js native dependency, all code that imports the database module must run in the **Node runtime**, not the Edge runtime. Future API routes and server-side helpers that use the database should therefore remain compatible with the standard Node execution model.

### 4. Drizzle Configuration

Add a dedicated Drizzle configuration file at:

- `travel-website/drizzle.config.ts`

The configuration should:

1. Target SQLite.
2. Reference the schema definition file under `src/db/schema.ts`.
3. Emit migration files to `./drizzle`.
4. Resolve the database path from `DATABASE_URL`, defaulting to `./data/travel.db`.

Although Task 3 is responsible for defining the first real schema, Task 2 should establish the configuration contract now so the migration workflow is ready before table work begins.

### 5. Schema Module Boundary

Reserve the schema definition boundary at:

- `travel-website/src/db/schema.ts`

Task 2 should not define the core tables yet, but the design should assume that Task 3 will place all table declarations, relations, and exported schema members in this module so both the app runtime and Drizzle CLI share the same source of truth.

This boundary is important because:

- Drizzle migrations are generated from TypeScript schema definitions.
- API handlers and business logic will import types and table objects from the same location.
- Seed scripts and tests will need stable schema imports once Task 3 is complete.

### 6. Migration Workflow

Use a **generate-and-apply** workflow rather than `drizzle-kit push`.

Recommended npm scripts:

- `db:generate` — generate SQL migrations from `src/db/schema.ts`
- `db:migrate` — apply pending migrations to the SQLite database
- `db:studio` — optional local inspection tool for developers

The intended lifecycle is:

1. Update `src/db/schema.ts`.
2. Run `npm run db:generate` to create a migration in `travel-website/drizzle/`.
3. Run `npm run db:migrate` to apply it to `data/travel.db`.

This approach is preferable for the project because it creates an explicit, reviewable migration history instead of mutating the local database directly from schema diffs with no committed migration artifacts.

### 7. Git and Local Artifact Handling

The implementation should distinguish between source-controlled and local-only database artifacts:

| Artifact | Location | Source control |
|---|---|---|
| Drizzle config | `travel-website/drizzle.config.ts` | Commit |
| Migration SQL and metadata | `travel-website/drizzle/` | Commit |
| Database module(s) | `travel-website/src/db/` | Commit |
| Local SQLite database file | `travel-website/data/travel.db` | Ignore |
| SQLite journal/WAL files | `travel-website/data/` | Ignore |

This split ensures the project can reproduce schema history from source control while keeping machine-specific database state out of the repository.

### 8. Dependency Set

The implementation should add the following package categories inside `travel-website/package.json`:

| Package | Role |
|---|---|
| `better-sqlite3` | SQLite driver used at runtime |
| `drizzle-orm` | Type-safe ORM used by app code |
| `drizzle-kit` | CLI for migration generation and database tooling |
| `@types/better-sqlite3` | Type support if required by the installed driver/toolchain combination |

No alternative ORM or database abstraction should be introduced. The goal is to keep the persistence layer aligned with the repository-level technical design and minimize future migration cost.

### 9. Integration With Future Tasks

This task should leave the following clean extension points for later issues:

- **Task 3** will add the actual table definitions in `src/db/schema.ts` and generate the first migration.
- **Task 4** will reuse the shared database module for user lookup and registration persistence.
- **Task 6** will use the same database configuration for destination seeding and image filename storage.
- **Tasks 7 and 9** will query and mutate data through Drizzle using the same database instance.

By separating connection setup from table definition, this task keeps the persistence platform stable while allowing schema work to evolve independently in the next issue.

### 10. Verification Expectations

Once implemented, the database foundation should be considered ready when:

1. Dependency installation succeeds under npm.
2. The Drizzle config resolves correctly against the intended schema path and SQLite file path.
3. The database module can be imported by server-side code without duplicate configuration logic.
4. The migration commands are available via npm scripts, even if the first non-empty migration is generated in Task 3.

## Implementation Plan

1. **Add persistence dependencies** in `travel-website/package.json`, using `better-sqlite3`, `drizzle-orm`, and `drizzle-kit` as the canonical SQLite + Drizzle stack.
2. **Create the database module structure** under `travel-website/src/db/`, centered on `src/db/index.ts` as the shared server-only database entry point.
3. **Define the database path contract** around `DATABASE_URL`, defaulting to `./data/travel.db`, and ensure the implementation treats it as a local SQLite file path.
4. **Add `travel-website/drizzle.config.ts`** pointing at `src/db/schema.ts`, the SQLite dialect, and the `./drizzle` migrations output directory.
5. **Add npm migration scripts** for generation and application of migrations, preferring explicit migration files over schema push workflows.
6. **Reserve `src/db/schema.ts` for Task 3** so the first real migration can be generated from the core table definitions without restructuring the database setup.
7. **Update ignore rules for local database artifacts** so the SQLite file and journal files remain local while migrations stay committed.
8. **Confirm the setup contract** by ensuring the project can resolve the DB config and expose the migration workflow cleanly for the next task.
