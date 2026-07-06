# AGENTS.md — Frontend (Next.js)

Guidance for AI agents and contributors working in `frontend/`. Keep this file current when conventions change.

## Stack

- **Next.js 16** with the **App Router** (`app/` directory) — React Server Components by default.
- **React 19** + **TypeScript 5** in `strict` mode (`noEmit`; type-checking only, Next handles the build).
- **Tailwind CSS v4** via `@tailwindcss/postcss` (config-less; styles live in `app/globals.css`).
- **Biome** for linting + formatting (not ESLint/Prettier).
- **pnpm** as the package manager (`pnpm-lock.yaml` is the source of truth — never commit an `npm`/`yarn` lockfile).

## Commands

Run from `frontend/`:

- `pnpm dev` — start the dev server (Turbopack) at http://localhost:3000.
- `pnpm build` — production build; run this before assuming a change is release-ready.
- `pnpm start` — serve the production build.
- `pnpm lint` — `biome check` (lint + import organization). Run before finishing a change.
- `pnpm format` — `biome format --write`.

## Architecture conventions

- **Server-first.** Components are Server Components unless they need interactivity. Add `"use client"` only when a component uses hooks, state, effects, or browser APIs. Push client boundaries as far down the tree as possible — keep pages/layouts server-rendered and isolate interactivity into small leaf client components.
- **Data fetching** belongs on the server (async Server Components, Route Handlers, or Server Actions). Do not fetch from the backend in client components with bare `fetch`/`useEffect` when a server path exists. Talk to the Quarkus backend from the server layer; expose only what the client needs.
- **Route Handlers** (`app/**/route.ts`) are for BFF-style endpoints/proxying to the backend, not business logic — business logic lives in the Quarkus backend.
- **Colocation.** Keep route-specific components, `loading.tsx`, `error.tsx`, and `not-found.tsx` next to their route segment. Promote shared UI to a top-level `components/` (or `app/_components/`) folder only once it's reused.
- **Imports** use the `@/*` alias (maps to the frontend root) — prefer it over long relative paths.
- **Metadata** via the `export const metadata` / `generateMetadata` API in layouts and pages — not manual `<head>` tags.

## Styling

- Tailwind utility classes are the default. Support light/dark via the `dark:` variant (already wired in `layout.tsx`).
- Fonts are loaded with `next/font` (Geist / Geist Mono, exposed as CSS variables). Reuse those variables rather than importing fonts elsewhere.
- Use `next/image` for images and `next/link` for internal navigation.

## Backend integration

- The backend is a **Quarkus** service (see `../backend/AGENTS.md`). The API is **hybrid GraphQL + REST**.
- Keep the backend base URL in an environment variable (`NEXT_PUBLIC_*` only for values that are genuinely safe in the browser; keep secrets server-side).
- Generate/track types from the backend contract rather than hand-duplicating DTOs where practical; keep shared shapes in one place.

## Conventions & gotchas

- TypeScript is strict — no implicit `any`, handle `null`/`undefined` explicitly.
- Let Biome own formatting; don't hand-format or fight it. `organizeImports` is on.
- Don't commit `.next/`, `node_modules/`, or `*.tsbuildinfo`.
- This project is **spec-driven** via OpenSpec (see root `AGENTS.md`). Check the relevant change under `openspec/changes/` before building a feature.
