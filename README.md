## Jammming — Spotify Playlist Manager

A minimal, modern web app to manage Spotify playlists: authenticate via Spotify, list/create/edit playlists, and search/add tracks.

### Overview
Below is a concise, end‑to‑end implementation plan using Next.js (App Router) + Tailwind + Postgres (Prisma) with Spotify OAuth (Authorization Code with PKCE). If you prefer React + Express instead, say so and I’ll adapt the plan.

### Phase 0 — Prerequisites
1) Accounts and apps
- Create Spotify Developer app; set redirect URIs.
- Provision Postgres (Neon/Supabase/Render).
- Create Vercel project (or preferred host).

2) Project scaffolding
- Next.js (App Router, TypeScript), Tailwind, ESLint/Prettier, React Query.
- Prisma + PostgreSQL driver.
- Env management: .env.local and Vercel project envs.

3) Design tokens
- Tailwind config: grayscale palette + 1 accent, radius, spacing.
- Global CSS baseline, dark theme, focus rings.

### Phase 1 — Database & Auth Foundations
4) Data model (Prisma)
- Tables: users, auth_tokens, sessions, playlist_cache, playlist_track_cache, audit_logs.
- Generate migrations; run on dev DB.

5) Security utilities
- Crypto helper for encrypting refresh tokens (AES-GCM).
- Session cookies: signed, HttpOnly, Secure, SameSite=Lax.

6) Spotify OAuth (server)
- Auth endpoints: login, callback, logout.
- Implement PKCE + state verification.
- Token exchange + refresh flow; store encrypted refresh token; compute/access expiry.

7) Session bootstrapping (frontend)
- Client route guard; fetch `/api/me` for session.
- Minimal TopNav with user avatar/name.

Deliverable: Login works end-to-end; users table populated; secure session cookie set.

### Phase 2 — Playlists: Read and Cache
8) Spotify API client
- Typed wrapper with retry/backoff for 429/5xx, pagination helpers, batching.

9) List playlists
- API: `GET /api/playlists?cursor=...`
- Fetch from Spotify; upsert playlist_cache; return merged source (cache+live).
- React Query hooks; Dashboard grid/list UI with skeletons/empty states.

10) Playlist details
- API: `GET /api/playlists/:id?cursor=...`
- Fetch tracks paginated; hydrate playlist_track_cache for quick reloads.
- Playlist detail page: header (name, owner, image), tracks virtualized list.

Deliverable: Users can see all playlists and open details quickly; pagination stable.

### Phase 3 — Create, Edit, Remove, Reorder
11) Create playlist
- API: `POST /api/playlists` (name, public, collaborative, description).
- UI: modal with form, validation, optimistic update; update cache.

12) Edit playlist metadata
- API: `PATCH /api/playlists/:id` (name/description/public/collab).
- UI: inline edit in header or modal; optimistic, then reconcile.

13) Remove tracks
- API: `DELETE /api/playlists/:id/tracks` (batch up to 100); audit log.
- UI: multi-select remove; optimistic list update.

14) Reorder tracks
- API: `PATCH /api/playlists/:id/reorder` (positions, snapshot_id safe).
- UI: drag-and-drop with `@dnd-kit`; debounce; batch commits; error rollback.

Deliverable: Full CRUD on playlists/tracks except search/add.

### Phase 4 — Search & Add Tracks
15) Search
- API: `GET /api/search?q=...&type=track&limit=...` passthrough with small in-memory cache.
- UI: debounced SearchBar, keyboard navigation, result list.

16) Add tracks
- API: `POST /api/playlists/:id/tracks` (batch add); update snapshot_id.
- UI: add-to-playlist flow from results; optimistic updates and toasts.

Deliverable: Users can search and add multiple tracks to any playlist.

### Phase 5 — Reliability, Security, UX Polish
17) Rate limits & retries
- Exponential backoff on 429/5xx; surface “throttled” toasts.
- Idempotency keys on mutating endpoints.

18) Error handling and edge cases
- Global error boundary; error toasts; re-auth on 401.
- Handle revoked tokens gracefully; logout + clear session.

19) Accessibility & performance
- ARIA for dialogs, DnD announcements, focus management.
- Virtualized lists for large playlists.
- Image optimization; bundle trimming; prefetch common routes.

20) Observability
- Structured logs (requestId, userId, action).
- Basic metrics: error rates, Spotify 429s, latency.
- Optional OpenTelemetry tracing for Spotify calls.

Deliverable: Stable, accessible, performant UX with clear failure modes.

### Phase 6 — Testing
21) Unit tests
- Token refresh, encryption, pagination helpers, request wrappers.

22) Integration tests
- API routes (mocks for Spotify); DB migrations; auth callback flow.

23) E2E tests
- Playwright/Cypress: login (stub), list playlists, edit metadata, reorder, search/add, remove.

Deliverable: Green test suite on CI, critical paths covered.

### Phase 7 — Deployment & Environments
24) CI/CD
- Lint/type-check/tests on PR; preview deployments.
- Env var gating for production.

25) Secrets and envs
- Set `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET` (server), `OAUTH_REDIRECT_URI`, `ENCRYPTION_KEY`, `DATABASE_URL`, `SESSION_SECRET`, `APP_BASE_URL`.

26) Database migrations
- Apply production migrations; verify read/write.

27) Final rollout
- Seed your own account through login; smoke test flows; enable monitoring alerts.

Deliverable: Production app live; monitoring + rollback plan in place.

### Phase 8 — Post-Launch Enhancements (Optional)
- Collaborative playlist indicators and filters.
- Bulk operations (move/copy tracks across playlists).
- Saved searches and smart playlists (locally computed rules).
- Activity/audit views per playlist.

### Acceptance Checklist (Go/No-Go)
- Login via Spotify works; secure session cookies; refresh tokens encrypted.
- List, view, create, edit playlists; reorder, remove tracks.
- Search and add tracks with optimistic updates.
- Handles pagination, rate limits, network errors cleanly.
- Tests pass; production deploy configured; metrics visible.


