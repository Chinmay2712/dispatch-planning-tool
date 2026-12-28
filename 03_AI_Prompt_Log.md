# AI Prompt and Verification Log

Evidence for the video and paper (brief items B1-B7, C1, C2). Read `00_Progress.md` first.
Started 28 Dec 2026. AI used so far: Claude Opus 5.6. P1-P10 come from one chat, P11 from a second one.

## How we use this file
1. Log the whole cycle, not only the good prompts: **spec -> prompt -> result -> check -> fix**. The assignment asks for weaknesses, errors and corrections too.
2. Quote prompts exactly as typed, including typos.
3. Rating: GOOD = usable after checking. PARTLY = needed a correction or follow-up. WEAK = had to be redone.
4. A rating needs evidence (a number, a source, a test). "Looks right" does not count.
5. Ratings below are Claude's proposals. **The team must confirm them**: Claude should not grade its own work.
6. Mark the best examples with [VIDEO].

## Part 1: Prompt log

### P1. Turn the PDFs into notes (22 Dec 2026)
- **Spec:** none yet (preparation)
- **Prompt (extract):** "First go through the assignment pdf and understand it, then ans this question [...] Let me know if the pdfs are readable by you [...] so that you can create a .md file or something so you dont have to spen a lot of token to always recisit the pdfs"
- **Result:** `01_Assignment_Brief.md` (checklist) and `02_Lecture_Notes.md`
- **Check:** assignment read in full; key slide charts read from images; a word search showed that the slides do not explain merit order, EnWG or spot markets
- **Rating:** GOOD | Team confirmed: [ ]
- **Why it worked:** order of steps given (read first, then answer) and the purpose stated (save tokens)

### P2. Set working rules (22 Dec 2026)
- **Spec:** none (method)
- **Prompt:** "Also let's set some rules for this chat: 1. Do not write any code without my permission 2. Do not create any file without my permission 3. Keep a md file which contains the progress that we make in this chat which you can read at the start everytime I'll add more later as I think of them"
- **Result:** progress file; the team keeps control over code and files
- **Check:** not a technical result
- **Rating:** GOOD | Team confirmed: [ ]
- **Why it worked:** short, numbered, each rule can be checked. Shows the students acting as lead engineers

### P3. Compare regions by available data (22 Dec 2026) [VIDEO]
- **Spec:** requirements A1, A2 (area of at least approx. 5,000 GWh, reliable sources)
- **Prompt:** "I want you to do deep research on the data availability on German regions so that we can pick the region with the most data available as i think data is king. Rank atleast 5 choices that would work. Think of all the possibilities and problems we may face during ding the assignment on the selected region. Make yours and our life easier by doing this part thouroghly as the region we decide will make our lives easy or hard"
- **Result:** ranking of 7 areas
- **Check:** files opened later (P5, P6, P7). Berlin stayed first. Other points changed: Hamburg load file "not found" but it exists; Frankfurt approx. 6.5 TWh estimated, 5.12 TWh measured
- **Rating:** PARTLY | Team confirmed: [ ]
- **Lesson:** goal, criterion and number of options were clear, but the prompt did not ask to open the files. Ask for tested data, not listed data

### P4. Small area in Baden-Württemberg (22 Dec 2026) [VIDEO]
- **Spec:** A1
- **Prompt:** "can we pick a small part of Baden-Württemberg that satisfies our criteria and also is a bit interesting?"
- **Result:** Claude recommended the Karlsruhe region
- **Check:** file test (P5) showed that only 1.46 of 6.7 TWh (approx. 22%) is measured
- **Rating:** WEAK, recommendation withdrawn after the test | Team confirmed: [ ]
- **Lesson:** "a bit interesting" cannot be measured, so data quality was not weighed enough. State measurable criteria

### P5. Test the load files (22 Dec 2026) [VIDEO]
- **Spec:** A2, A4
- **Prompt:** "yes you have the permission to do so. Also do the same with the frieburg and neighbours so we can comapre"
- **Result:** completeness, gaps, peak and yearly energy for five grid operators
- **Check:** errors E1-E3 found
- **Rating:** GOOD | Team confirmed: [ ]
- **Why it worked:** same test on both options, so they can be compared fairly

### P6. Test Berlin, Munich, Hamburg (22 Dec 2026) [VIDEO]
- **Spec:** A2, A4
- **Prompt:** "What I would want you to do is to do the file test on berlin, munich and hamburg. Decide the best case scenario based on your test. Go step by step and think of possible hurdles that we can face and also if these are tacklable. Make the same table you made with green yellow and red"
- **Result:** tested comparison with hurdles and fixes per step
- **Check:** yearly sums compared with the operators' published totals. This exposed Claude's own error (E5)
- **Rating:** GOOD after correction | Team confirmed: [ ]
- **Why it worked:** names the test, the decision rule, the hurdles and the output format

