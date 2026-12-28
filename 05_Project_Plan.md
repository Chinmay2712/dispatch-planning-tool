# Project Plan: Dispatch Planning Tool, Munich 2025

**Status: PROPOSED on 28 Dec 2026. Not yet agreed by the team.**
Deadline: 25 January 2027. Planned submission: 24 January 2027.

This plan is based on Chinmay's `Dispatch_Project_Plan.md` (branch `chinmay`, folder `Chinmay/`). That file stays the reference for equations, modelling choices, legal notes, and paper and video outlines. Where the two differ, section 8 lists the change.
Requirement IDs (A1, B1, ...) are defined in `01_Assignment_Brief.md`. Input data is in `04_Munich_Data.md`.

## 1. Decisions

Answers given by Abhishek on 28 Dec 2026. Chinmay and Saakshi still have to confirm.

| ID | Decision | Answer | Status |
|---|---|---|---|
| D1 | Time step, year, interface | 15 minutes, 2025, Streamlit app on top of a separate Python package | Decided |
| D2 | Wind (city has only 5 MW) | Contracts with wind parks outside the city, with an on/off switch. Size still open; 10% of demand would need roughly 425 MW | Decided, confirm with professor |
| D3 | Old GuD1, 196 MW gas turbines | Include it, with an on/off switch | Decided, confirm with professor |
| D4 | Definition of demand | 6.74 TWh including grid losses, peak 1,129 MW (`04_Munich_Data.md`, section 1) | Decided |
| D5 | AI models | One AI builds, a different one reviews. Which two is still open | Decided in principle |
| D6 | Roles | Section 3 is only a suggestion | Later |
| D7 | Shared folder structure and team branch | Section 7 is only a suggestion | Later, before coding starts |

## 2. Schedule

| Dates | Work | Done when | Status |
|---|---|---|---|
| 28-30 Dec | Decisions D1-D7; email the professor | Decisions written down | [ ] |
| 30 Dec - 3 Jan | Overall specification, module interfaces, detailed specs F1-F6; save the raw data | **M1:** specs approved by the team | [ ] |
| 3-6 Jan | Build and test F1-F6 | Demand and merit order charts pass their checks | [ ] |
| 5-6 Jan | Detailed specs F7-F12 | Approved before any of them is coded | [ ] |
| 7-10 Jan | Build F7-F9 and a simple F11 | **M2:** the full year runs from start to end | [ ] |
| 11-13 Jan | F10, full F11, F12 | **M3:** all features finished | [ ] |
| 14-17 Jan | Peer review, robustness tests, benchmark, fixes | **M4:** code frozen on 17 Jan | [ ] |
| 18-20 Jan | Paper, slides, video script, screencasts | Paper draft within 3 pages | [ ] |
| 21-23 Jan | Record and edit video; final check | Same numbers in tool, paper and video | [ ] |
| 24 Jan | Submit | **M5:** submitted | [ ] |

**If M2 slips past 10 January, cut in this order:** optional features, battery optimisation (use a simple rule), dashboard polish.
**Never cut:** verification, imbalance, the four required scenario types.

## 3. Roles (suggestion)

| Person | Builds | Reviews | Review angle |
|---|---|---|---|
| Abhishek | F1-F4 | Chinmay's modules | Data quality |
| Chinmay | F5-F8 | Saakshi's modules | Technical |
| Saakshi | F9-F12 | Abhishek's modules | Economics, usability |

- F9-F12 come last and have the least spare time, so Saakshi should write those specs early.
- Everyone must be able to explain the whole tool in the video and the exam.

## 4. Modules

| ID | Module | Main result | Key check | Requirements |
|---|---|---|---|---|
| F1 | Data import | Clean 15-minute tables | 35,040 steps; gaps reported, never silently filled | A2, A3 |
| F2 | Demand | Load in MW | Yearly energy within 0.1% of the source; seasons, weekdays and day pattern visible | A1, A4 |
| F3 | Solar: household roofs and solar parks | Available MW | Zero at night; yearly yield within 10% of the city's figure | A5, A6 |
| F4 | Wind | Available MW | Follows the power curve; plausible full load hours | A5, A6 |
| F5 | Gas, waste, geothermal, hydro, pumped storage | Available MW, marginal cost, minimum output from heat | Outages respected; cost equals hand calculation | A5, A6 |
| F6 | Merit order | Sorted plant list and chart | Always ascending; unavailable plants excluded | A7, A8 |
| F7 | Contracts and day-ahead, make or buy | Schedule, dispatch chart, volumes bought and sold | Balance closes; contract price does not change dispatch | A7-A11 |
| F8 | Intraday | Adjusted schedule and cost | No change if the forecast does not change | A9, A10 |
| F9 | Imbalance and balancing energy | MW, MWh and cost per step | Zero with a perfect forecast; sign correct in a hand-made case | A10, A13, A14 |
| F10 | Scenarios | Changed inputs | Only the intended inputs change | S1-S4 |
| F11 | Economics | Yearly result per plant | Plants add up to the portfolio total | A12 |
| F12 | Dashboard | Charts, key figures, export | Shown values equal exported values | A8 |

The legal part (A15, EnWG) is not a module. See section 5a.
Tolerances are proposals and are fixed in the specifications.

## 5. Scenarios

