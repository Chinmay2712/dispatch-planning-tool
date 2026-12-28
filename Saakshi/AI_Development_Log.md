# MAIT project: AI development log

Dec 28, 2026 · @saakshi aeron

## About this log

This log records how the team uses AI in the MAIT project (WS 2026/2027): each prompt, what the AI did, what it found, how the result was checked and what was decided. The AI tool is Claude (model Opus 5.6).

**Wording of prompts.** The prompts in Phase 1 were edited for language and structure after they were sent. Their content was not extended. The original messages are in the Claude chat.

## Overview of steps

| Step | Date | Topic | Outcome |
| --- | --- | --- | --- |
| 1.1 | 27 Dec 2026 | City proposal from the assignment requirements | Munich proposed, Cologne second |
| 1.2 | 27 Dec 2026 | Berlin and Frankfurt added | Munich narrowly ahead, Berlin second |
| 1.3 | 28 Dec 2026 | Pros and cons of Munich, Cologne and Berlin | Munich still preferred |
| 1.4 | 28 Dec 2026 | Risks of choosing Munich | Six modelling risks, capacity figure corrected |
| 1.5 | 28 Dec 2026 | Readability of the official data | Berlin readable, Munich not yet opened |
| 1.6 | 28 Dec 2026 | Full check of the Munich 2025 data | Complete and usable |
| 2.1 | 28 Dec 2026 | Review of Abhishek’s GitHub branch | Six files read, one AI error found |
| 2.2 | 28 Dec 2026 | Lecture slides turned into structured notes | Three decks covered, gaps listed |
| 2.3 | 28 Dec 2026 | Second review: Abhishek’s and Chinmay’s branches | Project plan and input data compared, five points to agree |

## Phase 1: City selection

### Step 1.1: Propose a city

**Prompt**

> **Context:** The project assignment (PDF) is attached. The first task is to select the supply area.
>
> **Task:** Review the requirements in the assignment and recommend the city that fits them best.

**Method.** Claude read the assignment, then searched for consumption, peak load, power plants and published grid data for Munich, Cologne and Hamburg.

**Result.** Munich was proposed: 6,150 GWh consumption in 2024, several plant types under one utility, and published 2025 grid data. Cologne reached about 5,680 GWh (2021), close to the 5,000 GWh minimum. Hamburg generates only a small part of its own electricity.

**Check.** Figures were taken from utility, grid operator and city sources. The data files had not been opened at this point.

### Step 1.2: Add Berlin and Frankfurt

**Prompt**

> **Task:** Extend the comparison to Berlin and Frankfurt.

**Method.** Claude applied the same points to both cities: consumption, peak load, local plants and load data.

**Result.** Berlin had the cleanest area boundary and the most accessible data (11,934 GWh and a 2,060 MW peak in 2025). Frankfurt used about 6,500 GWh in 2024, but its utility generated only about 1,550 GWh in 2025. The ranking became Munich, Berlin, Cologne, Frankfurt, Hamburg.

**Check.** Berlin’s consumption and peak load came from the grid operator’s annual report and disclosure page. No downloadable load file was found for Frankfurt.

### Step 1.3: Compare the three finalists

**Prompt**

> **Task:** List the advantages and disadvantages of Munich, Cologne and Berlin as the supply area for this project.

**Method.** Claude summarised the findings from steps 1.1 and 1.2. No new research was done.

**Result.** Munich offers the widest generation mix, Berlin the cleanest data and Cologne the simplest plant fleet. Munich stayed the preferred option.

### Step 1.4: Identify the risks of Munich

**Prompt**

> **Task:** Explain which points need particular attention if Munich is selected.

**Method.** Claude re-examined the earlier findings for Munich and its own assumptions.

**Result.** Six risks were identified:

- North plant Block 2 is not planned for continuous baseload
- South plant capacity may have changed in 2026
- District heating affects when plants run
- Much of the utility’s wind generation is far from Munich
- The grid area is larger than the city
- Adding up voltage levels counts electricity more than once

**Check.** This step corrected the available plant capacity used in step 1.1 (see Corrections).

