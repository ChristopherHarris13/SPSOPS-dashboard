# PokéTracker — Pokémon TCG Collection App: Product & Technical Plan

A mobile-first app to **search** any Pokémon card, **scan** your own cards with the camera, see **raw and graded prices** (PSA/BGS/CGC), and **log and track** your collection's value over time.

---

## 1. Core Features (MVP → v2)

### MVP (Phase 1–3)
1. **Card Search & Browse**
   - Search by name, set, card number, rarity, artist, type.
   - Set browser (all sets from Base Set → current, with logos and release dates).
   - Card detail page: hi-res image, set info, rarity, variants (holo, reverse holo, 1st edition), and current market prices.

2. **Card Scanning**
   - Point the camera at a card → identify the exact card + set + variant.
   - Works on singles in sleeves/toploaders (glare tolerance).
   - Fallback: manual search if confidence is low, with top-3 candidate matches to pick from.

3. **Pricing (raw + graded)**
   - Raw (ungraded) market price: TCGplayer (US) and Cardmarket (EU) price points — market, low, mid, high, by variant.
   - Graded prices: PSA 10/9/8, BGS 9.5, CGC 9.5/10 estimates from sold-listing data.
   - "Should I grade this?" helper: raw price vs PSA 9/10 spread minus grading fees.

4. **Collection Logging**
   - Add from search or scan in one tap; set quantity, variant, condition (NM/LP/MP/HP/DMG), grade if graded, purchase price, purchase date, notes, photo of your actual copy.
   - Organize into folders/binders (e.g., "Binder 1", "Slabs", "For Sale").
   - Wishlist / chase-list with price alerts (v2).

5. **Portfolio Tracking**
   - Total collection value, cost basis, gain/loss ($ and %).
   - Value-over-time chart (daily snapshot job).
   - Top movers, most valuable cards, breakdown by set / rarity / graded vs raw.

### v2 (Phase 4+)
- Price alerts (push notification when a card crosses a threshold).
- CSV/Excel import & export.
- Bulk scan mode (scan a stack card-after-card without leaving the camera).
- Centering/pre-grade estimator from the scan (stretch goal).
- Sharing: public read-only binder link.
- Multi-user trade valuation ("my stack vs your stack").

---

## 2. Data & API Strategy

### Card catalog (the "which card is this" database)
| Option | Notes |
|---|---|
| **Pokémon TCG API (pokemontcg.io)** — recommended | Free, ~20k+ cards, all sets, images, and embedded TCGplayer + Cardmarket price snapshots. API key is free; rate limits are generous. |
| TCGdex API | Free, multilingual alternative; good fallback. |

Plan: nightly sync of the full catalog into our own database (cards, sets, images cached to our storage/CDN). Owning a local copy makes search fast, enables offline mode, and insulates us from upstream rate limits/outages.

### Raw prices
- **pokemontcg.io** embeds TCGplayer (`prices.holofoil.market` etc.) and Cardmarket (`trendPrice`, `averageSellPrice`) — good enough for MVP, refreshed daily by our sync job.
- Later/optionally: direct **TCGplayer API** (requires partner approval) for fresher data, and **PriceCharting API** (paid, ~$10/mo tier) which also covers graded.

### Graded prices (PSA/BGS/CGC)
No free first-party API. Options, in order of practicality:
1. **PriceCharting API** (paid, cheap): returns ungraded + Grade 7/8/9/9.5/PSA 10 prices per card. Easiest legitimate source — recommended for MVP graded pricing.
2. **eBay Marketplace Insights / Browse API**: query sold/completed listings for `"<card> <set> PSA 10"` and compute a trimmed median. More work (title parsing), but first-party data. Good v2 upgrade.
3. PSA's own APIs cover cert verification & pop reports (useful for the "verify cert #" feature), not prices.

### Card recognition (scanning)
| Option | Trade-off |
|---|---|
| **Ximilar Card Identification API** — recommended for MVP | Purpose-built for TCG card ID (incl. Pokémon), returns card + set + confidence. Paid per-call, but removes months of CV work. |
| Self-hosted: perceptual hash / embedding match | Compute image embeddings (e.g., CLIP or a small fine-tuned CNN) for all ~20k card images, index in a vector DB (pgvector), match the phone photo after perspective-correction. Free at runtime, most control — but real engineering effort (glare, sleeves, holo patterns). Good v2 cost-reduction project. |
| On-device ML (TFLite/Core ML) | Best UX (instant, offline) but hardest; only after self-hosted pipeline is proven. |

MVP approach: client does card **detection/cropping** (find the card rectangle, perspective-correct), server calls Ximilar → maps result to our catalog ID. Architecture keeps recognition behind our own `/scan` endpoint so we can swap Ximilar for the self-hosted matcher later with zero client changes.

---

## 3. Recommended Stack

**Mobile-first is non-negotiable** (scanning = camera). Recommendation: **React Native (Expo)** — one codebase for iOS + Android, first-class camera (`expo-camera` / VisionCamera), OTA updates, and we can ship a companion web app later from largely shared code.

