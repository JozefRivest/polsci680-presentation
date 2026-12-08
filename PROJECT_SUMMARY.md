# Missing the Train — project summary and working notes

Summary of the project as presented in `presentation.qmd` (POLSCI 680 grant-proposal presentation, APSA Doctoral Dissertation Research Improvement Grant format), and of the revision work done on the slides in December 2026.

---

## 1. The project in brief

**Research question.** Do voters punish governments for *politically allocated* losses, and where does loyalty hold?

**Case.** Municipalities bypassed by the Kyushu Shinkansen. Openings were staggered: 2004 (Shin-Yatsushiro–Kagoshima-Chūō), 2011 (Hakata–Shin-Yatsushiro), and 2022 (Nishi-Kyushu, Takeo-Onsen–Nagasaki). Trains do not stop in every town, so towns along the same corridor become infrastructure winners or losers.

**Gap.** Existing work covers four things:

- who gets public goods (allocation);
- how autocrats use infrastructure for control;
- what infrastructure does to local economies;
- how "left behind" places vote.

The political effects of infrastructure on *losers* are thinly studied. Existing studies are historical or non-democratic. The "left behind" studies look at market-driven decline in settings where populists are on the ballot. Bypass differs on both counts: **a political decision creates the loss**, so voters have someone to blame.

**Theory (four steps).**

1. **Relative loss:** activity concentrates around stations.
2. **Place-based grievance:** "decision-makers ignore places like ours."
3. **Attribution:** because placement is political, the grievance has a target.
4. **Response depends on supply:** where a populist party exists, voters turn to it. Otherwise they punish the incumbent (*voice*) or withdraw (*exit*).

**Japan as a hard case.**

- Rural areas are the LDP's core base, held through clientelism and pork (Scheiner; Smith; Catalinac).
- High-speed rail rewards the cities, so the party's own base is the one left behind.
- There was no national populist party until Sanseito (2022).

**Hypotheses** (bypassed vs. connected):

| | Response | Prediction |
|---|---|---|
| H1a | Voice | ↓ LDP vote share |
| H1b | Exit | ↓ Turnout |
| H2 | Networks | Larger effects in **non-merged** municipalities |
| H3 | Clientelist history | **Buffering**: smaller effects where past pork was high · **Betrayal**: larger effects |

Either H3 result is informative. Clientelism may shield incumbents from left-behind grievance (buffering). Or it may raise expectations that make the grievance worse (betrayal).

**Design.**

- Nonequivalent groups, with staggered difference-in-differences (Sun & Abraham).
- In Campbell & Stanley's terms: a multiple time-series design with switching replications.
- Municipal SMD data, 1996–2024, harmonized to 2024 boundaries.
- Four groups:
  - connected;
  - bypassed;
  - near-corridor (close, never a candidate);
  - far (eastern Kyushu).
- Pattern-matching prediction: effects ordered bypassed > near-corridor > far.

**Evidence to date.** Event studies of LDP vote share and margin, comparing each group with the far group. These are a descriptive first look, not tests of H1–H3.

- There is no visible gap between bypassed and connected towns yet.
- There are pre-trends against the far group. The margin falls in both groups before opening, which is a selection × maturation pattern.

**What the grant funds.**

- **Data & computing (Year 3):**
  - Data collection and cleaning.
  - Simulated counterfactual routes (Borusyak & Hull 2023) to model the unknown assignment function.
  - Bayesian hierarchical models for H2/H3, because there are few units per cell.
- **Fieldwork in Japan (Year 4):**
  - Matched bypassed–connected pairs, stratified by merger × past pork.
  - Interviews with municipal officials, LDP assembly members and kōenkai, station-attraction campaigns, and business associations.
  - Archives: siting petitions, assembly minutes, and regional press.
  - Purpose, following Seawright (2021): test the design's assumptions. What does bypass mean to residents? What does a lost vote mean? Are there other channels or spillovers? Why do effects differ?

**Companion paper (`799_paper.pdf`).** Treats placement as the outcome: why the line goes where it does. It is a simulation framework in which placement is an optimization over electoral returns and construction costs. The simulated routes supply the counterfactual exposure the bypass paper needs. Together they form a dissertation: *who gets the station* and *what happens to those who don't*.

---

## 2. Current slide deck (12 min max)

