# Munich Data, reference year 2025

Input data for the specifications, with source, check and limits. All sources read on 28 Dec 2026.
Source IDs [S1] to [S18] are listed in section 8. Open points are tracked in `00_Progress.md`.

**Status labels**
- **Official**: value taken directly from an official or operator source
- **Own calculation**: computed from official data
- **Assumption**: must be confirmed before it is used

This file holds summaries. The hourly series are not stored in the project; section 8 says where to get them.

## 1. Demand and feed-in

| Item | Value | Status |
|---|---|---|
| **Demand 2025 (decided, D4)** | **6,745 GWh, peak 1,129 MW on 16 Dec 2025, 12:45** | Own calculation from the 15-min files [S1] |
| Same, without 232 GWh grid losses | 6,513 GWh | Same |
| All feed-in added up | 6,799 GWh, peak 1,134 MW. Do not use as demand | Same |
| Local generation share | 45.0% | Same |
| Feed-in at high voltage (large plants) | 2,276 GWh, max 817 MW | Same |
| High-voltage feed-in January / August | 403 / 40 GWh | Same |

- File errors to handle: the missing hour at the clock change is written as 0; the last row is dated 01.01.2026.
- Recalculated on 28 Dec 2026 from all files.

**How demand is calculated** (GWh, for every quarter-hour, then added up)

| Part | Value |
|---|---|
| Load of the high-voltage grid (110 kV) | 5,965.8 |
| + feed-in at high/medium voltage | 384.7 |
| + feed-in at medium voltage | 232.5 |
| + feed-in at low voltage, mainly rooftop solar | 161.6 |
| **= demand including grid losses** | **6,744.6** |

- The feed-in below 110 kV must be added because it is used locally and never passes the high-voltage grid.
- Why not 6,799 GWh: that sum also counts power that flows back out of Munich to the national grid. The difference between both curves follows this backflow almost exactly (correlation 0.9998).

**Match with official records**
- Yearly sums from the files equal the totals SWM Infrastruktur must publish by law (EnWG section 23c) for load, feed-in and losses at every voltage level.
- SWM gives the city's consumption as 6.15 TWh for 2024 and expects about 6.2 TWh for 2025 [S18]. Our 6.51 TWh without losses is about 5% higher. The grid area also covers some neighbouring municipalities; how much this explains was not calculated.
- Solar power used directly inside a building is not in the file, so real consumption is slightly higher.

## 2. Prices 2025, monthly averages

| Month | Day-ahead, EUR/MWh [S2] | Hours below zero [S2] | Intraday ID3, EUR/MWh [S3] | Gas THE, EUR/MWh [S3] | CO2, German auction, EUR/t [S3] |
|---|---|---|---|---|---|
| Jan | 114.14 | 14 | 111.74 | 48.99 | 72.68 |
| Feb | 128.52 | 0 | 126.13 | 52.15 | 77.47 |
| Mar | 94.73 | 30 | 92.36 | 43.11 | 69.38 |
| Apr | 77.94 | 75 | 75.67 | 36.33 | 63.29 |
| May | 67.34 | 129 | 70.12 | 35.76 | 69.89 |
| Jun | 63.99 | 141 | 66.12 | 37.49 | 72.38 |
| Jul | 87.80 | 12 | 88.29 | 34.70 | 69.94 |
| Aug | 76.99 | 64 | 76.22 | 33.21 | 71.34 |
| Sep | 83.51 | 60 | 86.12 | 32.52 | 74.95 |
| Oct | 84.40 | 48 | 84.75 | 32.80 | 77.53 |
| Nov | 101.88 | 0 | 100.48 | 32.09 | 80.18 |
| Dec | 93.47 | 0 | 92.16 | 29.24 | 83.18 |
| **Year** | **89.32** | **573** | **88.95** | **37.27** | **73.50** |

