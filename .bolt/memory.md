# Project memory

## Product intent & audience

- Project is **AcademyFlow**, cloned from `github.com/ahadasad20066-code/acadmyflow.git` (58 files imported as-is).
- School management app: dashboard, students, classes, attendance, fees, staff, Call Centre (parent calls), reports, analytics, verification, settings, and a login screen.
- Intended users appear to be school administrators/staff; parents are contacted via the Call Centre feature.
- User is exploring converting AcademyFlow into a **multi-academy SaaS**; a read-only audit of tenant readiness was completed (no files/DB/API/Cloudflare modified).

## Brand personality & voice

- Not yet observed beyond standard admin-app conventions; no distinct brand voice inferred yet.

## Visual design & UX direction

- Stack: React + TypeScript + Tailwind CSS.
- Multi-page admin/dashboard layout pattern (sidebar/nav-driven pages typical of school management tools).
- Aesthetic specifics (colors, typography, components) not yet inventoried from the codebase.

## Decisions, constraints & rationale

- App talks to the **original author's deployed Cloudflare Worker backend with a D1 database** — login and data requests hit that live backend, not a local/owned database. Do not reset/migrate/modify Cloudflare infrastructure or database. D1 migrations require tooling this workspace doesn't have access to; user hasn't yet decided on migrating to a self-owned database (Supabase offered).
- Preview-specific configuration was applied so the app works correctly in the Bolt preview.
- Dependencies installed; type check and production build verified passing.
- Explicit user instruction: repository files/code must be imported exactly as-is (cloned verbatim). Do not modify cloned code without user direction.
- **Mobile Direct Calling (Call Centre)**: implemented via `tel:` links opening the device's native dialer with the guardian's number prefilled; user confirms the call manually (no auto-dial). Pakistani number normalization handles 03XXXXXXXXX, +92XXXXXXXXXX, 0092…, and bare 3XXXXXXXXX. Missing/invalid numbers show a clear error message pointing to the Students page instead of dialing. Minimal-change approach: normalization helper lives in the Call Centre page (single call site); job status moves to "Calling"; button relabeled "Start Call" → "Call"; no other pages, DB, API, or auth touched. Live dialer behavior on a real device still needs one test call to confirm.
- **Multi-tenancy audit findings** (read-only, no code changes made):
  - Schema: 11 single-tenant tables. `classes` → `class_sections`; `students` → attendance_sessions/records, verifications, monthly_fees, call_jobs → call_notes; plus `staff`, `settings` (hard-coded row `id = 'app'`), `audit_events`, `login_throttle`. All data transitively roots at `students`/`classes` except `staff`/`settings` — clean root structure makes migration tractable.
  - Proposed tenant model: new `academies` table; `academy_id` (+ index) on every table; `academy_id` in auth token payload, re-verified server-side per request (same pattern as existing `token_version` check); tenant predicate auto-injected via the single `Database` wrapper choke point rather than ~40 hand-written queries; settings becomes one row per academy; login resolves academy from staff record.
  - Security risks: no tenant isolation today (forgotten-query leak risk); single hard-coded CORS origin; ID-direct object references with no ownership recheck; call_jobs snapshots parent PII; token is base64 (not JWT) so academy_id must be verified server-side, never trusted client-side; `login_throttle` keyed by staff id only (fine once staff is scoped).
  - Phased plan: 1) Foundation — `academies` table, backfill one default academy, `academy_id` columns/indexes, token changes (zero behavior change, reversible); 2) Enforcement — wrapper-level tenant predicate on all routes, per-academy settings; 3) Onboarding — signup/provisioning, per-tenant CORS; 4) Polish — super-admin views, per-academy analytics, billing hooks.
  - Recommended first step: Phase 1 as above with no query changes yet.

## Open questions & assumptions

- Data ownership unresolved: migrate from the author's Cloudflare/D1 backend to this project's own Supabase database, or continue on the third-party backend? Honest prerequisite for a user-owned multi-academy SaaS is a self-owned database.
- Unknown whether the live third-party backend will remain available/accessible long-term.
- Credentials/accounts from the original deployment may be required for login; any such secrets must never be stored in this memory (use `.bolt/prompt` / secure storage only).
- `.bolt/prompt` global instructions exist; consult them for design/production standards and stack conventions.
- Genuinely malformed phone numbers (foreign/landline without country code) are intentionally treated as invalid rather than guessed at.
- Multi-tenancy scope of cross-tenant access (super-admins, multi-academy users, academy switcher UI) not yet decided.