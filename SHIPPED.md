# SHIPPED 2026-12-11 18:25 UTC

The Q4 2026 Arctic pack is online on both properties. X post remains HELD (`X-POST-DRAFT.md`).

## ArcticTradeLanes.com (ATL)

- `https://arctictradelanes.com/arctic-capital` (EN) + `/ru/`, `/zh/`, `/ko/`, `/ja/` editions, hreflang cluster with x-default.
- Source: `data/arctic-capital-2026.json` (= this pack's `ROSTER.json`), page module `src/pages/arcticCapital.ts`.
- Content: NSR 2026 scoreboard, 13 org cards in 3 sections, 8 people, 9 liquidity events, 4 ports, confidence labels, source list, JSON-LD (Article + Organization/Person mentions).
- Commercial ladder: 5 USDC route run (x402 pay), 149 USDC corridor sponsor, 49 USD/mo enterprise feed, people-map listing, contribute, join.
- Discovery: `/sitemap-arctic-capital.xml` in the sitemap index, `llms.txt` entry, home CTA band (5 locales), OG card `public/og/atl-arctic-capital-2026.jpg`.
- Machine-readable: `/api/arctic-capital-2026.geojson` (port pins only).
- Deploy: `update_user_service svc_UpoHDo9rDHs`; verified live 200 for all 5 editions, sitemap, geojson and home.

## UnicornsMap.com (UM)

- 21 nodes additive in `ARCTIC_PANEL_NODES` (`um-radar-seo-worker.js`), worker `882df9ac-7d99-4002-87e7-904e1449bb12`:
  - 8 people: `/person/<slug>`
  - 13 orgs: `/company/<slug>`
  - 1 event: `/radar/nsr-2026-season-results`
- Every node carries its sources, a confidence label and native names only where sourced. Coordinates only for documented HQ cities.
- Verified after deploy: homepage 200 (people 1,216 -> 1,224), event page 200 with title, localized pages 200 (`/zh/person/li-xiaobin`, `/ru/company/novatek`).

## 2026-12-12 quality pass (live, organic search)

- ATL `/arctic-capital` (5 locales): added **China P&I Club** (Hongkou, Shanghai; VERIFIED 80, Shanghai gov + MOT + MOFCOM sources), **Xu Lirong** as chairman (VERIFIED 75, single official source), the **Seaspan RMB P&I premium** event (LIKELY 60, SIMIC) and the **seven-agency shipping-insurance guidance** (VERIFIED 90, MOFCOM + Jiemian). Roster now 9 people / 14 orgs / 11 events / 4 ports.
- ATL page upgrades: **UM radar cross-links** on every roster entry that has a UM slug (21, plus `sameAs` in JSON-LD), a 3-question **FAQ in all 5 locales** with `FAQPage` JSON-LD, per-locale meta descriptions that name the players, and a year in the title.
- QA: `/arctic-capital` and `/ru/`, `/zh/`, `/ko/`, `/ja/` all HTTP 200; China P&I Club rendered in each; JSON-LD parses (Article + FAQPage); sitemap, sitemap index, GeoJSON and home 200.
- Discovery: IndexNow key served at `https://arctictradelanes.com/b8c0f3816d58413f8d9922ee23d360e6.txt`; the 5 arctic-capital URLs submitted 2026-12-12 to api.indexnow.org (200) and yandex.com/indexnow (200, success:true).
- Git: site commit `554852df3` pushed to International-Arctic/Arctic-Trade-Lanes; pack repo `alexdolbun/arctic-commercial-liquidity-q4-2026-osint-um-atl` holds this pack.
- Deploy: `update_user_service svc_UpoHDo9rDHs` (ATL). UM unchanged: the 21 Arctic nodes are already live (worker `882df9ac-...`) and the UM worker cannot be redeployed from this environment (no Cloudflare credentials present).

## Not shipped / next

- X post: held pending approval (`X-POST-DRAFT.md`).
- Per-locale full translations of the roster notes on UM: notes stay in English (source-derived), stated on the ATL page in each locale.
## 2026-12-12 quality pass (live, organic search)

- ATL `/arctic-capital` (5 locales): added **China P&I Club** (Hongkou, Shanghai; VERIFIED 80, Shanghai gov + MOT + MOFCOM sources), **Xu Lirong** as chairman (VERIFIED 75, single official source), the **Seaspan RMB P&I premium** event (LIKELY 60, SIMIC) and the **seven-agency shipping-insurance guidance** (VERIFIED 90, MOFCOM + Jiemian). Roster is now 9 people / 14 orgs / 11 events / 4 ports.
- ATL page upgrades: **UM radar cross-links** on 21 roster entries (plus `sameAs` in the Article mentions), a 3-question **FAQ in all 5 locales** with `FAQPage` JSON-LD, per-locale meta descriptions that name the players, and a year in the title.
- QA after restart: all 5 editions HTTP 200; Article + FAQPage JSON-LD parse on every locale; no undefined strings; sitemap, sitemap index, GeoJSON and home 200.
- IndexNow: ATL key served at `/b8c0f3816d58413f8d9922ee23d360e6.txt`; 5 arctic-capital URLs submitted to api.indexnow.org and yandex.com (accepted, 2xx).
- Git: site commit `554852df3` pushed to International-Arctic/Arctic-Trade-Lanes; pack repo `alexdolbun/arctic-commercial-liquidity-q4-2026-osint-um-atl` updated.
- UM side unchanged in this pass: the 21 Arctic nodes are already live (worker `882df9ac-...`); the UM worker cannot be redeployed from this environment (no Cloudflare credentials present).

## Not shipped / next

- X post: held pending approval (`X-POST-DRAFT.md`).
- Per-locale full translations of the roster notes on UM: notes stay in English (source-derived), stated on the ATL page in each locale.
