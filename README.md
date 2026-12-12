# Arctic commercial players + liquidity events, Q4 2026 / Q1 2027 (OSINT, UM + ATL)

Sourced OSINT pack for the 2026 Arctic shipping season, published on two properties:

- **UnicornsMap.com `$UM-Radar`** - person, company and event nodes under `/radar`, `/person/<slug>` and `/company/<slug>`, with localized editions (`/ru/`, `/zh/`, `/ko/`).
- **ArcticTradeLanes.com `$ATL`** - `/arctic-capital` (en/ru/zh/ko/ja), a 5-locale capital map with FAQ, confidence labels and a source list.

No private data. Every figure carries a confidence label and at least one public source. An unknown field stays empty instead of being estimated.

## Live pages

| Page | URL |
| --- | --- |
| ATL Arctic capital map (EN) | https://arctictradelanes.com/arctic-capital |
| ATL RU / ZH / KO / JA | https://arctictradelanes.com/ru/arctic-capital · /zh/ · /ko/ · /ja/ |
| ATL season event node | https://unicornsmap.com/radar/nsr-2026-season-results |
| UM people (examples) | https://unicornsmap.com/person/li-xiaobin · /person/leonid-mikhelson · /person/kim-hyun-kyum |
| UM companies (examples) | https://unicornsmap.com/company/novatek · /company/panstar-group · /company/kobc |
| Machine-readable | https://arctictradelanes.com/api/arctic-capital-2026.geojson |

## Roster (ROSTER.json)

- 9 people, 14 organisations, 11 liquidity/policy events, 4 ports.
- Fields: `slug`, `name`, `native`, `um` (UM radar slug), `role`/`type`, `country`, `hq_city`, `languages`, `currencies`, `label` (VERIFIED / LIKELY / UNVERIFIED), `confidence` (0-100), `sources[]`, `notes`.
- Confidence scale: 90-100 multi-source or official record; 70-89 two sources; 40-69 single source; 0-39 speculative.

## Headline verified facts

- **NSR 2026**: 175 transit voyages, 126 vessels, 6.29 Mt transit cargo (+97%), over 41 Mt total cargo by 30 Nov (CHNL / Rosatom).
- **Sea Legend Line**: 8 China-Europe Arctic sailings, about 14,000 TEU; COO Li Xiaobin; CEO Fang Yi.
- **PanStar Group**: PanStar Acro, 2,758 TEU, Busan-Felixstowe-Rotterdam-Gdansk-Busan, 22 Aug-11 Oct 2026, 737 TEU outbound. Chairman appears as Kim Hyun-kyum (name collides with a figure skater and is flagged).
- **KOBC + KAMCO**: KRW 50bn vessel-financing fund (KRW 30bn + 20bn).
- **Korea Arctic Shipping Act**: passed May 2026, effective 17 Dec 2026.
- **China P&I Club**: shipowners' mutual P&I insurer in Shanghai's North Bund cluster; over 104M GT insured (North Bund Forum, Oct 2026); the seven-agency shipping-insurance guidance (17 Sep 2026) names ice-zone risks.
- **Energy**: Vostok Oil first cargo at Bukhta Sever (6 Sep 2026); EU long-term Russian LNG contract ban from 1 Jan 2027.

## Not asserted

- The NewNew Shipping x China P&I container-fleet cover reported for 4 Sep 2026 was not confirmed by a public source in this pass; it is excluded from the roster.
- KRW 120bn KOBC programme, KOBC president Ahn Byung-gil, VTB RUB 800bn Arctic book, Sber / Gazprombank / Chinese-bank figures and the "General Director" title for Ke Jin stay UNVERIFIED and out of page copy where no source exists.
- No attendance, AUM, deal or premium is asserted anywhere.

## X post

`X-POST-DRAFT.md` is **HELD** pending approval. Nothing has been posted.

## Layout

- `ROSTER.json` - the published roster (source of the ATL page and the UM nodes).
- `PAGES-DRAFT.md` - UM node schema + ATL entries, language matrix, currency order.
- `PORTS-HUB.md` - port hub notes.
- `X-POST-DRAFT.md` - held X post text and carousel outline.
- `GITHUB.md` - repo layout notes.
- `SHIPPED.md` - deployment record.
- `asoc-brief-arctic-q4-2026.json` - ASOC swarm brief.

Public sources only. Corrections welcome via https://arctictradelanes.com/contribute.
