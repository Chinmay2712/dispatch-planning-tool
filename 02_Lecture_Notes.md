# Lecture Notes, condensed for the assignment

Sources (Prof. Freiburg, TH Köln, WS 2026/27), cited as deck + slide, e.g. (V3 s28):
- **V1** Intro and Electrical Grids, 86 slides
- **V2** Substations and Components, 51 slides
- **V3** Grid Operation, normal state, 54 slides

Dispatch-relevant content is detailed; grid hardware and circuit theory are only indexed (section 9). Chart values were read from images; "~" means read off an axis. Personal study use: slides are marked not for transfer to third parties.

## 1. Balance and frequency
- Generation must equal consumption at every moment; imbalance changes frequency (V1 s17, V3 s16). Electricity cannot practically be stored in large amounts (V1 s16).
- Load up -> kinetic energy is drawn from rotating machines -> frequency falls. Rate depends on inertia and imbalance (V3 s16).
- dP = (2 * Wkin0 / f0) * df/dt, from Wkin = Wkin0 * (f/f0)^2, near f0 (derived from V3 s17). Slide example: 1500 MWs, 60 Hz, +5 MW -> df/dt = 0.1 Hz/s (own calculation; slide gives no result).
- Europe: kept within +/-10 mHz; primary control activates from 10 to 200 mHz deviation, 0-100%; beyond that, failures likely and automatic load shedding starts (V3 s15).
- Frequency stability is the TSOs' duty (V3 s16). LFC = load frequency control, a basic automatic function (V3 s20).

### Under-frequency stages (V3 s32, table image, source FNN)
| Hz | Action | Cumulative load shed |
|---|---|---|
| 49.8 | Activate reserves immediately, shed pumped-storage pumps (<10 s) | |
| 49.2 | Shed pumped-storage pumps immediately | |
| 49.0 / 48.8 / 48.6 / 48.4 | Shedding steps 1-4, ca. 12.5% each | 12.5 / 25 / 37.5 / 50% |
| 47.5 | Power plants separate from grid | |

## 2. System states (V3 s5-11)
E = generation/load equality, I = limits respected.
| State | E | I | Note |
|---|---|---|---|
| Normal | yes | yes | >99% of the time; N-1 must hold |
| Alert | yes | yes | reduced security; preventive control |
| Emergency | yes | no | overloads; emergency control |
| In extremis | no | no | islands, generators trip, blackout |
| Restorative | no | yes | loads reconnected stepwise |

## 3. Load and forecasting
- Aggregated load at transmission/subtransmission level is well predictable from statistics (V3 s19).
- Varies by season, weekday, time of day; holidays are considered. Forecast loads are averaged over e.g. 10-15 min (V3 s21-22).
- 24 h forecasts daily; medium term up to a week, short term minutes to hours (V3 s21).
- Plants planned by cost, efficiency, availability, emissions (V3 s21), plus start-up times (V3 s22).
- Activating reserves is expensive (V3 s21). Main forecast difficulty now: weather-dependent generation (V3 s22).
- **Load duration curve:** load values sorted high to low; daily or over 8760 h (V3 s23).

## 4. Full load hours and utilization
- Annual energy W = integral of P(t) over 8760 h = Pr * Ta; full load hours Ta = W / Pr (V3 s24).
- Utilization m = mean yearly power / rated power (V3 s25), i.e. Ta / 8760.

| Technology | Full load hours (V3 s25) | m on slide | Ta/8760 (own check) |
|---|---|---|---|
| Base load plants | >7800 | 0.95 | >0.89 |
| Wind onshore | ~1600 | 0.15 | 0.18 |
| Wind offshore | ~4500 | 0.5 | 0.51 |
| PV | ~1200 | 0.1 | 0.14 |

- Historical German chart (V3 s27, UBA): onshore ~0.16-0.22, offshore ~0.3-0.4 since 2016, PV ~0.07-0.11.
- Onshore full load hours by year: ~1400-1870, 10-year mean ~1650 (V3 s26, Fraunhofer IEE).

## 5. German system data
**Installed net capacity 2025, GW** (V1 s19, energy-charts.info)
| Hydro | Biomass | Lignite | Hard coal | Oil | Gas | Other non-ren. | Wind off. | Wind on. | Solar AC |
|---|---|---|---|---|---|---|---|---|---|
| 5.5 | 9.0 | 14.7 | 15.4 | 3.9 | 35.5 | 2.3 | 9.2 | 67.4 | 105.0 |

- Total installed 287.8 GW in the latest bar, probably 2026 (V1 s12; chart updated 16.10.2026).

