# Progress Log: Chinmay

Read this first at the start of every session, then `Dispatch_Project_Plan.md`.
Same structure as Abhishek's `00_Progress.md` (branch `Abhishek`). The assignment brief and lecture notes are there too and are not repeated here.
Last updated: 28 Dec 2026

## Working rules (set by Chinmay)
1. Read the latest version of the shared team doc "Project Bijli Vibhag Mahavitran" before starting work.
2. Write to the shared doc only when Chinmay asks, and show the draft first.
3. Never push to `main`. All work goes to branch `chinmay`; the team merges later.
4. Use the private GitHub email for commits.
5. Log prompts, checks and errors in `03_AI_Prompt_Log.md`.

The repository is public: no passwords, lecture PDFs, or data that may not be shared.

## Status
- Phase: preparation. No specifications or code yet.
- Deadline: 25 January 2027
- Team: Abhishek, Chinmay, Saakshi. Supply area: Munich.

## Done
- 28 Dec 2026: Drafted `Dispatch_Project_Plan.md`: model logic, 12 modules with acceptance criteria, scenarios, roles, schedule, paper and video outlines. Not yet reviewed by the team.
- 28 Dec 2026: Compared pros and cons of Munich and tested the 2025 data (table below; details in plan section 5).
- 28 Dec 2026: Added progress to Chinmay's status in the shared doc.
- 28 Dec 2026: Created branch `chinmay` and a local block against pushing to `main`.
- 28 Dec 2026: Created these log files and moved the plan into the repository.

## Decisions
- 28 Dec 2026: Supply area is Munich (recorded in the shared doc and in Abhishek's log).
- 28 Dec 2026: Personal files go in the folder `Chinmay/`, so they do not collide with Abhishek's files when branches are merged.

Proposed in the plan, **not yet agreed by the team**: 15-minute time step, price-taker assumption, Streamlit interface, role split.

## Munich data check (28 Dec 2026; files opened and checked, not saved in the repository)

| Data for 2025 | Result | Source |
|---|---|---|
| Grid load, feed-in, losses | 35,040 quarter-hours | swm-infrastruktur.de |
| Day-ahead price | Complete, mean 89.32 EUR/MWh, 573 negative hours | SMARD filter 4169 |
| Load, PV, onshore wind: actual and forecast | Complete for Germany; load and PV also for TenneT | SMARD |
| Imbalance price (reBAP) | 35,040 values, -4,391 to +5,400 EUR/MWh | 50hertz.com, monthly CSV |
| Daily gas price (THE) | Mean approx. 37 EUR/MWh; 353 values read, so a few days need checking | ENGIE PDF of EEX prices |
| CO2 price | 73.86 EUR/t, yearly average | UBA/DEHSt |
| Solar radiation, both DWD Munich stations | **No global radiation values** | opendata.dwd.de |
| Solar radiation, Weihenstephan-Dürnast (05404) | 64 of 52,560 values missing | opendata.dwd.de |
| PVGIS | Offline until 4 January | re.jrc.ec.europa.eu |

### Plant capacity (Bundesnetzagentur list, status 5 Nov 2026, net MW)
Nord Block 2 gas 333 | Süd GuD 2 420 | Süd GuD 1 gas turbines 196 (being rebuilt) | Freimann 105 | waste units 40 | Leitzach pumped storage 92 | Uppenborn hydro 46

## Matches with Abhishek's log
| Topic | Abhishek | Chinmay | Note |
|---|---|---|---|
| Total supply 2025 | 6.79 TWh | 6.74-6.77 TWh | Adding all feed-in including the extra-high-voltage level gives 6.79; counting from the high-voltage level gives 6.74-6.77. Agree on one definition |
| Daily gas price 2025 | Not found yet | Found (ENGIE PDF) | Closes Abhishek's open point after checking the missing days |
| Waste unit output | Approx. 52 MW (412 - 360) | 40 MW net listed | Gross and net figures are probably mixed |
| Old GuD 1 | 269 MW | 196 MW | The list no longer counts the steam turbine, retired in 2024 (79.7 MW net) |
| Efficiencies | GuD 2 approx. 43%, new GuD 1 approx. 54% | No unit values found | Use Abhishek's estimates |

## Open questions
- Must the code be submitted? Ask the professor.
- May wind and solar parks outside the city count as part of the supply portfolio? Ask the professor.
- Should Nord Block 2 count as normal capacity or only as reserve?
- Start date of the new GuD 1.
- Still missing: free intraday prices, hourly heat demand, monthly CO2 prices, efficiency of Nord Block 2.

## Next step
Write the specifications for Munich with the team, before any code.
