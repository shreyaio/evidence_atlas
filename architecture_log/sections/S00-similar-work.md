# S00: Similar papers and GitHub projects

**Status:** Finished (DEC-039) · **Last updated:** 2026-12-22

This is the result of step P00 in the [plan](../PLAN.md). It answers three things: who already built something like Evidence Atlas, what worked and what failed for them, and what that changes for us.

**Questions:** Q-091, Q-092 · **Decisions:** DEC-037 to DEC-039

**We tested nothing ourselves here.** Every score below was reported by the makers, on their own data. Scores from different projects cannot be compared with each other.

---

## 1. The short answer

1. **The idea is not new. Every single part of it exists somewhere.** At least one small open project, RSCE, already goes from a question to a graph of supporting and conflicting claims with checked quotes.
2. **We did not find one project that does all of it together**: themes, for and against, exact quotes, editing by the researcher, and a published score for each step. This was one round of searching, so it means "we did not find", not "nobody has".
3. **The weak spot is the same almost everywhere: finding and judging disagreement.** Several projects have a "contradicts" link. The ones that measured it honestly often got poor scores.
4. **So our difference cannot be the map. It has to be proof**: disagreement that is really found, and scores anyone can check. This supports our plan to prove the base first.

---

## 2. The closest matches

| Project | What it does | What it reports | What is missing for us |
|---|---|---|---|
| **RSCE** [G1], code, biomedical | Question → PubMed papers → claims with a checked quote → similar claims paired → small checker → AI judge → graph | Its checker found only **44%** of real contradictions, but 87% of what it flagged was right (338 pairs) | No themes. Only the checker was scored, not the whole chain. |
| **Atlas of Human-AI Interaction** [1], MIT Media Lab | 308,802 findings from 31,741 papers, as "X increases Y". Every finding links to its source sentence. Overview first, then details. | Small user study: 5 people with it, 5 without. The makers claim no statistical difference. | A fixed collection, not your own question. The authors say experts still need to check the extracted findings. |
| **AskChem** [2][G2], chemistry | 2.4 million claims, each with exact quote and DOI. The **claim** is what gets searched. | 97.9% of 146 checked links had the right type. How many links were missed was not measured. | Search tool for one field, not a map per question |
| **ClaimSpect** [3][G3] | Takes one claim, splits it into a tree of aspects, and shows for, neutral and against for each, with papers | 85 to 89% of the viewpoints checked by people had a supporting passage, but only 28 were checked at that setting | Starts from a claim, not a question |
| **Typed Claim Network** [4] | 8,260 links that say how one paper judges another | Better for summarising opinions about a paper. **No clear gain** for answering questions. | About papers judging papers, not findings against findings |
| **claim-conflict-finder** [G4], code | Compares claims and says **why** papers differ: other people studied, other data, other method | No score given | An add-on for AI coding tools. Nothing measured. |
| **ClaimTrace** [G5], code | Claims and quotes in plain files. A script rejects any quote that is not in the source. A person approves before saving. | Used on 1,124 papers, says the maker. No accuracy score. | No question search, no map |
| **DimInd** [5] and **MindTrellis** [6] | Tables and theme trees from papers; a graph that user and AI build together | Less effort for users (23 and 12 people) | They study the screen, not whether the content is right |

**Two things you should know:**
- **The name and the field overlap.** The MIT "Atlas" covers human-AI interaction, which sits inside our first field (DEC-041, was OPEN-02). I still suggested that field: it gives us something to compare with. The name is a separate choice (ASK-51).
- **What we can reuse.** RSCE, AskChem, claim-conflict-finder and ClaimTrace allow reuse (MIT licence), as do ClaimSpect, Ai2 ScholarQA, PaperQA and OpenScholar (Apache 2.0). Four projects below have **no licence**, so we may learn from them but not copy their code (RISK-41).

---

## 3. What we learned, step by step

### Finding the right passages (P03, P07, P08, P09)

- **How the test questions are written can decide the winner.** In one project [G6], word search put the right passage first for 63% of questions that an AI wrote while looking at the passage, but only 20% of questions in a person's own words. Meaning search did the reverse: 39% and 60%. The second set had only 15 questions, so this is a hint, not proof.
- **Merging both searches is not always better.** In three projects the usual merging method (RRF) did **worse** than word search alone [G6][G7][G8]. But their test questions were close to the paper's own wording, which helps word search. On questions in a person's own words, merging did better [G6]. One project now hands the best 10 of each search to the second ranking, without merging the scores [G6].
- **The second ranking was the biggest gain in one project** (right passage first: 27% to 71%) [G8]. But it is slow without a GPU: about 3 seconds for 16 passages on a laptop [G6], about 12 seconds for 50 [G7].
- **Passage size mattered less than the search method** [G7]. Good sizes were around 200 to 350 words [G6][G7]. Ai2 ScholarQA uses 480 word pieces, cut at sentence and section ends [7]. Adding the paper title and section name to each passage helped word search a little [G7].

