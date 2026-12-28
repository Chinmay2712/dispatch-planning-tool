# Project plan: Power plant dispatch planning tool

TH Köln, MAIT WS 2026/27, Prof. Freiburg. Team of 2-3. **Deadline: 25 January 2027.** Plan written 28 December 2026, so there are four weeks.

Items marked **[verify]** come from general knowledge, not a source checked for this plan. Confirm them before they go into the paper.

## 1. What has to be handed in

| Deliverable | Hard limits | What it must show |
|---|---|---|
| Video | 10-12 min, English, presenters visible in front of the screen, speaking time shared | Slides, tool screencasts, AI method, errors found and how they were fixed |
| IEEE-style paper | Max. 3 pages | How the tool was developed, verified and improved |
| Python tool | Not listed as a separate deliverable, but shown in both. **Ask whether the code must be submitted too.** | All functions in section 4 |

Both deliverables centre on the **verification process**. Record evidence from day one, because it is hard to reconstruct later.

## 2. Decisions to make first

| Decision | Recommendation | Reason |
|---|---|---|
| Supply area | **Munich (decided 28 Dec 2026)** | SWM states 6.15 TWh for 2024, above the 5,000 GWh minimum. Quarter-hour 2025 grid data is public. SWM owns gas CHP, waste, hydro, pumped storage and geothermal plants. Full check in section 5. |
| Perspective | The municipal utility as supplier, plant operator and balance responsible party | Make-or-buy, contracts and imbalance cost all then belong to one actor |
| Base year | 2025 | Recent full year of public data |
| Time step | 15 minutes, 35,040 steps | Matches German balancing settlement and, since 1 October 2025, day-ahead trading |
| Role in market | Price taker | One city does not set the German price |
| Interface | Streamlit app over a separate Python package | Quick to build, good for screencasts, core stays testable |

**Alternative:** Hamburg, about 10.8 TWh in 2024 according to Statistikamt Nord. It generated only about 2.2 TWh itself, so there would be less plant dispatch to show. I found no reliable citywide total for Cologne.

**Weak point of Munich:** almost no wind inside the city (two turbines, 1.5 and 3.5 MW). Model SWM's or other outside wind parks as contracted supply (a power purchase agreement), and state clearly that they are outside the area but inside the portfolio.

## 3. Model logic

### 3.1 The sequence of a delivery day

| Stage | What the tool does | Information used |
|---|---|---|
| 1. Long-term | Fixes base/peak contracts, wind PPA and a small bilateral/peer-to-peer volume | Annual expectation |
| 2. Day-ahead | Forecasts load and renewables, ranks plants, decides make or buy, trades the rest; the auction closes at 12:00 | Day-ahead forecast and price |
| 3. Intraday | Updates the forecast; corrects by trading or by re-dispatching flexible plants | Intraday forecast and price |
| 4. Real time | Remaining deviation becomes imbalance | Actual values |
| 5. Settlement | Costs, revenues, imbalance payment, yearly plant economics | All of the above |

**Rule:** no stage may use information from a later stage. Test this explicitly.

### 3.2 Core equations

**Marginal cost** (EUR/MWh electric)

`MC = fuel_price / efficiency + emission_factor / efficiency * CO2_price + variable_O&M`

**Make or buy**, for each plant and time step:

- `MC < day-ahead price`: make, up to available capacity. Sell any surplus.
- `MC > day-ahead price`: buy, unless heat supply or minimum load forces the plant to run.
- Saving from buying = `(MC - price) * energy`.

**Balance at every step**

`load + sales + battery charging = own generation + contracts + purchases + battery discharging + imbalance energy`

**Imbalance** = actual net position - final schedule. Negative means the portfolio is short.

### 3.3 Points that are easy to get wrong

1. **Contracts do not change optimal dispatch.** A fixed long-term price changes profit, not whether running a plant is cheaper than buying now.
2. **Balancing energy is not a market the utility chooses to buy from.** The transmission system operator activates FCR, aFRR and mFRR for the net imbalance of the whole system. The utility pays or receives the imbalance price (reBAP) for its own deviation. Report "imbalance" and call any split into reserve products illustrative.
3. **Intraday trading comes before imbalance.** Only what is left after intraday is imbalance.
4. **CHP plants also follow heat demand.** Give them a temperature-driven minimum output and a heat credit. Otherwise their running hours will look wrong.
5. **Gas prices are normally quoted on higher heating value**, while efficiencies usually use lower heating value. Convert (factor about 1.108) **[verify]**.
6. **Clock changes.** Calculate in UTC and display local time. Local days have 92 and 100 quarter-hours on the two change dates.
7. **Rooftop PV can be counted twice.** Measured grid load is already reduced by PV used behind the meter. State whether demand is before or after self-consumption.
8. **Prices before October 2025 are hourly.** Repeat each value over four steps and document it.