### Step 1.5: Check whether the official data is readable

**Prompt**

> **Task:** Check the official grid data. Assess whether it is readable, easy to understand and suitable for this project.

**Method.** Claude tried to download the files for Munich and Berlin, then read parts of Berlin’s high-voltage load file through a web reader.

**Result.** Berlin’s file is a clear CSV with 15-minute values. Munich’s ZIP files could not be opened with the tools used, so no statement about them was made.

**Check.** The start of the year, both clock changes and the end of the file were inspected. Claude reported 31 December as missing; this was wrong (see Corrections).

### Step 1.6: Check the complete Munich data

**Prompt**

> **Context:** Munich is the planned supply area.
>
> **Task:** Check only the official Munich data and answer:
>
> 1. Is the complete official data available?
> 2. Can the tool be developed with it?
> 3. Is it easy to understand and work with?

**Method.** Claude opened the grid operator’s page in Chrome, read the six ZIP archives for 2025 and ran a script over all 22 CSV files. The script checked row counts, blank, zero and negative values, minimum, maximum and yearly energy.

**Result.** The data is complete and usable. Each file holds 35,044 rows: 35,040 valid quarter-hours and four zero rows for the hour skipped on 30 March. Total feed-in was about 6,800 GWh, with a peak of about 1,134 MW on 16 December at 12:45.

**Check.** Yearly totals calculated from the files were compared with the published values:

| Quantity | From files (GWh) | Published (GWh) |
| --- | --- | --- |
| Load, high voltage | 5,965.8 | 5,965.8 |
| Load, high to medium voltage | 6,070.1 | 6,070.1 |
| Load, low voltage | 3,743.2 | 3,743.2 |
| Feed-in, high voltage | 2,275.7 | 2,275.7 |
| Grid losses | 232.0 | 232.0 |

## Corrections during Phase 1

Four AI statements were corrected, and one inconsistency was found in the official source.

| Found in | First statement | Correction | Reason |
| --- | --- | --- | --- |
| Step 1.2 | Cologne is the second choice | Berlin is the second choice | Berlin had not been researched in step 1.1 |
| Step 1.4 | About 1,110 MW of local thermal capacity is available | Nearer 800 MW in normal operation | Block 2 is mainly kept for grid stability; its size of roughly 300 MW is still unconfirmed |
| Step 1.6 | Use the high-to-medium voltage load (6,070 GWh) as demand | Use the sum of all feed-ins (about 6,800 GWh, including losses) | One voltage level misses part of the load |
| Step 1.6 | Website: high-to-medium voltage peak on 16 December | File: 28 January, 12:30 to 12:45 | The website and the file disagree; the file is used |

**Berlin 2025 file (step 1.5).** Claude reported that 31 December was missing. In fact, 96 rows on 1 May have broken date stamps (`#BEZUG!`), and every later date label is one day too early. The year is complete once the dates are rebuilt from the row order. Abhishek’s prompt log (error E5) had already recorded this, and the broken rows were then confirmed in the official file.

## Decision and open points

The team plans to use Munich, defined as the SWM Infrastruktur electricity grid area with base year 2025. Final confirmation by the team is still open.

- [ ] Confirm Munich as the supply area and note who decided and when
- [ ] Have a team member repeat the Munich data check independently
- [ ] Confirm the electrical capacity of North plant Block 2 and the South plant
- [ ] Open the sources marked as search extracts before citing them in the paper

## Phase 2: Preparation

The prompts in this phase were also edited for language and structure after they were sent.

### Step 2.1: Review Abhishek’s work

**Prompt**

> **Task:** Check the branch “Abhishek” in the team’s GitHub repository. Read all files in it and take them into account in the further project work.

**Method.** Claude cloned the repository and read all six files on the branch.

**Result.** The branch holds the progress log, assignment checklist, lecture notes and prompt log; there is no code yet. Abhishek’s Munich figures (6.79 TWh total supply, 45% generated locally) match step 1.6.

**Check.** His error E5 contradicted step 1.5. The official Berlin file was read again and confirmed that he was right (see Corrections).