### Finding opposing evidence (P10)

- **Searching for the opposite of a claim, which is our plan, did very badly in the one direct test we found** [8]. Merging 25 opposite-worded searches scored 0.02 of 1 for opposing evidence. Fetching many passages by word search and then filtering for words like "not" and "no effect" scored 0.75.
- That was biomedical text. A filter for "not" would also miss disagreement written without such words, for example "decreased" against "increased". So we test it, we do not copy it.

### Checking: does the quote back the claim? (P11, P14)

- **A small checker alone is not enough.** Used without training, small checkers failed in opposite ways. One missed over half of the contradictions [G1]. Another found 89% of them, but only 15% of its alarms were right [9].
- **A free, mid-sized AI model did better**: Qwen3 8B scored 0.78 (F1) on contradictions in the same test [9]. Making both agree did **not** help.
- **A very small AI model did badly.** In one project only 5 of 25 "contradicts" links were right. 17 of the 25 really agreed [G9]. We recounted this from its label file.
- **Short passages beat whole papers.** Given the full paper, the AI models found at most 1 of 13 known contradictions. Given only the right section, the best found 12 of 13 [10].
- **"Goes against" is chosen too rarely when the AI is free to choose.** In one study only 0.4% of links inside a paper were labelled "contradicts" [11].

### Claims and quotes (P12, P13)

- **Exact quotes can be enforced by a simple script.** In one project 99.3% of quotes were word-for-word correct after one repair round [G10]. But a real quote can still be used for the wrong point, so P11 stays necessary.
- **Direction is easy to get wrong.** The same project mixed up "increases" and "decreases" so often that its author does not trust the signs in the graph [G10]. We should store the direction as its own field and test it separately.
- **Store who was studied and how.** In that project's expert labels, one idea was supported in 25 of 34 observation studies but only 4 of 13 experiments [G10]. Without the study type, that looks like disagreement when it may not be.
- **Bad claims cause bad links.** Paper titles were mistaken for claims and later became false contradictions [G9].

### Themes and the map (P03, P15, P16)

- **Expert-made themes already exist to test against.** TaxoBench has 72 survey papers with their theme trees and 3,815 papers [12]. CS-TaxoBench has 460 trees [13]. Both are computer science.
- **This is hard.** The best AI research agent found only 20.9% of the papers that experts used [12].
- **A graph can lose to a simpler or a broader method.** The Typed Claim Network did not clearly beat normal search for questions, and lost to GraphRAG on variety of sources, though at about one twentieth of the cost [4].

### Scoring (P03, P19)

- **Locked questions matter.** One project improved from 53% to 67% on its practice set, then **fell** from 49% to 42% on questions it had not seen [G11].
- **AI judges are too kind.** One rated 85.5% of answers correct when 74.8% were [G10].

---

## 4. What changes in the plan (accepted, DEC-039)

The order of the steps stays the same. These are extra things to test or rules to add. They are now written into [PLAN.md](../PLAN.md). No tool is chosen by this: every option still needs its test.

| Step | Change |
|---|---|
| P02 | Count full texts **and** summaries separately. The MIT Atlas got full text for 81% of the open papers it wanted. |
| P03 | Write test questions in your own words **before** looking at the passages. Mark claim direction, who was studied, and study type. |
| P07 | Test passages of about 200 and 350 words, cut at sentence and section ends, with and without title and section name. |
| P08 | Always show word search alone as a comparison. Test "best 10 of each" beside the usual merging. |
| P09 | Test how many passages to re-rank (about 16, 20 and 50), and report seconds per question. |
| P10 | Add a third option: fetch many passages, then filter and check them sentence by sentence. Treat "search for the opposite" as the doubtful option. |
| P11 | Compare a small checker, a free mid-sized AI model, and small checker first with AI second. Always show missed and false contradictions separately. |
| P13 | Reject any claim whose quote is not word for word in the paper. Store direction, people studied and method as separate fields. |
| P14 | Add the reason for a difference: other people, other method, other conditions, or a real conflict. |
| P15 | Use TaxoBench or CS-TaxoBench as a public test beside our own marked themes. |
| P16 | Count missed links too, not only wrong ones. AskChem measured only the wrong ones. |

**One thing to try early:** run RSCE on one of its own topics, as an extra comparison in P04. It is the nearest thing to our chain, it runs from the terminal, and its licence allows it. It needs a free Gemini key and only covers biomedical papers.

