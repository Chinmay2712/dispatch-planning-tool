# Progress Log: Dispatch Planning Tool Assignment

Read this first at the start of every session. Then read `01_Assignment_Brief.md`, `02_Lecture_Notes.md` when lecture facts are needed, `04_Munich_Data.md` for input data, and `05_Project_Plan.md` for schedule, roles and modules.
Last updated: 28 Dec 2026

## Working rules (set by the user)
1. Do not write any code without the user's permission.
2. Do not create any file without the user's permission.
3. Keep this progress file up to date and read it at the start.
4. Log prompts, checks and errors in `03_AI_Prompt_Log.md` (added 28 Dec 2026).
5. Commits and pull requests carry only the student's name: no AI co-author line and no AI mention in the message (added 28 Dec 2026).

More rules may be added later.

## Status
- Phase: preparation. No specifications or code yet.
- Deadline: 25 January 2027
- Team: 3 students. Supply area: Munich (decided 28 Dec 2026). Main data gaps closed 28 Dec 2026; rest listed under "Still open".

## Done
- 22 Dec 2026: Read the assignment and the 3 lecture PDFs; all are readable.
- 22 Dec 2026: Created `01_Assignment_Brief.md` (requirements checklist) and `02_Lecture_Notes.md` (condensed lectures).
- 28 Dec 2026: Filled in Abhishek's status fields in the shared team doc "Project Bijli Vibhag Mahavitran" (https://claude.ai/artifact/6RzBBeeJ4nG4guh3ZVUKmX) from this file.
- 28 Dec 2026: Created `04_Munich_Data.md` (prices, weather, plants, solar, wind, heat for 2025, with sources).
- 28 Dec 2026: Read Chinmay's plan and created `05_Project_Plan.md` from it (proposed, not yet agreed by the team). Saakshi's branch had no work yet.

## Decisions
- 28 Dec 2026: **Supply area is Munich** (Abhishek, final). The area comparisons below are kept as evidence; their "NOT decided" labels and rankings are superseded.
- 28 Dec 2026: **The team will work through GitHub** (Abhishek). Repository created by Chinmay: https://github.com/Chinmay2712/dispatch-planning-tool. Abhishek works on branch `Abhishek`; the PDFs are not pushed.
- 28 Dec 2026: Decisions D1 to D5 answered by Abhishek (D4: demand is 6.74 TWh; D5: which two AIs is still open); D6 and D7 later. Details in `05_Project_Plan.md`, section 1. D2 and D3 to be confirmed with the professor.

## Open questions
- Supply area: ANSWERED, Munich (28 Dec 2026). Earlier notes: needs at least approx. 5,000 GWh per year. Cologne, Hamburg and Munich were mentioned as candidates, not yet compared.
  - Group idea: Freiburg. City alone is too small: ~975 GWh in 2022 (Klimabilanz Freiburg, Table 4).
  - Region Südlicher Oberrhein would pass: Freiburg + Emmendingen + Breisgau-Hochschwarzwald ~2,749 GWh (2018, Energiebilanz Region Freiburg 2.0) + Ortenaukreis ~3,300 GWh (2017, district report) = ~6,050 GWh. Mixed years; needs checking against newer data.
  - Weak point: local generation only ~1,500 GWh, few large controllable plants, so heavy market purchases. Not decided.
- Must the code be submitted? Ask the professor.

### Supply area research (22 Dec 2026, Claude's ranking, team has NOT decided)
| Rank | Area | Size | Load data | Main weakness |
|---|---|---|---|---|
| 1 | Berlin | 12.3 TWh (2024), peak 2,060 MW (2025) | 15-min CSV 2011-2025 + feed-in per voltage level, stromnetz.berlin | Almost no wind or solar parks inside the city |
| 2 | Baden-Württemberg (TransnetBW zone) | approx. 66 TWh (derived) | SMARD, per control area, incl. generation by type | Large; ask professor if acceptable |
| 3 | Munich | approx. 6-7 TWh (estimate), peak approx. 1,050 MW | 15-min ZIP, 2025 (+ 2026 monthly), swm-infrastruktur.de | Gas-dominated; one full year |
| 4 | Cologne (RheinNetz area) | 7.3 TWh (2024) | XLSX 2025, rheinnetz.de | Gas-dominated; grid area larger than city |
| 5 | Hamburg | 10.8 TWh (2024) | Not found in search; check | Local generation only approx. 20% |
| 6 | Frankfurt | approx. 6.5 TWh (2024) | Not checked | Data centres; plants not checked |
| 7 | Südlicher Oberrhein (Freiburg) | approx. 6 TWh, old mixed data | No single load curve found | Few large plants |

