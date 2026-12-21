# Awesome Shopping Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, vendor-neutral directory of cross-border Chinese marketplace shopping agents (Taobao, Tmall, Weidian, 1688), operational status notices, shipping estimators, open datasets, browser extensions, and developer tools.

> **Verification & Transparency**: Operational status and recharge exchange-rate (FX) spreads are snapshots verified on **2026-12-20** against public read-only data published by [QCRadar](https://qcradar.com/). Always confirm live carrier quotes and fee schedules directly before placing orders.

## Contents

- [Active Shopping Agents](#active-shopping-agents)
- [Status Notices — Inactive or Paused Agents](#status-notices--inactive-or-paused-agents)
- [Transparency Tools & Calculators](#transparency-tools--calculators)
- [Open Datasets & Benchmarks](#open-datasets--benchmarks)
- [Browser Extensions & Developer Tools](#browser-extensions--developer-tools)
- [Methodology & Caveats](#methodology--caveats)

---

## Active Shopping Agents

Selected active agents verified as accepting orders as of `2026-12-20` (grouped by public directory tier and observed FX recharge spread):

### Tier 1 Platforms

- **[Sugargoo](https://qcradar.com/sugargoo-spreadsheet)** — Established platform (`FX +0.31%` observed spread), 100-day storage, 11-country freight routes.
- **[CSSBuy](https://qcradar.com/cssbuy-spreadsheet)** — Long-running agent (`FX +0.50%` observed spread), supports Taobao/Weidian/1688 and broad EU/US parcel lines.
- **[KakoBuy](https://qcradar.com/kakobuy-spreadsheet)** — High-throughput fulfillment (`FX +8.46%` observed spread; `59.6%` 20-day QC turnaround rate, `P50 = 5 days`).
- **[Superbuy](https://qcradar.com/superbuy-spreadsheet)** — 13-year veteran platform (`FX +8.58%` observed spread), broad payment methods and parcel lines.
- **[OopBuy](https://qcradar.com/oopbuy-spreadsheet)** — Popular European & global corridors (`FX +12.13%` observed spread; `P50` warehouse QC turnaround `3 days`).
- **[LitBuy](https://qcradar.com/litbuy-spreadsheet)** — Major multi-corridor agent (`FX +18.00%` observed spread).

### Tier 2 & Low-FX Emerging Agents

- **[Boonbuy](https://qcradar.com/boonbuy-spreadsheet)** — Verified profile with live shipping snapshots and QC catalog (`FX +15.08%` observed spread).
- **[GTBuy](https://qcradar.com/gtbuy-spreadsheet)** — Active shopping agent (`23.0%` 20-day QC turnaround, `P50 = 4 days`; `FX +12.13%` observed spread).
- **[LoongBuy](https://qcradar.com/loongbuy-spreadsheet)** — Verified profile & fulfillment index archive reference (`FX +7.05%` observed spread).
- **[Fansbuy](https://qcradar.com/fansbuy-spreadsheet)** — Low recharge FX markup (`+1.26%` observed spread).
- **[HUBBUY](https://qcradar.com/hubbuy-spreadsheet)** — 300-day storage window (`FX +6.96%` observed spread).
- **[FishGoo](https://qcradar.com/fishgoo-spreadsheet)** — Low FX spread (`+7.27%`) and competitive US/UK/SA weight-tier freight quotes.
- **[Fsbuy](https://qcradar.com/fsbuy-spreadsheet)** — Competitive light-parcel US/CA/SA quotes (`FX +8.31%` observed spread).
- **[Lovegobuy](https://qcradar.com/lovegobuy-spreadsheet)** — Active QC feed (`FX +9.30%` observed spread).
- **[MyCNBox](https://qcradar.com/mycnbox-spreadsheet)** — Multi-line shipping (`FX +10.19%` observed spread).
- **[USFans](https://qcradar.com/usfans-spreadsheet)** — High 20-day QC turnaround (`51.5%`, `FX +11.66%` observed spread).
- **[JoyAGoo](https://qcradar.com/joyagoo-spreadsheet)** — Active multi-platform agent (`FX +12.20%` observed spread).
- **[RizzitGO](https://qcradar.com/rizzitgo-spreadsheet)** — Active QC source & voucher packs (`FX +13.59%` observed spread).
- **[Hipobuy](https://qcradar.com/hipobuy-spreadsheet)** — Global parcel corridors (`FX +16.13%` observed spread).
- **[iTaoBuy](https://qcradar.com/itaobuy-spreadsheet)** — Active shopping agent (`FX +18.10%` observed spread).

Full directory of 30+ active agents: [qcradar.com/spreadsheet](https://qcradar.com/spreadsheet)

---

## Status Notices — Inactive or Paused Agents

Neutral operational status records (kept for historical link resolution and shipping/QC archival reference):

- **LoloBuy** — Purchasing currently disabled (`isPurchasable = false` as of `2026-12-20`); historical profile remains at [qcradar.com/lolobuy-spreadsheet](https://qcradar.com/lolobuy-spreadsheet).
- **Hoobuy** — Purchasing paused (`isPurchasable = false` as of `2026-12-07`); upstream host unreachable across global probes since `2026-11-04`.
- **CNFans** — Inactive (`isPurchasable = false`); domain offline in DNS probes since late `2026-11`.
- **TigBuy** — Inactive (`isPurchasable = false`); origin returning gateway errors in `2026-11`/`2026-12` checks.
- **Mulebuy** — Defunct / purchasing disabled.
- **ACBuy / AllChinaBuy** — Defunct / purchasing disabled.

---

## Transparency Tools & Calculators

- **[Haul Planner & Volumetric Weight Calculator](https://qcradar.com/haul-planner)** — Multi-item parcel planner comparing actual vs. volumetric weight across 36 categories.
- **[Verified Agent Spreadsheet Index](https://qcradar.github.io/agent-spreadsheet-directory.html)** — Open methodology index linking to verified agent profiles on QCRadar.
- **[Shopping Agent Link Converter](https://qcradar.com/link-converter)** — Strip referral parameters to clean raw Weidian/Taobao/1688 URLs, convert across 40+ agents (including legacy Pandabuy recovery), and bulk-export CSV.
- **[QCRadar QC Photo Finder](https://qcradar.com/qc)** — Search community-indexed warehouse inspection (QC) photos by Taobao, Weidian, 1688, or shopping-agent link with preserved original agent watermarks.
- **[International Shipping Cost Estimator](https://qcradar.com/shipping-cost)** — Compare real carrier quotes across 11 destination countries (`US`, `GB`, `DE`, `FR`, `IT`, `ES`, `NL`, `BE`, `PL`, `CA`, `SA`) and weight buckets.
- **[Total Landed Cost & FX Markup Comparison](https://qcradar.com/cheapest-shopping-agent)** — Side-by-side comparison combining recharge FX spreads, service fees, and freight rates.
- **[Agent Fulfillment Index](https://qcradar.com/agent-fulfillment)** — Rolling 20-day post-purchase QC turnaround rates and P50/P80 lead times.
- **[Active Agent Coupons](https://qcradar.com/coupons)** — Verified new-user shipping voucher packs.
- **[Cross-Border Parcel Tracker](https://qcradar.com/track)** — Multi-carrier parcel milestone lookup.

---

## Open Datasets & Benchmarks

- **[Zenodo Archive (DOI: `10.5281/zenodo.24944148`)](https://zenodo.org/records/24944148)** — Citable monthly CSV snapshots of 20-day fulfillment turnaround and 11-country freight quotes (`CC BY 4.0`).
- **[Kaggle Dataset](https://www.kaggle.com/datasets/qcradar/shopping-agent-fulfillment-and-shipping-benchmarks)** — Public tabular benchmark dataset (`CC BY 4.0`).
- **[Hugging Face Dataset](https://huggingface.co/datasets/qcradar/shopping-agent-benchmarks)** — Public `shopping-agent-benchmarks` dataset repository (`CC BY 4.0`).
- **[GitHub Reproducible Export Scripts](https://github.com/qcradar/shopping-agent-benchmarks)** — Zero-dependency Node.js export pipeline.
- **[Open Methodology Specifications](https://qcradar.github.io/open-benchmarks.html)** — Detailed mathematical formulas, cohort boundaries, and FX probe definitions.

---

## Browser Extensions & Developer Tools

- **QCRadar QC Finder Extension** — Inline warehouse QC counts and shipping estimates directly on Taobao, Weidian, 1688, and 40+ agent pages:
  - [Chrome Web Store](https://chromewebstore.google.com/detail/qcradar-qc-finder-%E2%80%94-qc-ph/enoklfaobjnbgmjpkofcpfkdkcfpenne)
  - [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/qcradar-qc-finder-%E2%80%94-qc-ph/nimijaiopcjkgdaandemhachfngonapa)
  - [Firefox Add-ons (AMO)](https://addons.mozilla.org/en-US/firefox/addon/qcradar-qc-finder/)
- **[qcradar-mcp-server](https://github.com/qcradar/qcradar-mcp-server)** — Read-only Model Context Protocol (MCP) server for AI assistants (`parse_china_shopping_link`, `compare_shopping_agents`, `estimate_international_shipping`, `get_agent_fulfillment_index`, `get_agent_coupons`).
- **[china-shopping-link-parser](https://github.com/qcradar/china-shopping-link-parser)** — Zero-dependency MIT JavaScript/ESM parser normalizing Taobao, Tmall, Weidian, 1688, and wrapped agent URLs.

---

## Methodology & Caveats

- Fulfillment benchmarks reflect observed eligible outbound product referrals that produced a new warehouse QC inspection batch within 20 days, not every private order placed on an agent platform.
- Recharge FX spreads are measured by automated probes comparing quoted USD/CNY rates against spot mid-market rates; freight quotes represent standard weight-tier snapshots before volumetric surcharges or coupons.

## License

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

This curated list is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
