# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS v4 + Wouter routing

## Artifacts

### `artifacts/social-growth-agency` (GrowthLab)

Full-stack web app for a social media growth agency. Purple/violet color palette.

Pages:
- `/` — Landing page with hero, stats, services, process, testimonials, blog preview, CTA
- `/servicios` — Services page (Estrategia, Web, Redes, Contenido)
- `/blog` — Blog listing with category filter and pagination
- `/blog/:slug` — Individual blog post page
- `/contacto` — Contact form (submits to DB)
- `/admin` — Blog admin panel (create, edit, delete posts)

### `artifacts/api-server` (API Server)

Express 5 API server with routes for blog posts and contacts.

Routes:
- `GET /api/posts` — list posts (with page, limit, category query params)
- `POST /api/posts` — create post
- `GET /api/posts/stats` — blog statistics
- `GET /api/posts/slug/:slug` — get post by slug
- `GET /api/posts/:id` — get post by ID
- `PUT /api/posts/:id` — update post
- `DELETE /api/posts/:id` — delete post
- `POST /api/contacts` — submit contact form

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── social-growth-agency/ # GrowthLab frontend (React+Vite)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
│       └── src/schema/
│           ├── posts.ts    # Posts table
│           └── contacts.ts # Contacts table
├── scripts/                # Utility scripts
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

- **Always typecheck from the root** — run `pnpm run typecheck`
- **`emitDeclarationOnly`** — we only emit `.d.ts` files during typecheck
- **Project references** — when package A depends on package B, A's `tsconfig.json` must list B in its `references` array

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Key Commands

- `pnpm --filter @workspace/api-server run dev` — run API dev server
- `pnpm --filter @workspace/social-growth-agency run dev` — run frontend dev server
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks/schemas
- `pnpm --filter @workspace/db run push` — push DB schema changes
