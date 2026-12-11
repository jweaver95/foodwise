<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Foodwise agent memory

This repo is **Foodwise only** (`jweaver95/foodwise`). Do not mix Downtown Partnership of Baltimore (DPOB / `dpob-new-website`) work into this checkout or its Cursor Project.

## Identity & ports

- Local Mac checkout: `~/Desktop/Clients/Outskill Build Phase/foodwise`
- Prefer localhost **`:3001`** for Foodwise. DPOB uses **`:3000`** — do not collide.
- Live: https://foodwise-mu.vercel.app · Vercel team project `gdiconnect/foodwise` (not the older `foodwise.vercel.app` SPA alias)
- Competition (2026-11 / Dec): Foodwise placed **first vs 12 other groups** — keep demo reliability and product quality at that bar.

## Product lookup (do not invent name search)

Live path: **barcode → Supabase `products` (exact) → Open Food Facts exact barcode** if stale/missing → classify ingredients vs allergen aliases.

- Scan UI: camera barcode, typed **digits** (after 20s), or OCR panel photo.
- No typed product-name search. OFF is barcode-keyed only; it does not fix spelling or fuzzy names.
- `whole_word` in code = ingredient alias matching (`egg` ≠ `eggplant`), not product search.
- OCR `/api/panel` classifies panel text; it does not hit the product DB / OFF.

## Demo scan gate

- Only when household `source === "demo"` (Try a sample household). Cap: **5** completed live `/api/lookup` + `/api/panel` responses that return a product.
- Sample aisle (local `PRODUCTS`) uncapped. Signed-in / local profiles uncapped.
- After 5 → block live lookups and link to `/account`.
- Persistence: `localStorage` `foodwise-demo-db-scans-v1` + cookie `fw_demo_db_scans` (read takes the higher count). Household reset does not clear the counter.

## Approved Dishes / cookbook

- Source recipes from client PDFs/menus (e.g. Allergy Safe Family Menu). Do **not** invent recipe text.
- PR [#1](https://github.com/jweaver95/foodwise/pull/1) merged (`2a10a45`): expanded blueberry pancakes, spinach hummus, sunflower sauce, sweet & sour turkey meatloaf, chocolate layer cake + frosting.

## Shipped recently

- PR [#2](https://github.com/jweaver95/foodwise/pull/2) merged (`08a30f3`): demo 5-scan gate (`src/lib/demoScanLimit.ts`).

## Agent habits

- Prefer Mac self-hosted worker on this checkout for localhost iteration.
- Durable Cursor rules also live under `.cursor/rules/`.
- Snapshot notes: `WHERE-WE-ARE.md` (may lag `main`; trust this file + rules for separation and lookup facts).