**Guaranteed share of capacity** (V1 s21): nuclear >90%, lignite >90%, hard coal >80%, gas >80%, oil >80%, biomass >60%, run-of-river ca. 25%, offshore 2%, onshore 1%, PV 0%.

**Peak-load balance, 28 Feb 2018, 19:00** (V1 s20, BDEW): installed 206.8 GW - unusable 77.0 - outages 1.6 - maintenance 7.1 - system service reserve 3.7 = 117.4 GW secured; load 78.9; remaining 38.5.

**Consumption:** net ~464 TWh in 2024, ~541 TWh around 2007/2010 peak (V1 s13, BDEW/Statista). Slide V1 s25 uses ca. 500,000 GWh incl. losses.
**Storage:** ca. 50 GWh, about 0.01% of annual consumption, <1 h of supply (V1 s25).

**Outlook, Fraunhofer ISE 2024, technology-open scenario** (V1 s23-24)
| | 2025 | 2030 | 2035 | 2040 | 2045 |
|---|---|---|---|---|---|
| Storage capacity, GWh | 50.1 | 143.1 | 309.2 | 399.5 | 440.7 |
| Generation capacity, GW | 258 | 384 | 580 | 779 | ~930 |

Growth is mainly batteries, solar and wind; coal disappears in the early 2030s; gas partly gives way to hydrogen from the late 2030s.

**Weekly patterns 2025** (V1 s22): June, midday PV exceeds load; March, load mostly above generation; October, strong wind above load. Responses: import/export, storage, plant and grid expansion.

## 6. Dispatch and redispatch (V3 s28-29)
- **Dispatch:** plan generation most efficiently from variable costs and possible market prices -> generation schedule. Operators register schedules with the TSO the day ahead.
- **Redispatch:** TSO load-flow simulation finds bottlenecks -> orders to lower generation on one side and raise it on the other; total stays equal. Redispatch 2.0 includes all plants >100 kW, DER included.
- For the assignment: redispatch is grid-driven, and grid modelling is excluded. Do not confuse it with balancing energy.

## 7. Flexibility (V3 s30-31)
Weather-dependent generation needs flexible dispatchable plants. Options: pumped storage, batteries (some hours), demand side management (e.g. EV charging).

## 8. Market structure and roles
- Liberalized in the 1990s; monopoly grid unbundled from generation and supply (V1 s29).
- Roles (V1 s30): generation; transmission (220-400 kV, non-discriminatory access); distribution (<220 kV); trading (wholesale); sales (customers, metering, billing).
- TSO: responsible for stability and reliability in its control area (V1 s40). More than 850 DSOs (V1 s45). ENTSO-E: grid codes, bottleneck management, exchange (V1 s44).
- Ancillary services (V3 s37): scheduling and (re)dispatch, voltage control, load-frequency control, protection, restoration, operational management.
- Class task close to the assignment (V3 s38): derive a region's consumption and the wind/solar capacity needed to cover it.

## 9. Index of material with little assignment relevance
| Topic | Where |
|---|---|
| Motivation, world energy, CO2 | V1 s6-11, 14-15 |
| History | V1 s26-28 |
| Voltage levels, 7-layer grid model | V1 s35-39 |
| Power flow basics, voltage selection, Pmax = U^2/X | V1 s47-55 |
| Topologies, MV/LV grids | V1 s56-72 |
| Phasors, impedance, complex power | V1 s73-86 |
| Substation topologies, switchgear, breakers | V2 s2-21 |
| Transformers, machines | V2 s22-31 |
| Instrument transformers | V2 s32-40 |
| Cables, overhead lines, insulators | V2 s41-51 |
| Reactive power and voltage | V3 s34-35 |
| Power flow analysis, manual network calculations | V3 s39-54 |

## 10. Gaps: assignment topics these slides do not explain
Need outside sources:
- Merit order (never named) and marginal cost calculation: fuel, CO2 price, efficiency
- Day-ahead, intraday, spot, long-term, bilateral/P2P contracts
- Make-or-buy logic
- Balancing products (FCR, aFRR, mFRR), balancing groups, imbalance pricing
- EnWG content
- Standard load profiles, weather data, PV and wind power models
- Regional consumption and plant data for the chosen area

## 11. Cautions when citing the slides
- V1 s12 is titled "Sources power generation" but shows installed capacity in GW, not energy.
- V3 s25 rounds utilization values and its offshore figure is above the historical chart on s27. Use current official data in the model.
- Capacity totals differ between charts (V1 s12, s19, s24) by date and definition. Do not mix them.
