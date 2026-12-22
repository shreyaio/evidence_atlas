# Decision log

**Status:** Proposed → Agreed → Replaced

## Agreed

These come from what you have told me directly.

| ID | Date | Decision | Sections |
|---|---|---|---|
| DEC-001 | 2026-12-22 | We are building **Evidence Atlas**, and `EVIDENCE_ATLAS_SPEC.md` is the starting point. | All |
| DEC-002 | 2026-12-22 | The main themes are **retrieval quality, AI safety and AI alignment**. The project must visibly show them. No theme is added unless it fits. | S05, S07, S13, S14, S22 |
| DEC-003 | 2026-12-22 | The project must be **customisable** (keys, maps, relationships, instructions, design) and **general** (not tied to one field). | S01, S09, S10, S11, S15 |
| DEC-004 | 2026-12-22 | The built-in prompt structure is **the same for everyone**. Researchers add their own instructions on top. | S11 |
| DEC-005 | 2026-12-21 | Limits: no GPU, no self-hosted large AI models, free AI services by default, and paid means only a bigger Render server. GitHub comes first, deployment second. *(From `PRODUCT_DIRECTION_V2.md`)* | S10, S20, S23 |
| DEC-006 | 2026-12-22 | We design the architecture **section by section, over several rounds**, and log every question and decision. | All |
| DEC-007 | 2026-12-22 | Much of the existing code is outdated. **The design is not based on it.** We decide later what is worth reusing. *(Decided in DEC-029)* | S24 |
| DEC-008 | 2026-12-22 | **Scope is required**, entered in a clear form with inclusion and exclusion fields. **Keywords are optional.** *(Q-001, Q-002)* | S03, S16 |
| DEC-009 | 2026-12-22 | **Nothing goes in without the researcher's approval**: not the search before it is sent, and not the papers before they enter the map. Papers are approved in a checklist. *(Q-010, Q-015)* | S03, S13, S16 |
| DEC-010 | 2026-12-22 | **The search is fully open to the researcher**: a live view that updates in place with estimated time, and the keywords and pairs used shown with the results. *(Q-011 to Q-013, Q-018)* | S03, S16, S20 |
| DEC-011 | 2026-12-22 | **Each paper shows 4 to 5 lines of information and a link** before the researcher decides on it. *(Q-016, Q-017)* | S03, S16 |
| DEC-012 | 2026-12-22 | **We run our own experiments on themes**: are they right, and are important ones missed? *(Q-023)* | S22, S25 |
| DEC-013 | 2026-12-22 | **Every main theme has citations and evidence**, and opens to show its relationships and citations. *(Q-026, Q-028)* | S15, S25 |
| DEC-014 | 2026-12-22 | **The app never invents a relationship.** Without a real link, themes stay separate. We test this behaviour. *(Q-031, Q-032)* | S08, S13, S14, S22 |
| DEC-015 | 2026-12-22 | **Researchers can fork a map, edit relationships and remove themes.** The app may politely point out that papers disagree, but the researcher decides. *(Q-033 to Q-035)* | S09, S14, S15 |
| DEC-016 | 2026-12-22 | **When corrected, the app asks why, shows what it understood with an example, and saves it only after approval.** *(Q-036 to Q-038)* | S26 |
| DEC-017 | 2026-12-22 | **Every AI task has a written protocol and rules.** *(Q-040)* | S11, S13, S14 |
| DEC-018 | 2026-12-22 | **The details section shows** the claim, disputes, findings, paper citations and evidence. *(Q-043)* | S12, S16 |
| DEC-019 | 2026-12-22 | **New relationships use a fixed form**: label, definition, what it is, what it is not, and examples if wanted. The AI then repeats the meaning in its own words with an example. *(Q-044, Q-045)* | S09 |
| DEC-020 | 2026-12-22 | **Every protocol contains rules, do's, don'ts and example scenarios** that show the reasoning. Adds to DEC-017. *(Q-048)* | S11, S13, S14 |
| DEC-021 | 2026-12-22 | **Feedback needs a reason, for approving and disapproving.** The AI shows its understanding, reasoning and an example. The researcher can correct it until it is final, and only then is it logged. Adds to DEC-016. *(Q-049 to Q-052)* | S26 |
| DEC-022 | 2026-12-22 | **Saved feedback shapes later work.** It is passed to the AI in its prompts, and the researcher can see it. *(Q-053 to Q-055)* | S11, S16, S26 |
| DEC-023 | 2026-12-22 | **Always show how much of a paper was read**: full text, abstract only, or only certain parts. *(Q-057)* | S04, S16 |
| DEC-024 | 2026-12-22 | **Liked items carry a visible symbol.** *(Q-061)* | S16, S17 |
| DEC-025 | 2026-12-22 | **Exports are PDF or PNG only for now.** The map can be exported alone, in either one. *(Q-065, Q-066)* | S18 |
| DEC-026 | 2026-12-22 | **The project export holds** the map, details, notes, citations, findings and the researcher's logged changes. **Each export starts with the AI model used and its settings.** *(Q-068, Q-069)* | S10, S18 |
| DEC-027 | 2026-12-22 | **Evidence Atlas gets a new repository**, which you create. The planning files move there. The old code does not. The old repository stays as an archive. **Done:** it is `evidence_atlas`. *(Q-072, Q-077)* | S00, S24 |
| DEC-028 | 2026-12-22 | **We research retrieval before choosing its design.** The tools named in earlier plans are candidates only. *(Q-071, Q-074)* | S00, S05, S22 |
| DEC-029 | 2026-12-22 | **The carry-over list is approved** ([UNDERSTANDING.md](../UNDERSTANDING.md), Part A): keep the ideas, write new code. Tools marked "test first" or "open" still need their test or decision. *(Q-075, was OPEN-05)* | S00, S24 |
| DEC-030 | 2026-12-22 | **The research plan is approved** (R1 to R8 in [RESEARCH.md](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-foundation)), starting with the test set (R1). *(Q-074, was OPEN-06)* | S00, S05, S22 |
| DEC-031 | 2026-12-22 | **The base comes before the screens.** We first prove in the terminal that finding evidence and themes works well. No frontend until then. *(Q-080, Q-083)* | S00, S20, S22, S24 |
| DEC-032 | 2026-12-22 | **We measure the base** with accuracy, precision, recall and F1, and check that evidence comes back in the correct order. The researcher also validates the results personally. Extra scores may be added. *(Q-084, Q-085)* | S05, S22, S25 |
| DEC-033 | 2026-12-22 | **Every confirmation follows a fixed documentation protocol**, with a router file for Claude. The architecture document is final only when every part is confirmed. *(Q-088 to Q-090)* | S00, S24 |
| DEC-034 | 2026-12-22 | **The two main functions are the mind map and the details tab.** Both must show correct information. *(Q-081)* | S01, S15, S16 |
| DEC-035 | 2026-12-22 | **The 20-step plan in [PLAN.md](PLAN.md) is approved**, with a look at the order again after P04. *(Q-079, was OPEN-07)* | S00, S24 |
| DEC-036 | 2026-12-22 | **The main objective is approved**: show what the papers really say, for and against, with every point traceable to its exact quote, and say so when the app does not know. *(Q-078, was OPEN-08)* | S01 |
| DEC-037 | 2026-12-22 | **We first research papers with very similar frameworks and retrieval frameworks.** This becomes step P00. *(Q-091)* | S00, S05 |
| DEC-038 | 2026-12-22 | **The search for similar work covers GitHub projects too**, not only papers. *(Q-092)* | S00, S05 |
| DEC-039 | 2026-12-22 | **The additions from the similar work are accepted, and P00 is finished.** They are extra tests and rules inside P02 to P16, now written in [PLAN.md](PLAN.md). The order of the steps stays the same. *(Q-091, Q-092, was OPEN-09)* | S00, S05 |
| DEC-040 | 2026-12-22 | **Version 1 stays small.** Custom relationships and section maps come later. *(was OPEN-01)* | S01 |
| DEC-041 | 2026-12-22 | **We test first in information systems and human-computer interaction.** *(was OPEN-02)* | S01, S22 |
| DEC-042 | 2026-12-22 | **Claims and themes replace the "codes" of the old project.** There is no separate layer of codes. *(ASK-49)* | S06, S25 |
| DEC-043 | 2026-12-22 | **The research goes deep, not short.** Every part is studied before it is tested, including the best keywords, keyword pairs, keyword expansion, AI protocols and instructions. *(Q-094, ASK-45)* | S00, S03, S11 |
| DEC-044 | 2026-12-22 | **The research topics in [RESEARCH.md](RESEARCH.md) are accepted, and each step is researched before it is tested.** Topics P12.1 to P12.5 and P12.10 (AI protocols) are studied right after P03. The limit of 3 to 5 options is only for tests, and a second round is allowed when the first gives no clear answer. *(Q-094, Q-095, was OPEN-10)* | S00, S11 |
| DEC-045 | 2026-12-22 | **No new documents. All research goes into [RESEARCH.md](RESEARCH.md)**, at the bottom, one section for each step, with test results. A final decision is written only after your yes, and then [PLAN.md](PLAN.md) is updated. The rule is in `CLAUDE.md`, so it holds in every session. *(Q-096)* It replaces the parts of the documentation protocol that made a file for each section, step and test. | S00 |
| DEC-046 | 2026-12-22 | **No decision models.** An AI that judges something must also explain why, and these models only give a yes, a choice or a score. *(Q-097, was OPEN-12)* | S07, S10, S11 |
| DEC-047 | 2026-12-22 | **We may use the full text of open papers with an outside AI.** The app shows short quotes with their source, never the whole paper. Papers behind a paywall: summary only. *(Q-098, was OPEN-11)* | S02, S10, S13 |
| DEC-048 | 2026-12-22 | **We research whole systems, not separate pieces.** We look for papers that built something close to Evidence Atlas and study their full method, from the question to the result. *(Q-100)* | S00 |
| DEC-049 | 2026-12-22 | **We do not use an AI model call for everything.** Retrieval must be done, and be shown, with embeddings (search by meaning) and retrieval strategies. *(Q-101)* | S05, S10 |
| DEC-050 | 2026-12-22 | **[RESEARCH.md](RESEARCH.md) now holds the research questions for the base framework, each with a search that can be run.** They follow the app from the typed question to the details section, not the steps of the plan one by one. The old content was removed at your request and stays in the [earlier version](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md). Decisions that came from it still hold. *(Q-102, Q-103)* | S00 |
| DEC-051 | 2026-12-22 | **The mind map is built as repeatably as possible.** Finding main themes is mostly calculation. An AI model judges the relationships, and we must make its answers repeatable too. *(Q-108, Q-111)* | S08, S11, S25 |
| DEC-052 | 2026-12-22 | **The number of papers shown is not fixed.** It is calculated for each search by looking for the point where new papers add little, within sensible limits. How is still open. *(Q-104)* | S03 |
| DEC-053 | 2026-12-22 | **The search for papers also looks for papers that disagree**, not only the ones that fit the question best. *(Q-105)* | S03, S05 |

