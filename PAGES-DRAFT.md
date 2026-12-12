# Arctic Q4 2026 / Q1 2027 — page drafts for $UM-Radar and $ATL

Status: **SHIPPED 2026-12-11** (see `SHIPPED.md`): ATL `/arctic-capital` live in en/ru/zh/ko/ja; UM worker `882df9ac` carries 21 roster nodes + the NSR 2026 event. X post stays HELD.
Companion data: `ROSTER.json` (entities, labels, confidence, sources).
All labels: `VERIFIED` (multi-source/official), `LIKELY` (two sources or one strong source), `UNVERIFIED` (single weak source or brief-only), `SPECULATIVE`.

---

## 1. Language matrix (decided from the live locale lists)

| Property | Locales available | Priority set for this pack | Gap |
|---|---|---|---|
| UnicornsMap $UM-Radar | en, ru, zh, ja, hi, ar, es, pt, ko, id, tr, vi, th, it, nl, pl, he, kk, de, fr, sv (21) | **en, ru, zh, ko** + de, fr, ja, sv | **Norwegian is not supported on UM** |
| ArcticTradeLanes $ATL | en, ru, zh, ja, ko, el, de, nl, fr, es, it, pt, tr, ar, hi, vi, id, da, fi, sv, nb, is (22) | **en, ru, zh, ko, nb** + fi, sv, ja | none for the brief's priority set |

**Finding for the brief:** the brief asks for NO as a priority language. ATL already ships `nb` (Norwegian Bokmål). UM does not have any Norwegian locale; adding one is a separate UM platform change (locale registry + `I18N_SEO` + translations), not a page-level task. Until then, Norwegian content lives on ATL and UM links to the ATL page as the sister-site dossier.

Other regional languages worth adding when volume justifies it: `fi` (Finland), `sv` (Sweden), `is` (Iceland), `da` (Denmark), `ja` (Japan) — all already in ATL; `ja`, `sv` exist in UM.

## 2. Currency display order

Default per brief (**local first**):

```
RUB → KRW → CNY → EUR → NOK → USD (reference) → USDC (x402 settlement only)
```

Rules:
- Never mix a local figure and a USD figure without labelling both.
- x402 prices stay quoted in USDC (that is the settlement unit); show the local approximation with a rate date, never a hard-coded conversion.
- No FX rate is invented in this draft: the existing site FX endpoints (`/api/radar/fx.json` on UM, `/api/atl-fx` on ATL) remain the only rate source.
- Per-entity override: a Korean entity page leads KRW, a Russian entity page leads RUB, a Chinese entity page leads CNY, a Norwegian page leads NOK.

## 3. UnicornsMap $UM-Radar page drafts

### 3.1 Node schema (matches the existing worker records)

```json
{
  "type": "person|organization|event",
  "slug": "kebab-case",
  "name": "English canonical name",
  "tr": { "ru": {"name": "..."}, "zh": {"name": "..."}, "ko": {"name": "..."} },
  "handle": "",
  "title": "role, org",
  "confidence": "HIGH|MEDIUM|LOW",
  "status": "VERIFIED|LIKELY|UNVERIFIED",
  "img": "",
  "desc": "public-record description, no net-worth or deal claims",
  "city": "city, country",
  "country": "ISO country name",
  "lat": null, "lng": null,
  "x402Price": 4.99,
  "languages": ["en","ru","zh","ko"],
  "currencies": ["RUB","KRW","CNY","EUR","NOK","USD","USDC"],
  "sources": ["https://..."],
  "relations": [ {"name": "slug", "relation": "why", "type": "person|org|event"} ]
}
```

`lat`/`lng` stay `null` for non-Arctic HQs until geocoded with the same Nominatim pipeline used by `/dp-world`; Arctic ports reuse the existing atlas coordinates (section 5).

### 3.2 Node list to create (draft)

People (8): `li-xiaobin`, `fang-yi`, `ke-jin`, `kim-hyun-kyum`, `leonid-mikhelson`, `alexei-likhachev`, `hwang-jong-woo`, `ahn-byung-gil`.
Orgs (13): `sea-legend-line`, `newnew-shipping-line`, `panstar-group`, `novatek`, `rosneft`, `rosatom`, `atomflot`, `korea-ocean-business-corporation`, `kamco`, `vtb`, `sber`, `gazprombank`, `sibirskiy-okean`.
Events (9): the `liquidity_events` array in `ROSTER.json`, each becomes a `/radar/<slug>` node.