| # | Slide | Purpose |
|---|---|---|
| 1 | What we know (and don't) | Opening question + literature table (Status: well established / thin) |
| 2 | Theory: from bypass to alienation | Four-step argument |
| 3 | Japan as a hard case | LDP's rural base left behind; voice/exit vs. loyalty |
| 4 | Research question & hypotheses | General question first, case second; H1a–H3 |
| 5 | Who's waiting for the train? | Running gag (stacked images, revealed on click) |
| 6 | Case: the Kyushu Shinkansen | Map, openings, four groups |
| 7 | Evidence to date | Two event-study figures |
| 8 | Design | Estimator, data, outcomes |
| 9 | Threats to validity | Campbell & Stanley / Trochim table, internal and external |
| 10 | What the grant funds | Data & computing; fieldwork |
| 11 | Feedback wanted | Comparison group; past-pork measure; site feasibility; SMD vs. PR |
| 12 | Takeaways | Votes test *whether*; fieldwork tests the assumptions and *why effects differ* |

How the deck maps to the POLSCI 680 requirements:

| Requirement | Slides |
|---|---|
| 1. Puzzle and literature | 1–4 |
| 2. Evidence to date | 6–7 |
| 3–4. Design | 8–10 (interview protocols etc. are optional) |
| 5. Feedback | 11 |

---

## 3. What changed during the revision

**Framing and literature**

- Theory drawn from the 799 paper's literature review, refocused on what happens *after* delivery rather than on allocation.
- "What we know" rebuilt as a table: Literature / What it shows / Status / Key works.
  - Added a **Political control** row (Burgess et al.; Wallace; Hong et al.).
  - Allocation now cites Mani & Mukand; Keefer & Khemani; Min.
  - The "left behind" row now says decline is **market-driven** and **populists are on the ballot**.
- Moved away from a "Japan paper":
  - The research question is general.
  - The puzzle slide is framed as a hard case.
  - The takeaway headline is general.
- Puzzle re-anchored in the LDP's rural base (Scheiner, Smith, Catalinac) instead of depopulation studies.
- H3 (buffering vs. betrayal) added, replacing a blanket "loyalty" rival.
- "Natural experiment" wording dropped, because it contradicted the claim that placement is political.

**Design and readings**

- The deck was restructured around the grant (fieldwork + computing), then cut from ~22 to 12 main slides.
- **Campbell & Stanley (1963)** and **Trochim & Donnelly (chs. 8–9)** gave us:
  - the threats-to-validity slide;
  - the "multiple time-series with switching replications" label;
  - pattern matching;
  - typed responses (design / analysis / observation);
  - the simulation recast as modelling the assignment function.
- **Seawright (2021)** reframed the fieldwork: from "finding the mechanism" to *testing the design's assumptions* (integrative multi-method design).

**Slides and technical fixes**

- Preliminary event-study figures added (PNG copies made for revealjs).
- Map trimmed and centred; gag frames built (`Figures/gag-1..3.jpg`).
- Blank slide removed: an HTML comment sat before the first heading.
- Render breakage diagnosed: two `quarto preview` processes, plus Dropbox syncing `_output/`.

---

## 4. Open issues and to-dos

**Substance**

- [ ] Deck title still leads with Japan. Choose a general title with the case as subtitle.
- [ ] Back the "rewards the cities" claim with data: population or rurality of bypassed vs. connected towns.
- [ ] Define **near-corridor** precisely: what makes a town a "candidate"? (Suggestion: no station on the parallel conventional line.)
- [ ] Fix the treatment-definition table if it returns: "Connected" and "Bypassed" are both labelled "Treatment group", and the Nishi-Kyushu line is missing.
- [ ] Consider Japan-specific allocation work (verify first): Horiuchi & Saito 2003; Hirano 2011; Catalinac, Bueno de Mesquita & Smith 2020; Golden & Min 2013.

**Data and estimation**

- [ ] Check event-time coding. Leads to −9 imply a 2024-treated cohort (Nishi-Kyushu?). If so, the long leads come only from that cohort.
- [ ] Harmonizing to 2024 boundaries puts bypassed former towns inside "connected" merged municipalities, which attenuates the estimate. It also confounds H2 with measurement error. Consider pre-merger treatment shares.
- [ ] SMD issues: redistricting (2002/2013/2017/2022) and districts with no LDP candidate. Run a PR-tier version.
- [ ] Next analyses: exit outcomes (LDP ÷ registered, turnout), H2/H3 splits, within-corridor comparison.
- [ ] Save PNGs directly from R (`ggsave(..., dpi = 300)`). Redo the map: fill by treatment group, colour segments by opening year, use a portrait size.

**Admin**

- [ ] Verify bib entries added during revision: `campbell_stanley63`, `trochim_donnelly06`, `trochim_donnelly06a`, `seawright21` (edition, year, pages).
- [ ] APSA proposal needs a timeline. Year 3 / 4 / 5 is on no slide now.
- [ ] APSA awards are small, so name specific budget items. A year in Japan needs other funding.
- [ ] Check slide overflow in preview: What we know, Threats to validity, What the grant funds.
- [ ] Run only one `quarto preview`. Optionally tell Dropbox to ignore build folders:
  `attr -s com.dropbox.ignored -V 1 _output` and `attr -s com.dropbox.ignored -V 1 .quarto`.
