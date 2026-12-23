---
license: cc0-1.0
pretty_name: "Cruise Drink Package & Shore Port DIY Index 2026 (Watchdog Live Dataset)"
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
tags:
  - cruise
  - travel-pricing
  - shore-excursions
  - drink-packages
  - consumer-index
  - living-dataset
size_categories:
  - n<1K
configs:
  - config_name: verified_drinks_and_ports
    data_files:
      - split: train
        path: data.csv
  - config_name: all_10_cruise_lines_audit
    data_files:
      - split: train
        path: companion-all-10-cruise-lines-packages.csv
---

# Cruise Drink Package & Shore Port DIY Index 2026

> **Canonical Calculator:** [CruiseBarMath (cruisebarmath.com)](https://cruisebarmath.com/)  
> **Watchdog Verification Run:** `2026-12-23T16:23:49.659Z` (HTTP `200` on `8/8` cruise & shore-port Watchdog URLs · `0` blocked)  
> **License:** `CC0-1.0` (Public Domain)

## Key Verified Findings (2026-12-23)

- **63% to 93% Shore Excursion Markup Across 10 Global Ports:** Verified 2026 public transit + attraction DIY costs range from **$9/pax in Juneau** (vs $125 ship excursion — **93% savings**) and **€24.40/pax in Santorini** (vs €145 ship excursion — **83% savings**) to **€44/pax in Palma de Mallorca** (vs €135 ship excursion — **67% savings**).
- **Live Seasonal Pricing & Closure Signals (2026-12-23):** Watchdog captured **Dubrovnik Pass winter pricing at €20 (1-Day) / €25 (3-Day) / €30 (7-Day)** (half the €40 summer peak), **Tren de Sóller's winter closure (23 Nov 2026 – 1 Feb 2027)** in Palma de Mallorca, and **Norwegian Cruise Line's `/cruise-deals/more-at-sea` page serving the title `NCL Free at Sea`** with Nov 5, 2025 & Feb 1, 2026 policy dates.
- **5.18 to 7.27 Cocktails/Day Break-Even Before Cabin-Mate Multipliers:** Royal Caribbean's Deluxe Beverage Package (`$78/day` pre-cruise + `18%` gratuity = `$92.04/day`; `$123.90/day` onboard) requires **5.57 cocktails/day** to break even (`$16.52` all-in cocktail), Carnival CHEERS! (`$82.54/day` pre-cruise all-in) requires **5.18 cocktails/day** under a strict **15-drink/24h cap**, MSC Premium Extra (`€74/day` pre-cruise) requires **5.60 cocktails/day** (`€13.22` all-in cocktail), and NCL Standalone Unlimited Open Bar (`$130.80/day` all-in) requires **7.27 cocktails/day** (vs `$30/day` More At Sea promo rate = `1.67 cocktails/day`).

## Part 1 — Watchdog-Monitored Cruise Beverage Packages (10 Verified Tiers · 4 Major Lines)

| Cruise Line & Package | Pre-Cruise All-In | Onboard All-In | Gratuity | Break-Even / Type | Daily Cap | Official Source |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- |
| Royal Caribbean — Refreshment Package | USD 40.12/day | USD 49.56/day | 18% | Non-alcoholic package | No published daily cap | [Official](https://www.royalcaribbean.com/booked/beverage-packages) |
| Royal Caribbean — Deluxe Beverage Package | USD 92.04/day | USD 123.9/day | 18% | 5.57 cocktails/day break-even | No published daily cap | [Official](https://www.royalcaribbean.com/booked/beverage-packages) |
| Carnival Cruise Line — Bottomless Bubbles | USD 11.21/day | USD 11.21/day | 18% | Non-alcoholic package | 15 alcoholic drinks/24h | [Official](https://www.carnival.com/help?topicid=1156) |
| Carnival Cruise Line — CHEERS! Beverage Program | USD 82.54/day | USD 88.44/day | 18% | 5.18 cocktails/day break-even | 15 alcoholic drinks/24h | [Official](https://www.carnival.com/help?topicid=1156) |
| MSC Cruises — Alcohol-Free Package | EUR 28/day | EUR 34/day | 0% | Non-alcoholic package | 15 alcoholic drinks/24h | [Official](https://www.msccruisesusa.com/onboard/dining/drinks-packages) |
| MSC Cruises — MSC Easy Package | EUR 46/day | EUR 52/day | 0% | 3.48 cocktails/day break-even | 15 alcoholic drinks/24h | [Official](https://www.msccruisesusa.com/onboard/dining/drinks-packages) |
| MSC Cruises — MSC Easy Plus Package | EUR 54/day | EUR 61/day | 0% | 4.08 cocktails/day break-even | 15 alcoholic drinks/24h | [Official](https://www.msccruisesusa.com/onboard/dining/drinks-packages) |
| MSC Cruises — MSC Premium Extra | EUR 74/day | EUR 85/day | 0% | 5.6 cocktails/day break-even | 15 alcoholic drinks/24h | [Official](https://www.msccruisesusa.com/onboard/dining/drinks-packages) |
| Norwegian Cruise Line (NCL) — More At Sea Beverage Promo | USD 30/day | USD 30/day | 0% | 1.67 cocktails/day break-even | No published daily cap | [Official](https://www.ncl.com/cruise-deals/more-at-sea) |
| Norwegian Cruise Line (NCL) — Unlimited Open Bar (Standalone) | USD 130.8/day | USD 130.8/day | 20% | 7.27 cocktails/day break-even | No published daily cap | [Official](https://www.ncl.com/cruise-deals/more-at-sea) |

## Part 2 — Verified 2026 Cruise Shore Port DIY vs Guided Tour Benchmarks (10 Ports · `2026-12-23`)

| Cruise Port | DIY Total / Pax | Independent Tour | Ship Excursion | Verified DIY Savings | Return Buffer | Official Primary Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Santorini (Greece) | EUR 24.4 | EUR 92 | EUR 145 | Save 120.6 EUR/pax (83% vs ship excursion) | 120 min return buffer (min 6h in port) | [Official](https://santorinicablecar.gr/price-list/) |
| Civitavecchia (Rome) (Italy) | EUR 34 | EUR 105 | EUR 155 | Save 121 EUR/pax (78% vs ship excursion) | 180 min return buffer (min 8h in port) | [Official](https://civitavecchia.portmobility.it/en/shuttles) |
| Barcelona (Spain) | EUR 36.5 | EUR 88 | EUR 135 | Save 98.5 EUR/pax (73% vs ship excursion) | 75 min return buffer (min 5h in port) | [Official](https://www.portdebarcelona.cat/en/business-and-services/cruise-ships/information-passenger/services/transport-services) |
| Naples (Italy) | EUR 29.6 | EUR 98 | EUR 155 | Save 125.4 EUR/pax (81% vs ship excursion) | 150 min return buffer (min 6.5h in port) | [Official](https://www.eavsrl.it/) |
| Dubrovnik (Croatia) | EUR 40 | EUR 95 | EUR 130 | Save 90 EUR/pax (69% vs ship excursion) | 105 min return buffer (min 4.5h in port) | [Official](https://www.dubrovnikpass.com/) |
| Cozumel (Mexico) | USD 47 | USD 89 | USD 129 | Save 82 USD/pax (64% vs ship excursion) | 75 min return buffer (min 4.5h in port) | [Official](https://cozumelparks.com/chankanaab-park) |
| Nassau (Bahamas) | USD 29 | USD 109 | USD 149 | Save 120 USD/pax (81% vs ship excursion) | 75 min return buffer (min 4h in port) | [Official](https://www.nassauparadiseisland.com/plan-your-trip/getting-around) |
| Juneau, Alaska (United States) | USD 9 | USD 79 | USD 125 | Save 116 USD/pax (93% vs ship excursion) | 90 min return buffer (min 6h in port) | [Official](https://juneaucapitaltransit.org/how-to-ride-to-the-mendenhall-glacier-visitor-center-with-capital-transit/) |
| Kotor (Montenegro) | EUR 29 | EUR 72 | EUR 125 | Save 96 EUR/pax (77% vs ship excursion) | 90 min return buffer (min 4h in port) | [Official](https://www.kotorcablecar.me/plan-your-visit/tickets) |
| Palma de Mallorca (Spain) | EUR 44 | EUR 98 | EUR 135 | Save 91 EUR/pax (67% vs ship excursion) | 105 min return buffer (min 5h in port) | [Official](https://www.emtpalma.cat/) |

## Methodology & Limitations

- **Drink Package Break-Even Math:** All-in daily package price = `base_price × (1 + package_gratuity_pct/100)`. Cocktail break-even divides pre-cruise all-in daily price by the line's audited all-in cocktail price (`alacarte_cocktail × (1 + alacarte_gratuity_pct/100)`). Does not assume sea-day vs port-day consumption drift (modeled interactively on [cruisebarmath.com](https://cruisebarmath.com/)).
- **Shore Port DIY Pricing:** Sum of official port shuttle + public transit + primary attraction admission verified on `2026-12-23` from official port authorities, transit operators, and monument ticketing sites. High-risk tender/distance ports (Santorini, Civitavecchia/Rome) explicitly specify required `returnBufferMinutes` (`120` min).
- **Companion Audit:** `companion-all-10-cruise-lines-packages.csv` preserves all `26` beverage packages across all `10` lines (`AIDA`, `Royal Caribbean`, `Carnival`, `MSC`, `Virgin Voyages`, `NCL`, `Celebrity`, `Costa`, `TUI Mein Schiff`, `P&O UK`, audited `2026-03-15`).

## Quick Start (Python)

```python
import pandas as pd
df = pd.read_csv("data.csv")
print(df[df["record_type"] == "cruise_shore_port_diy"][["entity_name", "primary_price_pre_or_diy", "benchmark_ship_or_alacarte_price", "savings_or_breakeven_metric"]])
```

## Cite This Index

> CruiseBarMath (2026). *Cruise Drink Package & Shore Port DIY Index 2026* (Version 2026.12.23) [Dataset]. CC0-1.0. https://cruisebarmath.com/