Dedupe check (done 2026-12-11 against `um-radar-seo-worker.js`): none of the 30 proposed slugs exists as a standalone node. BUT the worker already contains an `ARCTIC_PANEL_NODES` block with 6 Arctic people (Alexey Chekunkov, Andrey Chibis, Aisen Nikolaev, Artyom Dovlatov, Vladimir Panov, Kirill Dmitriev) and references to Rosatom/Atomflot (in the Vladimir Panov node) and VTB/Sber (relations/financing text). Rule: link the new org nodes to those existing nodes in `relations`; do not create a second person node for anyone already in `ARCTIC_PANEL_NODES`.

### 3.3 Localized names (only where sourced)

| Slug | ru | zh | ko |
|---|---|---|---|
| novatek | ПАО «НОВАТЭК» | 诺瓦泰克 | — |
| rosneft | ПАО «Роснефть» | 俄罗斯石油公司 | — |
| rosatom | Госкорпорация «Росатом» | 俄罗斯国家原子能公司 | — |
| atomflot | ФГУП «Атомфлот» | — | — |
| vtb | ПАО «ВТБ» | — | — |
| sber | ПАО «Сбербанк» | — | — |
| gazprombank | «Газпромбанк» (АО) | — | — |
| newnew-shipping-line | — | 新新海运 | — |
| korea-ocean-business-corporation | — | — | 한국해양진흥공사 |
| kamco | — | — | 한국자산관리공사 |

A dash means **not translated in this draft** rather than machine-translated. The page falls back to the English name, which is the existing UM behaviour. Native review fills the rest.

### 3.4 Example page draft (KOBC)

- URL: `https://unicornsmap.com/radar/korea-ocean-business-corporation` (+ `/ru/`, `/zh/`, `/ko/` variants)
- H1: Korea Ocean Business Corporation (KOBC)
- Lede: "Korean policy financier for shipping and Arctic-capable tonnage. HQ Busan. Operator of the Arctic route support centre under the law effective 17 Dec 2026." [VERIFIED for the law; KOBC eligibility is in the enforcement decree]
- Verified numbers: KRW 50bn KOBC–KAMCO vessel fund (KOBC KRW 30bn, KAMCO KRW 20bn).
- Held back: the KRW 120bn annual programme and President Ahn Byung-gil (UNVERIFIED, no public source found in this pass).
- Currencies: KRW first, then USD, USDC for x402.
- x402: 4.99 USDC unlock for the full dossier (same price as existing nodes).
- Related nodes: `korea-arctic-shipping-act-2026`, `panstar-acro-arctic-roundtrip-2026`, `hanwha-ocean` (existing shipyard).

## 4. ArcticTradeLanes $ATL page drafts

ATL already carries the roster as atlas rows: PanStar programme `ARC-PROG-249`, Sea Legend lane `ARC-LANE-027`, NewNew port/industry `ARC-PORT-132` / `ARC-FAC-391`, the Korea Arctic pilot roadmap `ARC-PROG-180`, the Busan maritime capital zone `ARC-PROG-730`, Novatek and Rosatom rows, Murmansk/Arkhangelsk/Sabetta/Pevek ports. **KOBC has zero rows in the atlas** and is the clearest additive gap.

### 4.1 Additive ATL entries

| Entry | Layer | ID (next free) | Basis | Status |
|---|---|---|---|---|
| Korea Ocean Business Corporation (KOBC) | industry | `ARC-FAC-NEW` | Busan HQ, policy financier, Arctic support-centre operator | VERIFIED |
| KOBC–KAMCO KRW 50bn vessel fund | programs | `ARC-PROG-NEW` | KOBC 30bn + KAMCO 20bn | VERIFIED |
| Korea Arctic Shipping Route Act support centre | programs | `ARC-PROG-NEW` | Effective 17 Dec 2026, PM-chaired committee | VERIFIED |
| PanStar Acro round trip 2026 | programs (update existing `ARC-PROG-249`) | `ARC-PROG-249` | 2,758 TEU, 22 Aug–11 Oct, 737 TEU outbound | VERIFIED |
| Sea Legend Arctic Express 2026 | lanes (update existing `ARC-LANE-027`) | `ARC-LANE-027` | 8 sailings, ~14,000 TEU | VERIFIED |

