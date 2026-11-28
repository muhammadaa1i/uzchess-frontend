# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Commands

- `npm run dev` / `npm run build` / `npm run start` — Next.js 16, App Router
- `npm run lint` — ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)
- `npx tsc --noEmit` — typecheck (no npm script; the `builder`/`tester` agents run it on top of the git hook)

No test runner is configured yet — don't assume Jest/Vitest exist until they're in `package.json`.

Husky `pre-commit` runs `npx lint-staged` = `eslint --fix` on staged `*.{js,jsx,ts,tsx,mjs}` (see `lint-staged` in `package.json`). It does not run `tsc`, so a commit can pass with type errors. `--fix` can modify staged files in place; re-check `git status`/`git diff` after a commit if that matters.

## Current state

App Router, TypeScript, Tailwind CSS v4 (`@tailwindcss/postcss`), alias `@/*` → `./src/*`. Everything under `src/app/` lives in the `[locale]` segment (no un-prefixed `page.tsx`; routes are always locale-prefixed). shadcn/ui is initialized (`components.json`, style `base-nova`, on `@base-ui/react`); the Figma palette is wired into shadcn's CSS variables in `src/app/globals.css` (dark theme only); Poppins via `next/font` in `src/app/[locale]/layout.tsx`; primitives in `src/components/ui/`; cross-feature wrappers (`TextField`, `CountrySelect`, chess components) in `src/components/shared/`.

Feature slices exist end-to-end under `src/features/` (each with model/viewmodel/view). Flat single-slice domains: `auth`, `contact`, `live`, `news`, `static-page`. Nested domains: `home` (home, game-of-day, promo-banners, top-books, top-courses, top-ranking, latest-news), `ranking` (ranking, completed-games), `courses` (course-catalog, course-detail, course-reviews, lessons, certificates, purchased-courses), `library` (book-catalog, book-detail, book-rating), `profile` (profile, profile-orders, saved-items), `commerce` (cart, checkout), `admin` (admin-shell, role-management, news-management, banner-management, book-list/-editor/-reference-data, course-list/-editor/-reference-data). Per-screen status, verification notes and backend gaps: [docs/figma-todo.md](docs/figma-todo.md). Treat this file's architecture as the standard for every new feature.

## Cross-cutting infrastructure (read before touching routing, auth, or data fetching)

- **i18n** — `next-intl`, `src/lib/i18n/routing.ts`: locales `uz`/`ru`/`en`, default `uz`, `localePrefix: "always"` (`/uz/...`, never a bare `/`). `src/proxy.ts` runs the middleware — **in this Next.js version the file is `proxy.ts`, not `middleware.ts`**. Messages: `src/lib/i18n/messages/{uz,ru,en}.json`. Use the locale-aware `Link`/`redirect` from `src/lib/i18n/navigation.ts`, not `next/navigation`'s, wherever a link must keep the locale.
- **Redux store** — `src/lib/store/store.ts` combines `baseApi.reducer` with a `redux-persist`-wrapped `auth` slice. Only `accessToken`/`refreshToken`/`user` are whitelisted; transient UI state (e.g. the auth modal view) stays out so a reload never reopens a stale modal. Import typed hooks from `src/lib/store/hooks.ts` (`useAppDispatch`/`useAppSelector`/`useAppStore`), never raw `react-redux` hooks (lint-enforced).
- **RTK Query base + refresh** — `src/lib/api/base-api.ts` exports the single `baseApi` (`endpoints: () => ({})`; features add endpoints via `.injectEndpoints()`). `baseQueryWithReauth` wraps `fetchBaseQuery`: on 401 it calls `POST /auth/refresh` once (de-duped via a shared `refreshPromise`), retries on success, dispatches `loggedOut()` on failure. Endpoint files never reimplement auth/refresh.
- **Env** — `NEXT_PUBLIC_API_BASE_URL` (backend base URL) must be set in `.env`/`.env.local`.
- **Agents** — `.claude/agents/builder.md` and `tester.md` build and verify feature screens against these conventions; foundational/cross-cutting work is done directly.
- **Admin gating** — role is not on any REST response, only in the JWT `roles` claim, so `/admin` decodes the JWT client-side for UI only (`auth/model/role.ts`, `jwt.ts`, `auth-selectors.ts`, `use-admin-access.ts`); the backend `@Roles()` guard is the real boundary. The `/admin` layout guard must wait for `selectAuthRehydrated` (PersistGate `loading={null}` leaves `accessToken` null for one tick) or it bounces real admins on refresh.

## Mandated architecture

Strict MVVM, as rigorous as a NestJS module/service/controller split:

- **Model** — types/zod schemas (validation + model layer) plus the API/data-access layer.
- **ViewModel** — hooks/services owning state, business logic, orchestration: Redux Toolkit slices, RTK Query endpoints, custom hooks. No JSX.
- **View** — "dumb" shadcn/ui components that only render, receiving data/handlers via props or hooks.