---

## 5. What was read, and how closely

| How closely | Which |
|---|---|
| Main text of the paper, not every appendix | [1] to [4], [7], [8], [9], PaperQA2 [14] |
| Only the parts about contradictions | [10], [11] |
| Only the opening pages | [5], [6], [12], [13], OpenScholar [15], and four more: ResearchPulse, SciRerankBench, Crase, DeepSciVerify |
| Project description, plus some code or result files | [G1], [G2], [G4], [G7], [G9], [G10] |
| Project description only | [G3], [G5], [G6], [G8], [G11] |

**Limits:** we did not run any of these projects. Paid tools such as Elicit, Consensus and scite were not studied. GitHub search shows only what its words match, so good projects may be missing. ScholarLens [G8] mixes expected values with measured ones in its tables, so we used only its measured search scores.

**Bigger projects worth knowing:** PaperQA (about 9,800 stars) and OpenScholar (about 1,700) for answering questions from papers, Ai2 ScholarQA for a full open chain, and DeTAILS and pakhom for finding themes in text with a person in control.

## Sources

**Papers**
1. [Atlas of Human-AI Interaction](https://arxiv.org/abs/2509.25499)
2. [AskChem](https://arxiv.org/abs/2607.28618) (2026)
3. [ClaimSpect](https://arxiv.org/abs/2506.10728) (2025)
4. [Typed Claim Network](https://arxiv.org/abs/2605.30966) (2026)
5. [DimInd](https://arxiv.org/abs/2504.18496) (2025)
6. [MindTrellis](https://arxiv.org/abs/2604.23129) (2026)
7. [Ai2 ScholarQA](https://arxiv.org/abs/2504.10861) (2025)
8. [Negation is Not Semantic](https://arxiv.org/abs/2603.17580) (2026)
9. [Small checkers and AI models for claim checking](https://arxiv.org/abs/2611.03093) (2026)
10. [AI and experts reading biomedical papers](https://arxiv.org/abs/2608.07250) (2026)
11. [Beyond Imitation](https://arxiv.org/abs/2610.11087) (2026)
12. [TaxoBench](https://arxiv.org/abs/2601.12369) (2026)
13. [TaxoAlign and CS-TaxoBench](https://arxiv.org/abs/2510.17263) (2025)
14. [PaperQA2](https://arxiv.org/abs/2409.13740) (2024)
15. [OpenScholar](https://arxiv.org/abs/2411.14199) (2024)

Opening pages only: [ResearchPulse](https://arxiv.org/abs/2509.03565), [SciRerankBench](https://arxiv.org/abs/2508.08742), [Crase](https://arxiv.org/abs/2608.24809), [DeepSciVerify](https://arxiv.org/abs/2605.27710)

**GitHub projects** (seen on 2026-12-22)

| No. | Project | Licence |
|---|---|---|
| G1 | [RSCE](https://github.com/Laaksh1205/RSCE) | MIT |
| G2 | [AskChem](https://github.com/bingyan4science/askchem) | MIT |
| G3 | [ClaimSpect](https://github.com/pkargupta/claimspect) | Apache 2.0 |
| G4 | [claim-conflict-finder](https://github.com/AppleBoiy/claim-conflict-finder) | MIT |
| G5 | [ClaimTrace](https://github.com/hasibagen/claimtrace) | MIT |
| G6 | [scholar-rag](https://github.com/Peanut2Butter9/scholar-rag) | **None** |
| G7 | [paperscout](https://github.com/SarthakNarang123/paperscout) | **None** |
| G8 | [ScholarLens](https://github.com/Priyanshuu-2109/ScholarLens) | **None** |
| G9 | [litmus](https://github.com/swapnil-dhanke/litmus) | **None** |
| G10 | [hypothesis-ledger](https://github.com/sayamrina/hypothesis-ledger) | MIT |
| G11 | [Biomedical stance detection](https://github.com/MattiaToffolo/Biomedical-Stance-Detection-with-RAG-and-a-Local-LLM) | MIT |

Also: [PaperQA](https://github.com/Future-House/paper-qa), [OpenScholar](https://github.com/AkariAsai/OpenScholar) and [Ai2 ScholarQA](https://github.com/allenai/ai2-scholarqa-lib) (Apache 2.0), [pakhom](https://github.com/abanoub-armanious/pakhom) (MIT), [DeTAILS](https://github.com/DaemonOnCode/DeTAILS) (GitHub lists GPL-3.0; its rules for reuse are stricter)

## Change history
| Date | Change |
|---|---|
| 2026-12-22 | Created: papers and GitHub projects compared, changes to the plan suggested |
| 2026-12-22 | Additions accepted, P00 finished (DEC-039) |