- Not verified: the files themselves were not downloaded or opened, only the pages listing them.
- Berlin plants found: Reuter West 564 MW coal, Moabit 89 coal, Lichterfelde 300 gas, Marzahn 260 gas, Klingenberg 188 gas (total 1,401 MW, not the full fleet).
- Fix proposed for Berlin: treat Brandenburg wind/solar parks as long-term (PPA) contracts.

### Smaller areas inside Baden-Württemberg (22 Dec 2026, user asked; NOT decided)
| Rank | Area | Size | Key plants | Load data | Main weakness |
|---|---|---|---|---|---|
| 1 | Karlsruhe region / Mittlerer Oberrhein (IHK district) | 6.7 TWh (2021, Fraunhofer ISE) | RDK 8 coal 834 MW (market); RDK 7 coal and RDK 4 gas in grid reserve; hydro approx. 23% of 900 MW renewables; Forbach pumped storage due autumn 2027; RDK 9 H2-ready gas approx. 850 MW planned | Karlsruhe city XLSX 2025 (netzservice-swka.de) + Netze BW CSV 2023-2025 | No single regional load curve; only 1 large plant in the market; approx. 1% wind |
| 2 | Mannheim, Heidelberg, Rhein-Neckar-Kreis | approx. 5.8 TWh (population estimate, NOT confirmed) | GKM 9 843 MW and GKM 6 255 MW coal; GKM 7 and 8 in reserve | MVV Netze XLSX | Size must be confirmed; coal only |
| 3 | Freiburg region + Hochrhein-Bodensee | approx. 9-10 TWh (mixed sources) | Hydro, PV | Netze BW etc. | Few large thermal plants found |

- Recommendation: Karlsruhe if the team wants Baden-Württemberg; Berlin remains easier on data.
- SMARD data for the TransnetBW zone can supply forecast errors and generation shapes.

### Load file test: Karlsruhe vs Freiburg and neighbours (22 Dec 2026; files opened and checked, not saved)
All 2025, 15-minute values. Annual energy = sum(kW)/4.

| Operator | File | Result |
|---|---|---|
| Stadtwerke Karlsruhe (city) | lastverlauf-hoechstlast-entnahmen.xlsx (netzservice-swka.de) | Clean, 1,460 GWh, peak 259.8 MW. HS feed-in column is blanked ("xxx") |
| Netze BW (most of the state) | CSV 2023-2025 (netze-bw.de/unternehmen/veroeffentlichungen) | Clean, 42,916 GWh, peak 7,724 MW. Usable for shape only, no split by district |
| Badenova Netze (Freiburg) | PDF table only (badenovanetze.de) | Numeric, needs extraction; "-" placeholders and mixed number formats. HS/MS 1,035 GWh, feed-in 432 GWh |
| naturenergie netze (Hochrhein, southern Black Forest) | Lastverlaeufe-2025.xlsx, also 2024 (naturenergie-netze.de) | Clean, HS/MS 2,279 GWh, peak 509 MW, feed-in approx. 1,687 GWh in 6 series |
| E-Werk Netze (Ortenau) | Lastgaenge_2025.xlsx (ew-netze.de/veroeffentlichungen) | Complete, HS/MS approx. 1,740-1,780 GWh; contains NEGATIVE values = backfeed |

- Measured share: Karlsruhe 1.46 of 6.7 TWh (approx. 22%). Freiburg + neighbours approx. 5.5 TWh fully measured (Badenova 1.46 incl. local feed-in, naturenergie 2.28, E-Werk 1.78; conservative estimate, overlaps between grids not checked).
- Claude's view: Freiburg + neighbours better on data; Karlsruhe better on large thermal plants. NOT decided.
- Idea: Freiburg area plus a long-term contract with RDK 8 in Karlsruhe.

### Load file test: Berlin, Munich, Hamburg (22 Dec 2026; files opened and checked, not saved)
| | Berlin | Munich | Hamburg |
|---|---|---|---|
| Years as 15-min files | 2024 and 2025 tested; page lists 2011-2025 | 2025, plus Jan-Sep 2026 | 2025 found |
| Demand | 11.78 TWh (HV level, 2025) | 6.79 TWh (total supply, 2025) | 9.91 TWh (HV level, 2025) |
| Local generation share | 40.7% | 45.0% | 19.8% (feed-in / total supply) |
| Large-plant (HV) feed-in | 4,276 GWh, max 1,404 MW | 2,276 GWh, max 817 MW | 1,469 GWh, max 517 MW |
| HV feed-in Jan vs Aug, GWh | 706 vs approx. 71 | 403 vs 40 | 206 vs 18 |
| File errors | 2025: 96 rows "#BEZUG!" on 1 May, all later dates one day too early. 2024 clean | DST hour = 0; last row dated 01.01.2026 | 1 March dates stored as Excel numbers |