### P7. Same tests on Cologne and Frankfurt (22 Dec 2026)
- **Spec:** A2, A4
- **Prompt:** "also do same tests on colonge and frankfurt and make table for all regions to compare"
- **Result:** one table for all regions; Cologne moved up to second place
- **Check:** errors E7, E8 found; peak matches the published value
- **Rating:** GOOD | Team confirmed: [ ]
- **Why it worked:** reuses a test that was already proven

### P8. Explain merit order and heat (22 Dec 2026)
- **Spec:** A7, A11 (understanding before specifying)
- **Prompt:** "can you explain bit about merit order and why berlin is better suited? Aslo you mentioned there are some complications due heat or smethng, explainnthat too" and follow-up "to understand abit more on make or buy, does the merit order cahange based on season?"
- **Result:** explanation of marginal cost, heat income and make or buy
- **Check:** later supported by P9 numbers; still needs a literature source for the paper
- **Rating:** GOOD | Team confirmed: [ ]

### P9. Munich: from opinion to test (28 Dec 2026) [VIDEO]
- **Spec:** A2, A7, A11
- **Prompt 1:** "Tell pros and cons of Munich"
- **Prompt 2:** "Get the data of Munich and see if it is workable"
- **Result 1:** Claude said plant efficiencies would have to come from literature and expected a flat merit order
- **Result 2:** fuel input found in permit documents, so efficiency can be estimated (approx. 43% and 32%); cost compared with 365 real daily prices
- **Check:** monthly averages of the prices match SMARD within 0.11 EUR/MWh; result fits the real feed-in (January approx. 540 MW, August approx. 54 MW)
- **Rating:** Prompt 1 PARTLY, Prompt 2 GOOD | Team confirmed: [ ]
- **Lesson:** asking for a test corrected the answer from asking for an opinion

### P10. Update the shared team doc (28 Dec 2026)
- **Spec:** none (team coordination)
- **Prompt:** "i would want to update the artifact bijli vibagh based on our progress md and under my name abhishek"
- **Result:** Abhishek's four status fields filled in from `00_Progress.md`; nothing else in the doc changed
- **Check:** fields were empty before writing; compared with the progress file. Open point: our old GuD1 estimate uses 269 MW, while Chinmay's net figures in the doc imply 196 MW (616-420)
- **Rating:** GOOD | Team confirmed: [ ]

### P11. Close the Munich data gaps (28 Dec 2026) [VIDEO]
- **Spec:** A2, A5, A7
- **Prompt:** "Close data gaps first"
- **Result:** complete 2025 power, gas and CO2 prices; plant list with net capacity; PV split by household; most plant efficiencies
- **Check:** Nord gross capacity 412.9 MW vs 412 MW published; CO2 mean 73.50 vs 73.86 EUR/t; PV 248.4 vs "almost 240" MWp. Errors E10-E12 found
- **Rating:** PARTLY, four items still open | Team confirmed: [ ]
- **Lesson:** the short prompt worked because the gaps were already listed in `00_Progress.md`

### P12. Put the data into one file (28 Dec 2026)
- **Spec:** A2, A3
- **Prompt:** "also can you create a file for thw data you extracted and closed the gaps on?"
- **Result:** `04_Munich_Data.md` with values, status, checks, limits and sources
- **Check:** monthly values average back to the yearly values; solar types add up to the total; error E13 found
- **Rating:** GOOD | Team confirmed: [ ]
- **Lesson:** writing data down with its source exposed a gap in the register query

### P13. Project plan (28 Dec 2026)
- **Spec:** B1 (preparation)
- **Prompt:** "no before that we need to make a proper plan for everything that we need to do" and follow-up "Create the file"
- **Result:** `05_Project_Plan.md`, based on Chinmay's plan, with listed changes
- **Check:** every requirement ID of the brief appears in the plan
- **Rating:** GOOD | Team confirmed: [ ]
- **Lesson:** reading the teammates' branches first avoided a second, competing plan and closed one data gap (reBAP)

### P14. Team decisions and demand check (28 Dec 2026) [VIDEO]
- **Spec:** A1, A2, A15
- **Prompt (extract):** "D4: how do we match it with the official records. how did you calculate this?" and "explain what EnWG note means, we are layman and not native speakers"
- **Result:** demand recalculated from all quarter-hours; EnWG task explained in simple words
- **Check:** file sums equal the published yearly totals at every voltage level; error E14 found
- **Rating:** GOOD | Team confirmed: [ ]
- **Lesson:** asking "how did you calculate this?" exposed a wrong definition

## Part 2: Errors found and fixed

