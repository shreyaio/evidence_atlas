# Plan: proving the base before building the app

**Status:** Approved (DEC-035) · **Last updated:** 2026-12-22

This is the working list. It says what we confirm, in which order, and what "confirmed" means. How each result gets written down is in the [documentation protocol](README.md#documentation-protocol). What we study and find is in [RESEARCH.md](RESEARCH.md). Only choices you confirmed are written here as final (DEC-045).

---

## Next session starts here

RESEARCH.md now holds only research questions, in the order the app works, each with a tested search (DEC-050).

1. **Start with [Stage 0](RESEARCH.md#stage-0-whole-frameworks-close-to-ours)** (DEC-048). Read the whole methods in its table in full, not only the summaries.
2. **For each one, write down** every step from question to result, and whether it uses embeddings, another calculation, or an AI model call (DEC-049). Also how it was tested, and what failed.
3. **Make one comparison table, then a first draft of our own framework**, and wait for your yes.
4. **Then fill the gaps** with the questions of Stages 1 to 12.

Still needed from you: Google's daily limit (ASK-52), and what happens to papers you leave out (ASK-54).

---

## 1. Main objective (approved, DEC-036)

> **Given a research question, Evidence Atlas shows what the papers really say, for and against, with every point traceable to its exact quote, and says so when it does not know.**

Two main functions deliver this (DEC-034):

| Function | The question it answers | It is correct when |
|---|---|---|
| **Mind map** | What are the main themes, and how are they related? | The themes are right, no important one is missing, and no link is invented |
| **Details tab** | What is the evidence for this point? | The right passages come back, best first, for and against, and each quote really backs the point |

The app screens come after both are proven in the terminal (DEC-031).

---

## 2. How we work

1. **The answer key comes first.** We cannot call a result correct until a person has written down what correct is.
2. **A simple version of the whole chain comes second.** Every later change must beat it.
3. **One change at a time**, so we know what caused the difference.
4. **Test each step twice:** once with perfect input, once with what the step before it really produced. This shows which step made the mistake.
5. **Write the pass mark before running the test**, never after seeing the score.
6. **Keep some questions locked away.** We tune on one set and use the locked set only in P19.
7. **You mark the answer before you see the app's answer.** Otherwise the app's answer influences yours.
8. **Each step has an end:** at most 3 to 5 candidates in a test, and one round. A second round is allowed only when the first gives no clear answer (DEC-044). If two are nearly equal, the simpler one wins.
9. **Research before testing** (DEC-043). We first study a step widely, then choose which options to test. The questions are in [RESEARCH.md](RESEARCH.md), in the order the app works and not step by step (DEC-050). Whole systems close to ours come first (DEC-048).
10. **An AI model call only where it is needed** (DEC-049). Retrieval uses embeddings and retrieval strategies.

**Why measure at every step, and not only at the end?** Mistakes add up. If five steps in a row are each right 90% of the time, the final result can be right only about 59% of the time, and a single final score would not show which step to fix.

---

## 3. The board

Tick a box only when the step's decision is **Agreed** by you. `R1` to `R8` are the approved research steps in [RESEARCH.md](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-foundation).

| Done | Step | What we confirm | Section | Research | Result |
|---|---|---|---|---|---|
| | **Stage 1: agree and check the ground** | | | | |
| [x] | P00 | Papers and GitHub projects with similar frameworks and retrieval frameworks | S00, S05 | - | [Findings](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p00-similar-work), DEC-039 |
| [x] | P01 | Main objective, first field, size of Version 1 | S01 | - | DEC-036, DEC-040 to DEC-043 |
| [ ] | P02 | Reality check: papers, full texts, free AI limits | S02, S10 | - | - |
| [ ] | P03 | Answer key and scoring rules | S22 | R1 | - |
| [ ] | P04 | Simple version of the whole chain, in the terminal | S20 | - | - |
| | **Stage 2: find the right evidence (base of the details tab)** | | | | |
| [ ] | P05 | Finding papers | S02, S03 | R2 | - |
| [ ] | P06 | Reading papers | S04 | R3 | - |
| [ ] | P07 | Splitting into passages, and rebuilding the context | S04 | R3 | - |
| [ ] | P08 | Search by meaning and by words | S05 | R4 | - |
| [ ] | P09 | Second ranking: the correct order | S05 | R4 | - |
| [ ] | P10 | Finding opposing evidence | S05 | R5 | - |
| [ ] | P11 | The checker: does the quote back the claim? | S07 | R5 | - |
| | **Stage 3: make sense of it (base of the mind map)** | | | | |
| [ ] | P12 | AI models and their written protocols | S10, S11 | - | - |
| [ ] | P13 | Finding the claims | S06 | - | - |
| [ ] | P14 | The five labels | S07 | - | - |
| [ ] | P15 | Main themes | S25 | R6 | - |
| [ ] | P16 | Relationships between themes | S08 | - | - |
| | **Stage 4: put it together and lock it** | | | | |
| [ ] | P17 | One shared base, or two lanes? | S05, S20 | R7 | - |
| [ ] | P18 | Written answers, and "I don't know" | S12, S14 | - | - |
| [ ] | P19 | Final exam on the locked questions, plus attack tests | S13, S22 | - | - |
| [ ] | P20 | Framework, storage and the final architecture document | S08, S19, S20, S21 | R8 | - |

**If time is short, protect these four:** P03 (without it nothing can be proven), P10 (our strongest idea and the hardest to get right), P11 (honesty depends on it) and P15 (the map depends on it).

---

## 4. The steps

"Closes" lists the logged items a step must answer before its box is ticked.

### Stage 1: agree and check the ground

**P00. Papers and GitHub projects with similar frameworks and retrieval frameworks**
- **Find out:** who has already built something close to Evidence Atlas, how it works, how it was tested, and where it failed. Also how strong retrieval systems for papers are built.
- **Done when:** the closest papers are read in full, and each lesson points to the step it changes
- **Closes:** Q-091 to Q-093 · OPEN-09 · RISK-39, RISK-41

**P01. Main objective, first field, size of Version 1**
- **Settle:** which field we test in, and how deep the research goes
- **Done when:** you have agreed to all of them. The objective itself is already agreed (DEC-036).
- **Closes:** OPEN-01, OPEN-02 · ASK-45, ASK-49

**P02. Reality check**
- **Research first:** limits of the free AI services and data sources, open papers in our field, publisher rules. [Questions](RESEARCH.md#stage-2-getting-the-papers-from-openalex-and-doaj)
- **Find out:** for about 50 papers in our field, how many give full text and how many only a summary. How many AI calls each free service really allows per day. How many calls one project needs with everything asked for since the first estimate of 45.
- **Added:** count full texts and summaries separately. *(DEC-039)*
- **Why so early:** if most papers offer only a summary, or the free calls run out, the design must change. This is cheap to learn now and expensive later.
- **Done when:** we have real counts, and a yes or no on whether the plan still fits
- **Research:** written, see [P02 research](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p02-reality-check). It fits, with conditions.
- **Confirmed:** no decision models, because every judgement needs an explanation (DEC-046). Open papers may be used in full, shown only as short quotes (DEC-047).
- **Still missing:** Google's real daily limit (ASK-52)
- **Closes:** ASK-50, ASK-52, ASK-53 · RISK-33, RISK-43 to RISK-45

**P03. Answer key and scoring rules**
- **Research first:** how experts mark evidence and themes, how many questions we need, which review papers and public tests to use. [Questions](RESEARCH.md#stage-12-proving-that-it-works)
- **Build:** our own questions, with the right papers, passages, claims and themes marked by a person. Some questions are locked away until P19.
- **To save your time:** use published review papers as a start. Their reference list shows the right papers, and their headings show themes chosen by experts. We still check these by hand.
- **Added:** write the questions in your own words, before looking at the passages. Also mark the direction of each claim (such as increases or decreases), who was studied, and the type of study. *(DEC-039)*
- **Public tests beside it:** LitSearch for finding papers, SciFact for checking claims. SciFact uses biomedical papers, so a good score there does not prove it works in our field.
- **Done when:** the marking rules are written, a first topic is marked, and the pass marks are agreed
- **Closes:** Q-022, Q-084, Q-085 · ASK-28, ASK-44, ASK-47, ASK-48 · RISK-01, RISK-30, RISK-31, RISK-32, RISK-36, RISK-37, RISK-38, RISK-40

**P04. Simple version of the whole chain**
- **Research first:** the plainest respected choice for each step. Also the AI protocol questions 11.1 to 11.5 and 11.8, then a simple first protocol for each AI job *(DEC-044)*. [Questions](RESEARCH.md#stage-0-whole-frameworks-close-to-ours)
- **Build:** the plainest choice at every step. You type a question in the terminal and get themes and evidence back.
- **Added:** run RSCE, the closest open project, on one of its own biomedical topics as an extra comparison. It needs a free Gemini key. *(DEC-039)*
- **Why:** it gives the first real scores, and shows which step is weakest
- **Done when:** it runs from start to finish on one marked topic, and every step has a first score
- **Closes:** Q-083 · RISK-35

> **Checkpoint:** after P04 we look at the scores together. The weakest step may move up the list.

### Stage 2: find the right evidence

**P05. Finding papers**
- **Research first:** **choosing the best keywords, expanding them, pairing them**, building the search, fair keywords for both sides, following citations. Questions: [Stage 1](RESEARCH.md#stage-1-from-your-question-to-good-keywords), [Stage 2](RESEARCH.md#stage-2-getting-the-papers-from-openalex-and-doaj), [Stage 3](RESEARCH.md#stage-3-ranking-the-papers-and-deciding-which-ones-to-show)
- **Compare:** word search, meaning search, and both, in OpenAlex and DOAJ. With and without scope and keywords.
- **Added:** the number of papers shown is calculated for each search, within limits, and is not one fixed number (DEC-052). The search also looks for papers that disagree (DEC-053).
- **Measure:** how many of the right papers were found (recall), and how many found papers were right (precision)
- **Closes:** Q-001 to Q-009 (the form on screen comes later) · Q-104 to Q-107 · ASK-01, ASK-02, ASK-04 to ASK-11, ASK-54 · RISK-04, RISK-42

**P06. Reading papers**
- **Research first:** two columns, tables, sections, page numbers, hidden text. [Questions](RESEARCH.md#stage-4-reading-the-papers-and-splitting-them-up)
- **Compare:** OpenAlex's ready-parsed text, GROBID, and PyMuPDF as the simple option
- **Measure:** share of text recovered, sections found correctly, page numbers correct
- **Closes:** Q-057 · ASK-36 · RISK-23

**P07. Splitting into passages (chunking), and rebuilding the context (reconstruction)**
- **Research first:** ways to split, overlap, adding title and section, small passages for searching and larger ones for reading. [Questions](RESEARCH.md#stage-4-reading-the-papers-and-splitting-them-up)
- **Compare:** fixed size, whole sentences, grouped paragraphs, and by section. Then: return only the passage, or also the text around it.
- **Added:** try passages of about 200 and 350 words, cut at sentence and section ends, with and without the paper title and section name. *(DEC-039)*
- **Measure:** how often the marked evidence is found, with everything else unchanged
- **Closes:** S04 "passage size and splitting method"

**P08. Search by meaning and by words**
- **Research first:** small models without a GPU, word search settings, ways to merge, searching passages or claims. [Questions](RESEARCH.md#stage-5-finding-the-right-passages-shared-by-the-map-and-the-details-section)
- **Compare:** small sentence-transformer models that run without a GPU, such as all-MiniLM, bge-small and e5-small, plus newer ones available at that time. Then word search alone, meaning search alone, and both merged.
- **Added:** always show word search alone as a comparison. Beside the usual merging, try handing the best 10 of each search to the second ranking. *(DEC-039)*
- **Measure:** recall in the first 20 results, speed and memory
- **Closes:** S05 "which model to use" and "merging the two"

**P09. Second ranking: the correct order**
- **Research first:** ranking models, how many passages to re-rank, avoiding many passages from one paper. [Questions](RESEARCH.md#stage-5-finding-the-right-passages-shared-by-the-map-and-the-details-section)
- **Compare:** no second ranking, and two or three small ranking models
- **Added:** try re-ranking about 16, 20 and 50 passages, and report the seconds per question. *(DEC-039)*
- **Measure:** is the best evidence at the top (nDCG in the first 10), and is the extra time worth it
- **Closes:** S05 "a second, more careful ranking"

**P10. Finding opposing evidence**
- **Research first:** how papers express disagreement, with and without "not", and why search models confuse opposites. [Questions](RESEARCH.md#stage-5-finding-the-right-passages-shared-by-the-map-and-the-details-section)
- **Compare:** a normal search, a search for the opposite of the claim, and both
- **Added:** a further option: fetch many passages, then filter and check them sentence by sentence. Searching for the opposite is now the doubtful option, because it did very badly in the one direct test we found. *(DEC-039)*
- **Measure:** how many of the marked opposing passages were found
- **Closes:** S05 "two separate searches"

**P11. The checker**
- **Research first:** checkers for scientific text, sentence or passage, checking numbers and directions. [Questions](RESEARCH.md#stage-6-claims-evidence-and-disagreement)
- **Compare:** small checking models (NLI) that run without a GPU, and an AI model doing the same job
- **Measure:** precision, recall and F1, separately for "supports", "goes against" and "neither"
- **Rule:** the final verdict must come with an explanation (DEC-046). A small checker gives none, so it can only be a first filter.
- **Added:** also try the small checker first and the AI model second. Always show missed and false contradictions separately. *(DEC-039)*
- **First test:** a few sentences with obvious answers, to prove the scores are read in the right order. This is the old mistake B-44.
- **Closes:** Q-071 · S07 "the separate checker" · RISK-08

### Stage 3: make sense of it

**P12. AI models and their written protocols**
- **Research first:** **what a good protocol contains, examples, wording and order**, answer forms, same answer each time, layers of instructions, hidden orders, honesty, versions. [Questions](RESEARCH.md#stage-11-rules-and-instructions-for-the-ai)
- **Write:** a protocol for each AI task: rules, do's, don'ts and example scenarios
- **Compare:** several free AI models on the same tasks, with the same protocol
- **Measure:** correct answers, answers in the right form, and calls used
- **Closes:** Q-040, Q-048 · RISK-09

**P13. Finding the claims**
- **Research first:** what counts as one claim, own finding or quoted, conditions and direction, merging the same claim. [Questions](RESEARCH.md#stage-6-claims-evidence-and-disagreement)
- **Compare:** one AI call per group of passages, and one per paper
- **Added:** reject any claim whose quote is not word for word in the paper. Store direction, people studied and method as separate fields. *(DEC-039)*
- **Measure:** claims found, claims missed, claims invented, and conditions kept, such as "only in small teams"
- **Closes:** S06

**P14. The five labels**
- **Research first:** how other fields rate evidence, weak studies, real conflict or different situations. [Questions](RESEARCH.md#stage-6-claims-evidence-and-disagreement)
- **Write:** exact rules for each label, counting papers and not passages
- **Added:** when papers differ, also record why: other people, other method, other conditions, or a real conflict. *(DEC-039)*
- **Measure:** agreement with your labels, shown for each label separately
- **Closes:** S07 "exact rules for the five labels"

**P15. Main themes**
- **Research first:** how researchers find themes by hand, grouping methods, how many themes, names people understand. [Questions](RESEARCH.md#stage-7-the-main-themes)
- **Compare:** the old grouping method (BERTopic), a simpler grouping method, and an AI model that proposes themes from the claims
- **Added:** use TaxoBench or CS-TaxoBench as a public test beside our own marked themes. *(DEC-039)*
- **Measure:** themes found, missed and extra, compared with the marked ones. Run it several times to see if the themes stay the same.
- **Added:** finding themes must be as repeatable as possible, and mostly done by calculation (DEC-051). Themes where papers disagree must be found too (Q-109).
- **Closes:** Q-020, Q-021, Q-023 to Q-026, Q-108 to Q-110 · ASK-17, ASK-18, ASK-24 · RISK-02, RISK-03

**P16. Relationships between themes**
- **Research first:** useful types of links, cause or only connection, when to say "no link". [Questions](RESEARCH.md#stage-8-relationships-between-themes)
- **Test:** pairs that are linked **and** pairs that are not. "No link" must be a possible answer.
- **Measure:** invented links and missed links, always counted separately. Similar projects often leave out the missed ones. *(DEC-039)*
- **Added:** an AI model may judge the links, but the same input should give the same answer (DEC-051).
- **Closes:** Q-019, Q-029 to Q-032, Q-111 · ASK-25 · RISK-05, RISK-06, RISK-07

### Stage 4: put it together and lock it

**P17. One shared base, or two lanes?**
- **Research first:** for which questions a graph helps, and its cost. [Questions](RESEARCH.md#stage-10-the-details-section-and-how-it-stays-in-line-with-the-map)
- **Compare:** the same questions with and without the graph
- **Expected, but not proven:** one shared base, with the map and the details tab as two arms
- **Closes:** Q-041, Q-042, Q-112 · RISK-16

**P18. Written answers, and "I don't know"**
- **Research first:** one source per sentence, fair answers, knowing when to refuse. [Questions](RESEARCH.md#stage-10-the-details-section-and-how-it-stays-in-line-with-the-map)
- **Measure:** sentences backed by their quote, both sides shown, and how often it correctly refuses when the papers hold no answer
- **Closes:** Q-043 (its content, not its look) · S12, S14

**P19. Final exam**
- **Research first:** attack tests, and reporting scores fairly. [Questions](RESEARCH.md#stage-12-proving-that-it-works)
- **Run:** the full chain on the locked questions, once. Add papers with hidden orders, and instructions that try to hide evidence.
- **Done when:** the scores and the failures are written down, good or bad
- **Closes:** S13, S22

**P20. Framework, storage and the final architecture document**
- **Research first:** pausing for approval, restarting, storage, cost and privacy. Not in RESEARCH.md yet, because it comes last.
- **Settle:** Pydantic AI or LangGraph, Neo4j or Postgres, sign-in or single user
- **Why last:** these do not change whether the right evidence is found. Plain scripts are enough until here.
- **Done when:** all confirmed choices in this plan fit together and you approve them. Then the screens begin. Whether they also get a separate `ARCHITECTURE.md` is your choice at that point (DEC-045).
- **Closes:** Q-014, Q-047, Q-074, Q-082, Q-090 · OPEN-03, OPEN-04 · ASK-15, ASK-22

---

## 5. The scores, in plain words

Example: a person marked **10** themes. The app shows **8**, and **6** of them are right.

| Score | What it asks | In the example | Used for |
|---|---|---|---|
| **Precision** | Of what it showed, how much was right? | 6 of 8 = 75% | All steps that pick something |
| **Recall** | Of what it should have found, how much did it find? | 6 of 10 = 60% | All steps that search |
| **F1** | One number that is only high when both are high | 67% | Comparing options |
| **Accuracy** | How many decisions were right in total? | Not possible here | Only where every item gets a label (P11, P14) |
| **nDCG** | Is the best evidence at the top? | - | Correct order (P09) |
| **Agreement** | Do two people, or two runs, give the same result? | - | Themes and labels (P14, P15) |

**Two warnings:**
- **Accuracy can mislead.** If 90 of 100 theme pairs have no link, an app that always says "no link" scores 90% and is useless. So we never report it alone.
- **F1 hides which mistake was made.** Missing a theme and inventing one are different problems, so precision and recall are always shown beside it.

For themes, somebody must decide whether "remote work and focus" and "concentration at home" are the same theme. The rule for that is part of P03.

---

## 6. After the base

Not started until P20 is done. Everything stays logged, so nothing gets lost.

| Topic | Sections | Items waiting |
|---|---|---|
| Approving the search and papers, live view | S03, S16 | Q-010 to Q-013, Q-015 to Q-018 · ASK-03, ASK-12, ASK-13, ASK-14, ASK-16 · RISK-15 |
| The map on screen, editing and forks | S15 | Q-027, Q-028, Q-033 to Q-035 · ASK-23, ASK-26, ASK-27 · RISK-17, RISK-24, RISK-28 |
| Custom relationships | S09 | Q-044 to Q-046 · ASK-29 · RISK-10, RISK-14 |
| Own instructions, and learning from corrections | S11, S26 | Q-036 to Q-038, Q-049 to Q-056 · ASK-19, ASK-20, ASK-30 to ASK-32, ASK-34, ASK-35 · RISK-11 to RISK-13, RISK-18 to RISK-22, RISK-29 |
| Notes, likes and screens | S16, S17 | Q-058 to Q-064 · ASK-37 to ASK-39 |
| Exports | S18 | Q-065 to Q-069 · ASK-33, ASK-40 to ASK-42 · RISK-25, RISK-26, RISK-27 |
| Privacy, putting it online, README | S21, S23, S24 | - |

**Not tied to a step:** ASK-43 (were old results used anywhere?) and ASK-51 (the product name) can be answered at any time. RISK-34 (copying old mistakes) applies to every step.

## Change history
| Date | Change |
|---|---|
| 2026-12-22 | Created as a proposal, from batch 5 |
| 2026-12-22 | Plan and main objective approved. P00 added at the start (DEC-037). |
| 2026-12-22 | P00 now covers GitHub projects (DEC-038). Findings written, changes to later steps suggested in OPEN-09. |
| 2026-12-22 | P00 finished. The additions are written into P02 to P16, marked DEC-039. |
| 2026-12-22 | P01 finished (DEC-040 to DEC-043). "Research first" added to every step, with the topics in RESEARCH.md. Studying AI protocols earlier is proposed in OPEN-10. |
| 2026-12-22 | OPEN-10 accepted (DEC-044): AI protocols are studied before P04. P02 started with its research. |
| 2026-12-22 | P02 research written: real counts of open papers, free AI limits and publisher rules. |
| 2026-12-22 | All research moved into RESEARCH.md. Confirmed choices are written in this plan (DEC-045). |
| 2026-12-22 | RESEARCH.md now holds research questions with searches (DEC-050). Added to P05, P15 and P16: adaptive number of papers, papers that disagree, repeatable themes and links (DEC-051 to DEC-053). |