### 3.4 Two views of merit order

- **Merit order chart:** available capacity sorted by marginal cost for a chosen time, with the residual load and market price drawn as lines.
- **Dispatch chart:** stacked generation, purchases and contracts over time against load.

## 4. Modules and acceptance criteria

Every specification needs: purpose, inputs, outputs, assumptions, limitations, acceptance criteria. These are the starting criteria; tolerances are proposals to agree as a team.

| ID | Module | Main output | Acceptance criteria |
|---|---|---|---|
| F1 | Data import | Clean 15-min tables | 35,040 unique steps; gaps reported, never silently filled; units checked |
| F2 | Demand | Load in MW | Annual energy within 0.1% of the source; winter above summer; workday above Sunday; peak within 10% of the 1,129 MW derived in section 5.2 |
| F3 | PV (rooftop and parks) | Available MW | Zero at night; never above capacity; annual yield within 10% of the city's figure (about 220 GWh from 240 MWp, or 917 kWh/kWp) |
| F4 | Wind | Available MW | Follows power curve incl. cut-out; plausible full-load hours |
| F5 | Thermal plants and CHP | Available MW, MC, minimum output | Outages respected; MC matches hand calculation to 0.01 EUR/MWh |
| F6 | Merit order | Sorted plant stack | Always ascending; ties resolved consistently; unavailable plants excluded |
| F7 | Contracts and day-ahead | Schedule, buy/sell volumes | Balance error below 0.001 MW; changing contract price leaves dispatch unchanged |
| F8 | Intraday | Adjusted schedule and cost | Zero adjustment if the forecast does not change |
| F9 | Imbalance | MW, MWh, cost by step | Zero with perfect forecast; correct sign in a hand-made short and long case |
| F10 | Scenarios | Modified inputs | Only the intended inputs change; base case is reproducible |
| F11 | Economics | Yearly result per plant | Plant sums equal portfolio total within 1 EUR |
| F12 | Dashboard | Charts, KPIs, export | Displayed values equal the exported results |

**Must have:** F1-F12 in simple form. **Only if ahead of schedule:** start-up optimisation, reserve-market revenue, price-impact modelling, uncertainty analysis.

### Modelling choices

- **Demand:** the grid data gives 2,529 GWh for customers without interval metering (households, small business). Treat the rest as larger metered customers. Use the BDEW 2025 profiles (H25, G25 and so on) for the first two, and a flatter shift profile for industry. BDEW says G25 is not dynamised; check its guide for how H25 is treated. Then scale to the annual total.
- **Validation of demand:** compare with the SWM Infrastruktur 2025 load curve (section 5.2). Do not also use that data for calibration, or the check proves nothing.
- **Forecast errors:** take the relative error between forecast and actual load, wind and PV from SMARD and apply it to the local series. This is more defensible than random noise.
- **Dispatch:** a rule-based merit order in pandas/NumPy. Independently, solve sample weeks as a linear program in SciPy or PuLP and compare total cost.
- **Batteries:** daily linear program with efficiency and energy limits. Needed only for the future scenario.

### Yearly economics per plant

Generation, full-load hours, market and contract revenue, heat credit, fuel cost, CO2 cost, variable and fixed O&M, start cost, contribution margin, and hours made versus bought.

## 5. Data check for Munich (28 December 2026)

### 5.1 What is available

*Tested* means the 2025 values were downloaded and counted. *Found* means the source opens but its contents were not tested.