### Step 2.2: Structure the lecture slides

**Prompt**

> **Context:** Three lecture slide decks are attached (V1, V2 and V3.1). They may help in developing the final tool.
>
> **Task:** Keep the decks as reference material for the project and keep a structured version of them.

**Method.** Claude read the text of all three decks and viewed the main chart and table slides as images.

**Result.** Structured notes link lecture content to the parts of the tool, with slide numbers. The most useful slide describes the five scheduling steps from forward trading to schedule nomination (V3.1, slide 29). The notes are kept as a private file because the slides may not be passed on.

**Check.** Chart values were compared with the slide images. Two slides give different start values for primary control (10 mHz and 20 mHz), so an official source is needed.

### Step 2.3: Review both teammates’ branches

**Prompt**

> **Task:** Read the team’s GitHub repository again, covering both Abhishek’s and Chinmay’s branches.

**Method.** Claude fetched the latest commits and read all new and changed files on both branches.

**Result.** Chinmay added a project plan with 12 modules (F1 to F12), acceptance criteria and a schedule. Abhishek added a file with Munich prices, weather and plant data for 2025. Together they close most data gaps. Five points still need a team decision:

- Definition of the supply total: 6.74 to 6.80 TWh, depending on the voltage levels counted
- Old South unit GuD 1 (196 MW): include it in the base case or not
- North Block 2 (333 MW): normal plant or reserve
- Wind: contracted parks outside the city
- Roles for modules F1 to F12

**Check.** The figures of all three team members were compared. The advice in step 1.6 to use the measured load as the demand curve was changed: demand should be modelled from standard profiles, and the measured load kept for validation, as Chinmay’s plan proposes.

## Sources for Phase 1

**Opened and read, fully or in part**

- [SWM Infrastruktur, electricity grid data 2025](https://www.swm-infrastruktur.de/netzzugang/unser-netz/netzstrukturdaten-strom)
- [SWM, renewable generation and Munich consumption](https://www.swm.de/unternehmen/magazin/energie/ausbau-erneuerbarer-energien-muenchen)
- [Stromnetz Berlin, disclosure page 2025](https://www.stromnetz.berlin/en/about-us/disclosure-requirements/enwg/)
- [Stromnetz Berlin, annual report 2025](https://www.stromnetz.berlin/files/globalassets/dokumente/geschaftsfuhrung/geschaeftsbericht-2025.pdf)
- [City of Cologne, greenhouse gas balance 2021](https://api.watch.kausal.tech/documents/515/Ergebnisbericht_Treibhausgasbilanz_2021_Klimaschutzplaner.pdf)
- [RheinNetz, electricity grid data 2025](https://www.rheinnetz.de/ueber-rheinnetz/netzinformationen/strukturmerkmale-strom/)
- [RheinEnergie, annual report 2025](https://www.lobbyregister.bundestag.de/media/14/7f/810135/geschaeftsbericht-2025.pdf)
- [Mainova, data sheet 2025](https://www.mainova.de/resource/blob/167252/e60e39033adbc05f64e2d7c4fedf96d7/gb-mainova-datentafel-2025-data.pdf)

**Seen only as search extracts**

- [SWM, combined heat and power plants](https://www.swm.de/unternehmen/kraft-waerme-kopplung) (South plant, 698 MW)
- [SWM, emissions data](https://www.swm.de/unternehmen/nachhaltigkeit/emissionsdaten) (North plant, 412 MW)
- [SWM, phase-out of fossil energy](https://www.swm.de/magazin/energie/klimaneutralitaet-energieerzeugung-muenchen) (operation of Block 2)
- [ingenieur.de](https://www.ingenieur.de/technik/fachbereiche/kuenstliche-intelligenz/zu-wenig-strom-fur-ki-wie-deutschland-jetzt-anschlusse-fur-rechenzentren-verteilt/) (Frankfurt consumption 2024)
- [Statistik Nord](https://www.statistik-nord.de/fileadmin/Dokumente/SI25_182.pdf) (Hamburg generation 2024)