| Series | Resolution | Missing | Min / max |
|---|---|---|---|
| Day-ahead DE-LU | 8,760 hours and 35,040 quarter hours | 0 | -250.32 / 583.40 EUR/MWh |
| Intraday ID3 | 8,760 hours | 0 | -218.43 / 923.65 EUR/MWh |
| Gas THE | daily value for all 365 days | 0 | 28.16 / 59.23 EUR/MWh |
| CO2 | latest auction price for all 365 days | 0 | 61.01 / 83.65 EUR/t |

- Check: the published CO2 average for 2025 is 73.86 EUR/t [S4]; ours differs by 0.5%, because every day counts equally here.
- Take day-ahead prices from SMARD. The hourly day-ahead series at Energy-Charts stops on 1 Oct 2025, when the market moved to 15 minutes.
- **Assumption to confirm, gas:** hub prices are normally per MWh of higher heating value (Hs), plant efficiencies use the lower value (Hi). If this holds for the series, multiply the gas price by approx. 1.11 before dividing by efficiency.

## 3. Weather 2025

| Month | Temperature, Munich city, C | Wind speed, Munich airport, m/s | Global radiation, Weihenstephan, kWh/m2 |
|---|---|---|---|
| Jan | 2.3 | 3.0 | 33.8 |
| Feb | 2.4 | 2.5 | 50.9 |
| Mar | 6.8 | 2.4 | 97.3 |
| Apr | 11.7 | 3.0 | 154.7 |
| May | 13.6 | 3.0 | 169.1 |
| Jun | 20.8 | 2.8 | 199.1 |
| Jul | 19.1 | 3.1 | 160.9 |
| Aug | 19.4 | 2.1 | 157.8 |
| Sep | 15.3 | 2.5 | 94.5 |
| Oct | 9.6 | 3.3 | 59.7 |
| Nov | 4.8 | 1.9 | 32.5 |
| Dec | 2.1 | 2.7 | 22.6 |

| Series [S5] | Station | Missing hours of 8,760 | Longest gap |
|---|---|---|---|
| Temperature | 03379 Munich city | 72 | 22 Apr 13:00 to 25 Apr 09:00 |
| Wind speed | 01262 Munich airport | 124 | 12 Jul 19:00 to 17 Jul 08:00 |
| Wind speed | 03379 Munich city | 73 | 22 Apr 14:00 to 25 Apr 10:00 |
| Global radiation | 05404 Weihenstephan | 34 | 23 Nov 05:00 to 23:00 |

- Monthly values ignore the missing hours.
- Weather times are UTC, the load file is in local time. Convert before combining.
- Wind speed is measured near the ground and must be scaled to hub height.

## 4. Large thermal plants in 2025

| Plant | Units | Net MW | Gross MW | Max heat, MW | Fuel | In operation since |
|---|---|---|---|---|---|---|
| HKW Sued GuD2 | GT61, GT62 | 2 x 146.3 | 2 x 146.5 | 428.8 (whole plant) | Gas | 2021 |
| | DT60 | 127.6 | 131.585 | | Gas | 2004 |
| HKW Sued old GuD1 | GT2, GT3 | 2 x 97.9 | 2 x 98.9 | 255.1 (as registered) | Gas | 1980 |
| HKW Nord Block 2 | T20 | 333 | 363 | 550 | Gas since summer 2024, before that hard coal | 1991 |
| HKW Nord Block 1 | T10 | 18 | 22.05 | 106.3 | Waste | 1991 |
| HKW Nord Block 3 | T30 | 22 | 27.8 | 59.6 | Waste | 1984 |
| HKW Freimann | GT11, GT12 | 52.5 + 52.8 | 53.2 + 53.5 | 113.1 (as registered) | Gas | 2021 |
| **Total** | | **1,094.2** | | | | |

Sources: capacity [S6]; heat output and second check of capacity [S7]; fuel change at Block 2 [S8].

**Checks**
- Nord gross: 363 + 22.05 + 27.8 = 412.9 MW. SWM publishes 412 MW [S8].
- Sued and Freimann gas units: 721.2 MW net in both [S6] and [S7].

**Efficiency**

