# Assignment Brief: Power Plant Dispatch Planning Tool

Source: `Assignment MAIT WS2026-2027.pdf` (3 pages, Prof. Freiburg, TH Köln). Condensed; every requirement kept. For exact wording, check the PDF.
Lecture facts are in `02_Lecture_Notes.md`.

## Key facts
- Build a **Python tool** that schedules electricity generation over time for a real German supply area.
- Teams of 2-3. **Deadline 25 January 2027** (upload to ILU, per lecture V1 slide 4).
- Mandatory: needed to be allowed to sit the exam. 25-40% of exam questions relate to the assignment (V1 s4).
- **Out of scope:** detailed grid topology, power flow calculations, detailed legal analysis.
- Three outputs: Python tool, 10-12 min video, IEEE-style paper (max 3 pages).

## A. Tool requirements

### Area and demand
- [ ] A1 Choose a realistic German area (large city, region or municipal supply area), annual consumption at least approx. **5,000 GWh**
- [ ] A2 Define it from original, reliable sources (network operators, utilities, suppliers, official statistics, regulators)
- [ ] A3 Reference all data sources and assumptions clearly
- [ ] A4 Break annual consumption into a time-resolved load profile for one year with seasonal, weekly and daily variation, suitable for dispatch planning and scenarios

### Generation
- [ ] A5 Include residential PV, solar parks, wind parks, conventional thermal plants, renewable thermal plants
- [ ] A6 Model technical availability, and weather dependency where applicable
- [ ] A7 Dispatch by **merit order** with appropriate technical and economic assumptions
- [ ] A8 Implement **and visualize** both the merit order and the resulting dispatch

### Markets and economics
- [ ] A9 Model the overall scheduling process including economics and trading/market activity
- [ ] A10 Distinguish, and link correctly to the dispatch logic: long-term contracts, day-ahead scheduling, intraday adjustments, spot market concepts, balancing power/control energy, bilateral or peer-to-peer supply contracts
- [ ] A11 **"Make or buy"** process of plant operators, based on the day-ahead market and long-term contracts already fixed
- [ ] A12 Overview of the economics of the included plants over one year

### Control energy
- [ ] A13 Show when balancing energy is needed (forecast deviations, unplanned demand peaks, reduced renewable generation)
- [ ] A14 Clearly explain planned dispatch vs activated balancing energy

### Legal
- [ ] A15 Reflect the EnWG in assumptions and discussion: secure supply, market roles, balancing responsibility, system operation

### Scenarios (at least these)
- [ ] S1 Normal operation over one representative year
- [ ] S2 Planned or unplanned demand peaks
- [ ] S3 Weather-related deviation, e.g. low PV on a summer day
- [ ] S4 At least one future scenario: EV integration, battery integration, or very high renewable share

## B. Required development method (assessed, not optional)
AI may be used as a "virtual development team". Students are the lead engineers, fully accountable for results, code, assumptions and conclusions. AI output must be critically reviewed, verified, corrected and documented.

- [ ] B1 **Specifications first**, for the whole tool and each component (e.g. demand profile, generation, merit order, dispatch, balancing, scenarios, data import, visualization). Each states: purpose, inputs, outputs, assumptions, limitations, objective acceptance criteria
- [ ] B2 **Precise prompts derived from the approved specs**; vague prompts are explicitly insufficient
- [ ] B3 **Verification per AI-supported step**: literature, official data, physical/economic principles, plausibility, benchmarks, unit tests where applicable, input/output consistency
- [ ] B4 Assess correctness, efficiency and robustness (changed inputs, missing/extreme values, different scenario assumptions)
- [ ] B5 **Structured peer review** by team members from technical, economic, data-quality or usability angles; specific, justified, linked to specs and criteria
- [ ] B6 Evaluate the feedback, decide what is valid, turn it into revised prompts/tasks, integrate improvements
- [ ] B7 Defend how far the tool meets the requirements, remaining limitations, and how verification supports reliability

**Practical consequence:** save specs, prompts, AI answers, test results, reviews and fixes from day one. The video and paper both need concrete examples of errors found and corrected.

## C. Deliverables
Both must show the verification, review and improvement method, not only the final result.

### C1. Video, 10-12 minutes, clear English
Speaking time shared appropriately across the team; presenters visible in front of the presentation screen; slides + explanations + screencasts. Must cover:
- [ ] objective and scope
- [ ] structure and main functions of the tool
- [ ] modelling of demand, generation, merit order, dispatch, balancing energy, scenarios
- [ ] AI-supported development method
- [ ] AI interaction examples, including how specs became prompts
- [ ] feedback and review process for AI results
- [ ] verification cycles
- [ ] concrete weaknesses/errors and how they were corrected
- [ ] demo of the final tool with screencasts
- [ ] final assessment against the requirements

### C2. IEEE-style paper, max 3 pages
Focus: how the tool was developed, verified and improved. Must include:
- [ ] short introduction to the objective
- [ ] program structure and main components
- [ ] specification-based development approach
- [ ] AI as virtual development team
- [ ] prompting strategy derived from the specs
- [ ] verification methods for correctness, efficiency, robustness
- [ ] objective comparisons (plausibility, literature, benchmarks, official data)
- [ ] peer-feedback or simulated review process
- [ ] examples of verification cycles and improvements
- [ ] conclusion on requirement fulfilment and limitations

Correctness/performance claims need verification evidence, not AI statements alone.

## D. Left open by the assignment (team decides)
- Supply area and reference year
- Time step. Not specified; lecture V3 s21 mentions averaging loads over 10-15 min
- Interface type (script, notebook, dashboard)
- Whether code must be submitted: the Deliverables section lists only video and paper. **Ask the professor.**
- Grading weights: none given
