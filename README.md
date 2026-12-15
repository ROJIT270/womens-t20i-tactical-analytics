# Women's T20I Tactical Phase Analytics (2024–2026)

Interactive Tableau dashboard analyzing **1,139 decisive Women's T20 International matches** (267,156 regulation deliveries across 88 national teams and 62 host countries) to quantify which innings phases separate winning from losing performances when defending versus chasing.

**Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/rojit.khadgi/viz/INDIVIDUAL_DATA_VISUALIZATION/Dashboard1)

![Final Dashboard](assets/dashboard_final.jpg)

## Key Analytical Findings
* **Middle-Over Acceleration Drives Wins:** Winners outscore losers by **+2.21 RPO** in the Middle Overs (7.11 vs. 4.88 RPO defending; 7.12 vs. 4.70 RPO chasing).
* **1st-Innings Win Bias:** Defending sides win **53.4%** of decisive matches (144.8 vs. 99.7 average cumulative runs).
* **Powerplay Chase Survival:** Winning chasers lose **1.17 wickets** in the Powerplay compared to **2.18 wickets** for losing chasers.
* **Death-Over Dismissal Shift:** Run-out dismissals spike in Overs 16–20 (21.33% for losers vs. 19.50% for winners).

## Dashboard Architecture & Design
* **5 Coordinated Views:** Phase Divergence Grouped Bar Chart, Faceted 20-Over Dual-Axis Scoring Worm, 88-Team Efficiency Quadrant Scatter Plot, 62-Country Proportional Symbol Map, and 100% Stacked Dismissal Breakdown.
* **Accessibility:** Designed with the Okabe–Ito Color Universal Design palette (`#0072B2`, `#D55E00`, `#009E73`, `#56B4E9`, `#E69F00`, `#64748B`), verified for WCAG 2.1 AA contrast and deuteranopia/protanopia legibility.
* **Core Calculations:** `FIXED` LOD expressions for exact legal-ball True RPO (excluding wides/no-balls from ball denominators) and `RUNNING_SUM` table calculations for over-by-over cumulative trajectories.

## Design Process
| Low-Fidelity Wireframe | High-Fidelity Annotated Mockup |
| :---: | :---: |
| ![Wireframe](assets/wireframe_low_fi.png) | ![Mockup](assets/mockup_high_fi.png) |

![Color-Vision Deficiency Verification](assets/palette_cvd_proof.png)

## Data Source & License Attribution
Ball-by-ball match data sourced from [Cricsheet.org](https://cricsheet.org/) (`t20s_female_json.zip`, last updated 24 Oct 2026) under the **Open Data Commons Attribution License (ODC-By v1.0)**.
