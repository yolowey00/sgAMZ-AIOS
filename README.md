# sgAMZ-AIOS

**三君科技 Amazon 商城自适应智能运营系统**
**Sengene Adaptive Intelligent Operation System for Amazon**

> Status: v0.1 draft — architecture and module contracts only.
> Nothing here publishes a listing, changes a price, or spends money.
> First product (pilot): Shuyi salad bowl L245 × H100 mm, E0 carbonized
> nan bamboo, single piece, no spoon/fork/lid — supplier reply pending.

## What this is

An orchestration system, not an automation that touches Seller Central
on its own. Each stage is a separate Lego block (see `modules/`) with a
fixed input → output → evidence contract. Blocks only talk through the
shared evidence ledger.

## First principles

- Profit = (price − platform fees − FBA − landed cost) × volume − returns/ads.
- Sellable = Seller Central test + a written forwarder reply. Forum posts don't count.
- Believable = every claim has an evidence ID with source and date.
- Automatable = only inside boundaries the user approved first.

## Four hard gates (never skipped)

1. No publish without a passed review.
2. No pricing without a profit calculation.
3. No claim without evidence.
4. No Seller Central / ad-budget change without the user's prior approval.

## Modules

| Block | What it does |
|---|---|
| M0 Step 0 | Zero-cost validation: Seller Central test, top-20 count |
| M1 Five gates | Demand → Competitor → Review pain points → Profit → Compliance (any one can veto) |
| M2 Competitor | Three-layer comparison + price anchor |
| M3 Profit | Break-even landed cost, $21 / $24.99 scenarios |
| M4 Compliance | APHIS / Lacey / HTS / FDA / Prop 65, forwarder written reply |
| M5 Supplier | 8-question inquiry, samples, quote |
| M6 Listing | Title, bullets, description, search terms |
| M7 Photo processing | Real-product photos, QC-gated |
| M8 Image generation | AI only for lifestyle / A+ backgrounds, real bowl composited in |
| M9 Publish | Human-approved listing only |
| M10 Ops watch | Sales, ads, reviews, fees — read-only, no auto price change |
| M11 Policy intel | Amazon + import-policy watchlist |
| M12 Independent site | Plan only; default: do not build until the 60-day pilot is reviewed |

Full architecture: `docs/architecture.md` (v0.1, 2026-12-04).

## What is NOT in this repo

- No passwords, API keys, bank accounts, or supplier quote originals.
- No `.mcp.json` with keys. No paid data source.
- No SP-API / Ads API integration yet — that gap is stated, not hidden.

## Quick start

1. Read `docs/architecture.md`.
2. Pick one module, read its `README.md` for its input/output contract.
3. Run it, file the evidence in `evidence/` by ID, and let the next
   block read only that output.