## Waiting for you

My smaller questions are in [QUESTIONS.md](QUESTIONS.md), numbered `ASK-01` onwards.

| ID | Choice | My recommendation | Section |
|---|---|---|---|
| OPEN-01 | Is Version 1 small, or does it include custom relationships and section maps? | Keep it small. **Approved, see DEC-040** | S01 |
| OPEN-02 | Which field do we test in first? | Information systems and human-computer interaction. **Approved, see DEC-041** | S22 |
| OPEN-03 | Where does the graph live: Neo4j (a graph database), or Postgres (a regular database)? | Decide in S08. The earlier plan leaned to Postgres because free Neo4j goes to sleep when unused. | S08, S19 |
| OPEN-04 | Do people need to sign in, or is Version 1 for one person on their own machine? | Decide early, because it changes how keys and data are stored | S21 |
| OPEN-05 | Do you approve the carry-over list in [UNDERSTANDING.md](../UNDERSTANDING.md), Part A? | Yes: keep the ideas, write new code. **Approved, see DEC-029** | S00, S24 |
| OPEN-06 | Do you approve the research plan (R1 to R8) in [RESEARCH.md](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-foundation)? | Yes, starting with the test set (R1). **Approved, see DEC-030** | S00 |
| OPEN-07 | Do you approve the 20 steps and their order in [PLAN.md](PLAN.md)? | Yes, with a look at the order again after P04. **Approved, see DEC-035** | S00, S24 |
| OPEN-08 | Do you approve the main objective in [PLAN.md](PLAN.md), part 1? | Yes. **Approved, see DEC-036** | S01 |
| OPEN-09 | Do you accept the suggested additions to the plan in [RESEARCH.md](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p00-similar-work), and is P00 finished? | Yes. The order of the steps stays the same. **Approved, see DEC-039** | S00, S05 |
| OPEN-10 | Do you accept the research topics in [RESEARCH.md](RESEARCH.md), and studying AI protocols right after P03 instead of at P12? | Yes. P04 and P05 already use an AI model, so they need first protocols. **Approved, see DEC-044** | S00, S11 |
| OPEN-11 | Which paper text may we send to an outside AI company? | Full text only when the paper has a clear open licence. For all others, the summary, shown with the "Summary only" badge. See the [P02 findings](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p02-reality-check). **Answered: all open papers are fine, see DEC-047** | S02, S10, S13 |
| OPEN-12 | Do we add "decision models" (AI that only answers yes or no, a choice or a score) to our tests? | Yes, as one candidate for judging jobs, not as the choice. See the [P02 findings](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p02-reality-check). **Rejected, see DEC-046** | S03, S05, S07, S10 |
| OPEN-13 | **Finding the evidence:** do we test this way? Search by words and by meaning, merge both, then try a second ranking. | Yes. Add the newer small model granite-small-r2, and an AI that orders 20 passages in one call. See [P08](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p08-search-in-papers) and [P09](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p09-second-ranking). **Not accepted, see DEC-048 and DEC-049** | S05 |
| OPEN-14 | **Checking with an explanation:** do we test this way? One claim per call. The AI gives the quote, the verdict and a short reason, and a script checks the quote. | Yes. Score the verdict and the explanation separately. The small checker is only a comparison or an alarm. See [P11](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p11-the-checker). **Not accepted, see DEC-048 and DEC-049** | S07, S11 |
| OPEN-15 | **Finding themes:** do we test this way? Label every claim, let an AI group the labels into themes, repeat it to see which themes are stable, and you approve them. | Yes, against three simpler or older ways. See [P15](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p15-themes). **Not accepted, see DEC-048 and DEC-049** | S25 |