| Data | Source | Result | Status |
|---|---|---|---|
| Grid load, 15 min | SWM Infrastruktur, 2025 ZIP files | All 35,040 quarter-hours, by voltage level | Tested, good |
| Local feed-in, losses, unmetered customer load | Same page | All 35,040 quarter-hours | Tested, good |
| Power plants | Bundesnetzagentur list, status 5 Nov 2026 | Unit capacity, fuel, CHP, status, grid operator | Tested, good |
| Day-ahead price | SMARD | Complete; mean 89.32 EUR/MWh; 573 hours with negative prices | Tested, good |
| Load, PV, onshore wind: actual and forecast | SMARD | Complete for Germany; load and PV also for the TenneT area | Tested, good |
| Imbalance price (reBAP) | 50Hertz monthly CSV files | 35,040 values; -4,391 to +5,400 EUR/MWh | Tested, good |
| Gas price, daily THE | ENGIE table of EEX prices (PDF) | Mean about 37 EUR/MWh; must be extracted from the PDF | Tested, usable |
| CO2 price | UBA/DEHSt | 73.86 EUR/t average for 2025 | Confirmed on the UBA page |
| Temperature, wind, radiation | Open-Meteo archive | 8,760 hours, no gaps; modelled, not measured | Tested, good |
| Measured wind | DWD Munich-Stadt | 437 of 52,560 ten-minute values missing; measured near ground, not hub height | Tested, limited |
| Measured solar radiation | DWD Munich-Stadt and airport | **No global radiation values for 2025** | Tested, unusable |
| Substitute radiation | DWD Weihenstephan-Dürnast (05404) and Hohenpeißenberg (02290) | 64 and 89 of 52,560 values missing; outside Munich | Tested, good |
| Installed PV | City of Munich | About 240 MWp at end of 2025; about 220 GWh a year | Found, good |
| Load profiles | BDEW | 2025 profiles as Excel | Found |
| PV reference | PVGIS | **Offline until 4 January** | Not available now |
| Intraday price index | EPEX SPOT | Appears to need a paid subscription | **Gap** |
| Hourly district heat demand | SWM | Only annual figures found | **Gap** |
| Efficiency per plant unit | Permit documents (Abhishek's log) | Estimates: GuD 2 about 43%, old GuD 1 about 32%, new GuD 1 about 54%. Nord 2 still missing | Partly closed |
| Real supply contracts | - | Confidential | **Gap, as for any city** |

### 5.2 Which consumption figure to use

| Figure | Value | Meaning |
|---|---|---|
| City consumption, SWM | 6.15 TWh (2024), about 6.2 TWh expected (2025) | Use to prove the 5,000 GWh requirement |
| Grid area load 2025 | 6.74 TWh, peak 1,129 MW on 16 Dec, 12:45 | Calculated here: high-voltage load plus feed-in at lower levels; includes losses |
| Same, without 232 GWh losses | 6.51 TWh | Closest to delivered energy |
| SWM electricity sales 2025 | 15.25 TWh | **Do not use:** includes trading and customers elsewhere |

**Recommendation:** model the SWM Infrastruktur grid area and say so. It covers Munich plus a few nearby municipalities, so it is larger than the city figure. Pumped-storage consumption may also be included. The published high-voltage peak of 1,024 MW is not the whole area's peak, because it leaves out generation connected below that level.

Cross-check: calculating the total from imports plus all local feed-in gives 6.77 TWh, 0.3% apart.

**File traps:** 30 March has four zero rows for the missing hour, 26 October has 100 rows, and the last row is labelled 1 January 2026.

### 5.3 Plants connected to the Munich grid

| Plant | Net MW | Note |
|---|---|---|
| HKW Süd GuD 2, gas CHP | 420 | Main gas plant |
| HKW Nord 2, gas CHP | 333 | Coal until 2024, gas since. Do not model as coal in 2025 |
| HKW Süd GuD 1, gas turbines | 196 | Listed as operating, but the steam turbine was retired in 2024 and the plant is being rebuilt. **Exclude from the base case** |
| HKW Freimann, gas turbines | 105 | Peak plant |
| HKW Nord 1 and 3, waste | 40 | Must-run |
| Leitzach, pumped storage | 92 | Storage |
| Uppenborn, hydro | 46 | Smaller hydro is not listed by unit |

- Usable thermal capacity without GuD 1 is about **898 MW**, below the 1,129 MW peak. The model must therefore buy power at times.
- SWM's own plants in the region generated 2.55 TWh in 2024, about 40% of city consumption. Of this, 2.13 TWh came from CHP.
- High-voltage feed-in was 403 GWh in January and 40 GWh in June. This fits heat-led operation, so a CHP heat rule is essential.
- SWM's 6.6 TWh renewable figure is **not local supply**. It is a yearly balance that includes wind in the North Sea, the UK and elsewhere. Actual 2025 output was 5.4 TWh.

### 5.4 Pros and cons

| Pros | Cons |
|---|---|
| Clearly above 5,000 GWh | Two valid totals (city and grid area) need explaining |
| Free, complete, measured 15-minute load: strong validation evidence | Demand must still be modelled, not just copied from this file |
| Real plant mix, listed by unit | Almost all dispatchable capacity is gas, so the merit order is rather flat |
| Capacity below peak: make-or-buy arises naturally | Heat demand drives the plants, but hourly heat data is missing |
| One utility fits the supplier, generator and trader roles | The grid company is legally separate; keep it apart in the model |
| 240 MWp of PV with an official yield | Most is rooftop; few solar parks inside the city |
| Pumped storage and batteries support the future scenario | Almost no local wind; outside parks need a clear boundary rule |
| Coal-to-gas switch and high imbalance prices make good discussion points | 2024 and 2025 plant data must not be mixed |

**Verdict: keep Munich.** Its cons can be handled with stated assumptions, while its load data gives the verification evidence the assignment asks for.

### 5.5 How to close the gaps

| Gap | Solution |
|---|---|
| Intraday price | Day-ahead price plus a documented spread; test how sensitive results are to it |
| Heat demand | Temperature-based profile scaled to annual SWM heat output |
| Efficiencies | Literature ranges by plant type, plus a sensitivity test |
| Radiation | Open-Meteo for Munich, checked against DWD 05404 |
| Wind | Model named outside parks with weather at their own location, as contracts |
| Flat merit order | Different efficiency, heat credit and start cost per unit; include purchases as a step |
| Contracts | Invent plausible volumes and label them clearly as assumptions |

Still to collect: O&M costs, emission factors, balancing data, and the exact legal provisions.

Keep `data/sources.csv` with: value, unit, year, publisher, link, access date, licence, who checked it. Mark each value as *measured*, *published* or *assumed*.

## 6. Scenarios

| ID | Scenario | Change to the base case | Main result |
|---|---|---|---|
| S0 | Normal year | None | Annual balance, cost, plant economics |
| S1a | Planned demand peak | +15% for 4 winter evening hours, known day-ahead | Covered by dispatch and purchases |
| S1b | Unplanned demand peak | Same peak, absent from forecasts | Covered by intraday, then imbalance |
| S2 | Low PV on a summer day | Actual PV 70% below forecast | Imbalance and extra cost |
| S3 | Future | EVs plus batteries plus high renewables | Residual load, curtailment, battery value |

S1a against S1b is the best demonstration of **planned dispatch versus balancing energy**: same physical load, different information. Run S3 with and without the battery to isolate its effect.

## 7. Legal framework

One page of notes is enough. Link each rule to a model feature.

| Topic | Provision | In the tool |
|---|---|---|
| Secure, affordable supply | EnWG § 1 | Demand must be covered at every step |
| System responsibility | EnWG §§ 12-14 | Operator, not utility, activates reserves |
| Unbundling | EnWG §§ 6 ff. | Grid operation stays outside the utility's trading decisions |
| Grid access and balancing groups | EnWG § 20 and Bundesnetzagentur decisions **[verify]** | Schedule and imbalance settlement |
| Balancing energy procurement | EnWG § 22 **[verify]** | F9 explanation |
| Energy sharing | EnWG § 42c, in practice since June 2026 | Peer-to-peer contract; a 2025 base year makes this an assumption |

The EnWG was amended in December 2025 and further changes were moving through parliament in 2026. Cite the version and access date. Older textbooks cite the StromNZV for balancing groups; check whether it still applies **[verify]**.

## 8. AI development and verification

### 8.1 Cycle for every module

1. Write and approve the specification.
2. Write the tests and hand-calculated examples **before** prompting.
3. Send a precise prompt and save it with the output.
4. Run tests and compare with reference data.
5. A teammate who did not write the module reviews it.
6. Decide: accept, correct or reject, with a reason.
7. Revise the prompt, repeat, and save before/after evidence.

### 8.2 Prompt template

```text
Role: Python developer for module <ID>.
Task: Implement <function signature>.
Context: <where it sits in the tool>
Inputs: <names, types, units, valid ranges>
Outputs: <names, types, units>
Rules: <equations and business rules>
Edge cases: <missing data, zero capacity, negative prices>
Do not: invent data, silently fill gaps, change the interface.
Acceptance criteria: <copied from the specification>
Return: code, tests, and a list of every assumption made.
```

### 8.3 Verification checks

| Type | Example |
|---|---|
| Hand calculation | Gas plant: fuel 30 EUR/MWh, efficiency 55%, 0.202 t/MWh, CO2 70 EUR/t, O&M 3 EUR/MWh gives **83.25 EUR/MWh** |
| Physical | Energy balance closes; no PV at night; output within limits |
| Economic | Higher CO2 price never improves the rank of a plant with higher emissions per MWh relative to a cleaner one |
| Official data | Annual demand, peak, PV yield against published figures |
| Benchmark | Merit order cost against linear program for sample weeks |
| Robustness | Missing hours, negative prices, zero wind, no plants available, doubled demand |
| Efficiency | Record full-year runtime before and after improvement; proposed target below 30 s |

### 8.4 Evidence to keep

- `docs/specs/`: one file per module, with version and approval date
- `docs/prompts/`: every important prompt and revision
- `docs/verification_log.csv`: check, expected, actual, pass/fail, action
- `docs/reviews.csv`: reviewer, perspective, finding, linked criterion, decision, fix
- Git commits that refer to module IDs, plus screenshots of faulty results **before** fixing them

Aim for at least **three well-documented real errors**. Likely places are time zones, MW versus MWh, imbalance sign, and use of future information. Do not invent errors; report what you find.

## 9. Team roles

| Person | Builds | Reviews | Perspective |
|---|---|---|---|
| A | F1-F4: data, demand, renewables | B's modules | Data quality |
| B | F5-F8: plants, merit order, markets | C's modules | Technical |
| C | F9-F12: imbalance, scenarios, economics, app | A's modules | Economics, usability |

With two people: A takes F1-F4, F10 and F12; B takes F5-F9 and F11. Each reviews the other. All members must be able to explain the whole model.

## 10. Schedule

| Dates | Work | Done when |
|---|---|---|
| 28-30 Dec | Agree section 2, roles, repository; send questions to the professor | Decisions written down |
| 30 Dec - 2 Jan | Collect data; write and approve specifications; define module interfaces | **M1: specs frozen**, critical data on disk |
| 3-6 Jan | F1-F6 with tests | Demand and merit order plots pass checks |
| 7-10 Jan | F7-F9 and a simple F11 | **M2: full base year runs end to end** |
| 11-13 Jan | F10-F12, all scenarios | **M3: feature complete** |
| 14-16 Jan | Peer review, robustness tests, linear program benchmark, fixes | Every finding has a decision |
| 17 Jan | Freeze code and results | **M4: no new features** |
| 18-20 Jan | Paper draft, slides, script, screencasts | Full paper draft within 3 pages |
| 21-22 Jan | Record and edit video | Between 10 and 12 min |
| 23 Jan | Final cross-check: numbers match in tool, paper and video | Checklist below complete |
| 24 Jan | Submit one day early | **M5: submitted** |

Start the paper's methods section and the verification log in week one. Other coursework is due shortly after, so there is little room for slippage.

**If M2 slips past 10 January, cut in this order:** optional features, battery optimisation (use a simple charge/discharge rule), dashboard polish. Never cut verification, imbalance or the four required scenario types.

## 11. Folder structure

```text
dispatch-tool/
  app.py                 Streamlit interface
  config/                plants, contracts, scenarios (YAML)
  data/raw/  data/processed/  data/sources.csv
  src/dispatch/          data_import, demand, renewables, thermal,
                         merit_order, dayahead, intraday, imbalance,
                         scenarios, economics, plots
  tests/
  docs/specs/  docs/prompts/  docs/verification_log.csv  docs/reviews.csv
  results/  paper/  video/
```

Keep all assumptions in `config/`, not in code. Scenarios are then only configuration changes.

## 12. Paper and video outlines

**Paper (3 pages)**

| Section | Space |
|---|---|
| Introduction and supply area | 0.3 page |
| Program structure (one diagram) | 0.5 page |
| Specifications, AI role and prompting strategy | 0.6 page |
| Verification and peer review (one results table) | 0.8 page |
| Improvement cycles and key results (one figure) | 0.5 page |
| Conclusion, limitations, references | 0.3 page |

**Video (target 11 min)**

| Time | Content |
|---|---|
| 0:00-1:00 | Objective, Munich, scope |
| 1:00-3:30 | Tool structure, demand, generation, merit order, markets, imbalance |
| 3:30-5:00 | Specification to prompt: one real example |
| 5:00-7:30 | Reviews, verification cycles, real errors before and after |
| 7:30-10:00 | Screencast: base year, S1a against S1b, low PV, future |
| 10:00-11:00 | Requirement fulfilment and limitations |

## 13. Main risks

| Risk | Response |
|---|---|
| Intraday prices, heat profile and efficiencies missing | Use the substitutes in section 5.5; agree them by 2 January |
| Model too complex | Get the simple full chain running by 10 January, then refine |
| AI code looks right but is wrong | Tests first, independent benchmark, review by someone else |
| Evidence missing at the end | Update logs in the same session as the code |
| Limits not stated | Say openly: no grid, price taker, simplified starts and heat, approximated intraday prices |

## 14. Final checklist

- [ ] Area above 5,000 GWh, with original source
- [ ] Seasonal, weekly and daily demand shown
- [ ] Rooftop PV, solar parks, wind, conventional and renewable thermal plants included
- [ ] Merit order and dispatch implemented and plotted
- [ ] Long-term, day-ahead, intraday, spot, balancing and bilateral/P2P distinguished
- [ ] Make-or-buy visible, and one-year economics per plant
- [ ] Planned dispatch versus balancing energy explained
- [ ] EnWG linked to assumptions
- [ ] All four scenario types run
- [ ] Specs, prompts, tests, reviews and corrections documented
- [ ] Requirement fulfilment judged as met, partly met or not met, with evidence
- [ ] Paper at most 3 pages; video 10-12 min with all presenters visible

## 15. Questions for Prof. Freiburg

1. Must the source code and AI logs be submitted?
2. May contracted wind and solar parks outside the city count towards the supply portfolio?
3. Is a simplified CHP heat model acceptable?
4. Do references count towards the 3-page limit?

## Sources checked for this plan

- Munich consumption: [SWM, Ökostrom für München](https://www.swm.de/unternehmen/magazin/energie/ausbau-erneuerbarer-energien-muenchen) (opened and confirmed)
- Hamburg 2024: [Statistikamt Nord, 182/2025](https://www.statistik-nord.de/fileadmin/Dokumente/SI25_182.pdf)
- 15-minute day-ahead market: [EPEX SPOT](https://www.epexspot.com/en/news/successful-implementation-15-minute-market-time-unit-mtu-sdac)
- Load profiles: [BDEW](https://www.bdew.de/energie/standardlastprofile-strom/) and [2025 guide](https://bdew.de/media/documents/2025-03-17_AWH_Aktualisierte_SLP_Strom_2025_Ver%C3%B6ffentlichung.pdf)
- EnWG amendment: [BDEW guide, March 2026](https://www.bdew.de/media/documents/260317_AWH_Energierechtsnovelle_2025_Strom_-__Fokus_EnWG.pdf)
- Energy sharing: [Bundestag, hib 707/2026](https://www.bundestag.de/1211784)
- Munich grid data: [SWM Infrastruktur](https://www.swm-infrastruktur.de/netzzugang/unser-netz/netzstrukturdaten-strom)
- Plants: [Bundesnetzagentur power plant list](https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/Versorgungssicherheit/Erzeugungskapazitaeten/Kraftwerksliste/start.html)
- SWM generation: [environmental statement 2025](https://www.swm.de/dam/doc/lokales-engagement/aktualisierte-umwelterklaerung-2025.pdf) and [annual report 2025](https://www.swm.de/dam/doc/swm/swm-geschaeftsbericht.pdf)
- City turbines: [SWM environmental statement 2024](https://www.swm.de/dam/doc/lokales-engagement/konsolidierte-umwelterklaerung-2024.pdf)
- PV: [City of Munich, Masterplan solares München](https://stadt.muenchen.de/infos/masterplan-solares-muenchen)
- Prices, load, forecasts: [SMARD](https://www.smard.de)
- Imbalance price: [50Hertz](https://www.50hertz.com/de/Vertragspartner/Bilanzkreiskunden/)
- Gas price: [ENGIE table of EEX THE prices](https://www.engie-deutschland.de/sites/engie-deutschland/files/2025-03/erdgas_eex-spotmarkt-handelstage_2025.pdf)
- CO2 price: [UBA/DEHSt](https://www.umweltbundesamt.de/en/press/pressinformation/emissions-trading-eu21-billion-channeled-into-the)
- Weather: [DWD open data](https://opendata.dwd.de/climate_environment/CDC/observations_germany/climate/10_minutes/) and [Open-Meteo](https://open-meteo.com)