| Plant | Electrical, net | Power + heat | Status |
|---|---|---|---|
| GuD2, no extra firing | 47.1% | 87.1% | Official, at 5 C and full load [S9]. Net or gross not stated |
| GuD2, maximum fuel input | approx. 41.9% | | Own calculation: 420.2 / 1,004 MW. Fuel input from the 2019 permit documents, so possibly from before the new turbines |
| Old GuD1, gas turbines only | approx. 30% | not found | Permit report, gas turbine value [S10] |
| Nord Block 2 | 38.3% | not found | Official for coal operation, 2019 [S11]. Value on gas not found |
| Nord Blocks 1 and 3, Freimann | not found | not found | Assumption needed |

- Why GuD2 has two values is not confirmed. Probable reason: 1,004 MW includes extra firing for more heat.
- Block 2 fuel input: 870 MW in the 2019 study [S11], 900 MW in the 2023 permit [S12]. With 900 MW the efficiency would be 37%.
- Block 2 minimum boiler load: 60%, based on coal operation [S11]. It may differ on gas.
- Block 2 was described in 2019 as a grid reserve plant that must supply 339 to 520 MW of heat in winter if GuD2 fails [S11].
- GuD2 is a back-pressure plant: it needs a use for its heat.

**Not part of 2025**
- Steam turbine DT1 of old GuD1, 79.7 MW: shut down in 2024 [S6].
- New GuD1 (GT11 145.7 MW and DT12 74.0 MW net): still registered as planned [S7]. SWM gives 215 MW power and 170 MW heat [S13]; efficiency in heating mode 47.3% electrical, 85.3% with heat [S9]. Use it for the future scenario.

## 5. Solar and wind

**Solar in the city of Munich** (own sum over the federal register [S7], MWp)

| Type | End 2024 | End 2025 | Units end 2025 |
|---|---|---|---|
| Rooftop, household | 118.2 | 145.5 | 15,666 |
| Rooftop, trade and services | 36.4 | 43.6 | 671 |
| Rooftop, public buildings | 13.8 | 16.3 | 395 |
| Rooftop, industry | 3.7 | 4.8 | 45 |
| Rooftop, farming | 3.0 | 3.3 | 82 |
| Rooftop, other or not stated | 14.8 | 17.4 | 910 |
| Ground-mounted | 1.6 | 10.9 | 8 |
| Plug-in balcony units | 3.6 | 6.7 | 7,339 |
| **Total** | **195.2** | **248.4** | **25,116** |

- Check: the City of Munich reports "almost 240 MWp" for the end of 2025 and approx. 220 GWh per year [S14]. Our sum is about 3.5% higher.
- Capacity grew by 27% during 2025. A fixed value for the whole year would be wrong at one end.

**Solar parks outside the city** (SWM [S15]): Auhofen 25 MWp (28.7 GWh per year), Ballersdorf 5.5 MWp (6.0 GWh), Niederhummel 3.5 MWp (4.1 GWh). Zengermoos, Garching, Stachusried and Wang are listed without capacity.

**Wind in the city:** 5.0 MW in total [S7]. Freimann 3.5 MW since 2021, approx. 7 GWh per year [S16]; Froettmaning 1.5 MW since 1999.
This is roughly 0.1% of demand. How to cover the required wind parks is a team decision.

## 6. Other renewables and storage

| Item | Value | Status |
|---|---|---|
| Hydro, SWM | 276.7 GWh in 2023 (251.9 in 2022) | Official [S17] |
| Geothermal power | 43.3 GWh in 2023; Sauerlach, Duerrnhaar and Kirchstockach with 5 to 6 MW each | Official [S17] |
| Power from the biogenic part of waste and sludge | 36.5 GWh in 2023 | Official [S17] |
| Leitzach pumped storage | 48 + 22 + 22 = 92 MW net | Official [S6] |
| Storage units in the city, end 2025 | 79.3 MW net, 11,375 units | Own sum [S7] |

- Geothermal and biogenic waste together form the "renewable thermal plants" the assignment asks for.
- These are SWM company figures. Some of the plants are outside the city.