- Claude's recommendation: Berlin with 2024 as reference year and 2025 (dates repaired) as check year. Munich is backup. NOT decided by the team.
- Main shared hurdle: large plants follow heat demand, so they hardly run in summer.

### Load file test: Cologne and Frankfurt (22 Dec 2026; files opened and checked, not saved)
| | Cologne area (RheinNetz) | Frankfurt (NRM) |
|---|---|---|
| Demand 2025 | approx. 7.7 TWh total supply (own balance; operator reported 7.3 TWh for 2024) | 5.12 TWh (HV level); only just above 5 TWh |
| Local generation share | 38% | 15% |
| Large-plant (HV) feed-in | 2,166 GWh, max 641 MW | 494 GWh, max 266 MW, zero in 36% of the year |
| HV feed-in Jan vs Aug, GWh | 272 vs 113 (2.4x) | 97 vs 13 (7x) |
| Weekday vs Sunday, HV feed-in | Tue 295 MW vs Sun 152 MW: follows the market | Tue 64 vs Sun 43 MW |
| File errors | Columns labelled kW hold kWh per 15 min: multiply by 4 | None. PDF summary shows other feed-in totals than the CSV; CSV balances with demand |

### Overall ranking after testing (NOT decided by the team)
1. Berlin (reference year 2024). 2. Cologne area. 3. Munich. 4. Freiburg + neighbours. 5. Karlsruhe. 6. Hamburg. 7. Frankfurt. Mannheim not tested.
- Cologne moved up: its plants run all year and react to weekdays, so make-or-buy is visible in real data. Weak point: almost only gas plants.
- Caution Cologne: Niehl 3 is also connected to the 380 kV grid, so the file may not show all plant output.

### Munich workability test (28 Dec 2026; NOT decided by the team)
Result: workable. Load file itself was tested on 22 Dec, not reopened on 28 Dec.

| Data | Status | Source |
|---|---|---|
| Load and feed-in | 2025 full year, tested 22 Dec | swm-infrastruktur.de |
| Power price | 2025 daily and monthly opened, complete (365 days); hourly and 15-min not opened | SMARD filter 4169 |
| Temperature | Station 03379 (Munich city) file to 31 Dec 2025 exists, not opened | opendata.dwd.de, hourly/air_temperature |
| Gas price | Monthly 2025 border price, complete. Daily exchange price for full 2025 NOT found yet | destatis.de |
| CO2 price | 2025 average 73.86 EUR/t; monthly values still needed | DEHSt/UBA |
| Plant fuel input | Sued old GuD1 850 MW, GuD2 1,004 MW, new GuD1 435 MW | Permit documents 2019, uvp-verbund.de |

- Derived electrical efficiency: GuD2 approx. 43% (429/1,004), old GuD1 approx. 32% (698-429=269; 269/850), new GuD1 approx. 54% gross without heat (235/435). Own estimates from mixed-year figures.
- GuD2 is a back-pressure unit: it cannot run without a use for its heat. Old GuD1 can.
- Rough test, days in 2025 on which the daily price beat plant cost (range = gas price basis): GuD2 with heat 279-292; old GuD1 with heat 156-199; old GuD1 without heat 4-5. Assumptions: 90% boiler as heat credit, 3 EUR/MWh other costs, flat CO2 price.
- Open: Nord Block 2 efficiency, waste block output (approx. 52 MW = 412-360), hourly heat demand (model from temperature), start date of new GuD1 (SWM: under construction; UBA list: 2027; GEM lists it as operating).

### Munich data gaps closed (28 Dec 2026, second session)
All values, checks and sources are in `04_Munich_Data.md`. Where it differs from the workability test above, `04_Munich_Data.md` is newer.

**Still open**
- Wind: 5 MW is approx. 0.1% of demand. The team must decide how to meet A5; proposal: SWM wind parks elsewhere in Germany as long-term contracts.
- Gas price basis: hub prices are normally per MWh of higher heating value (Hs), efficiencies use the lower value (Hi). Confirm for the THE series; if so, multiply the gas price by approx. 1.11.
- Time zones: DWD weather is in UTC, the load file in local time. Convert before combining.
- Block 2 efficiency on gas; efficiency of Freimann and the waste blocks.
- The 28 Dec cost test must be repeated: it used old GuD1 with its steam turbine, GuD2 before new turbines, and a flat CO2 price.
- Imbalance prices (reBAP): found and tested by Chinmay (50Hertz, 35,040 values).

## Next step
1. Get Chinmay's and Saakshi's OK on D1 to D5, choose the two AIs, and send the questions to the professor (by 30 Dec).
2. Then write the overall specification, before any code.

## AI development log
Moved to `03_AI_Prompt_Log.md` on 28 Dec 2026 (prompts, ratings, errors E1-E9).
