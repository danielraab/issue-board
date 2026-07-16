# AGENTS.md — Frontend

Guidance for AI agents and contributors working in `frontend/`. Keep this file current when conventions change.

## Stack

- **React 19** + **TypeScript 5** in `strict` mode
- **Vite** — bundler and dev server (`vite.config.ts`)
- **TanStack Router** — type-safe, file-based routing (`src/routes/`)
- **TanStack Query** — server state, data fetching, and cache management
- **graphql-request** — lightweight GraphQL client (used with TanStack Query)
- **Tailwind CSS v4** via `@tailwindcss/vite` (config-less; styles live in `src/index.css`)
- **Biome** — linting + formatting (not ESLint/Prettier)
- **pnpm** — package manager (`pnpm-lock.yaml` is the source of truth — never commit an `npm`/`yarn` lockfile)

## Commands

Run from `frontend/`:

- `pnpm dev` — start the dev server at http://localhost:3000
- `pnpm build` — production build; run this before assuming a change is release-ready
- `pnpm preview` — serve the production build locally
- `pnpm lint` — `biome check` (lint + import organization). Run before finishing a change.
- `pnpm format` — `biome format --write`

## Architecture conventions

- **Client-side SPA.** There is no server-side rendering. All data fetching happens in the browser via TanStack Query. The backend handles all data and auth.
- **Routing** via TanStack Router. Define routes as files under `src/routes/` following the file-based convention. Routes are typed end-to-end; use route loaders (`loader`) for data that must be present before the route renders.
- **Data fetching** via TanStack Query + graphql-request. Colocate query keys and fetch functions with the components that use them, or group them in `src/api/`. Do not use bare `fetch`/`useEffect` for server data — use `useQuery` / `useMutation`.
- **Auth** is cookie-based: the backend sets an `httpOnly; Secure` cookie on login. The frontend checks auth status by calling `GET /api/me` on app load (via a query at the root route). Auth state flows from that query; there is no local token storage.
- **Component structure**: colocate route-specific components under `src/routes/`. Promote shared UI to `src/components/` only once genuinely reused. Keep page components thin — extract logic into hooks.
- **Imports** use the `@/*` alias (maps to `src/`) — prefer it over long relative paths.
- **No `useEffect` for data fetching** — use TanStack Query or route loaders. `useEffect` is for side effects (subscriptions, DOM manipulation), not server data.

## Styling

- Tailwind utility classes are the default. Support light/dark via the `dark:` variant.
- Avoid inline styles except for truly dynamic values (e.g. computed widths).
- Use standard HTML/Tailwind for layout — no CSS-in-JS.

## Backend integration

- The backend is a Go/Gin service (see `../backend/AGENTS.md`). The API is **hybrid GraphQL + REST**.
- **GraphQL** (`POST /graphql`) for all structured domain queries and mutations.
- **REST** for file uploads and auth flows (`/auth/*`).
- Keep the backend base URL in `VITE_API_URL` (set in `.env.local`). Never hardcode the URL.
- Generate/track GraphQL types from the schema rather than hand-duplicating them — keep shared shapes in one place (e.g. `src/gql/`).

## Conventions & gotchas

- TypeScript is strict — no implicit `any`, handle `null`/`undefined` explicitly.
- Let Biome own formatting; don't hand-format or fight it. `organizeImports` is on.
- Don't commit `dist/`, `node_modules/`, or `*.tsbuildinfo`.
- TanStack Router generates a `routeTree.gen.ts` file — do not edit it by hand; it is regenerated on `pnpm dev` / `pnpm build`.
- This project is **spec-driven** via OpenSpec (see root `AGENTS.md`). Check the relevant change under `openspec/changes/` before building a feature.
