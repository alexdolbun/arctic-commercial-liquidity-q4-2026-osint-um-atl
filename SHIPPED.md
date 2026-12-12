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

## Later pass 2026-12-11 - commercial quality and discovery

- ATL `/arctic-capital`: added China P&I Club (shipowners' mutual P&I insurer, Hongkou/Shanghai), Xu Lirong (chairman), the Seaspan RMB-premium event and the seven-agency shipping-insurance guidance (17 Sep 2026). Roster is now 9 people / 14 orgs / 11 events / 4 ports.
- ATL page code: every roster entry with a UM slug links to its UnicornsMap node (21 links, plus JSON-LD `sameAs`), a 3-question FAQ with FAQPage JSON-LD in all 5 locales, per-locale meta descriptions and a year in the title.
- Verified live: all 5 `/arctic-capital` editions return 200 with the new entries; `sitemap-arctic-capital.xml` stays in `/sitemap-index.xml`, which robots.txt lists.
- UM: no change - the worker cannot be redeployed from this environment (no Cloudflare credentials on this machine); the existing Arctic nodes stay live.

## Not shipped / next

- X post: held pending approval.
- Per-locale full translations of the roster notes on UM: notes stay in English (source-derived), stated on the ATL page in each locale.

## 2026-12-12 additive quality pass (organic search)

- ATL `/arctic-capital` (5 locales): added **China P&I Club** (Hongkou, Shanghai; VERIFIED 80, Shanghai gov + MOT + MOFCOM sources), **Xu Lirong** as chairman (VERIFIED 75, single official source), the **Seaspan RMB P&I premium** event (LIKELY 60, SIMIC) and the **seven-agency shipping-insurance guidance** (VERIFIED 90, MOFCOM + Jiemian).
- ATL page upgrades: per-entity **UM radar cross-links** (21 roster entries now render a link to `unicornsmap.com/radar/<slug>`), a 3-question **FAQ in all 5 locales** with `FAQPage` JSON-LD, `sameAs` in the Article mentions, and a per-locale meta description that names the players instead of a truncated intro.
- Verified live after restart: `/arctic-capital`, `/ru/`, `/zh/`, `/ko/`, `/ja/` all HTTP 200, China P&I Club rendered in each, FAQ JSON-LD present.
- UM side unchanged in this pass: the 21 Arctic nodes are already live (worker `882df9ac-...`) and the UM worker cannot be redeployed from this environment (no Cloudflare credentials present).