## Places where our own documents disagree

We must settle these, so they do not become hidden mistakes.

| Topic | The conflict | Settle in |
|---|---|---|
| Relationship types | The old code has a fixed list of 5, the earlier plan has 8, and the spec has 6 ready-made ones plus your own. | S08, S09 |
| Use of AI when asking questions | The earlier plan says the AI model is optional at question time. The spec promises written answers, which normally need it. | S10, S12 |
| OpenAlex key | **Settled.** A key is required since February 2026. The spec and `PRODUCT_DIRECTION_V2.md` now say so. | S02 |
| Reinforcement learning | **Settled (DEC-022).** Feedback is saved and passed to the AI in its prompts. The model is not retrained. The spec now says so. | S26 |
| Export formats | **Settled for now (DEC-025):** PDF or PNG only. The spec now says so. Still open: the reference file for citation tools (ASK-42). | S18 |

## Notes to remember

- **The product spec was brought up to date on 2026-12-22** with DEC-008 to DEC-028. DEC-029 to DEC-039 and DEC-043 to DEC-051 do not change the product, only how we work. DEC-052 and DEC-053 were added to the spec. DEC-040 and DEC-041 were added to the spec. DEC-042 needs no change there, because the spec never used codes. Where something is agreed but its details are open, the spec says so.
- **If we reuse the old checking code, fix this first.** `utils/nli_verifier.py` reads the checking model's three scores in the wrong order: it takes the "neutral" score as "supports", and "supports" as "neutral". The [model's documentation](https://github.com/UKPLab/sentence-transformers/blob/master/docs/cross_encoder/pretrained_models.md) gives the order as contradiction, entailment, neutral. Past groundedness results are therefore unreliable. Not fixed, because the old code is not carried over. See B-44 in [UNDERSTANDING.md](../UNDERSTANDING.md).

## Form for a full entry

```
### DEC-xxx: title
- Date and status:
- Answers: Q-xxx
- What we decided:
- Why:
- Other options, and why not:
- What it affects:
- What would make us change it:
```
