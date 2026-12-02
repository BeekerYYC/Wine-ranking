# Wine Ranking: project context

A personal wine-cellar app for one person (the owner) and their home wine fridge in Canada.
It is used mostly on an iPhone as an installed home-screen web app.
Read this before making product or UI decisions.

> The product sections below were written from the code, the PR history and the
> owner's requests in chat. Where they are a guess, they say so. Correct them as
> you learn more.

## Product

### Goal
Know what's in the wine fridge at a glance, keep that record up to date with as
little typing as possible, and pick the right bottle for tonight.

### Who it's for
A single owner. It is not a social product and there are no multiple accounts. Wine is the main
category; the code also supports coffee and beer (`src/lib/categories.ts`), but
wine drives the design.

### Jobs to be done
1. **"What should I drink tonight?"** When I'm cooking or ordering, help me pick a
   bottle I already own that fits the food. *(Home "What should I drink?" box,
   the centre **Pair** tab `/fridge/drink`, `/api/fridge/suggest`.)*
2. **"What do I have?"** When I'm standing at the fridge or at a store, show me
   what's in my cellar, how many of each are left, and let me sort it by what matters
   right now (score, price, body/taste, region). *(Cellar, `/fridge`.)*
3. **"I just bought wine."** When I come home with bottles, get them in with a
   photo, not a form. *(Scan drawers `/fridge/scan`, receipt `/add/receipt`,
   manual `/add`.)*
4. **"Is my record still right?"** Every so often, check the app against the
   real fridge and fix drift: missing bottles, duplicates, wrong counts.
   *(Audit `/fridge/audit`, Find duplicates `/fridge/dedupe`.)*
5. **"I opened one."** Take a bottle out in one tap, then rate it later, once I've
   actually drunk it. *(`src/components/DrinkFlow.tsx`: open with undo, review queue + bell.)*
6. **"What's my cellar worth / what do I drink?"** Simple insights: value, mix,
   consumption over time. *(Insights `/dashboard`.)*

### Problem statements
- Typing wine details on a phone is tedious. **Photos and AI do the data entry;
  the user only confirms.**
- Labels are hard to read and naming varies, so the same wine gets added twice.
  **The app must catch duplicates and merge them safely. It must never silently
  collapse different vintages or colours.**
- A cellar record drifts from reality as bottles are drunk and bought.
  **Bottle counts (`quantity`) are the core truth, and the UI should show them
  everywhere.**
- Knowing what a wine *is* (taste, body, drinking window, score) takes research.
  **AI enrichment fills this in so choosing a bottle is easy.**
- Data loss destroys trust. **Never lose a bottle or photo, show failures
  clearly instead of empty states, and make destructive actions undoable.**

### Principles
- **Phone first.** Check every UI change at iPhone width (~390px). Tap targets
  must be comfortable, nothing may scroll horizontally by accident, and dropdowns
  must stay on screen.
- **Count bottles, not entries.** One `Wine` row with `quantity: 3` is three bottles.
  Counts, "new this week", section headers, etc. sum `quantity`.
- **Low friction, with undo.** Prefer one tap plus undo over confirm dialogs.
  Don't put destructive taps where a scroll could trigger them (the
  shelf check-mark buttons were removed for that reason).
- **Be honest about AI.** Scores show their source (`WS`, `JR`, `AI`), and market
  prices are labelled as estimates with their currency. Prefer an empty field to an
  invented number.
- **Make errors visible.** A failed load says so and offers Retry. It never
  looks like an empty cellar.
- **Visual style:** dark wine-red theme, serif headings (`font-serif`), small pill
  badges, and the Tailwind tokens defined in `src/app/globals.css` (`text-gold`,
  `bg-gold-muted`, `bg-pink-muted`, `bg-surface-raised`, `border-border-subtle`, …).
  Reuse these; don't introduce raw colours.

### Not goals (inferred)
Social features, multiple users, buying wine in the app, and tasting-note writing for its own sake.

## Tech

- **Next.js 15 (App Router) + React 19 + TypeScript**, Tailwind v4, Recharts.
- **Prisma + Postgres** (Vercel Postgres). Schema: `prisma/schema.prisma`.
  The core model is `Wine`; scanning uses `ScanBatch`/`ScanItem`; opening and rating use
  `ConsumptionLog`/`PendingReview`.
- **Claude API**: every call goes through `src/lib/claude.ts` (one model
  constant, structured JSON outputs, a 50s timeout to stay under Vercel's 60s limit).
  It's used for label reading, receipt parsing, enrichment (`src/lib/enrich.ts`),
  pairing suggestions, label-image search and market price (`src/lib/marketPrice.ts`,
  web search, CAD preferred).
- **Auth**: one shared password (`APP_PASSWORD`). `src/middleware.ts` +
  `src/lib/auth.ts`. Scripts can send the `x-app-password` header.
- **PWA**: `src/app/manifest.ts` + icons in `public/`. There is no service worker. After a
  deploy, the iOS app shows the update when it is fully closed and reopened.
- **Currency**: CAD. USD market prices are converted at a fixed rate of 1.40 for the value
  total.

### Where things live
| Area | Files |
|---|---|
| Home | `src/app/page.tsx` |
| Cellar (grid/list, filters, sort pills, bottles-left pill) | `src/app/fridge/page.tsx`, `src/lib/cellarSort.ts` |
| Wine detail | `src/app/wine/[id]/page.tsx` |
| Scan → review → confirm | `src/app/fridge/scan/**`, `src/app/api/scan/**`, `src/lib/crop.ts`, `src/lib/photo.ts` |
| Audit / duplicates | `src/app/fridge/audit`, `src/app/fridge/dedupe`, `src/lib/audit.ts`, `/api/wines/duplicates`, `/api/wines/merge` |
| Open bottle / review queue | `src/components/DrinkFlow.tsx`, `/api/wines/[id]/consume` |
| Insights | `src/app/dashboard/page.tsx`, `/api/stats` |
| Less-used pages menu ("…") | `src/components/MoreMenu.tsx` |
| Images (user photo → AI label image → placeholder) | `src/lib/wineImage.ts`, `src/components/WineImage.tsx` |

## Working on this repo

- **Deploys:** Vercel deploys `main` to production automatically. Every PR gets a
  Vercel preview. **A change isn't live until its PR is merged to `main`.** Tell
  the owner that plainly, because it has confused them before.
- **Previews share the production database.** `scripts/db-push.mjs` only runs
  `prisma db push` on production builds, so a schema change takes effect when it merges.
  Make schema changes additive (new nullable columns), never drop or rename.
- **Workflow:** branch from the latest `origin/main`, make one focused change per
  PR, and squash merge (titles like `Cellar: …`, `Home: …`). Only merge when the owner
  asks.
- **Checks:** `npx tsc --noEmit` must pass. ESLint is not configured. There is
  no test suite.
- **Visual checks:** you don't need the database. Run `npx next dev -p 3123`, then use
  Playwright with `devices['iPhone 13']`, mock the API with
  `page.route('**/api/wines**', r => r.fulfill({ json: [...] }))`, and screenshot
  `/fridge`. Do this for any UI change.
- **Env vars** (in Vercel): `DATABASE_URL`, `DIRECT_URL` / `POSTGRES_*`,
  `ANTHROPIC_API_KEY`, `APP_PASSWORD`.
- **Explain the why in comments:** many files carry comments about a past bug
  and why the code is the way it is. Keep doing that, and don't remove those comments
  without understanding them.
- **Talking to the owner:** keep it short and in plain language. Say what changed on screen, whether it's
  live, and what they need to do (merge, reopen the app).