| Layer | Choice | Why |
|---|---|---|
| Mobile app | React Native + Expo, TypeScript | Camera, cross-platform, fast iteration |
| State/data | TanStack Query + Zustand | Server cache + light local state |
| Backend | Node.js (NestJS or Fastify), TypeScript | Shared types with the app end-to-end |
| Database | PostgreSQL (+ `pg_trgm` for fuzzy search, `pgvector` later for image matching) | One DB covers search, portfolio, and future vector matching |
| Auth | Supabase Auth or Clerk (email + Apple/Google sign-in) | Don't build auth |
| Storage/CDN | S3-compatible + CDN for card images and user photos | Fast image loads |
| Jobs | Scheduled workers (catalog sync nightly, price snapshot daily, alert evaluation) | BullMQ or platform cron |
| Hosting | Supabase/Railway/Fly.io for MVP | Cheap, simple, scales enough |

*(Alternative considered: Supabase-only backend with edge functions — viable and even cheaper for MVP; the plan's API design works either way.)*

## 4. Data Model (core tables)

```
sets            (id, name, series, release_date, printed_total, logo_url, symbol_url)
cards           (id, set_id, number, name, supertype, subtypes[], rarity, artist,
                 image_small, image_large, tcgplayer_id, cardmarket_id, search_tsv)
card_variants   (id, card_id, variant)          -- normal | holo | reverse_holo | 1st_ed | ...
price_snapshots (id, card_id, variant, source, captured_at,
                 market, low, mid, high, currency)             -- daily, append-only
graded_prices   (id, card_id, grader, grade, price, sample_size, captured_at)

users           (id, email, display_name, created_at)
collections     (id, user_id, name, kind)       -- binder | slabs | wishlist | for_sale
collection_items(id, collection_id, card_id, variant, quantity,
                 condition, grader NULL, grade NULL, cert_number NULL,
                 purchase_price, purchase_date, notes, user_photo_url, added_at)
portfolio_snapshots (id, user_id, captured_at, total_value, total_cost)  -- daily
scans           (id, user_id, image_url, matched_card_id, confidence, created_at)
```

Key decisions:
- **Append-only price snapshots** → value-over-time charts come free.
- **Variant is first-class** (a Base Set Charizard holo vs. shadowless is a different asset).
- An item's current value = latest snapshot for (card, variant), or `graded_prices` row when `grade` is set.

## 5. API Surface (v1)

```
GET  /sets                       GET  /sets/:id/cards
GET  /cards?q=&set=&rarity=...   GET  /cards/:id            (incl. current prices)
GET  /cards/:id/price-history    GET  /cards/:id/graded-prices
POST /scan                       (image upload → {card, variant, confidence, alternates[]})
GET/POST/PATCH/DELETE /collections and /collections/:id/items
GET  /portfolio/summary          GET  /portfolio/history
POST /alerts   (v2)
```

## 6. Build Phases

**Phase 0 — Foundations (week 1)**: Repo/monorepo scaffold (`apps/mobile`, `apps/api`, `packages/shared`), CI, Postgres, auth, pokemontcg.io sync job pulling all sets/cards/prices.

**Phase 1 — Search & card detail (weeks 2–3)**: Fuzzy search endpoint + UI, set browser, card detail with raw prices. *Milestone: find any card and see its price.*

**Phase 2 — Collection & portfolio (weeks 3–5)**: Collections CRUD, add-to-collection flow with variant/condition/purchase info, portfolio summary + daily snapshots + chart. *Milestone: log your binder and watch its value.*

**Phase 3 — Scanning (weeks 5–7)**: Camera screen with card-edge detection and auto-capture, `/scan` endpoint via Ximilar, confirm-or-pick-alternate UI, one-tap "add scanned card". *Milestone: scan a card in hand → priced and logged in under 10 seconds.*

**Phase 4 — Graded layer (weeks 7–8)**: PriceCharting integration for PSA/BGS/CGC price points, grade fields on items, cert-number lookup (PSA cert verification), "should I grade it?" calculator.

**Phase 5 — Polish & v2**: price alerts, CSV import/export, bulk scan, public binder sharing, self-hosted recognition to cut Ximilar costs.

## 7. Costs, Risks, Legal

- **Running costs (MVP)**: hosting ~$10–25/mo; PriceCharting ~$10/mo; Ximilar pay-per-scan (est. $0.01–0.05/scan — cache aggressively, dedupe repeat scans). pokemontcg.io is free.
- **Risks**: pokemontcg.io is community-run (mitigate: local catalog copy + TCGdex fallback); scan accuracy on holo/glare (mitigate: capture guidance UI, alternates picker, manual fallback); graded price thinness on low-pop cards (show sample size, fall back to multiplier heuristics).
- **Legal**: Pokémon IP — this is a fan-made collection tool; don't use official logos/branding in the app identity, include the standard "not affiliated with Nintendo/Creatures/GAMEFREAK/TPCi" disclaimer (as pokemontcg.io itself does). Card images served under the same fair-use posture as existing collection apps; revisit before any commercial launch.

## 8. Success Criteria for MVP

1. Search any English-language card and see its current market price by variant.
2. Scan a physical card and get the right match ≥90% of the time on the first try.
3. Log 100+ cards into binders with condition/variant/cost basis.
4. See total collection value, gain/loss, and a value-over-time chart with graded items priced at their grade.
