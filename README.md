<div align="center">

<img src="public/icons/icon-192.png" alt="PricePilot AI logo" width="96" height="96" />

# PricePilot AI

### Search Smarter. Compare Better. Pay Less.

AI-powered shopping intelligence and real-time price comparison for Indian shoppers, built on [TinyFish](https://tinyfish.ai) web agents.

[![CI](https://github.com/Cod4Nitish/pricepilot-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Cod4Nitish/pricepilot-ai/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ecf8e?logo=supabase&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**[Live demo](https://pricepilot-ai-sigma.vercel.app)** &nbsp;|&nbsp; **[API docs](docs/API.md)** &nbsp;|&nbsp; **[Architecture](docs/ARCHITECTURE.md)** &nbsp;|&nbsp; **[Deploy](docs/DEPLOYMENT.md)**

</div>

---

## Why PricePilot?

Comparing prices in India means opening five tabs, squinting at EMI numbers, and wondering whether the "256GB" listing is really the same phone. PricePilot sends **real browser agents** to the retailers for you, checks that every listing is the **exact same product**, and shows you only prices it actually read from the page, each with a visible **verification level**.

> **The rule we never break:** no fabricated prices, no invented history, no fake deals. If a store can't be read, PricePilot says so.

## Screenshots

<p align="center">
  <img src="docs/screenshots/home-1440.png" alt="PricePilot homepage: search and shop-by-category cards" width="92%" />
</p>

| TrueCost breakdown (mobile) | Research Cost panel | Deal Decision Receipt |
|:---:|:---:|:---:|
| <img src="docs/screenshots/truecost-mobile.png" alt="TrueCost breakdown on a retailer card" width="220" /> | <img src="docs/screenshots/research-cost-desktop.png" alt="Research Cost panel with metered TinyFish usage" width="300" /> | <img src="docs/screenshots/receipt-desktop.png" alt="Deal Decision Receipt" width="300" /> |

| Saved research (no re-research) | Saved product snapshot | Mobile home |
|:---:|:---:|:---:|
| <img src="docs/screenshots/saved-list-390.png" alt="Saved products and reports list" width="200" /> | <img src="docs/screenshots/saved-product-390.png" alt="Saved product snapshot, prices labelled as saved" width="200" /> | <img src="docs/screenshots/home-390.png" alt="Homepage on mobile" width="200" /> |

<sub>TrueCost / Research Cost / Receipt / Saved screenshots use the dev-only mock dataset (labelled MOCK) so no credits were spent; live numbers are in the tables below.</sub>

## How a search runs

```mermaid
flowchart LR
    U([Shopper query]) --> P{Intent parser}
    P -->|"best phone under 50K"| D[Discovery<br/>TinyFish Search + Fetch<br/>budget listing pages first]
    P -->|"Samsung Galaxy S24 256GB"| X[Exact product]
    D --> SL[Small shortlist<br/>in-budget first]
    SL --> X
    X --> C{Cache?}
    C -->|hit| R
    C -->|miss| S[TinyFish Search<br/>5 Indian retailers]
    S --> F[TinyFish Fetch<br/>read price from page · $0]
    F -->|price read| M[Exact-variant match]
    F -->|no price, strong match,<br/>budget left| A[Paid TinyFish Agent<br/>$0.016 / step]
    A --> M
    M -->|2 retailers verified| E[[Early stop]]
    M --> T[TrueCost<br/>listed · minimum · conditional]
    E --> T
    T --> R[Verdict + Deal Receipt<br/>+ Research Cost]
    style A fill:#FFF4E5,stroke:#F59E0B
    style F fill:#E8FFF4,stroke:#13A579
    style S fill:#E8FFF4,stroke:#13A579
    style T fill:#EFF3FF,stroke:#365CF5
    style R fill:#EFF3FF,stroke:#365CF5
```

## Measured: paid agent cost before vs after adaptive routing

Same 3 queries, real TinyFish, one run each (2026-11-01). Cost = provider-metered agent steps × $0.016.

```mermaid
xychart-beta
    title "Paid agent steps per query (lower is better)"
    x-axis ["S24 256GB", "Phone < 50K", "Laptop RTX 4050 < 70K"]
    y-axis "Agent steps" 0 --> 25
    bar [11, 10, 22]
    bar [0, 0, 0]
```

Legacy routing: 6 paid agent runs, 43 steps, **$0.688**, 110–177 s per query. Adaptive routing: 0 runs, **$0.00**, 11–21 s. Full table and caveats (including a laptop price bug found during this test): [Measured A/B](#measured-ab-same-3-queries-real-tinyfish-localhost-2026-11-01).

Live recommendation results after the discovery fixes: **"Best phone under 50K" → 5 verified in-budget phones** (₹39,999–₹48,499), **"Best gaming phone under ₹30K" → 3** (₹26,499–₹29,449), both with **0 paid agent runs**. One sample per query; retailer results vary between runs.

## How it works (workflow)

```mermaid
flowchart LR
    U([User query<br/>or product URL]) --> P[Parse spec<br/>brand, model,<br/>storage, budget]
    P --> S[TinyFish Search<br/>per retailer, India]
    S --> F[TinyFish Fetch<br/>read product pages]
    F --> Q{Price found<br/>on page?}
    Q -- yes --> M[Match engine]
    Q -- "no (JS page)" --> A[TinyFish Web Agent<br/>reads the live page]
    A --> M
    M --> X{Same exact<br/>product?}
    X -- "yes, high confidence" --> R[Ranked offers<br/>+ verification badge]
    X -- "no / unsure" --> E[Excluded list<br/>never ranked cheapest]
    R --> D[Deal recommendation<br/>with caveats]
    R --> H[(Supabase<br/>price observations)]
```

1. **Parse**: the query becomes a structured spec (brand, model, storage, RAM, colour, condition, max price).
2. **Search**: TinyFish Search runs against each supported retailer (`location=IN`, domain-restricted).
3. **Fetch**: TinyFish Fetch reads the product pages (markdown) and the extractor pulls price, MRP, availability and offer text, keeping a short verbatim evidence string.
4. **Agent fallback**: JavaScript-heavy pages with no readable price are opened by a TinyFish Web Agent with a strict output schema (capped per request to protect your credits).
5. **Match**: a strict matcher rejects wrong storage, wrong generation, `Ultra`/`FE`/`Plus` variants and refurbished-vs-new. Uncertain matches are shown separately and excluded from the "cheapest" ranking.
6. **Verify and explain**: every offer carries a badge, and the recommendation lists its caveats (bank-offer conditions, unknown delivery charges, thin evidence).
7. **Remember**: genuinely observed prices are stored in Supabase so history charts and alerts are real.

## Verification levels

| Badge | Meaning |
|---|---|
| `verified` | Price read from the retailer's product page via TinyFish Fetch |
| `agent_verified` | Price read from the live page by a TinyFish Web Agent |
| `snippet_only` | Seen only in a search snippet, not confirmed on the page |
| `unverified` | Could not be confirmed, shown without a price claim |

## Features

| Feature | Needs |
|---|---|
| Universal product search (text, "under ₹X" budgets, pasted product URLs) | `TINYFISH_API_KEY` |
| Live price comparison across Amazon India, Flipkart, Croma, Reliance Digital, Vijay Sales | `TINYFISH_API_KEY` |
| Honest per-retailer status (ok, partial, blocked, no results, error) | `TINYFISH_API_KEY` |
| Strict AI product matching with confidence scores | none (logic) |
| Smart deal recommendation with caveats | `TINYFISH_API_KEY` |
| Smart Basket optimizer (store split, delivery thresholds) | `TINYFISH_API_KEY` |
| AI shopping assistant that triggers real searches | `ANTHROPIC_API_KEY` + `TINYFISH_API_KEY` |
| Price history (7/30/90 days) from real observations | Supabase |
| Watchlist and target-price alerts | Supabase |
| Installable PWA with offline shell and timestamped cache | none |
| Scheduled price refresh endpoint | `CRON_SECRET` + Supabase |

Without server configuration the API returns `503 NOT_CONFIGURED`. It never falls back to sample data.

## Spend less, decide better: purchase cost AND research cost

PricePilot optimizes both what the shopper pays and what the AI web research costs to run.

### TrueCost (`src/lib/engine/ecommerce/truecost.ts`)

`payable = listed price + verified fees - confirmed discounts`, with four honest states:

| State | Meaning |
|---|---|
| `CONFIRMED` | every required charge is known: this is the payable total |
| `LOWER_BOUND` | e.g. shipping not shown: the total is a **minimum**, never treated as ₹0 shipping |
| `CONDITIONAL` | total known, plus card/coupon offers that need an eligibility check at checkout (never deducted, never stacked) |
| `UNKNOWN` | listed price not verified |

"Cheapest Confirmed" is awarded only to a verified, exact-variant, in-stock offer with a fully known total. Otherwise the UI shows "Lowest Listed Price" and "Lowest Known Minimum" separately and says there is no confirmed winner.

### Deal Decision Receipt (`src/lib/receipts/build.ts`)

Built only from the completed comparison (no extra TinyFish calls): product, variant, per-retailer price + verification time + source link, TrueCost status, verdict and reason, evidence quality, limitations, research cost. Copy, download JSON, or native share. Nothing is stored server-side.

### Cost-aware adaptive agent routing (`src/lib/search.ts`, `src/lib/tinyfish.ts`, `src/lib/cost/*`)

`Cache → TinyFish Search → TinyFish Fetch → paid TinyFish Agent only when justified.`

- The Agent runs only for a page whose price Fetch could not read, whose title strongly matches the query, at a relevant retailer that has no verified price yet.
- It **stops early** once 2 retailers have verified, in-budget prices, and says so in the result ("a lower price elsewhere is possible").
- Identical concurrent searches share one in-flight pipeline. Cache keys are normalized but keep every variant token.
- Caches are separate: product discovery (6 h), agent price observations (15 min, shown with their original time and labelled "cached"), product identity (24 h).
- "Re-check prices now" forces a live check (TinyFish Fetch `ttl: 0`).
- Budgets are set by env: `PP_AGENT_MAX_PER_SEARCH` (2), `PP_AGENT_MAX_CONCURRENT` (2), `PP_AGENT_DAILY_MAX_RUNS` (100), `PP_AGENT_DAILY_BUDGET_USD` (2), `PP_AGENT_MAX_DURATION_S` (75), `PP_TARGET_VERIFIED_RETAILERS` (2), `PP_PRICE_TTL_S` (900), `PP_USD_PER_AGENT_STEP` (0.016), `PP_COST_ALERT_USD` (1), and `PP_ROUTING=legacy` for A/B testing. Timeouts bound run time, not money: the daily budget is checked before each run, so one run can overshoot it by its own steps.

**Telemetry.** Every response carries `usage`, which shows the real counts: Search requests, fetched URLs, paid agent runs, the provider-metered `num_of_steps`, cache hits, latency and verified retailers. `GET /api/cost` gives aggregate counters for the server instance; there are no queries, IPs or keys in it. Cost is **calculated** as steps × $0.016 (TinyFish wallet rate card, 2026-11-01; Search and Fetch are $0). It is not a billing record; the actual bill is in the TinyFish dashboard.

### Measured A/B, same 3 queries, real TinyFish (localhost, 2026-11-01)

| Routing | Paid agent runs | Agent steps | Calculated cost | Time per query | Verified retailers (S24 / phone<50k / laptop<70k) |
|---|---|---|---|---|---|
| legacy (before) | 6 | 43 | $0.688 | 110 to 177 s | flipkart / none / amazon + vijay* |
| adaptive (after) | 0 | 0 | $0.00 | 11 to 21 s | amazon + flipkart / none / amazon + vijay* |

\* In both runs the laptop "verified" prices were wrong (₹3,199 = a free-gift value, ₹25,000 = return-policy text). This was found during the A/B and fixed afterwards: retailers whose fetched page has no price now trust only structured prices. The same query re-run after the fix: 2 paid agent runs, 12 steps, $0.192 calculated, and **no verified laptop within ₹70,000**, which is reported honestly. One run per query; retailer search results vary between runs, so treat these as a single sample, not a benchmark average.

Also found and fixed during the sprint: TinyFish began rejecting `description` keys in Agent `output_schema` (HTTP 400). That had silently disabled every Agent fallback; schemas are now sanitized.

## Supported retailers

| Retailer | Discovery | Price extraction |
|---|---|---|
| Amazon India | TinyFish Search | Fetch |
| Flipkart | TinyFish Search | Fetch |
| Croma | TinyFish Search | Web Agent fallback (page is JS-rendered) |
| Reliance Digital | TinyFish Search | Fetch / Web Agent, product-page filtered |
| Vijay Sales | TinyFish Search | Fetch / Web Agent, product-page filtered |

A retailer that cannot be read is reported as unavailable instead of being guessed.

## Tech stack

Next.js 15 (App Router) · TypeScript (strict) · Tailwind CSS 4 · Motion · TanStack Query · Recharts · Zod · Supabase (Postgres + Auth + RLS) · TinyFish Search / Fetch / Agent · Anthropic Claude · PWA (manifest + service worker) · Vercel

## Quick start

```bash
git clone https://github.com/Cod4Nitish/pricepilot-ai.git
cd pricepilot-ai
npm install
cp .env.example .env.local   # then fill in your own values
npm run dev
```

Open http://localhost:3000. `GET /api/health` shows which integrations are configured (booleans only, never secrets).

## Environment variables

| Variable | Scope | Purpose |
|---|---|---|
| `TINYFISH_API_KEY` | server | TinyFish Search / Fetch / Agent |
| `ANTHROPIC_API_KEY` | server | AI shopping assistant |
| `SUPABASE_URL` | server | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | server only | Privileged DB access. Never expose to the client |
| `NEXT_PUBLIC_SUPABASE_URL` | client | Supabase URL for browser auth |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | client | Public anon key (protected by RLS) |
| `CRON_SECRET` | server | Authorises scheduled refresh calls |
| `PP_KEY_SECRET` | server | Encrypts a user's personal TinyFish key cookie (Settings > TinyFish connection). Not in `.env.example` |
| `PP_*` budgets | server | Optional agent cost limits, see [Cost-aware adaptive agent routing](#cost-aware-adaptive-agent-routing-srclibsearchts-srclibtinyfishts-srclibcost) |

Never commit real values. `.env*` files are gitignored.
<!-- TODO: consider adding PP_KEY_SECRET to .env.example. -->

## Supabase setup

1. Create a project at supabase.com.
2. Apply the SQL files in `supabase/migrations/` in filename order (SQL editor, or the CLI):
   ```bash
   npx supabase link --project-ref <your-ref>
   npx supabase db push
   ```
3. Copy the project URL, anon key and service role key into your environment.
4. Confirm Row Level Security is enabled on user tables.

## Install as an app (PWA)

- **Android (Chrome)**: open the site, tap the menu (three dots), then **Install app**.
- **iPhone (Safari)**: tap **Share**, then **Add to Home Screen**, then **Add**.
- **Desktop (Chrome / Edge)**: click the install icon in the address bar, then **Install**.

Offline, the app opens its shell and shows cached data with timestamps. It never presents cached prices as live.

## Security

- API keys are read server-side only and never shipped to the browser.
- User-supplied URLs pass SSRF checks and an allow-list of retailer domains before any automation runs.
- Per-IP rate limiting, request timeouts, retries with backoff, concurrency caps and an agent-run budget protect usage costs.
- Supabase Row Level Security isolates user data.

See [SECURITY.md](SECURITY.md).

## Scripts

| Command | Action |
|---|---|
| `npm run dev` | Dev server |
| `npm run build` / `npm start` | Production build / serve |
| `npm run lint` | Lint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Unit tests (vitest) |
| `npm run icons` | Regenerate PWA icons |

## Project structure

```
src/
  app/                 Next.js pages (shop, search, discover, basket, assistant, saved, watchlist, history, settings)
  app/api/             route handlers (search, shop, basket, assistant, cost, health, cron/refresh, ...)
  lib/                 search pipeline, TinyFish client, extract/match, cost meter, receipts, saved (IndexedDB)
  lib/engine/          e-commerce engine: TrueCost, discounts, ranking, orchestrator
  lib/shop/            category rules (smartphone, laptop, headphones, TV), discovery, decision
supabase/migrations/   database schema
docs/                  API, architecture, deployment, screenshots
```

## Limitations

- Prices come from public pages and can change or be blocked; always confirm at checkout.
- `snippet_only` and `unverified` offers are not confirmed prices.
- Delivery cost appears only when found; otherwise basket totals are marked unknown.
- Bank/card offers are shown as page text with unverified conditions, never as guaranteed discounts.
- Price history starts when tracking starts; nothing is backfilled.
- Retailer pages rarely show shipping, so most totals are `LOWER_BOUND` (minimums), not confirmed totals.
- Croma / Reliance / Vijay Sales prices need the paid Agent and often still cannot be read.
- Cost telemetry is in memory per server instance (resets on cold start); Supabase is not connected yet.
- Budget Rescue (alternatives when nothing fits the budget) is **not implemented**.
- Saved products/reports live in this browser only (IndexedDB); no cross-device sync. The local price monitor exists in code but is not enabled yet.
- Recommendations cover smartphones, laptops, headphones and TVs; other categories (monitors, mice, appliances) return an honest "not supported yet".
- Personal TinyFish key (Settings > TinyFish connection) is stored encrypted in an httpOnly cookie; it needs `PP_KEY_SECRET` on the server.
- Not affiliated with any retailer.

## Roadmap

- [ ] **Quick Commerce Battle**: Blinkit vs Zepto basket comparison by pincode, with live TinyFish agent progress
- [ ] Swiggy Instamart, BigBasket, JioMart (only where access is permitted)
- [ ] More retailers and categories
- [ ] Push notifications for price alerts
- [ ] Browser extension

## Contributing

PRs are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Keep the no-fabrication rule intact.

## License

MIT, see [LICENSE](LICENSE).

<div align="center">

Built with TinyFish web agents for the hackathon.

</div>