Apply SOLID per component/hook/service. A new feature gets separate model / viewmodel / view pieces; never mix data-fetching or business logic into JSX.

**Feature slice grouping** — nest slices under a domain folder (`src/features/courses/course-detail/`) once a domain has more than one slice; a one-slice domain stays flat (`src/features/<slice>/`). Purely a directory convention, **not** a DI/module boundary: never add a barrel `index.ts` at the domain level (it breaks code splitting by pulling siblings into one bundle). A slice named like its domain still nests (`src/features/ranking/ranking/`). For a new slice: nest it if it belongs to an existing domain; for a new domain, decide at scaffold time whether siblings are likely. Split large slices and self-contained data-fetching widgets into sibling slices (e.g. admin `book-list`/`book-editor`/`book-reference-data`); sibling slices may reuse each other's Views, but each slice's model layer stays self-contained.

Enforced by custom rules in `eslint.config.mjs` (a violation fails `npm run lint` and the pre-commit hook):
- No JSX inside `**/model/**`, `**/viewmodel/**`, `*.slice.ts`, `*-api.ts`.
- No `useDispatch`/`useSelector`/`useStore` from `react-redux` — go through `src/lib/store/hooks.ts`.
- No default exports except Next.js special files (`page`/`layout`/`route`/etc.) and a short allow-list of framework config files.
- `next/router` is banned; use `next/navigation`.
- kebab-case filenames; `import/order` external → internal `@/*` → relative, alphabetized.

## Mandated tech stack

- **State**: Redux Toolkit only; `useState`/context only for ephemeral, view-local UI (a dropdown's open state). `redux-persist` for persisted client state (auth tokens).
- **Data fetching**: RTK Query, code-split per feature — one endpoint-less base slice, each feature injects its own endpoints with `.injectEndpoints()` in its own model-layer file (e.g. `src/features/auth/model/auth-api.ts`). Never add endpoints to the base slice, never define feature A's endpoints in feature B's file.
- **Code splitting (project-wide)**: App Router splits per `page.tsx` for free — don't undo it with cross-feature imports or barrel re-exports; a feature's model/viewmodel/view are reachable only through its own routes. Use `next/dynamic` (`ssr: false` for browser-only) for heavy or conditionally/below-the-fold pieces (certificate/print view, video player, modals/dialogs not visible on first render), not for small always-visible UI.
- **Forms**: `react-hook-form` + `zod` via `@hookform/resolvers` for every form; no manual form state, no other validation library.
- **UI**: shadcn/ui for every element (prefer its typography primitives over bare `<p>`/`<span>`); check for an existing shadcn component (install via the CLI) before hand-rolling HTML/CSS.
- **Loading**: shadcn `Skeleton` matching the eventual layout for every async view — never a bare spinner or blank flash.
- **Images**: `next/image` always, never `<img>`. Add `images.remotePatterns` in `next.config.ts` for the backend asset host only once a feature renders a backend-hosted image.

## Before building any feature: Figma and backend must agree

Before writing code, read the relevant Figma frames (layout/styling) AND the relevant live Swagger group (fields/flow/validation) and reconcile them. Figma governs visuals only; the backend governs what data exists, what's required, and what the flow does. If a frame implies a field, step, or endpoint the backend lacks, don't build it or invent a client-only workaround — flag it as a backend gap in [docs/figma-todo.md](docs/figma-todo.md) (the pattern used for phone auth, news comments, notifications, ranking game tabs). Applies to `builder`/`tester` agent work too.

- Figma: [UzChess](https://www.figma.com/design/rOvRUuLpYyFLJ1q8OUQIoO/UzChess?node-id=0-1) (single canvas "Main"; Uzbek, dark theme); re-fetch via the `figma` MCP — the to-do list is a snapshot.
- Backend: deployed `https://uzchess.onrender.com`; Swagger groups `home`, `account`, `books`, `courses` at `GET {base}/swagger/{group}-json` (re-fetch if a shape looks stale). Endpoint map per group + the books-vs-products terminology note: [docs/backend-api-reference.md](docs/backend-api-reference.md).

**Standing decisions** (details in docs/figma-todo.md):
- Auth and Profile follow the backend, not Figma's flow: no phone auth/phone field exists (email+password only; forgot-password is email+code). Auth is a modal flow (`authModalOpened`), not routes.
- The header has no search trigger (each News/Courses/Library page has its own debounced 700ms title-search box); notifications stay decorative (no endpoint).
- Ranking's "Tamomlangan/Barcha o'yinlar" tabs stay disabled (backend gap).
- Admin screens (no Figma): news, banners, books, courses CRUD plus role management; everything else in the admin backlog is deferred.
- Open product call: production country list for the Ranking filter (curated vs. full FIDE list).
- Unbuilt but buildable: profile-page "Chiqish" button with a log-out confirmation dialog (backend already supports it).