Rule: update existing rows rather than mint a second row for the same entity; every new row needs `sources` and `confidence` in the same CSV/GeoJSON schema as its layer.

### 4.2 Person pages

ATL already serves `/p/<slug>` (currently 91 Greece speakers). Proposed additive person pages, same template:

`/p/li-xiaobin`, `/p/fang-yi`, `/p/ke-jin`, `/p/kim-hyun-kyum`, `/p/leonid-mikhelson`, `/p/alexei-likhachev`, `/p/hwang-jong-woo` (and `/p/ahn-byung-gil` only if the role is confirmed).

Each page: portrait only if a public, licensed image exists (none collected yet), role/org/city, Person JSON-LD, canonical `/p/<slug>`, cross-link to the UM dossier and the relevant ATL port/programme row. No net-worth, no deal figures, no private contacts.

### 4.3 Language shells

ATL fact pages already localize layer labels in 22 languages. For the new person pages, reuse the same label files (`i18n/labels.{lang}.json`) and add only the new keys, e.g.:

```json
{ "person": { "role": "Role", "org": "Organisation", "city": "City", "dossier": "Full dossier" } }
```

for `en, ru, zh, ko, nb` first, then the remaining 17 locales. No English leakage check: run `node scripts/x402-i18n-qa.mjs --strict-leak` before publish.

## 5. Ports hub (free aggregated layer)

Concept: `PROPOSED https://arctictradelanes.com/ports-hub` (naming to confirm; the existing `/arctic-economic-atlas` and `/dp-world` are the precedents).

- **Free tier:** all 155 port rows already in `public/data/ports.csv` / atlas `ports` layer, searchable, deep-linkable, with UN/LOCODE, ice-class support and coordinates from the existing data. No new port facts invented.
- **Financing match panel:** each port row can show matches to verified financing programmes (KOBC Arctic support centre, KOBC–KAMCO fund, VTB/Sber/Gazprombank rows only when sourced). Match fields: `provider`, `product`, `amount`, `amount_basis`, `confidence`, `source_url`, `rate_date`.
- **Paid tier:** unchanged existing SKUs only (5 USDC route intel, 149 USDC corridor sponsorship, 49 USD/mo enterprise feed). No new price is introduced in this draft.
- **Rule:** an empty match is rendered as "no verified programme" — never a guessed lender or a guessed amount.

## 6. Shared multilingual key pack (draft)

Template keys for both properties, translated only into the five priority locales. These are UI strings, not facts.

| Key | en | ru | zh | ko | nb |
|---|---|---|---|---|---|
| `arctic_roster_title` | Arctic commercial roster | Арктический коммерческий реестр | 北极商业名录 | 북극 상업 명단 | Arktisk næringslivsregister |
| `verified_chip` | Verified public record | Подтверждено публичным источником | 公开记录已核实 | 공개 기록 확인됨 | Verifisert offentlig kilde |
| `unverified_chip` | Needs source | Требует источника | 待核实 | 출처 확인 필요 | Trenger kilde |
| `liquidity_events` | Liquidity events | События ликвидности | 流动性事件 | 유동성 이벤트 | Likviditetshendelser |
| `ports_hub` | Ports hub | Портовый хаб | 港口枢纽 | 항만 허브 | Havneknutepunkt |
| `financing_match` | Financing match | Финансовое соответствие | 融资匹配 | 금융 매칭 | Finansieringsmatch |
| `full_dossier_x402` | Full dossier (x402) | Полное досье (x402) | 完整档案 (x402) | 전체 자료 (x402) | Full dokumentasjon (x402) |
| `source_line` | Source: {url} | Источник: {url} | 来源：{url} | 출처: {url} | Kilde: {url} |

All five columns are draft translations and should be reviewed by a native speaker before shipping.

## 7. Publish gates (must pass before any deploy)

1. Every figure on a page traces to a `sources[]` URL in `ROSTER.json`.
2. No `UNVERIFIED` item renders as fact; it renders as "needs source" or is omitted.
3. Name-collision check (Kim Hyun-kyum vs the figure skater; Li Xiaobin vs other Li Xiaobin) done on every person page.
4. Homepage of both properties returns HTTP 200 after any change.
5. `publish_x=false`; X post stays HELD until explicit approval.
6. Additive only: no existing row, slug, route or price is removed or changed.
