# Module 8 final presentation: Big Data (Group 02)

Group 02's final presentation for Module 8 at Inteli. The project turns the Army's public health spending data into figures the Military Regions can trust. The presentation includes a browsable copy of the DataApp, built on the project's Automated Data Cube.

- **Partner:** Southeastern Military Command, for the Army Health System
- **Pilot:** 2nd and 5th Military Regions, with 65 executing units
- **Data:** copy of the cube with data up to June 2026

## Outline

| Page | Content |
| --- | --- |
| Purpose | Who we are, the partner and the scope of the pilot |
| The problem | No common pipeline turns the Army's public health spending data into reliable management information |
| Our solution | One repeatable path from the raw files to the manager's screen |
| Why now | Digital transformation: from manual reports to automated data, new data every month, growth from 2 to 12 Military Regions |
| Impact | Estimate of about R$572K a year in staff time in the pilot (assumes 15 hours a month per unit, not yet validated) |
| Final architecture | From the partner's package to the screen |
| Proposed price | R$129.1K to build; an optional R$27.3K for 12 months of maintenance (208 hours, 4 h a week, on the Army’s servers) |
| Five business drivers | How the ten business questions are grouped |
| Demo: what every level gets | Amount paid and change, health coverage (BQ-04), commitment to payment (BQ-07), source of each number |
| Demo: national, regional and local views | What is specific to each level: the other eight business questions |
| Module journey | What was delivered in each of the five sprints |
| Team | Group members |

## Architecture

```
Partner package ──► Convert ──► Object storage ──► Transform ──────► Warehouse
(150 monthly files) to Parquet  RustFS, versioned  clean, filter,    ClickHouse
                                                   reconcile             │
                                                                         ▼
Managers ◄── DataApp ◄────── App copy ◄────── Data cube (4 dimensions) ◄─┘
             API + web views  fast table

Orchestration: Prefect
```

The Central Bank's price indices are downloaded by a script, outside the pipeline run. Amounts are shown in reais of December 2025 (IPCA).

## Business questions answered in the demo

| Demo part | Who | What it decides | Questions |
| --- | --- | --- | --- |
| 1. What every level gets | Everyone | | BQ-04, BQ-07 |
| 2. National view | National planner | Reallocate between regions, follow payment delays | BQ-05, BQ-06 |
| 3. Regional view | Regional manager | Adjust resources, choose which unit to ask | BQ-01, BQ-02, BQ-10 |
| 4. Local view | Hospital administrator | Control the unit's own execution | BQ-08, BQ-03, BQ-09 |

By business driver:

| Driver | Questions |
| --- | --- |
| 1. Know what is health | BQ-04: How much of the spending is health? |
| 2. See where spending changes | BQ-01: Where and when did spending change? · BQ-02: Where is health spending concentrated? |
| 3. Compare on the same basis | BQ-03: How does a unit compare with similar units? · BQ-05: How do the two regions compare? |
| 4. Follow the money to payment | BQ-06: How large are the carried-over payables? · BQ-07: How is the budget executed by stage? · BQ-08: What does the unit spend by stage? |
| 5. Trace and negotiate | BQ-09: What concentrates the unit's spending? · BQ-10: Does a value need to be examined? |

## Team

- Alessandra Nascimento Santos Sena
- Alexis Roland Jacques Tentenier-Marionneau
- Evie Monique Farfra-Jallet
- Guilherme Hassenpflug
- Isiah Yankel Maxime Mawoulawé Perelman
- Luana de Jesus Lima
- Pedro Henrique de Lima Castro
- Romain Matias Nunes
