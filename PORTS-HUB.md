# Arctic ports hub - concept draft (free aggregated hub + financing matches)

Status: DRAFT. No route created, no atlas change, no deploy.
Property: ArcticTradeLanes.com $ATL (Arctic data), cross-linked from UnicornsMap $UM-Radar where a person or institution node exists.

## 1. Product concept
A free, aggregated Arctic ports hub: every port row ATL already holds (155 at the 2026-12-11 manifest), searchable and mapped, plus a "financing match" panel that connects a port or operator profile to real, sourced programmes. Free at the directory level; paid only at the existing SKUs (route intel, corridor sponsorship, enterprise feed).

Why it is additive: it reuses `public/data/atlas.4326.geojson` (layer `ports`) and the existing i18n labels. No new dataset, no new runtime dependency, no paid basemap.

## 2. Page shape
Route: `/ports` + `/{lc}/ports` in the 22 ATL locales (hreflang matrix), canonical `https://arctictradelanes.com/ports`.

Sections:
1. **Port index** - table of all port rows: name, country, UN/LOCODE, ice-class support, berths, depth, operator, source confidence. Every figure is an existing atlas value; empty stays empty.
2. **Map** - MapLibre GL JS + OpenFreeMap (`tiles.openfreemap.org/styles/dark`), init once, clustered port source, feature-state hover, OSM attribution always visible.
3. **Financing match panel** - filter by country / fleet type / role:
   - `provider`, `product`, `instrument`, `amount` (only when sourced), `eligibility`, `confidence`, `source`, `status`.
4. **Corridor intel** - x402 gate for the paid route-intel layer.
5. **Contribute** - existing `/contribute` intake for corrections.

## 3. Financing match registry (only sourced rows are published)

| provider | product | amount | eligibility | confidence | status | source |
|---|---|---|---|---|---|---|
| KOBC + KAMCO | vessel fund (maritime-capital region) | KRW 50bn (KOBC 30bn + KAMCO 20bn) | Korean shipping companies, credit rating BBB+ or lower | 85 | VERIFIED | hellenicshippingnews.com |
| KOBC | ice-class vessel support (annual programme) | KRW 120bn reported (LTV up to 90%) | ice-class vessel owners | 20 | UNVERIFIED - do not publish | brief only |
| Korea government | Arctic shipping support centre (Act, effective 2026-12-17) | enabling assistance, no amount announced | operators, logistics, shipbuilding, research | 95 | VERIFIED | en.portnews.ru |
| Sber | Arc7 dry-bulk fleet financing partnership | not disclosed | AZRF resident project | 45 | ATLAS ROW ONLY | ARC-PROG-719 |
| VTB | Arctic loan book | RUB 800bn reported | n/a | 10 | UNVERIFIED - do not publish | brief only |
| Gazprombank | Arctic book | n/a | n/a | 10 | UNVERIFIED - do not publish | brief only |
| Chinese banks | Arctic LNG 2 support | n/a | n/a | 10 | UNVERIFIED - do not publish | brief only |

Rule: the panel shows only VERIFIED or clearly-labelled ATLAS ROW entries. Unverified figures are listed in this draft for the owner, never on the page.

## 4. Banking products taxonomy (no invented terms)
- **Vessel acquisition finance** (policy lender, commercial bank)
- **Ice-class newbuild export credit** (ECA / policy bank)
- **Working capital / trade finance** (commercial bank)
- **x402 micro-payment** for per-request route intelligence (5 USDC run)

No interest rate, tenor, spread or guarantee percentage is published unless a provider publishes it.

## 5. Data contract
```json
{
  "match_id": "fin-kobc-kamco-vessel-fund-2026",
  "provider_slugs": ["kobc", "kamco"],
  "product": "vessel fund",
  "instrument": "equity / lease",
  "amount_local": { "value": 50000000000, "currency": "KRW" },
  "eligibility": "Korean shipping companies rated BBB+ or lower",
  "confidence": 85,
  "status": "VERIFIED",
  "sources": ["https://www.hellenicshippingnews.com/kobc-and-kamco-to-set-up-50-billion-won-fund-for-korean-ship-financing"],
  "valid_from": "2026-12",
  "disclaimer": "Public information, not financial advice."
}
```

## 6. SEO / OG
- Title: `Arctic Ports Hub - 155 ports in the Arctic atlas + financing matches | ArcticTradeLanes`
- JSON-LD: `Dataset` for the port index, `ItemList` for matches, `BreadcrumbList`.
- OG card 1200x630 rendered from the live map (existing `atl-og-card.py` pattern).
- Sitemap: `/sitemap-ports.xml` in the existing index.

## 7. Languages
ATL 22 locales. Port and provider names stay in their native script; UI strings go through `i18n/labels.{lang}.json`. Norwegian (`nb`) is first-class here (unlike on UnicornsMap).

## 8. Monetization
Free hub. Paid: 5 USDC route-intel run (x402), 149 USDC/30d corridor sponsorship, 49 USD/mo enterprise feed, dataset licence. No new SKU and no new price.

## 9. Build order (when approved)
1. Draft `/ports` route reading the existing ports layer (read-only).
2. Add the financing match JSON with only VERIFIED rows.
3. i18n keys for 22 locales.
4. Local QA: 320/430/768/1024/1728 widths, scrollWidth == viewport, map attribution visible.
5. `node --check` + serve, homepage stays 200, no existing slug changes.
