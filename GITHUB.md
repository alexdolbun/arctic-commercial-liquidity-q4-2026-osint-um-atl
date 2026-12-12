# GitHub additive entries - plan only (nothing pushed yet)

Answer to brief question 3: there is no single "accelerators" repo. The existing pattern is a dedicated OSINT pack per topic plus the shared conductor registry:

| Repo | What it is | Additive entry proposed here |
|---|---|---|
| `alexdolbun/agentic-swarm-orchestra-conductor` | ASOC conductor: `registry/{platforms,locales,fx-snapshot}.json`, `briefs/um-atl.json` | NEW `briefs/arctic-q4-2026.json` (in this folder as `asoc-brief-arctic-q4-2026.json`). No registry change needed: `ko-KR`, `ru-RU`, `zh-CN`, `no-NO` already exist with KRW/RUB/CNY/NOK. |
| NEW `alexdolbun/arctic-commercial-liquidity-q4-2026-osint-um-atl` | Topic pack for this brief, same shape as `chernogorsky-gok-uae-arctic-osint-2026` / `capital-link-invest-in-greece-2026-osint-um-radar` | `README.md`, `data/ROSTER.json`, `data/arctic_ports_hub.json`, `drafts/PAGES-DRAFT.md`, `drafts/X-POST-DRAFT.md`, `sources/SOURCES.md` |
| `alexdolbun/ArcticTradeLanes-Dataset` (fork of `International-Arctic`) | Open Arctic GIS/OSINT dataset | Only if upstream agrees: KOBC industry row + the two Korea programs rows, in the existing CSV schema. Not pushed by this draft. |

Rules: additive only, no force-push, no history rewrite, no deletion. The new repo is public by default (matches the other OSINT packs); say the word if it should be private.

Ready to execute on confirmation of the repo name/visibility.