| ID | Scenario | Change | Requirement |
|---|---|---|---|
| S0 | Normal year | None | S1 |
| S1a | Planned demand peak | +15% for 4 winter evening hours, known the day before | S2 |
| S1b | Unplanned demand peak | Same peak, not in the forecast | S2 |
| S2 | Low solar on a summer day | Actual solar 70% below forecast | S3 |
| S3 | Future | Electric cars, batteries, more renewables, new GuD1 | S4 |

S1a against S1b shows the difference between planned dispatch and balancing energy: same load, different information.
The scenario IDs come from Chinmay's plan and differ from the brief's S1-S4. The last column links them.

## 5a. The EnWG note (requirement A15)

The EnWG (Energiewirtschaftsgesetz) is Germany's main energy law. The assignment wants the tool's assumptions to respect it. It does not want a legal analysis.
**Task:** write about one page: each rule in one simple sentence, and where it appears in the tool. A short version goes into the paper and the video. Owner: open (D6).

| Rule | In simple words | In the tool |
|---|---|---|
| Section 1 and 2 | Supply must be as secure, affordable and climate-friendly as possible; energy companies must contribute to this | Demand is covered in every step (F7) |
| Section 1a | Prices form freely on the market; everyone should keep to their own schedule | Market prices, also negative ones (F7, F8) |
| Section 6 | The grid operator must be independent from selling and producing power | The tool acts as supplier and plant owner, not as grid operator |
| Sections 12 and 13 | The transmission grid operator keeps the whole system stable | Only the grid operator activates balancing energy (F9) |
| Section 20 (1a) | Every supplier needs a balancing group (Bilanzkreis), in which supply and use must match. Its manager pays for deviations | Imbalance and its cost (F9) |
| Section 22 | Grid operators must buy balancing energy in a fair, market-based way | Explanation of balancing energy prices (F9) |
| Section 42c | Neighbours may share renewable power | Example of a peer-to-peer contract (F7); assumption for 2025 |

Source: https://www.gesetze-im-internet.de/enwg_2005/ (read on 28 Dec 2026). The law was last changed on 21 Dec 2026, so always give the access date.

## 6. Working method for every module

1. Write the specification: purpose, inputs, outputs, assumptions, limitations, acceptance criteria (B1).
2. Write tests and hand-calculated examples before prompting (B3).
3. Write the prompt from the approved specification and save it (B2).
4. Run the tests; compare with official data (B3, B4).
5. A teammate who did not build the module reviews it (B5).
6. Decide what is valid, fix, and test again (B6).
7. Log the cycle on the same day, including errors.

The final check against all requirements covers B7. Aim for at least three well-documented real errors; 13 are already logged in `03_AI_Prompt_Log.md`.

**Deliverables**
- [ ] C1 Video, 10-12 minutes, all presenters visible, speaking time shared
- [ ] C2 IEEE-style paper, max. 3 pages
- [ ] Python tool, plus code and logs if the professor wants them

## 7. Shared repository (proposal for D7)

| Folder or file | Content |
|---|---|
| `src/`, `tests/`, `app.py` | Code |
| `config/` | Plants, contracts, scenarios. All assumptions go here, not in the code |
| `data/` | Input files and a source list |
| `docs/specs/` | One specification per module |
| `docs/logs/` | Progress, prompts, tests, reviews |
| `paper/`, `video/` | Deliverables |

- Each person works on their own branch. Changes reach the shared branch through a pull request that a teammate has reviewed.
- The repository is public according to Chinmay's log: no lecture PDFs, no passwords, and check the licence before adding raw data.

## 8. Changes compared with Chinmay's plan

| Topic | Chinmay's plan | This plan | Reason |
|---|---|---|---|
| Specifications | All 12 by 2 January | F1-F6 by 3 January, F7-F12 by 6 January | 12 specs over New Year is too tight |
| F5 | Thermal plants and CHP | Also geothermal, hydro and pumped storage | Renewable thermal plants are required (A5) |
| Intraday prices | Gap, replaced by a spread | Hourly ID3 prices for all of 2025 | Found at Energy-Charts |
| CO2 price | Yearly average | Auction price for every day | Same source |
| GuD2 and old GuD1 efficiency | 43% and 32% | Up to 47.1% and approx. 30% | GuD2 has new turbines; old GuD1 lost its steam turbine |
| Nord Block 2 efficiency | Missing | 38.3% (2019, on coal); value on gas still open | City council study |
| Heat demand | Profile from temperature | Same, now with heat split by source for 2021-2023 | SWM environmental statement |

Taken over from Chinmay: balancing energy prices (reBAP, 35,040 values, 50Hertz) and forecast against actual values (SMARD). Both were missing in our data.

## 9. Questions for the professor

1. Must the code and AI logs be submitted?
2. May wind and solar parks outside the city count towards the supply portfolio?
3. Is a simplified heat model for the CHP plants acceptable?
4. Do references count towards the 3-page limit?
5. May we include the old GuD1 gas turbines? They are officially listed as operating, but the plant is being replaced.

## 10. Main risks

| Risk | Response |
|---|---|
| Full year not running by 10 January | Build the simple version first; use the cut list in section 2 |
| One person falls behind | Short check-in every two days; F9-F12 specs early |
| Professor says no to outside wind parks | Keep them as a separate, switchable contract |
| AI code looks right but is wrong | Tests first, official totals, review by someone else |
| Heat demand is only modelled | State it as a limitation and test how much it changes the result |
| Evidence missing at the end | Log on the same day |
