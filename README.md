# Ocean Freight THC & D&D Benchmarks 2026 — Free Sample Data

Free sample data for logistics practitioners and analysts: **terminal handling charges (THC)** at 10 major container ports and **demurrage & detention (D&D) free time and daily tiers** for 5 major ocean carriers, as published in December 2026.

Excerpted from the free reference pages of **[BtoB-GoGo (btob-gogo.com)](https://btob-gogo.com/)**, a freight benchmark covering **150 carriers, 100 corridors (86 ocean · 7 air · 7 rail) and 30 ports**, published in 7 languages.

- **Pages published:** 2026-12-18 · **Last checked:** 2026-12-17 · **Benchmark as of:** 2026-12-10
- **Sample size:** 10 ports (of 30 in the free THC table) · 5 carriers · 27 D&D tier rows
- **Format:** UTF-8 CSV (comma-separated) plus the Markdown tables below

## Files

| File | Contents | Rows |
| --- | --- | ---: |
| [`data/sample_port_thc_2026.csv`](data/sample_port_thc_2026.csv) | Terminal handling charge (THC) per container, 20ft and 40ft, at 10 major ports | 10 |
| [`data/sample_carrier_dd_2026.csv`](data/sample_carrier_dd_2026.csv) | Free days and daily demurrage & detention tiers for 5 carriers — Korea import & export, ONE Japan import, Maersk US import | 27 |

### CSV columns

`sample_port_thc_2026.csv`: `port`, `country`, `port_code` (UN/LOCODE), `thc_20ft`, `thc_40ft`, `currency`, `effective_date`, `note`, `source`.

`sample_carrier_dd_2026.csv`: `carrier`, `market`, `direction`, `free_days`, `free_days_basis` (`calendar` / `working`), `tier_counting_basis` (`days_from_discharge` / `days_over_free_time`), `tier_from_day`, `tier_to_day` (empty = open-ended), `rate_20ft_per_day`, `rate_40ft_per_day`, `currency`, `effective_date`, `note`.

## Sample: THC at 10 major ports

Per container, as printed by the carrier named in the source column.

| Port | Country | 20ft | 40ft | Currency | Effective | Source |
| --- | --- | ---: | ---: | --- | --- | --- |
| Busan | South Korea | 150,000 | 240,000 | KRW | 2026-07-01 | Hapag-Lloyd Asia THC (Dec 2026); Maersk THC Korea (2026-10-01) |
| Incheon | South Korea | 150,000 | 240,000 | KRW | 2026-07-01 | Hapag-Lloyd Asia THC (Dec 2026) |
| Shanghai | China | 672 | 890 | CNY | 2024-01-15 | Hapag-Lloyd Asia THC (Dec 2026) |
| Ningbo-Zhoushan | China | 673 | 893 | CNY | 2024-01-15 | Hapag-Lloyd Asia THC (Dec 2026) |
| Shenzhen (Yantian) | China | 888 | 1,657 | CNY | 2026-10-01 | Hapag-Lloyd Asia THC (Dec 2026) |
| Hong Kong | Hong Kong | 2,140 | 2,855 | HKD | 2026-07-01 | Hapag-Lloyd Asia THC (Dec 2026) |
| Singapore | Singapore | 300 | 400 | SGD | 2026-07-01 | Hapag-Lloyd Asia THC (Dec 2026); CMA CGM Singapore (2026-01-01) |
| Tokyo | Japan | 35,000 | 52,000 | JPY | 2026-04-01 | Hapag-Lloyd Asia THC (Dec 2026) |
| Los Angeles / Long Beach | United States | 500 | 650 | USD | 2026-10-01 | Hapag-Lloyd N. America THC (2026-10-01); Maersk US/Canada import terminal fees (2026-07-01); PierPass TMF (LA/LB) |
| Rotterdam | Netherlands | 285 | 285 | EUR | 2026-10-01 | Maersk Netherlands THC (2026-10-01) |

Notes:

- **Any size:** the Rotterdam THC (EUR 285) is charged per container for any container size, so the 20ft and 40ft columns carry the same figure.
- **A 2024 effective date** (Shanghai, Ningbo-Zhoushan) is a level the December 2026 tariff still prints — it is not the age of the data.
- **Full table:** the live page lists 30 ports, each with an effective date and source line: [btob-gogo.com/charges](https://btob-gogo.com/charges).

## Sample: demurrage & detention free time and daily tiers

Free days are the days a container may stay before the daily charge starts. **Demurrage** applies while the container is inside the terminal; **detention** applies while it is outside it and not yet returned empty. Your service contract or B/L terms override the published tariff.

### Korea — import (dry, KRW per day, 20ft / 40ft, days counted from discharge)

| Carrier | Free days | Daily ladder (20ft / 40ft) | Effective |
| --- | ---: | --- | --- |
| Maersk | 10 | 11–15: 15,000 / 30,000 → 16–20: 30,000 / 50,000 → 21+: 50,000 / 90,000 | valid from PCD 2024-07-15 |
| Hapag-Lloyd | 10 | 11–15: 15,000 / 30,000 → 16–20: 30,000 / 50,000 → 21+: 50,000 / 90,000 | effective 2025-01-01 (export table of 2026-07-01 identical) |
| OOCL | 12 | 13–19: 15,000 / 30,000 → 20–26: 30,000 / 50,000 → 27+: 45,000 / 85,000 | new tariff from 2026-08-01 |
| COSCO Shipping Lines | 12 | 13–19: 15,000 / 30,000 → 20–26: 30,000 / 50,000 → 27+: 40,000 / 60,000 | effective 2026-03-01 (all Korean ports) |

### Korea — export (dry, KRW per day, 20ft / 40ft, days counted from discharge)

| Carrier | Free days | Daily ladder (20ft / 40ft) | Effective |
| --- | ---: | --- | --- |
| Maersk | 14 | 15–21: 15,000 / 30,000 → 22+: 30,000 / 50,000 | valid from PCD 2024-07-15 |
| Hapag-Lloyd | 14 | 15–21: 15,000 / 30,000 → 22+: 30,000 / 50,000 | effective 2025-01-01 (export table of 2026-07-01 identical) |
| OOCL | 14 | 15–19: 15,000 / 30,000 → 20+: 30,000 / 50,000 | new tariff from 2026-08-01 |
| COSCO Shipping Lines | 14 | 15–21: 15,000 / 30,000 → 22+: 30,000 / 50,000 | effective 2026-03-01 (all Korean ports) |

### ONE — Japan import (dry, reefer-as-dry and tank; JPY per container per day)

| Days over free time | 20ft | 40ft / 45ft |
| --- | ---: | ---: |
| 1–4 (Tier 1) | 5,500 | 8,200 |
| 5–9 (Tier 2) | 13,100 | 19,800 |
| 10–14 (Tier 3) | 21,900 | 32,900 |
| 15+ (Tier 4) | 33,000 | 49,300 |

Free time: **6 working days**. Source: ONE Japan notice of 2 March 2026, in force from 2026-04-01.

### Maersk — US import (working-day basis, USD per day, same for 20ft and 40ft)

| Days after discharge | Per day |
| --- | ---: |
| 5–8 | $300 |
| 9–13 | $345 |
| 14+ | $395 |

Free time: **4 working days**. Source: Maersk US import demurrage tariff, effective 2026-06-20.

This sample covers 5 carriers; the live page also carries T.S. Lines (Japan) and other markets: [btob-gogo.com/charges](https://btob-gogo.com/charges).

### Running totals — what demurrage adds up to (40ft, computed from the published tables)

| Carrier · market | Day 7 | Day 14 | Day 21 | Day 30 |
| --- | ---: | ---: | ---: | ---: |
| Maersk · Korea import | ₩0 | ₩120,000 | ₩490,000 | ₩1,300,000 |
| Hapag-Lloyd · Korea import | ₩0 | ₩120,000 | ₩490,000 | ₩1,300,000 |
| OOCL · Korea import | ₩0 | ₩60,000 | ₩310,000 | ₩900,000 |
| COSCO Shipping Lines · Korea import | ₩0 | ₩60,000 | ₩310,000 | ₩800,000 |
| Maersk · Korea export | ₩0 | ₩0 | ₩210,000 | ₩660,000 |
| Hapag-Lloyd · Korea export | ₩0 | ₩0 | ₩210,000 | ₩660,000 |
| OOCL · Korea export | ₩0 | ₩0 | ₩250,000 | ₩700,000 |
| COSCO Shipping Lines · Korea export | ₩0 | ₩0 | ₩210,000 | ₩660,000 |
| Maersk · US import | $900 | $3,320 | $6,085 | $9,640 |

Arithmetic on the published tariff tables — not a quotation. Count your own days with the free running-total calculator on [btob-gogo.com/charges](https://btob-gogo.com/charges).

## Sample: what one 40ft really costs — Busan → Los Angeles

From the free landed-cost breakdown page: [btob-gogo.com/cost/sea-busan-los-angeles](https://btob-gogo.com/cost/sea-busan-los-angeles) (published 2026-12-18, last checked 2026-12-17).

| Line | Amount | Basis |
| --- | ---: | --- |
| Ocean freight | $7,143 | Benchmark per 40ft, range $6,429–$7,857 (±10%), KCCI published route, 2026-12-10. 12–15 days port to port. |
| THC at Busan (origin) | $182 | ₩240,000 per 40ft, Hapag-Lloyd Korea row in force from 2026-07-01 (Maersk prints ₩220,000 from 2026-10-01). Dollar figure is the site's conversion. |
| THC at Los Angeles (destination) | $650 | Hapag-Lloyd North America table, effective 2026-10-01: $500 per 20ft, $650 per 40ft. |
| PierPass at Los Angeles / Long Beach | $81.26 | $40.63 per TEU, charged on top of THC; a 40ft counts as 2 TEU. |
| Demurrage — Maersk US import | $0 / $1,200 / $3,320 | 4 working days free, then $300, $345 and $395 per day by tier (effective 2026-06-20). Days: 4 / 8 / 14 working days after discharge. |
| Merchandise processing fee (MPF) | $173.20 | 0.3464% of entered value; minimum $34.58, maximum $670.86 from 2026-10-01 (CBP Dec. 26-14, 91 FR 48398). Example entered value: $50,000. |
| Documentation, B/L and handling fees | not published | No published amount was found. Ask for each line in the quote; shown as $0 in the totals. |
| Harbor maintenance fee (HMF) | not published | A separate ocean-cargo fee set by law. Its rate was not read from an official page for this edition. Your broker's entry bill lists it. |
| Customs duty and add-on tariffs | by HTS code | Entered value × the rate for the HTS code. CBP's Korea page says most Korean industrial and consumer goods enter duty free under the free trade agreement when origin is certified. Check the HTS line for your goods. |

**Totals for the same container** (excluding documentation, HMF and duty):

| Pickup | Total |
| --- | ---: |
| Inside free time (4 working days) | $8,229.46 |
| Working day 8 | $9,429.46 |
| Working day 14 | $11,549.46 |

## Free tools and full data on btob-gogo.com

| Page | What it gives you |
| --- | --- |
| [btob-gogo.com/charges](https://btob-gogo.com/charges) | THC at 30 ports, D&D free time and daily tiers by carrier, and a running-total calculator (free) |
| [btob-gogo.com/stats](https://btob-gogo.com/stats) | 100-corridor freight benchmark as of 2026-12-10 — 86 ocean lanes per 40ft, 7 air lanes per kg, 7 China–Europe rail corridors — with error bands and basis grades (free to cite, CC BY 4.0 for the aggregate tables) |
| [btob-gogo.com/cost/sea-busan-los-angeles](https://btob-gogo.com/cost/sea-busan-los-angeles) | Landed-cost calculator for one 40ft container — change freight, entered value, duty rate, documentation and pickup day (free) |
| [btob-gogo.com/carriers/maersk](https://btob-gogo.com/carriers/maersk) · [hapag-lloyd](https://btob-gogo.com/carriers/hapag-lloyd) · [oocl](https://btob-gogo.com/carriers/oocl) · [cosco-shipping-lines](https://btob-gogo.com/carriers/cosco-shipping-lines) · [one-ocean-network-express](https://btob-gogo.com/carriers/one-ocean-network-express) | Carrier profiles with each carrier's published D&D ladder and free-time cockpit (free) |
| [btob-gogo.com/dossier](https://btob-gogo.com/dossier) | Paid 2026 Freight Intelligence Dossier — full 30-port THC set, 17-sheet master workbook, per-corridor tier quotes (Basic and Premium editions) |
| [btob-gogo.com/license](https://btob-gogo.com/license) | Data licence and citation terms |

**Scale of the full dataset:** 150 carriers · 100 corridors (86 ocean · 7 air · 7 rail) · 30 ports · 7 languages.

## How to read this sample

- **THC is per container** as printed by the carrier named in the source column. Some quotes fold THC into the ocean rate and some bill it as a separate line — ask for it listed and compare it against the table.
- **Free days and counting rules differ by carrier and market:** calendar days for Korea, working days for ONE Japan and Maersk US. The clock start rule and the B/L terms matter more than the count. Where a carrier has published no tariff, it is shown as unpublished and is not filled in from another carrier.
- **Demurrage is not detention.** Demurrage accrues inside the terminal; detention once the box is outside and not yet returned empty. Terminal storage is a separate clock billed by the terminal (on the Maersk Korea page, free terminal storage at Busan is 4 days, so storage starts before demurrage does).
- **Effective dates matter.** Check the tariff version in force on the billing date.
- **Not a quotation.** Every figure is a published reference, not a booking rate. Confirm with the carrier and its written quotation before contracting.

## Citation

If you use these tables, carry the source, the effective date and this link:

```
BtoB-GoGo (MMS Consulting Group — Freight Desk (Korea)), "2026 THC and Demurrage & Detention sample data",
published 2026-12-18, last checked 2026-12-17 — https://btob-gogo.com/charges
```

The aggregate benchmark tables on btob-gogo.com/stats are free to cite under CC BY 4.0 with the as-of date and a link; the full citation terms are at [btob-gogo.com/license](https://btob-gogo.com/license). The paid dossier is licensed separately and is not redistributed here.

## Disclaimer

This repository is a small excerpt of publicly available reference pages, provided for information only. It is not a quotation, a booking rate, or legal, customs or financial advice. Rates, tariffs and regulation change; confirm with the carrier, terminal or a licensed customs broker before contracting. Carrier names and trademarks belong to their owners and appear for information only. BtoB-GoGo is independent of the carriers listed and is not a freight broker or forwarder.

---

MMS Consulting Group — Freight Desk (Korea) · support@btob-gogo.com
