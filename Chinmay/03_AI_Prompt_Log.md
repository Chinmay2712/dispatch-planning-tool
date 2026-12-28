# AI Prompt and Verification Log: Chinmay

Evidence for the video and paper. Read `00_Progress.md` first.
Started 28 Dec 2026. AI used so far: Claude Opus 5.6 in Claude Code. All entries come from one chat.
IDs start with **C** (CP1, CE1) so they do not clash with Abhishek's P and E numbers. Requirement IDs (A1, B1 ...) refer to Abhishek's `01_Assignment_Brief.md`.

## How we use this file
Same rules as Abhishek's log:
1. Log the whole cycle: **spec -> prompt -> result -> check -> fix**, including weak results.
2. Quote prompts exactly as typed, including typos.
3. GOOD = usable after checking. PARTLY = needed a correction or follow-up. WEAK = had to be redone.
4. A rating needs evidence: a number, a source or a test.
5. Ratings are Claude's proposals. **The team must confirm them.**
6. Mark the best examples with [VIDEO].

## Part 1: Prompt log

### CP1. Make a project plan (28 Dec 2026)
- **Spec:** none yet (preparation); input was the assignment PDF
- **Prompt:** "form a detailed plan"
- **Result:** `Dispatch_Project_Plan.md`, first version
- **Check:** worked cost example recalculated (CE1). Several data assumptions failed when tested in CP2 (CE4, CE5)
- **Rating:** PARTLY | Team confirmed: [ ]
- **Lesson:** a short prompt gave a complete structure, but it did not ask for tested data, so untested sources were listed

### CP2. Pros and cons of Munich, with data check (28 Dec 2026) [VIDEO]
- **Spec:** A1, A2, A3
- **Prompt:** "give all the cons and pros of choosing munich and check all the data avaialable"
- **Result:** pros and cons, tested data table, plant list, substitutes for missing data (plan section 5)
- **Check:** files opened and values counted. Day-ahead mean of 89.32 EUR/MWh equals the Bundesnetzagentur figure. Two ways of adding up grid supply differ by 0.3% (6,744.6 and 6,765.8 GWh)
- **Rating:** GOOD after corrections CE2 and CE3 | Team confirmed: [ ]
- **Why it worked:** it asked to check the data, not only for an opinion

### CP3. Connect the shared team doc (28 Dec 2026)
- **Spec:** none (team coordination)
- **Prompt (extract):** "whenever i start working in this chat, i want you to first read the latest update and then start what i ask, and when closing or leaving the chat, i want you to make an entry in it (like keeping a log)."
- **Follow-ups:** "dont add any entry for now", "add the progress what i have done until no", "combine B and C, entry only when i ask and alsways show me first"
- **Result:** the doc is read before work; entries only on request, with the draft shown first
- **Check:** not a technical result. Limit found: Claude cannot detect when a chat is closed
- **Rating:** PARTLY, the rule changed after first use | Team confirmed: [ ]
- **Lesson:** state who approves text before it reaches a shared document

### CP4. Set up the repository branch (28 Dec 2026)
- **Spec:** none (method)
- **Prompt (extract):** "never push anything onto the main branch, create a new branch for my name, and push any code we start working on onto that branch, we will, merge later onto the main branch."
- **Follow-up:** "Use private email"
- **Result:** branch `chinmay`, local block for pushes to `main`, private commit email
- **Check:** `main` and `chinmay` pointed to the same commit after the push; the block refused `main` and allowed `chinmay` when tested
- **Rating:** GOOD | Team confirmed: [ ]
- **Why it worked:** clear rule that can be tested

### CP5. Create matching log files (28 Dec 2026)
- **Spec:** B2, B3 (documentation of AI use)
- **Prompt:** "check abhishek's branch and create a similar logging files for me too, and create a specific folder or use the git repos folder to save all these files. evenn the Dispatch Project plan.md file"
- **Result:** this file, `00_Progress.md`, and the plan, all in `Chinmay/`
- **Check:** compared with Abhishek's log. This explained the different supply totals (6.79 and 6.74-6.77 TWh)
- **Rating:** open, Chinmay to review | Team confirmed: [ ]

## Part 2: Errors and data problems found

| ID | Date | Step | Problem found | Fix | How verified |
|---|---|---|---|---|---|
| CE1 | 28 Dec 2026 | Cost example in the plan | AI ERROR: marginal cost written as 83.26 EUR/MWh | Corrected to 83.25 | Recalculated: 30/0.55 + 0.202/0.55 x 70 + 3 = 83.2545 |
| CE2 | 28 Dec 2026 | Search for Munich grid data | AI ERROR: the search summary mixed in figures from a different utility also called SWM (126.9 GWh at medium voltage) | Used only the official SWM Infrastruktur page | Official medium-voltage figure is 5,524 GWh |
| CE3 | 28 Dec 2026 | Imbalance price check | AI ERROR: check script read the wrong column and reported 0 rows | Read the date from the second column | 35,040 values, equal to a full year |
| CE4 | 28 Dec 2026 | Weather data | Plan assumed DWD Munich radiation data was usable; all 52,560 global radiation values for 2025 are missing at both Munich stations | Use Open-Meteo, checked against Weihenstephan-Dürnast | Missing values counted per station |
| CE5 | 28 Dec 2026 | Solar acceptance criterion | Plan relied on PVGIS, which is offline until 4 January | Compare with the city's figure: 220 GWh from 240 MWp | 917 kWh per kWp |
| CE6 | 28 Dec 2026 | Load file import | 30 March has four zero rows, 26 October has 100 rows, last row is labelled 1 January 2026 | Handle in the import specification | Rows counted per day |
| CE7 | 28 Dec 2026 | SWM environmental statement | Row labels shift when text is extracted from the PDF, so values can be matched to the wrong plant type | Check that the parts add up to the total | 2,130.1 + 314.8 + 7.7 + 8.5 + 49.7 + 42.8 = 2,553.5 GWh, equal to the published total |

Best example for the video: **CE2**, a believable but wrong number, caught by opening the official source.

## Part 3: What makes a prompt work for us
- Ask to open and count the data, not only to list sources (CP1 vs CP2)
- Compare every total with an official number (CE2, CE7)
- Treat "0 rows" or "no errors" as suspicious until checked (CE3)
- Say who approves before something is published (CP3)

**Gap:** no prompt so far was derived from a written specification, because none exists yet. The assignment requires this for development (B1, B2).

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

### CP_. Title (date)
- **Spec:** ID and version
- **Who:** team member | **AI model:**
- **Prompt:** exact text
- **Result:**
- **Check:** test, expected value, actual value
- **Peer review:** reviewer, angle (technical, economic, data quality, usability), comment, accepted or rejected and why
- **Revised prompt:** if needed
- **Rating:** GOOD / PARTLY / WEAK | Team confirmed: [ ]
- **Lesson:**
