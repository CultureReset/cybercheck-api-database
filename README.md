# cybercheck-api-database

**What it is.** The Express backend for CyberCheck, Gulf Coast Radar (GCR) and Trip Swipe, deployed on Vercel. It is also a large working folder of scraping, matching, de-duplication and import scripts, plus the scraped data they produced (about 490 MB checked out, 3,494 tracked files).

**What it does.** `server.js` mounts 31 route files (plus a few inline handlers) over two Supabase databases (the "main" CyberCheck DB and a separate GCR DB). The API covers business owner login, dashboards, per-domain public sites, bookings, Stripe Connect and Square payments, SMS, reviews, rides, QR tracking, FareHarbor sync, Google Business Profile, menus and specials editing, and the Trip Swipe tourist app. The root scripts (about 230 `.js` files) fill and clean the GCR database from Google Places data and scraped restaurant menus.

**Status.** Partial. The API is real and complete enough to deploy, but `CLAUDE.md` and the old README say the live GCR API is now [`gcr-api-clean`](https://github.com/CultureReset/gcr-api-clean). The repo is also a mix of the API, one-off scripts, exports, and status notes written in May to July 2026. There are no tests (`CLAUDE.md` says "No test suite or linter configured"; nothing in `package.json` runs tests). The code was read and route-checked statically; the server was not started.

## Where it fits

This is the older CyberCheck / GCR generation, not the Ghost box. There is no Ghost, approval-gateway, Paperclip or phone-SMS code here. It is the "CyberCheck (private business network)" and "Gulf Coast Radar (public visitor guide)" owner surfaces in their earlier cloud-hosted form: one Vercel app and Supabase, no email-first intake. Related repos in the same org include `gcr-api-clean` (the successor API), `cybercheck-backend`, `cybercheck-login` (the dashboard front end, named in the CORS list and `DASHBOARD_URL`) and the GCR front-end repos.

## How it works

1. `server.js` loads `dotenv`, sets CORS (allows any origin in practice: the callback returns `true` even for unlisted origins), mounts `routes/webhooks.js` first (needs the raw body for Stripe signature checks), then `express.json` (10 MB limit).
2. `/api/public/*` runs `middleware/domain.js`, which maps the request `Host` to a `site_id` in the main DB, so one deployment serves many business sites.
3. `middleware/auth.js` has `authRequired` and `adminRequired`. `authRequired` accepts three token types in order: the app's own JWT (`JWT_SECRET`), an old Supabase JWT for Circle Boats, and a GCR Supabase JWT for Trip Swipe users. `POST /api/admin/login` checks a bcrypt hash in the `users` table and issues a 24-hour JWT.
4. `db.js` gives the main Supabase client (`SUPABASE_URL`, `SUPABASE_SERVICE_KEY`). `gcr-db.js` gives a lazy GCR client (`GCR_SUPABASE_URL`, `GCR_SUPABASE_KEY`).
5. Route files then do the work (table below). Config for `/api/site-data` falls back to a bundled `site-data.json` and overlays live rows from `businesses`, `site_content`, `media` and `reviews`; `POST /api/site-data` upserts into `site_data_store`.
6. Background work in `server.js`: a 2-minute `setInterval` deletes expired `booking_holds`; an hourly job calls `/api/sms/send-day-of-waivers` between 7 and 9 AM; at start `runMigrations()` tries to add `rental_addons.image_url`. Vercel crons in `vercel.json` call other endpoints (see Run).
7. `module-registry.js` is a small plug-in registry (`register`, `mountAll`, `getGrokTools`, `getManifest`). Its header says `server.js` calls `mountAll()`, **but `server.js` never requires it** and nothing else loads `modules/sms-automation` or `modules/social-manager`, so neither module is active. `modules/social-manager/index.js` also requires `./routes`, which does not exist in the repo.
8. AI features go through `routes/ai-provider.js` (Anthropic, OpenAI, Groq, xAI/Grok, Gemini, Ollama, chosen by `AI_PROVIDER`).
9. Data pipeline (not part of the server): scripts find Google place IDs, scrape restaurant sites with Playwright/Puppeteer, extract menus with Claude Haiku (`extract-*-haiku.js`, `agents/batch-extract-haiku.js`), fuzzy-match venues and events to GCR `entity` rows (`match-*`, `fuzzy-match-*`, `relink-*`, `scripts/`), de-duplicate (`dedupe-*`, `cleanup-*`) and import into Supabase (`import-*`, `insert-*`). Outputs are the JSON, CSV, XLSX and photo folders in the repo.

Route map (from `server.js` and `CLAUDE.md`):

| Prefix | File | Purpose |
|---|---|---|
| `/api/auth` | `routes/auth.js` | signup, login, logout, refresh, session, reset for business owners |
| `/api/dashboard` | `routes/dashboard.js` (5,432 lines) | authenticated owner actions: profile, hours, bookings, etc. |
| `/api/public` | `routes/public.js` | customer-facing per-domain routes, waivers, services |
| `/api/admin` | `routes/admin.js` (9,239 lines) | platform admin and GCR entity CRUD (`/api/admin/gcr/*`), image upload to the `entity-media` bucket |
| `/api/gcr` | `routes/gcr.js` | public GCR discovery: businesses, events, specials, happy hours, search, AI chat |
| `/api/simple`, `/api/update`, `/update/:token` | `simple-menu-edit.js`, `update-link.js` | slug-based menu/specials editor and tokenized mobile "daily update" form |
| `/api/tourist`, `/api/tourist/groups`, `/api/tourist-auth` | `tourist*.js`, `setup-questions.js`, `admin-tourists.js` | Trip Swipe saves, profile, groups, signup/verify |
| `/api/stripe`, `/api/square`, `/api/webhooks` | `stripe.js`, `square.js`, `webhooks.js` | Stripe Connect and keys, Square payments, Stripe/Google/Sendblue/Twilio webhooks |
| `/api/sms` | `sms.js` | inbox, reply, blast, reminders, booking confirmations |
| `/api/reviews`, `/api/rides` | `reviews.js`, `rides.js` | POS review webhooks and SMS requests; ride dispatch and driver rotation |
| `/api/qr`, `/api/analytics`, `/api/links` | `qr.js`, `analytics.js`, `links.js` | QR scan tracking and digests, page-view analytics, links pages |
| `/api/integrations/fareharbor`, `/api/google-business` | `fareharbor.js`, `google-business.js` | activity-booking sync; Google OAuth and review sync |
| `/api/photographer`, `/api/charter`, `/api/boat-rental`, `/api/availability`, `/api/live-photo` | same-named files | vertical booking modules and cross-platform availability search |
| `/api/apps`, `/api/modules`, `/api/site`, `/api/user` | `apps.js`, `modules.js`, `site.js`, `user.js` | app catalog/installs and multi-tenant site/menu data |
| `/api/health`, `/api/send-email`, `/api/site-data` | inline in `server.js` | health, generic email, site data |

### Handler counts and auth (verified by grep of `routes/*.js`)

Counts are `router.<verb>(` handlers per file. "Guard" says what protects them in code.

| File | Handlers | Guard in code |
|---|---|---|
| `admin.js` | 254 | `/login` open; the rest use `adminRequired` (98 references) |
| `dashboard.js` | 189 | `router.use(authRequired)` at line 82 |
| `gcr.js` | 53 | None for public reads. `PATCH/POST/DELETE /admin/gcr/entities` call `verifyAdminToken`, which verifies the HS256 signature with `SUPABASE_JWT_SECRET` and checks `role === 'admin'`; it rejects every token if the secret is unset. `POST /reindex/:slug` accepts a shared secret (`REINDEX_SECRET`, falling back to `JWT_SECRET`) or an admin JWT. Many writes (`/tourist/register`, `/claim`, `/lead-notify`, `/nfc-card-lead`, `/track`, `/settings`, `/sales-page/:pageId`, `/menu-themes/...`) have no guard in the router. GET responses get `Cache-Control: s-maxage=86400` |
| `public.js` | 51 | none (per-domain public API); `send-reminders` cron route checks `CRON_SECRET` |
| `site.js` | 41 | `authRequired` |
| `update-link.js` | 36 | 5 references; tokenized public form at `/update/:token` |
| `user.js` | 34 | 2 references |
| `tourist.js` | 30 | local `touristAuth` and `touristOrAdminAuth` functions |
| `qr.js` | 25 | `authRequired` on 13; cron digests check `CRON_SECRET` |
| `photographer.js` | 17 | `authRequired` |
| `reviews.js`, `stripe.js` | 15 each | partly `authRequired`; `reviews/send-daily` checks `CRON_SECRET` |
| `charter.js`, `boat-rental.js`, `rides.js` | 13, 11, 11 | partly `authRequired`; `rides/expire` checks `CRON_SECRET` |
| `google-business.js` | 10 | partly `authRequired` (OAuth callback is public) |
| `sms.js` | 9 | `inbound` is an open webhook. `reply`, `inbox`, `thread/:phone`, `send`, `blast` require `authRequired`; non-admin users can only use their own `site_id`. The three cron routes (`send-reminders`, `send-day-of-waivers`, `send-daily-menu-prompts`) return 401 unless `CRON_SECRET` is set and matches |
| `tourist-groups.js`, `tourist-auth.js` | 9, 8 | none in the router (tourist token is read inside handlers; not traced) |
| `square.js`, `fareharbor.js`, `admin-tourists.js`, `modules.js`, `apps.js` | 8, 7, 7, 7, 3 | `authRequired` / `adminRequired` |
| `webhooks.js` | 4 | `stripe`, `twilio`, `google`, `sendblue`; Stripe signature checked, none seen for the others |
| `analytics.js`, `availability.js`, `live-photo.js`, `links.js` | 5, 3, 4, 1 | none |
| `simple-menu-edit.js` | 6 | none (slug-based menu editor) |
| `menu-edit.js` | 6 | `x-link-passcode` header compared with a hard-coded passcode. **Not mounted** in `server.js` |
| `setup-questions.js` | (two routers) | `publicRouter` at `/api/tourist`, `adminRouter` at `/api/admin/setup-questions` |
| `ai-provider.js` | 0 | helper, not a router |
| `modules/sms-automation/routes.js` | 11 | `authRequired`, but the module is never mounted |

Inline in `server.js`: `GET /`, `POST /api/send-email`, `POST /api/upload-image`, `GET` and `POST /api/site-data`, `GET /api/health`.

## What's inside

| Path | What it contains |
|---|---|
| `server.js`, `db.js`, `gcr-db.js`, `module-registry.js` | App entry, the two Supabase clients, module registry |
| `routes/` | 35 route files; also `dashboard.js.bak` and `public.js.bak` backups |
| `middleware/` | `auth.js`, `domain.js` |
| `lib/` | `entity-resolver.js`, `menu-gcr.js` |
| `utils/` | `email.js` (Nodemailer/Resend/SendGrid), `sms.js` (Brevo; logs `not_configured` if no provider) |
| `modules/` | `sms-automation` (routes plus `migrations.sql`), `social-manager` |
| `public/menu.html` | A static menu page |
| `migrations/` | 57 files: SQL for GCR schema, tourist, QR, update-link, rental, AI memory tables, plus seed and reset scripts (`nuke-gcr.js`, `reset-gcr-activities.js`, `seed-*.js`) |
| `supabase/` | 13 numbered SQL files (tables, security/RLS, concierge, storage policies, analytics/SEO/social, messages, reviews, media blocks, waitlist) and `run-all-schemas.sh` |
| Root `*.sql` | Many overlapping GCR schema dumps (`GCR-COMPLETE-SCHEMA.sql`, `MASTER-SCHEMA-FINAL.sql`, `MASTER-SCHEMA-FIXED.sql`, `GCR-FULL-SCHEMA.sql`, `schema.sql`, fixes) |
| `agents/` | About 100 helper scripts: `check-db.js`, `check-platform.js`, `gcr-*` audits of upload flows, menus, search and mobile, batch scrapers, Haiku extractors, `export-*` |
| `scripts/` | 46 one-off jobs for venue/event matching, Google lookups, old-DB to GCR migration and copy |
| `consolidation/` | 48 files: venue/event match results, merged JSON, dedup maps, and four `.cjs` merge/schema scripts |
| Root `*.js` (about 230) | `import-*`, `insert-*`, `match-*`, `relink-*`, `dedupe-*`, `cleanup-*`, `check-*`, `find-*`, `extract-*`, `scrape-*`, `export-*`, `verify-*`, `audit-*` jobs |
| Root `*.json`, `*.csv`, `*.xlsx` | Data exports: `gulf-coast-radar-full-export.json` (about 31 MB), `profiles-*`, `MASTER-*-BUSINESSES.json`, `restaurants-ob-gs-*.json`, `category-*-ob-gs.json`, `GCR-*-AUDIT.xlsx`, `GCR-EVERYTHING.xlsx` |
| `extracted-restaurants/` (533 files), `restaurant-extractions-local/` (115), `menu-extractions/` (6) | Structured per-restaurant extractions, keyed by Google place ID and name |
| `scraped-menus/` (430), `scraped-menus 2/` (257) | Raw scrape output per restaurant site (`raw.json`, `data.json`, text) |
| `activity-photos/` (406 folders), `shopping-services-photos/` (479), `specialty-photos/` (321) | Photos, one folder per Google place ID, about 1,200 JPGs in total |
| `data/`, `data-analysis/` | Per-business seed scripts (Circle Boats, Cobalt, Tee Off at the Wharf) and Orange Beach / Gulf Shores category breakdowns |
| `test-screenshots/` | 56 PNGs of dashboard pages (names such as `ai-organize`, `ai-settings`, `api-keys`) |
| `*.md` at root (31) | Setup guides, data inventories, audits and status notes (`LAUNCH-READY.md`, `COMPLETE-SYSTEM-SUMMARY.md`, `CONSOLIDATION-PLAN.md`, `SCRAPER-GUIDE.md`, `GCR-SETUP-GUIDE.md`, `uiux-report.md` and others). They are point-in-time notes and some describe other repos' files. |
| `Untitled 2..11.rtf`, `~$*.xlsx` | Pasted notes and Office lock files, accidentally committed |
| `CLAUDE.md`, `.env.example`, `vercel.json`, `package.json` | Agent guidance, env template, Vercel build and crons, dependencies (`express`, `@supabase/supabase-js`, `stripe`, `square`, `bcrypt`, `jsonwebtoken`, `multer`, `sharp`, `playwright`, `puppeteer`, `xlsx`, `@anthropic-ai/sdk`) |

Main DB tables seen in the SQL (not an exhaustive list): `businesses`, `users`, `bookings`, `site_content`, `site_data_store`, `media`, `reviews`, `sms_log`, `qr_*`, `waivers`, `rental_*`, `tourist_*`, `trip_itineraries`. GCR DB tables (per `CLAUDE.md`): `entity`, `entity_sections`, `section_items`, `entity_photos`, `entity_events`, `entity_specials`, `menu_sections`/`menu_items`, `drink_*`, `happy_hour_*`, `entity_hours`, `entity_tags`, `entity_features`.

## Run / deploy

```bash
npm install
cp .env.example .env      # fill in values
npm run dev               # node --watch server.js (PORT defaults to 3000)
npm start                 # node server.js
npm run check             # agents/check-platform.js
npm run check:db          # agents/check-db.js
```

Deploy: Vercel, `@vercel/node` on `server.js`, `maxDuration` 30 s. Production URL in the docs is `cybercheck-api-database.vercel.app`. Crons in `vercel.json`: `/api/sms/send-reminders` (every 15 min), `/api/public/waivers/send-reminders` (10:00), `/api/qr/digest/daily` (08:00), `/api/qr/digest/weekly` (Mon 08:00), `/api/reviews/send-daily` (10:00), `/api/rides/expire` (every minute), `/api/integrations/fareharbor/sync-all` (03:00). Set up the database by running `supabase/*.sql` (see `supabase/run-all-schemas.sh`) and `migrations/`.

Env var names used in code: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `SUPABASE_ANON_KEY`, `GCR_SUPABASE_URL`, `GCR_SUPABASE_KEY`, `JWT_SECRET`, `PORT`, `NODE_ENV`, `CORS_ORIGINS`, `CRON_SECRET`, `SUPABASE_JWT_SECRET`, `MENU_EDIT_PASSCODE`, `ADMIN_EMAIL`, `ADMIN_PASS`, `ADMIN_KEY`, `GCR_ADMIN_SECRET`, `PLATFORM_ADMIN_EMAIL`, `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY` (and `_TEST`/`_LIVE`), `STRIPE_WEBHOOK_SECRET`, `STRIPE_CLIENT_ID`, `STRIPE_CONNECT_REDIRECT_URI`, `STRIPE_KEY_ENCRYPTION_KEY`, `PLATFORM_FEE_PERCENT`, `SQUARE_PLATFORM_FEE_PERCENT`, `BREVO_API_KEY`, `BREVO_SMS_ENABLED`, `BREVO_SMS_SENDER`, `SENDBLUE_KEY_ID`, `SENDBLUE_SECRET`, `OWNER_PHONE`, `ADMIN_SMS_NUMBER`, `EMAIL_FROM`, `ANTHROPIC_API_KEY`, `CLAUDE_API_KEY`, `OPENAI_API_KEY`, `GROQ_API_KEY`, `XAI_API_KEY`, `GROK_API_KEY`, `GEMINI_API_KEY`, `GOOGLE_AI_KEY`, `AI_PROVIDER`, `OLLAMA_URL`, `GOOGLE_PLACES_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `OAUTH_TOKEN_ENCRYPTION_KEY`, `REVIEW_WEBHOOK_SECRET`, `REINDEX_SECRET`, `EMBED_API_KEY`, `DASHBOARD_URL`, `DASH_URL`, `SITE_URL`, `PUBLIC_URL`, `PUBLIC_SITE_BASE_URL`, `LINKS_BASE_URL`, `TRIP_SWIPE_URL`, `MENU_EDITOR_BASE_URL`, plus model-name vars (`*_MODEL`, `*_VISION_MODEL`).

## Last month

Branch `main`, commits since 2026-11-07:

- 2026-11-11: README rewritten (`6cab5c3`).
- 2026-12-07: first README merged (#5, `a794ad2`), docs only.
- 2026-11-17: Credentials redacted from seven JSON data exports (`4a46ce1`, #2): `backup-deleted-venues-2026-05-09.json`, `consolidation/CONSOLIDATED-ALL-TABLES.json`, `gulf-coast-radar-all-data.json`, `gulf-coast-radar-full-export.json`, `profiles-all-data.json`, `profiles-full-export.json`, `restaurants-ob-gs-places.json`.
- 2026-11-17: The daily menu prompt SMS cron removed from `vercel.json` (`dde94a9`, #4).
- 2026-11-29: `utils/sms.js` now skips `sms_log` inserts when there is no `site_id`, checks logger errors and retries without the metadata column (`4beee97`).

Other remote branches (not reviewed; `fix/strip-google-keys` is open fix work and was not touched): `chore/disable-daily-menu-prompt-cron`, `chore/redact-leaked-credentials`, `claude/cybercheck-twilio-hardcoding-pj7eyo`, `claude/repo-code-analysis-y4n1k7`, `claude/repo-modular-architecture-1qxzql`, `feature/square-payment`, `fix/sms-log-null-site-id`, `gcr-live-data`, `gcr-schema-migration`, `tourist-rewards-ui-wiring`, `unified-db-integration`.

## Gaps and risks

- **Committed credentials.** Re-scanned `main` for JWTs, Google API keys, Stripe and Square key patterns. Only two tracked paths match: `data/circle-boats.js` (a Supabase JWT whose role is `anon`, public by design) and `GCR-EVERYTHING.xlsx` (a Google API key pattern inside the workbook). The credentials listed in the 2026-11-17 redaction (#2) no longer match in the seven JSON exports or in `consolidation/`, `scraped-menus*/` or the CSVs, but they remain in git history, so rotate them. `routes/menu-edit.js` now reads its passcode from `MENU_EDIT_PASSCODE` and refuses if unset (file not mounted). `.env.example` contains placeholders only.
- **Forgeable admin check.** `verifyAdminToken` in `routes/gcr.js` does not verify the JWT signature (see the table above). Anyone who can reach the API can create, edit and delete GCR entities by sending a hand-made token.
- **SMS and cron routes.** `/api/sms/inbound` is still an open webhook. Cron routes now refuse requests when `CRON_SECRET` is unset, so set it in the deployment.
- **Dead code.** `modules/` and `module-registry.js` are never loaded; `routes/menu-edit.js` is not mounted; `routes/*.bak` are old copies.
- **CORS** effectively allows every origin (`server.js` ends the origin callback with `callback(null, true)`; the allow-list is ignored).
- **Docs disagree with code.** `CLAUDE.md` says Twilio was removed, but `routes/webhooks.js` still has a `/api/webhooks/twilio` handler. `server.js` runs `setInterval` jobs that do not run reliably on Vercel serverless, as its own comment admits. The `/api/sms/send-reminders` cron and others rely on routes that are guarded by `CRON_SECRET`; I did not check each.
- **Duplicates and clutter.** Superseded by `gcr-api-clean`; `routes/*.bak` files; about six near-identical master schema SQL files; `scraped-menus` and `scraped-menus 2`; `.gitignore` lists `data/`, `scraped-menus/`, `*.csv` and other files that are tracked anyway; empty files (`find-may-data.js`, `import-menus-fixed.js`); Office lock files (`~$*.xlsx`); folder names with stray quote characters (`"specialty-photos` etc.).
- **Size.** Photos, exports and menus make the repo heavy (about 490 MB working tree; the 31 MB `gulf-coast-radar-full-export.json` alone).
- **Hard-coded values.** A fixed `SITE_DATA_KEY` UUID and many business-specific cleanup scripts (`cleanup-cobalt.js`, `extract-bahama-bobs.js`, `insert-zekes.js`).
- **Not verified.** The server was not started and no script was run. The roughly 230 root scripts, 102 `agents/` files and 46 `scripts/` files were categorised by name and header, not read line by line. The bodies of the 189 dashboard and 254 admin handlers, the SQL files (about 90) and the 31 root `.md` notes were not compared with each other, so the live schema is not established. The tourist token checks in `tourist-groups.js` and `tourist-auth.js` were not traced.