## 7. Heat production (SWM, GWh)

| Source of heat | 2021 | 2022 | 2023 |
|---|---|---|---|
| Combined heat and power plants and heating plants | 4,399 | 3,584 | 3,466 |
| Geothermal | 317 | 556 | 560 |
| Biogas | 0.3 | 1.7 | 0 |
| Biogenic part of waste and sludge | 560 | 529 | 567 |
| **Total** | **5,277** | **4,670** | **4,593** |

- Source: [S17]. The columns add up to the published totals.
- The 2025 total and an hourly curve were not found. Plan: spread a yearly total over the hours using temperature.
- Do not assign the whole total to the gas plants: geothermal and waste cover part of it.

## 8. Sources

| ID | Source |
|---|---|
| S1 | SWM Infrastruktur, 15-min load file 2025, swm-infrastruktur.de |
| S2 | SMARD (Bundesnetzagentur), day-ahead price DE-LU, filter 4169: https://www.smard.de |
| S3 | Energy-Charts (Fraunhofer ISE): https://www.energy-charts.info/charts/price_spot_market/data/de/year_2025.json |
| S4 | Umweltbundesamt, press release on 2025 emissions trading revenue: https://www.umweltbundesamt.de/presse/pressemitteilungen/emissionshandel-21-milliarden-euro-fliessen-in-den |
| S5 | DWD Climate Data Center, hourly station data: https://opendata.dwd.de/climate_environment/CDC/observations_germany/climate/hourly/ |
| S6 | Bundesnetzagentur, Kraftwerksliste (CSV v=11): https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/Versorgungssicherheit/Erzeugungskapazitaeten/Kraftwerksliste/start.html |
| S7 | Marktstammdatenregister, public unit list: https://www.marktstammdatenregister.de/MaStR |
| S8 | SWM, emissions data HKW Nord: https://www.swm.de/unternehmen/klimaschutz-umweltschutz/emissionsdaten |
| S9 | SWM, Aktualisierte Umwelterklaerung 2023: https://www.swm.de/dam/doc/lokales-engagement/aktualisierte-umwelterklaerung-2023.pdf |
| S10 | Permit documents new GuD1, chapter 8 energy efficiency: https://www.uvp-verbund.de/documents-ige-ng/igc_by/5345D4C1-E5AE-4E97-B3E2-1FA9C3F9E8D3/073_08_Energieeffizienz_Erl%C3%A4uterungsbericht.pdf |
| S11 | Study on HKW Nord 2, 7 Oct 2019 (city council system): https://risi.muenchen.de/risi/dokument/v/5686066 |
| S12 | Regierung von Oberbayern, permit HKW Nord, 3 Jul 2023: https://www.regierung.oberbayern.bayern.de/mam/dokumente/bereich5/pfb/immissionsschutz/hkw-mue-nord/2023-07-03_bescheid_17_bimschg.pdf |
| S13 | SWM, Energiestandort Sued: https://www.swm.de/unternehmen/magazin/energie/energiestandort-sued |
| S14 | City of Munich, Masterplan Solares Muenchen: https://stadt.muenchen.de/infos/masterplan-solares-muenchen.html |
| S15 | SWM, solar energy: https://www.swm.de/unternehmen/solarenergie |
| S16 | SWM, wind turbine Freimann (read as search result only): https://www.swm.de/unternehmen/magazin/energie/windrad-freimann |
| S17 | SWM, Konsolidierte Umwelterklaerung 2024: https://www.swm.de/dam/doc/lokales-engagement/konsolidierte-umwelterklaerung-2024.pdf |
| S18 | SWM, Oekostrom fuer Muenchen: https://www.swm.de/unternehmen/magazin/energie/ausbau-erneuerbarer-energien-muenchen |

**Repeating the register query [S7]:** filter "Gemeindeschluessel" 09162000 for Munich, status "in operation", start date up to the cut-off day. The large SWM plants are filed under the short codes 09162 (Sued, Freimann) and 09184 (Nord), so a query for 09162000 alone misses them.