| ID | Date | Step | Spec / prompt | Problem found | Fix | How verified |
|---|---|---|---|---|---|---|
| E1 | 22 Dec 2026 | Load file check (exploratory script run in the browser) | Check completeness, gaps, min/max, annual sum | Netze BW writes 0 kW for the missing hour on 30 Mar 2025, which would look like a blackout | Treat these 4 values as missing | Located the 4 zero rows, 02:00-02:45 |
| E2 | 22 Dec 2026 | Same | Same | Timestamps differ: Karlsruhe/Netze BW mark the start of the interval, naturenergie/E-Werk the end | Shift to one convention, use UTC | First and last rows compared |
| E3 | 22 Dec 2026 | Same | Same | E-Werk Netze load goes negative (backfeed from solar etc.) | Add local feed-in back to get real demand | Min -169.6 MW at HS/MS |
| E4 | 22 Dec 2026 | Load file check, Berlin 2025 | Check completeness, gaps, annual sum | Broken date stamps on 1 May; every later date label is one day too early, so Sundays look like Saturdays | Ignore the date column, rebuild timestamps from row position | Weekday averages: by row position the lowest day is Sunday, by label it is Saturday. 1 May (holiday) is low by position |
| E5 | 22 Dec 2026 | Same | Same | AI ERROR: Claude first reported "31 December is missing" for Berlin. Its script had silently skipped 96 rows with broken dates | Count skipped rows and compare the sum with the operator's published total | Sum 11,752 GWh vs published 11,778 GWh exposed it; corrected sum matches |
| E6 | 22 Dec 2026 | Load file check, Hamburg 2025 | Same | 1 March stored as Excel day numbers (45717) | Convert Excel numbers to dates | Corrected sum 9,914 GWh matches published 9,913.5 GWh |
| E7 | 22 Dec 2026 | Load file check, Cologne 2025 | Check completeness, skipped rows, min/max, sums | Column says kW but holds kWh per 15 min; used as is, power is 4 times too low | Multiply by 4 to get kW | Max x 4 = 927.4 MW, equals the published peak of 927,435 kW |
| E8 | 22 Dec 2026 | Load file check, Frankfurt 2025 | Same | PDF summary and CSV disagree on HV feed-in | Use the CSV | Upstream 4,636.8 + feed-in 493.6 = 5,130.4 GWh = demand 5,121.1 + losses 9.3 GWh |
| E9 | 28 Dec 2026 | Munich cost test (exploratory script, not saved) | Compare estimated plant cost with 2025 daily prices | Heat credit decides the result: same plant is competitive on 156-199 days with it and 4-5 days without it | Specify heat income explicitly in the merit order | Monthly averages of the 365 prices match SMARD monthly values within 0.11 EUR/MWh |
| E10 | 28 Dec 2026 | Munich plant data | Find open plant facts | AI ERROR: the first cost test used outdated plants. Old GuD1 was counted with its steam turbine (shut down 2024), GuD2 with its old gas turbines (43% instead of 47.1%) | Use the current Kraftwerksliste and SWM efficiencies; repeat the cost test | 2 x 97.9 = 195.8 MW, matches the 196 MW in the team doc |
| E11 | 28 Dec 2026 | Register query for Munich PV | Sum PV by type | The location filter was ignored at first and returned plants from Muenster | Correct the filter text; check the municipality of every record | All 31,408 PV units returned are in Munich |
| E12 | 28 Dec 2026 | Plant search | Find Nord Block 2 data | AI ERROR: a search summary said Block 2 is a coal unit and not a gas unit | Open the primary source | Kraftwerksliste lists it as natural gas; SWM: converted in summer 2024 |
| E13 | 28 Dec 2026 | Register query for Munich plants | Sum units by type | The query missed all large SWM plants, because the register files them under short area codes without a municipality | Query 09162 and 09184 as well | Gas units then give 721.2 MW, equal to the Kraftwerksliste. No solar units under 09162 |
| E14 | 28 Dec 2026 | Munich demand | Define yearly demand | AI ERROR: 6.79 TWh was used as total supply, but this sum also counts power flowing back out of Munich | Use high-voltage load plus feed-in below it: 6,745 GWh | Difference follows the backflow curve (correlation 0.9998); same result as Chinmay (6.74 TWh, 1,129 MW) |

Best example for the video: **E5**, an error made by the AI itself and caught by comparing with an official total.

## Part 3: What makes a prompt work for us
- Ask for a test with real data, not an opinion (P4 vs P5, P9)
- Name the decision rule and the output format (P6)
- Ask for problems and whether they can be solved (P3, P6)
- Run the same test on every option (P5, P7)
- Always compare with an official number (E5, E6, E7)

**Gap:** the prompts so far are research prompts. None was derived from a written specification, because no specifications exist yet. The assignment requires this for development (B1, B2), so Part 4 applies from the first line of code.

## Part 4: Template for development prompts

**Prompt structure**
1. Role and task: which function, for which spec ID
2. Inputs: files, units, time step, time zone
3. Output: format, units
4. Assumptions and limits from the spec
5. Acceptance criteria: numbers that decide pass or fail
6. Edge cases: missing values, clock change, extreme values
7. "List your assumptions and anything you are unsure about"

**Log entry**

### P_. Title (date)
- **Spec:** ID and version
- **Who:** team member | **AI model:**
- **Prompt:** exact text
- **Result:**
- **Check:** test, expected value, actual value
- **Peer review:** reviewer, angle (technical, economic, data quality, usability), comment, accepted or rejected and why
- **Revised prompt:** if needed
- **Rating:** GOOD / PARTLY / WEAK | Team confirmed: [ ]
- **Lesson:**
