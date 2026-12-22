# Research: what we study, and what we found

> **This is the only file for research** (DEC-045). Parts 1 to 5 say what we study. [The findings](#findings-step-by-step) are at the bottom, one section for each step.

**Status:** Agreed (DEC-043, DEC-044) · **Last updated:** 2026-12-22

[PLAN.md](PLAN.md) says what we test and in which order. This file says what we must **find out first**, so we test the best options and not only the ones we happen to know.

---

## 1. How we research one step

**First, whole systems (DEC-048).** Before we study single steps, we study papers that built something close to Evidence Atlas, and follow their method from start to end. For every step of their method we note whether it uses embeddings, another method, or an AI model call (DEC-049).

1. **Study widely.** Read papers, GitHub projects and official documentation on every topic of the step.
2. **Write it down at the bottom of this file**, in the section of the step: what works, what fails, for whom, how sure we are, and what we did not read. Always with links.
3. **Make a short list.** At most 3 to 5 options go on to the test, each with a reason. The others are listed with why they were left out.
4. **Test them on our own questions**, as described in PLAN.md.
5. **You decide.** Only then does the final decision go into the step's section here, and into [PLAN.md](PLAN.md).

**A topic is done when** we know the realistic options, at least one known weakness of each, and how we will test them.

**We research a step just before we do it**, not all steps now. Tools change quickly, and each result changes the next question. There is one exception: AI instructions (part 3), because many steps use them.

**Marks:** ⬜ not started · 🟨 first look · ✅ done

---

## 2. Keywords and finding papers (P05)

A paper that is never found can never appear in the map. So this comes before everything about passages.

### Choosing the best keywords

| No. | What we find out | Mark |
|---|---|---|
| P05.1 | **What makes a keyword good?** Too broad brings noise, too narrow misses papers. How to measure this for one keyword: how many results, how many fit, and which good papers *only* this keyword finds. | ⬜ |
| P05.2 | **Where do good keywords come from?** Compare: the question and scope, the AI model, keywords the authors gave their papers, OpenAlex topics, words taken from papers already known to be right, and tools such as KeyBERT and YAKE. | 🟨 |
| P05.3 | **Words that appear together.** The litsearchr method finds important terms by seeing which keywords occur together in many papers. | 🟨 |
| P05.4 | **Words with several meanings.** In the old project, "grounded" brought in dementia papers. How do we spot this before searching? | ⬜ |

### Expanding keywords

| No. | What we find out | Mark |
|---|---|---|
| P05.5 | **Which kinds of expansion help?** Synonyms, spelling (British and American), short forms (AI, HCI), older and newer names (telework, remote work), broader and narrower terms, and names used in neighbouring fields. | ⬜ |
| P05.6 | **Where should the new words come from?** From the AI model's memory, or from papers we really found? | 🟨 |
| P05.7 | **When does expansion do harm?** How many words is too many, and how do we stop the search from drifting off the topic? | 🟨 |
| P05.8 | **A second round.** Learn new keywords from the first good papers, then search again. When do we stop? | ⬜ |

### Pairing and building the search

| No. | What we find out | Mark |
|---|---|---|
| P05.9 | **Pairing.** Split the question into its main ideas, put similar words together with OR, and join the ideas with AND. Is it better to use pairs, three together, or many small searches? | ⬜ |
| P05.10 | **Excluding words.** NOT can silently remove good papers and opposing evidence. When is it safe? | ⬜ |
| P05.11 | **What OpenAlex can really do.** Exact phrases, words near each other, which fields are searched, and the longest search allowed. Also DOAJ. Known: searches with more than 5 AND, OR or NOT are limited to 1 or 2 a second ([P02](#findings-p02-reality-check)). | 🟨 |
| P05.12 | **Weights.** How much the question, scope and keywords each count *(Q-004)*. | ⬜ |
| P05.13 | **Fair keywords.** "Benefits of remote work" finds mostly good news. Which neutral and opposing words must be added so both sides are found? | ⬜ |

### Beyond keywords

| No. | What we find out | Mark |
|---|---|---|
| P05.14 | **Search by meaning** beside keywords, for papers that use other words | ⬜ |
| P05.15 | **Following citations** from good papers, backwards and forwards | 🟨 |
| P05.16 | **Choosing the final papers.** How to judge if a paper fits the scope, remove doubles, and know how many we probably missed | ⬜ |

### First look: what we already see

*Only summaries were read, not the full papers. This is a direction, not a conclusion.*

- **AI keyword expansion can make a search worse.** This happens when the AI does not know the topic well, or the question is unclear [1]. In a large comparison, expansion helped weak search methods but usually hurt strong ones [2].
- **Some reported gains may not be real.** The AI may already have known the test answers [3].
- **AI models can write full searches (AND, OR), but the results change a lot** with the model and the instructions. Giving a few known good papers helps [4]. Simple instructions often struggle to find enough papers without also bringing in too many wrong ones [5].
- **Following citations works best beside a keyword search, not instead of it** [6][7].
- **OpenAlex has limits that shape our design:** very long searches can be refused, and its search by meaning cannot be combined with its other searches in one request [8].

**What I expect, but we have not tested:** the AI suggests keywords, real papers confirm them, and you approve them.

**Your answers will be needed here:** ASK-02 (may the app suggest similar words?) and ASK-04 (what is a keyword pair to you?).

---

## 3. AI protocols and instructions (P12)

A **protocol** is the written set of rules for one AI job.

### One protocol for each job

| Job | Used in | The biggest risk |
|---|---|---|
| Suggest and expand keywords | P05 | Invents terms, drifts off topic |
| Judge whether a paper fits the scope | P05 | Removes papers that disagree |
| Judge whether a passage helps answer the question | P09 | Prefers passages that repeat the question's words |
| Pull out claims | P13 | Invents claims, loses conditions such as "only in small teams" |
| Check a claim against a quote | P11 | Mixes up "goes against" and "says nothing about it" |
| Give one of the five labels, and the reason papers differ | P14 | Sounds more sure than the evidence allows |
| Propose and name themes | P15 | Different themes every time, small themes lost |
| Find links between themes | P16 | Invents a link because it was asked for one |
| Write an answer, or say "I don't know" | P18 | Fills gaps from memory |

### What we research

| No. | What we find out | Mark |
|---|---|---|
| P12.1 | **What a good protocol contains.** Role, task, exact definitions, rules, do's, don'ts, examples, answer form, and a clear way to say "not sure" *(Q-048)* | ⬜ |
| P12.2 | **Examples.** How many, which ones, in which order. Do examples of *wrong* answers help? Does the AI copy the examples too closely? | 🟨 |
| P12.3 | **Wording and order.** Short or detailed, one large job or several small ones, and where to place the paper text | 🟨 |
| P12.4 | **Reason first, or answer first?** Does copying the quote *before* judging it give better judgements? *([first look](#findings-p11-the-checker))* | 🟨 |
| P12.5 | **Fixed answer forms.** Do strict forms reduce quality? What do we do when an answer breaks the form? | ⬜ |
| P12.6 | **Same answer each time.** Settings, repeating the question, and voting. Is it worth the extra calls? *([first look](#findings-p11-the-checker))* | 🟨 |
| P12.7 | **Which model for which job.** The best protocol for one model may be poor for another. | 🟨 |
| P12.8 | **Improving a protocol.** By hand, or with tools such as GEPA and DSPy? How many marked examples are needed? | 🟨 |
| P12.9 | **Layers.** Built-in rules, your own instructions and saved corrections: which one wins, and how do we show a conflict? | ⬜ |
| P12.10 | **Safety.** Papers may contain hidden orders. How do we make the AI treat paper text as information and never as instructions? | ⬜ |
| P12.11 | **Honesty.** Not flattering, not filling gaps, showing both sides, and admitting when it does not know | ⬜ |
| P12.12 | **Versions.** Number every protocol, and run the same tests again after every change | ⬜ |

### First look: what we already see

*Again, only summaries were read.*

- **There are no magic words.** In a controlled test of six models on four text-marking tasks, popular prompt tricks gave mixed and sometimes negative results, and no single model or style was best for all tasks [9]. So every protocol must be tested on its own job.
- **Improving instructions without marked answers is unreliable.** Only 9 of 20 people got better results after four or more tries. Automatic tools also struggled with few marked answers [10]. This is one more reason why the answer key (P03) comes early.
- **With a good test set, automatic improvement can help.** In one medical task it raised accuracy from 58% to 69% for a mid-sized open model [11].

---

## 4. All other steps

The same method applies. These lists grow when a step starts.

| Step | What we find out first |
|---|---|
| **P02** Reality check · 🟨 [findings](#findings-p02-reality-check) | Limits of each free AI service and data source, now and what they did when limits changed · how many papers in our field are open · what publishers allow · quality of ready-parsed text |
| **P03** Answer key | How experts mark evidence, claims and themes · how many questions give a trustworthy score · how to mark alone without fooling yourself · which review papers and public tests we can use · when two themes count as the same |
| **P04** Simple chain | The plainest respected choice for each step · which records to keep so a test can be repeated · how RSCE is built |
| **P06** Reading papers | Two columns, tables, figures, footnotes, scanned pages · finding Methods and Results · page numbers for quotes · hidden text |
| **P07** Splitting and rebuilding | Splitting by size, sentence, paragraph, section and meaning · overlap · adding title and section · small passages for searching and larger ones for reading · fixing "it" and "they" when a passage stands alone |
| **P08** Search in papers · 🟨 [findings](#findings-p08-search-in-papers) | Small models that run without a GPU, for general and for scientific text · different instructions for questions and passages · word search settings · ways to merge · whether to search passages, claims, or both |
| **P09** Correct order · 🟨 [findings](#findings-p09-second-ranking) | Small ranking models, and AI models as rankers · how many passages to re-rank · Results before background remarks · avoiding ten passages from one paper |
| **P10** Opposing evidence | Words and forms of disagreement, with and without "not" · opposite findings, no effect, and different conditions · why search models confuse opposites · avoiding one-sided results |
| **P11** Checker · 🟨 [findings](#findings-p11-the-checker) | Which small checkers fit scientific text · sentence or passage · how sure it must be · training our own small checker · checking numbers and directions |
| **P13** Claims | What counts as one claim · own finding or quoted from others · conditions, direction, people, method · merging the same claim in other words · exact quotes |
| **P14** Labels | How medicine and social science rate evidence · counting papers, not passages · small and weak studies · real conflict or different situations |
| **P15** Themes · 🟨 [findings](#findings-p15-themes) | How researchers find themes by hand · BERTopic, simpler grouping, and AI models · how many themes · names people understand · same themes every time · small but important themes |
| **P16** Relationships | Which types of links are useful · cause or only connection · proof needed for a link · when to say "no link" |
| **P17** Graph or not | For which questions a graph helps · its cost · searching the graph and the text together |
| **P18** Answers | One source per sentence · showing both sides fairly · knowing when to refuse · questions that already assume the answer |
| **P19** Final exam | Attack tests: hidden orders, missing evidence, leading questions · how to report scores fairly |
| **P20** Framework | Pausing for approval, restarting, storage, cost and privacy |

---

## 5. What this changes in the plan (agreed, DEC-044)

1. **AI protocols are needed earlier than P12.** P04 already uses an AI model, and so does P05. We research P12.1 to P12.5 and P12.10 right after P03, and we write a simple first protocol for every job P04 needs. P12 then compares models and improves the protocols.
2. **Study widely, test narrowly.** The limit of 3 to 5 options stays, but only for the **test**. A second round is allowed when the first one gives no clear answer.
3. **Nothing else moves.** P02 is next.

---

## Sources for parts 2 and 3
*Seen on 2026-12-22. For 1 to 5 and 9 to 11 we read the summary (abstract). For 6 to 8 we only saw search results.*

1. [AI query expansion fails for unfamiliar and ambiguous queries](https://arxiv.org/abs/2505.12694) (2025)
2. [When do query and document expansions fail?](https://arxiv.org/abs/2309.08541) (2023)
3. [Hypothetical documents or knowledge leakage?](https://arxiv.org/abs/2504.14175) (2025)
4. [Reassessing AI-written Boolean searches for systematic reviews](https://arxiv.org/abs/2505.07155) (2025)
5. [AutoBool](https://arxiv.org/abs/2602.00005) (2026)
6. [Hybrid search strategies for literature reviews in software engineering](https://arxiv.org/abs/2004.09741) (2020)
7. [Automated citation searching: a simulation study](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/8B102232B819BB01644FB37BA1376CCA/S1759287924000152a.pdf/automated-citation-searching-in-systematic-review-production-a-simulation-study.pdf) (2025)
8. OpenAlex: [searching guide](https://developers.openalex.org/guides/searching)
9. [Magic Words or Methodical Work?](https://arxiv.org/abs/2603.26898) (2026)
10. [Prompting in the Dark](https://arxiv.org/abs/2502.11267) (2025)
11. [Prompt optimisation for errors in medical notes](https://arxiv.org/abs/2602.22483) (2026)

Tools named above: [litsearchr](https://github.com/elizagrames/litsearchr), [KeyBERT](https://github.com/MaartenGr/KeyBERT), [YAKE](https://github.com/LIAAD/yake), [GEPA](https://arxiv.org/abs/2507.19457)

## Change history
| Date | Change |
|---|---|
| 2026-12-22 | Created: first answer on the old framework, first look at the evidence, research plan |
| 2026-12-22 | Carry-over list and research plan approved |
| 2026-12-22 | Files moved to the new repository |
| 2026-12-22 | Linked to the new plan. The base comes before the screens (DEC-031). |
| 2026-12-22 | Plan approved. Similar papers are researched first (DEC-037). |
| 2026-12-22 | Similar work written up in its own file |
| 2026-12-22 | Similar work accepted, P00 finished (DEC-039) |
| 2026-12-22 | Research goes deep (DEC-043), with topics for every step in RESEARCH.md |
| 2026-12-22 | Created: papers and GitHub projects compared, changes to the plan suggested |
| 2026-12-22 | Additions accepted, P00 finished (DEC-039) |
| 2026-12-22 | Created, with a first look at keywords and AI instructions |
| 2026-12-22 | All research moved into this one file (DEC-045): the foundation, similar work (P00) and the reality check (P02) |
| 2026-12-22 | First research on the main frameworks: search (P08), second ranking (P09), checker (P11) and themes (P15). The number of AI calls in P02 corrected. |
| 2026-12-22 | Those suggestions were not accepted. Research now starts from whole systems close to ours (DEC-048), and not every step may use a model call (DEC-049). |

---

# Findings, step by step

*New findings go at the bottom. Each step has one section, and source numbers such as [1] belong to that section only.*

---

## Findings: Foundation

**Status:** In discussion · **Last updated:** 2026-12-22

This section comes before all others. It answers three things: is the old framework good enough, where do we build, and what must we research before choosing our tools?

**Questions:** Q-070 to Q-077, Q-079, Q-080, Q-082, Q-086 to Q-095 · **Decisions:** DEC-027 to DEC-031, DEC-033, DEC-035, DEC-037 to DEC-039, DEC-043, DEC-044

**Final decisions:** a new repository (DEC-027), tools are chosen only after a test (DEC-028), the carry-over list (DEC-029), the research steps R1 to R8 (DEC-030)

### Is the old framework good enough for retrieval?

**No. Its ideas are good, but its retrieval is not enough for Evidence Atlas.**

The main reason is that it was built for a different job. The old project **grouped** passages into themes. It never had to find the best passages for a question somebody typed. That is the heart of Evidence Atlas, and it does not exist there.

The four biggest gaps:

1. **No real question search.** It has no word search inside papers and no careful second ranking. The file meant for this (`retrieval/rag.py`) is empty.
2. **It throws text away before searching.** It keeps at most 15 passages from a full paper, then drops every passage that scores below a cut-off. Evidence that was dropped can never be found.
3. **Its search for opposing evidence looks in the wrong place.** It looks for passages that are only slightly similar to a claim. But a paper that disagrees usually talks about the same thing in the same words, so it is very similar. The old plan admits this weakness.
4. **Its checking step reads the wrong score.** See defect B-44 in [UNDERSTANDING.md](../UNDERSTANDING.md).

**The later proposal in [PRODUCT_DIRECTION_V2.md](../PRODUCT_DIRECTION_V2.md) is much better.** It adds word search, a second ranking and a separate search for opposing evidence. But its tools were picked by reasoning, and nothing was tested on our kind of papers. So we treat it as a list of candidates, not as the answer.

### How the options compare

| Step | Old project | Later proposal (V2) | What a first look at current evidence says |
|---|---|---|---|
| **Find papers** | One word search per topic, first 50 results | OpenAlex and DOAJ, then a relevance filter | OpenAlex now also offers search by meaning. It is still in beta, with at most 50 results per search [1]. On a test with AI papers, the best meaning-based search found far more of the right papers than word search did [2]. |
| **Read papers** | Plain text only, no sections | Find sections such as Methods and Results | In a 2023 test of tools, only GROBID did well at finding sections (score 0.74 of 1). The old tool, PyMuPDF, could not find them at all [3]. OpenAlex says it offers ready-parsed text for many open papers [1], which could save us this work. |
| **Split into passages** | Fixed size, may cut mid-sentence | Compare five methods | A large 2026 test found that simple fixed-size cutting did poorly, and grouping whole paragraphs did best [4]. Another found that the best method depends on the task [5]. |
| **Search by meaning** | SPECTER2 on passages | bge-small, with SPECTER2 as a comparison | SPECTER2 was made for whole papers (title and summary), not for passages. For short questions it needs a special add-on [6], which the old project did not use. Newer small models exist and should be tested. |
| **Search by words** | None inside papers | Yes, merged with search by meaning | Worth keeping as a partner, since it catches exact terms and names. To be tested on our papers. |
| **Second ranking** | None | Small ranking model | Ai2 ScholarQA and OpenScholar, two leading research assistants, both use one [7][8]. |
| **Follow citations** | None | Yes, through OpenAlex | PaperQA2, another strong system, uses citations to find extra papers [9]. |
| **Find opposing evidence** | Slightly similar passages | Search for the opposite of the claim | Still hard for everyone. Systems that did well on a small test lost at least 15 points on a larger, more realistic one [10]. We must measure this honestly. |
| **Use the graph in search** | No, the graph is only an output | Partly | Studies find that graph search and normal search are good at **different** things: graphs for broad questions, normal search for exact facts [11]. This matters for Q-041 and Q-042. |
| **Measure quality** | Grouping quality only | Test each step on and off | Nothing measured whether the right evidence was found. This comes first in the new project. |

This was a **first look, not full research**. Most points come from summaries of the sources, and none has been tested by us.

### What we need to research

*Plan approved on 2026-12-22 (DEC-030). The detailed topics for each step are in parts 2 to 4 above.*

**The most important rule: build the test before choosing the tools.** Otherwise we are only guessing.

| Step | What we find out | How |
|---|---|---|
| **R1. Build the test set** | What "good retrieval" means for us | Our own questions, with the right papers and passages marked by a person. Public tests too: LitSearch for finding papers, SciFact for checking claims. |
| **R2. Finding papers** | Word search, meaning search, or both? | Count how many of the right papers each one finds |
| **R3. Reading and splitting** | Can we use OpenAlex's parsed text? Which splitting method? | Compare on the same papers |
| **R4. Search and second ranking** | Which small models work best without a GPU? | Test candidates on quality, speed and memory |
| **R5. Opposing evidence and checking** | Which method finds real disagreement, and which checker can we trust? | SciFact, plus our own marked examples |
| **R6. Finding themes** | Is the old grouping method (BERTopic) good, or is there a better one? | Compare with themes marked by people |
| **R7. Using the graph** | Does it improve answers, and for which questions? | Same questions, with and without the graph |
| **R8. App framework** | Pydantic AI, LangGraph, both or neither? | Build one small task that pauses for approval and survives a restart |

**How we choose:**
- Change one thing at a time.
- It must run on a normal laptop without a GPU.
- If two options are nearly equal, take the simpler one.
- Write down what failed, not only what won. This becomes part of the public trust page.

**On Pydantic AI and LangGraph (Q-047):** they overlap less than it seems. Pydantic AI is strongest at making sure answers fit a fixed form. LangGraph is strongest at running long steps that pause and continue. According to several comparisons, both now support pausing for approval and surviving a restart [12]. So Pydantic AI looks possible as the only one, but R8 should prove it.

### Same repository or a new one?

**A new one (DEC-027).**

- The product is different: a tool for researchers, not a pipeline for one study.
- The core has to be rebuilt anyway.
- All three AI models set in the old code have been shut down by Groq [13], at least for free accounts, so it cannot run as it is.
- The old README describes a different project and would confuse visitors.
- A clean start lets every decision in this log lead to the code.

**Keep the old repository. Do not delete it.** Mark it as archived. The old plans now exist only in its history.

### How to proceed

> The detailed steps are now in [PLAN.md](PLAN.md) (DEC-035). It keeps R1 to R8 and says where each one belongs.

1. ~~Create the new repository and copy the files listed in the [log README](README.md#moving-to-the-new-repository).~~ Done on 2026-12-22.
2. The size of Version 1 is settled (DEC-040). The carry-over list and the research plan are already approved (DEC-029, DEC-030).
3. Do R1, then R2 to R5. These decide the base.
4. Then design the other sections in the order given in [SECTIONS.md](SECTIONS.md). R6 goes with S25, R7 with S08, and R8 with S20.

### Still open
- ASK-43, ASK-44
- What score is good enough for each test? To be agreed in P03, before any test runs.

### Sources
1. OpenAlex: [semantic search](https://developers.openalex.org/guides/semantic-search), [announcements](https://blog.openalex.org)
2. [LitSearch](https://arxiv.org/abs/2407.18940) (2024)
3. [Benchmark of PDF extraction tools for academic papers](https://arxiv.org/abs/2303.09957) (2023)
4. [Study of 36 splitting methods](https://arxiv.org/abs/2603.06976) (2026)
5. [Study on repeating chunking results](https://arxiv.org/abs/2602.16974) (2026)
6. [SPECTER2](https://github.com/allenai/SPECTER2)
7. [Ai2 ScholarQA](https://arxiv.org/abs/2504.10861) (2025)
8. [OpenScholar](https://arxiv.org/abs/2411.14199) (2024)
9. [PaperQA2](https://arxiv.org/abs/2409.13740) (2024)
10. [SciFact-Open](https://arxiv.org/abs/2210.13777) (2022)
11. [RAG vs. GraphRAG](https://arxiv.org/abs/2502.11371) and [When to use Graphs in RAG](https://arxiv.org/abs/2506.05690) (2025)
12. [Pydantic's own comparison](https://pydantic.dev/docs/ai/comparisons/vs-langchain-langgraph/) and [ZenML's](https://www.zenml.io/blog/pydantic-ai-vs-langgraph). The first is written by the makers of Pydantic AI.
13. [Groq's list of retired models](https://console.groq.com/docs/deprecations)

---

## Findings: P00 similar work

**Status:** Finished (DEC-039) · **Last updated:** 2026-12-22

This is the result of step P00 in the [plan](PLAN.md). It answers three things: who already built something like Evidence Atlas, what worked and what failed for them, and what that changes for us.

**Questions:** Q-091, Q-092 · **Final decision:** the additions under "What changes in the plan" are accepted (DEC-039)

**We tested nothing ourselves here.** Every score below was reported by the makers, on their own data. Scores from different projects cannot be compared with each other.

### The short answer

1. **The idea is not new. Every single part of it exists somewhere.** At least one small open project, RSCE, already goes from a question to a graph of supporting and conflicting claims with checked quotes.
2. **We did not find one project that does all of it together**: themes, for and against, exact quotes, editing by the researcher, and a published score for each step. This was one round of searching, so it means "we did not find", not "nobody has".
3. **The weak spot is the same almost everywhere: finding and judging disagreement.** Several projects have a "contradicts" link. The ones that measured it honestly often got poor scores.
4. **So our difference cannot be the map. It has to be proof**: disagreement that is really found, and scores anyone can check. This supports our plan to prove the base first.

### The closest matches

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

### What we learned, step by step

#### Finding the right passages (P03, P07, P08, P09)

- **How the test questions are written can decide the winner.** In one project [G6], word search put the right passage first for 63% of questions that an AI wrote while looking at the passage, but only 20% of questions in a person's own words. Meaning search did the reverse: 39% and 60%. The second set had only 15 questions, so this is a hint, not proof.
- **Merging both searches is not always better.** In three projects the usual merging method (RRF) did **worse** than word search alone [G6][G7][G8]. But their test questions were close to the paper's own wording, which helps word search. On questions in a person's own words, merging did better [G6]. One project now hands the best 10 of each search to the second ranking, without merging the scores [G6].
- **The second ranking was the biggest gain in one project** (right passage first: 27% to 71%) [G8]. But it is slow without a GPU: about 3 seconds for 16 passages on a laptop [G6], about 12 seconds for 50 [G7].
- **Passage size mattered less than the search method** [G7]. Good sizes were around 200 to 350 words [G6][G7]. Ai2 ScholarQA uses 480 word pieces, cut at sentence and section ends [7]. Adding the paper title and section name to each passage helped word search a little [G7].

#### Finding opposing evidence (P10)

- **Searching for the opposite of a claim, which is our plan, did very badly in the one direct test we found** [8]. Merging 25 opposite-worded searches scored 0.02 of 1 for opposing evidence. Fetching many passages by word search and then filtering for words like "not" and "no effect" scored 0.75.
- That was biomedical text. A filter for "not" would also miss disagreement written without such words, for example "decreased" against "increased". So we test it, we do not copy it.

#### Checking: does the quote back the claim? (P11, P14)

- **A small checker alone is not enough.** Used without training, small checkers failed in opposite ways. One missed over half of the contradictions [G1]. Another found 89% of them, but only 15% of its alarms were right [9].
- **A free, mid-sized AI model did better**: Qwen3 8B scored 0.78 (F1) on contradictions in the same test [9]. Making both agree did **not** help.
- **A very small AI model did badly.** In one project only 5 of 25 "contradicts" links were right. 17 of the 25 really agreed [G9]. We recounted this from its label file.
- **Short passages beat whole papers.** Given the full paper, the AI models found at most 1 of 13 known contradictions. Given only the right section, the best found 12 of 13 [10].
- **"Goes against" is chosen too rarely when the AI is free to choose.** In one study only 0.4% of links inside a paper were labelled "contradicts" [11].

#### Claims and quotes (P12, P13)

- **Exact quotes can be enforced by a simple script.** In one project 99.3% of quotes were word-for-word correct after one repair round [G10]. But a real quote can still be used for the wrong point, so P11 stays necessary.
- **Direction is easy to get wrong.** The same project mixed up "increases" and "decreases" so often that its author does not trust the signs in the graph [G10]. We should store the direction as its own field and test it separately.
- **Store who was studied and how.** In that project's expert labels, one idea was supported in 25 of 34 observation studies but only 4 of 13 experiments [G10]. Without the study type, that looks like disagreement when it may not be.
- **Bad claims cause bad links.** Paper titles were mistaken for claims and later became false contradictions [G9].

#### Themes and the map (P03, P15, P16)

- **Expert-made themes already exist to test against.** TaxoBench has 72 survey papers with their theme trees and 3,815 papers [12]. CS-TaxoBench has 460 trees [13]. Both are computer science.
- **This is hard.** The best AI research agent found only 20.9% of the papers that experts used [12].
- **A graph can lose to a simpler or a broader method.** The Typed Claim Network did not clearly beat normal search for questions, and lost to GraphRAG on variety of sources, though at about one twentieth of the cost [4].

#### Scoring (P03, P19)

- **Locked questions matter.** One project improved from 53% to 67% on its practice set, then **fell** from 49% to 42% on questions it had not seen [G11].
- **AI judges are too kind.** One rated 85.5% of answers correct when 74.8% were [G10].

### What changes in the plan (accepted, DEC-039)

The order of the steps stays the same. These are extra things to test or rules to add. They are now written into [PLAN.md](PLAN.md). No tool is chosen by this: every option still needs its test.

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

### What was read, and how closely

| How closely | Which |
|---|---|
| Main text of the paper, not every appendix | [1] to [4], [7], [8], [9], PaperQA2 [14] |
| Only the parts about contradictions | [10], [11] |
| Only the opening pages | [5], [6], [12], [13], OpenScholar [15], and four more: ResearchPulse, SciRerankBench, Crase, DeepSciVerify |
| Project description, plus some code or result files | [G1], [G2], [G4], [G7], [G9], [G10] |
| Project description only | [G3], [G5], [G6], [G8], [G11] |

**Limits:** we did not run any of these projects. Paid tools such as Elicit, Consensus and scite were not studied. GitHub search shows only what its words match, so good projects may be missing. ScholarLens [G8] mixes expected values with measured ones in its tables, so we used only its measured search scores.

**Bigger projects worth knowing:** PaperQA (about 9,800 stars) and OpenScholar (about 1,700) for answering questions from papers, Ai2 ScholarQA for a full open chain, and DeTAILS and pakhom for finding themes in text with a person in control.

### Sources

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

---

## Findings: P02 reality check

**Step:** [P02](PLAN.md) · **Status:** Research written · **Last updated:** 2026-12-22

**Final decision:**
- **No decision models** (DEC-046). A model that judges must also explain why.
- **Open papers may be used in full** (DEC-047). We show only short quotes with their source. Papers behind a paywall: summary only.
- *Still open:* Google's real daily limit (ASK-52).

**How sure we are:** ✅ read on the official page, or counted by us · 🟨 from other websites only · ❓ not known yet

### The short answer

**Yes, the plan still fits, with four conditions.**

1. **About 6 in 10 papers have full text.** The rest must be shown as "Summary only" or left out.
2. **One project a day is realistic on free AI services, not many.** People with bigger projects need their own key, as the spec already says.
3. **We must save every AI answer** and never pay for the same one twice. Otherwise testing alone uses up the free calls.
4. **Only open papers are sent in full to an AI company** (DEC-047).

One number is still missing: Google's real daily limit for its free writing models (ASK-52). If it is much lower than reported, one project takes several days.

### How many papers can we really read? ✅

We counted in OpenAlex on 2026-12-22, with six example questions from our field. For each we took the **50 best matches**, and also **50 random matches**.

| | 300 best matches | 300 random matches |
|---|---|---|
| **Full text** available in OpenAlex | 185 (62%) | 191 (64%) |
| **Summary only** | 70 (23%) | 73 (24%) |
| **Neither** | 45 (15%) | 36 (12%) |
| Full text **and** a clear open licence | 132 (44%) | 138 (46%) |

**So a project of 50 papers has about** 31 full papers, 12 summaries, and 7 with only a title. About 22 of the 31 have a clear open licence.

**Full text for each question (best 50):**

| Example question | Full text |
|---|---|
| Dark patterns | 38 |
| Trust in AI advice | 37 |
| Social media and wellbeing | 30 |
| Remote work and productivity | 29 |
| Technostress and performance | 26 |
| Gamification and engagement | 25 |

**It depends on the publisher.** Among the best matches, OpenAlex had full text for 32 of 39 papers from ACM, but only 4 of 16 from Emerald and 5 of 14 from Taylor & Francis. The map could therefore lean towards some publishers without anyone noticing (RISK-43).

**What this count does not show**
- We trusted OpenAlex when it said a file exists. We did not open the files. That is P06.
- I chose the six questions. They are not your test questions.
- Some papers without a file in OpenAlex may be free somewhere else, and people can upload their own PDFs.

**A mistake I made and fixed:** my first count left out conference papers, which are important in this field. The numbers above include them.

<details><summary>How to repeat the count</summary>

OpenAlex `works`, `search.title_and_abstract`, filter `publication_year:2015-2026,type:article|conference-paper|review|preprint`, `per_page=50`. Random: `sample=50&seed=7`. Full text means `has_content.pdf` is true. Open licence means `best_oa_location.license` starts with `cc-` or is `public-domain`.

- `("remote work" OR telework OR "working from home") AND productivity`
- `(trust OR reliance) AND ("AI advice" OR "algorithmic advice" OR "AI-assisted decision")`
- `"dark patterns"`
- `"social media" AND (wellbeing OR "well-being")`
- `gamification AND engagement AND (users OR employees)`
- `technostress AND (performance OR productivity)`
</details>

### Free AI services

| Service | Free limit | Sure? | Good to know |
|---|---|---|---|
| **Google Gemini**, writing models | About 20 calls a day for Flash and 500 for Flash-Lite | 🟨 | Google's page says these models are free, but shows the daily limit only after sign-in [1][2] |
| **Google Gemini Decision**, judging models | **10,000 calls a day**, 200 a minute, 50,000 tokens a minute | ✅ | New. See "A new kind of AI model" below [1] |
| **Groq** | **100 calls and 200,000 tokens a day for each model**, 8,000 tokens a minute | ✅ | Most websites still say 1,000 calls. Groq's own page says 100 [3] |
| **OpenRouter** free models | **50 calls a day**, or 1,000 after buying at least 10 credits once | ✅ | Failed calls may count too 🟨 [4] |
| **Cerebras** | No lasting free plan. $5 of trial credit for 30 days | ✅ | Needs a payment method [5] |
| **Mistral** | No free API use | ✅ | Other websites still say it is free [6] |
| **GitHub Models** | **Closed** since 30 July 2026 | ✅ | [7] |

*A token is a piece of a word. 1,000 tokens are about 750 English words.*

**What we learn**
- **Free offers disappear quickly.** Of the six companies here, one closed its service, one gives only a trial, and one has no free API use. This confirms RISK-33: changing the AI model must be easy.
- **Websites that list free limits are often out of date.** We only trust the official page.
- **A whole paper does not fit into one Groq call.** 19 AI papers I had downloaded had about 13,600 tokens each (the middle value, without references). Groq allows 8,000 a minute.

#### Two rules in Google's terms ✅ [8]
- **Google may use what we send on the free plan** to improve its products, and people may read it. It says not to send private or confidential text. So a researcher's unpublished PDF must never go there without a clear warning (RISK-44).
- **If the app is offered to people in the EU's wider economic area, Switzerland or the UK, only Google's paid plan is allowed** (ASK-53).

### A new kind of AI model: decision models

These models do not write text. They answer **yes or no, pick one from a list, or give a score**, with a probability. Gemini Decision 2 accepts up to 1,000 questions about one text in a single call [9].

**Why this matters for us:** many of our AI jobs are judgements, not writing:
- Does this paper fit the scope?
- Does this quote support the claim, go against it, or say nothing about it?
- Is this passage about the question?

**What independent tests say.** They tested Jev, a similar model from another company, and not Gemini Decision.

| Finding | Source |
|---|---|
| On 495 claims it did about as well as a much more expensive AI model | [10] |
| **But it accepted 23% of the unsupported claims**, against 14% for the expensive model. The equal total score hid this. | [10] |
| It is good at judging one text, and weak when several texts must be combined | [11] |
| Its answers can change when asked again: 4 of 510 did | [12] |
| It answered all 20 scientific choices correctly, but so did five other models. That is a very small test. | [13] |

Google also advises: ask one thing per question, avoid questions with "not", and send only the text that is needed [9].

**Decided (DEC-046): we do not use these models**, because they give no explanation. What we found stays here as a record. Our idea was that it could be the writer's independent checker, but it must first show that it does not let unsupported claims through.

### How many AI calls does one project need?

This is **my estimate, not a measurement**. P04 will measure it. It assumes 50 papers: 31 full texts and 12 summaries.

| Job | Kind | Calls |
|---|---|---|
| Suggest and expand keywords | writing | 2 to 5 |
| Pull out claims from 31 papers, 1 to 3 calls each, plus the summaries | writing | 35 to 95 |
| Merge the same claims | writing | 5 to 15 |
| Propose and name themes | writing | 5 to 15 |
| Propose links between themes | writing | 10 to 25 |
| Explain labels and disagreements | writing | 10 to 20 |
| **All writing** | | **about 65 to 175** |
| Judge whether about 150 found papers fit | judging | about 150 |
| Check about 300 claims, for and against | judging | about 300 |
| Check links between themes | judging | about 50 |
| **All judging** | | **about 500** |
| Each question asked later | both | 2 to 4 |

The first estimate was 45 calls. It did not include reading every paper for claims, looking for opposing evidence, or explaining labels.

**Does it fit in one day?**

| Service | Writing (65 to 175) | Judging (500) |
|---|---|---|
| Gemini Flash-Lite, if 500 a day is right 🟨 | Yes, 2 to 7 projects | Not needed there |
| Gemini Decision | Cannot write | Yes |
| Groq | Partly. 31 papers need about 420,000 tokens, and each model allows 200,000 a day | No |
| OpenRouter without credits | No | No |

**Update after DEC-046.** Judging must now come from a model that can explain itself, so the writing model does both. One call per judgement would need about 565 to 675 calls for one project, which is too many. Two ways to bring this down, both to be tested:
- **Several judgements in one call.** With 10 papers or 5 claims in each call, one project would need about 150 to 260 calls.
- **A small checker on our own computer goes first** and removes the clear cases.

**Corrected after the P11 research:** both ideas are weaker than I thought. Several claims in one call can change the verdicts, and the small checker we read about cannot recognise "says nothing about it". If claims are checked one at a time, one project needs **about 430 to 540 calls**, or about 230 to 340 if only the claims on the map are checked. See [P11](#findings-p11-the-checker).

### Where papers come from

| Source | Limit | Sure? |
|---|---|---|
| **OpenAlex** with a free key | $1 of use a day. That is 1,000 searches **or** 100 PDF downloads | ✅ [14] |
| OpenAlex without a key | $0.10 a day, shared by everyone on the same network | ✅ [14] |
| OpenAlex, searches with more than 5 AND, OR or NOT | 1 a second without a key, 2 with a free key | ✅ [15] |
| **DOAJ** | 2 requests a second | ✅ [16] |
| **Semantic Scholar** with a key | 1 request a second | ✅ [17] |
| Unpaywall, CORE | Their pages did not show the limits | ❓ |

One project of 50 papers uses about a third of a day's OpenAlex allowance, mostly for PDFs. OpenAlex also offers papers already turned into structured text, which may save work in P06.

### What publishers allow

*This is not legal advice. The publisher rules come from a university library guide [18], not from the publishers themselves.*

- **Papers behind a paywall:** Elsevier, ACM, SAGE, Springer Nature and others do not clearly allow sending the full text to an outside AI service, or ask for permission first. Taylor & Francis forbids mining with AI tools without a separate licence. IEEE forbids using content from its API to develop AI without permission.
- **Papers with a Creative Commons licence:** reuse is allowed under conditions. Always name the source. NC means not for commercial use, and ND means no changed versions. Creative Commons says linking each AI answer to its source is ideal [19]. That is exactly what our app does.
- **Free to read is not the same as free to reuse.** 53 of the 185 papers with full text had no clear open licence.

**Decided (DEC-047):** the full text of open papers may be used. So all of the about 31 full papers in every 50 can be read, not only the 22 with a clear licence. PDFs that people upload themselves need their own rule later (S21).

### What we could not read
- **Google's daily limits for Flash and Flash-Lite:** only visible after sign-in (ASK-52)
- **ACM's open access page:** the site refused automatic reading
- **AIS eLibrary:** its front page does not say which journals and conferences are free
- **Unpaywall and CORE:** limits not shown
- **GitHub:** [jev-scifact-eval](https://github.com/aleksandryessin/jev-scifact-eval) tests decision models on scientific claims. This session was not allowed to open it. Worth reading before P11.
- **The papers [10] to [13]:** I read the summaries and a few passages, not the full papers

### Sources
*All opened on 2026-12-22, unless noted above.*

1. [Gemini limits](https://aistudio.google.com/docs/rate-limits)
2. [Gemini prices](https://aistudio.google.com/docs/pricing). The 20 and 500 come from [other](https://www.aifreeapi.com/en/posts/gemini-api-rate-limits-per-tier) [websites](https://dev.to/yangkai/gemini-api-free-tier-the-real-limits-and-the-data-catch-ji1), seen in search results only.
3. [Groq limits](https://console.groq.com/docs/rate-limits)
4. [OpenRouter limits](https://openrouter.ai/docs/api-reference/limits)
5. [Cerebras limits](https://inference-docs.cerebras.ai/support/rate-limits)
6. [Mistral usage and limits](https://docs.mistral.ai/deployment/laplateforme/tier/)
7. [GitHub Models](https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models)
8. [Gemini terms](https://aistudio.google.com/docs/terms), effective 23 March 2026
9. [Gemini Decisions API](https://aistudio.google.com/docs/decisions-api)
10. [Jev-as-a-Judge for claim verification](https://arxiv.org/abs/2610.20634) (2026)
11. [What Can't Jev Decide?](https://arxiv.org/abs/2610.24929) (2026)
12. [Typed Decision Models: an early evidence audit](https://arxiv.org/abs/2609.32160) (2026)
13. [Jev for Scientific Decisions](https://arxiv.org/abs/2609.24965) (2026)
14. [OpenAlex example costs](https://help.openalex.org/access/example-costs/)
15. [OpenAlex keys and limits](https://help.openalex.org/api/authentication/)
16. [DOAJ API](https://doaj.org/api/docs)
17. [Semantic Scholar API](https://www.semanticscholar.org/product/api)
18. [HKUST Library: publishers' rules for text mining](https://libguides.hkust.edu.hk/tdm), updated 22 December 2026
19. [Creative Commons on AI](https://creativecommons.org/using-cc-licensed-works-for-ai-training-2/). It is written about training AI models, not about our use.

---

## Findings: P08 search in papers

**Step:** [P08](PLAN.md) · **Status:** Research written, not tested by us · **Last updated:** 2026-12-22

**Final decision:** none yet. The suggestion was not accepted (OPEN-13). These findings are background only (DEC-048, DEC-049).

### The short answer

**Question: should we search by words, by meaning, or both?**
Both. In the two tests we trust, using both was a little better than either one alone. The gain is small, so this is not where we win or lose.

**Question: which small model should do the meaning search?**
Test `granite-embedding-small-english-r2` next to `bge-small`. It scored higher on scientific text and reads much longer passages. The older plan did not have it.

### What we found

**Words, meaning, or both**

| Test | Words only | Meaning only | Both |
|---|---|---|---|
| Right sentence comes first, inside a known paper (SciFact) [1] | 49% | 55% | **56%** |
| Right paper found for a social media post, 6,076 posts, score 0 to 1 [2] | 0.50 | 0.52 | **0.56** |

- **Word search stays useful.** It costs almost nothing and is never far behind.
- **This partly disagrees with P00**, where three projects did worse after merging. Their questions used the paper's own words. So P03 must use questions in your own words.
- **Following similar papers helped a lot in one system** [3]. After the first search, it added papers similar to the best ones. The share of needed papers among the first 50 rose from 81% to 97%. This was the makers' own practice set, with only 55 questions. It is worth trying in P05.

**Small models that can run on our computer** (score 0 to 100, higher is better) [4]

| Model | Size (million) | SciFact: find papers for a claim | SciDocs: find related papers |
|---|---|---|---|
| e5-small-v2 | 33 | 68.9 | 17.7 |
| bge-small-en-v1.5 | 33 | 71.3 | 20.5 |
| granite-embedding-30m | 30 | 71.3 | 22.5 |
| **granite-embedding-small-r2** | 47 | **75.5** | **24.0** |
| *bge-base, for comparison* | 109 | 74.3 | 21.7 |

These numbers come from the makers of granite, so we check them ourselves. On all 15 test sets together, bge-small was slightly better (51.7 against 50.9). Granite is ahead on the scientific ones.

**One study we do not count:** SciRet [5] says "both" found everything. But it used the results of "both" as the right answers, with only 15 questions. That test cannot show which one is better.

### How sure we are
Fairly sure about "both". Not sure about the model. No test covers our field, full papers, and questions in a person's own words together.

### Suggested for the test
1. Word search alone (the simple comparison)
2. Meaning search alone: granite-small-r2, bge-small, and all-MiniLM as the oldest option
3. Both merged, with the better model

### What we could not read
- Speed without a GPU. The only speeds we found were measured on a very fast one. We must time it ourselves.
- Scores for all-MiniLM in the same table

### Sources
*Read: the result tables and the parts around them, not every page.*
1. [Small checkers and AI models for claim checking](https://arxiv.org/abs/2611.03093) (2026)
2. [SciClaimSeekers](https://arxiv.org/abs/2607.24803) (2026)
3. [Lit3R](https://arxiv.org/abs/2609.16912) (2026), [code](https://github.com/tus-ist-nlp/littraceqa), not opened yet
4. [Granite Embedding R2](https://arxiv.org/abs/2508.21085) (2025)
5. [SciRet](https://arxiv.org/abs/2608.03860) (2026)

---

## Findings: P09 second ranking

**Step:** [P09](PLAN.md) · **Status:** Research written, not tested by us · **Last updated:** 2026-12-22

**Final decision:** none yet. The suggestion was not accepted (OPEN-13). These findings are background only (DEC-048, DEC-049).

### The short answer

**Question: do we need a second, more careful ranking?**
Probably, but a small ranking model may not be enough. In the clearest test, a general ranking model did not help, and an AI model helped a lot but was slow.

### What we found

Same 6,076 posts as in P08 [1]:

| After searching with both | Score (0 to 1) |
|---|---|
| No second ranking | 0.56 |
| General ranking model (bge-reranker-v2-m3) | 0.54, **slightly worse** |
| AI model judging each paper | **0.64** |

- **The price:** the AI model judged up to 50 papers for each question, one by one. It took about 11 hours on two graphics cards. On free AI services, 50 calls for one question is impossible.
- **A possible way out, not proven:** give the AI all 20 passages in **one** call and ask for the best order. The authors name this as future work. We found no test of it for our case.
- **This partly disagrees with P00**, where a ranking model was one project's biggest gain (27% to 71%). So it depends on the text and the model, and only our own test can tell.

### How sure we are
Not sure. The best test is about social media posts and short summaries, not about passages in full papers.

### Suggested for the test
1. No second ranking
2. One small ranking model on our own computer
3. An AI model that orders 20 passages in a single call

### What we could not read
Tests of ranking models on full papers in our field. We did not find any.

### Sources
1. [SciClaimSeekers](https://arxiv.org/abs/2607.24803) (2026), result table and discussion

---

## Findings: P11 the checker

**Step:** [P11](PLAN.md), also P12.4 and P12.6 · **Status:** Research written, not tested by us · **Last updated:** 2026-12-22

**Final decision:** an explanation is required (DEC-046). The rest of the suggestion was not accepted (OPEN-14). These findings are background only (DEC-048, DEC-049).

### The short answer

**Question: can an AI model judge and explain well?**
It can judge fairly well. But **a right verdict does not mean a right explanation.** In one study, about 1 in 5 to 1 in 8 pieces of the explanation did not hold up. So we must check the explanation too.

**Question: can a small checker remove the easy cases first?**
Not safely. It almost never says "this says nothing about the claim".

**Question: can we check several claims in one call, to save calls?**
This is risky. With only 5 items in one call, 9 to 16% of the verdicts changed.

**Question: what matters most?**
Giving it the right passage. That made a much bigger difference than anything else we saw.

### What we found

**1. The right passage matters most** [1]. The same AI models judged health claims in three ways:

| What the model got | Score (F1, 0 to 1) |
|---|---|
| Only the claim | 0.33 |
| The claim and passages found by search | 0.34 |
| The claim and the **right** evidence | **0.65** |

In that test the search rarely found the right source. So a good checker cannot repair a bad search.

**2. Verdict and explanation are two different things** [2]. Three AI models judged 84 false claims about real medical studies:
- The model with the best verdicts gave the expert's own reasons only 10% of the time. Most of its other reasons were still valid.
- Of all pieces of explanation, 13 to 20% were rejected: not in the study, not relevant, or not enough.
- **Clear instructions helped a lot.** One model went from 33% to 75% right with a more detailed instruction.

**3. The small checker is weak at "says nothing about it"** [3]. Out of 1,025 such cases, it got 47 right. It called the others "supports" or "contradicts". When a small checker and an AI model had to agree, the result got **worse** (0.79 to 0.74). It did notice 89% of the contradictions, but 85% of its alarms were false.

**4. Several items in one call change the verdicts**
- Five AI models of the size we could use for free: with 5 items in one call, 9 to 16% of the verdicts differed from judging one at a time. With 50 items it was 12 to 23% [4].
- **The total score hid this**, because the changes went both ways [4]. On easy, clear cases only 3 to 4% changed.
- In another study, batching lowered accuracy in 7 of 8 settings, and the smaller model said "yes" more often [5]. Saying yes too easily is the worst mistake for us.
- *Neither study was about scientific claims. They used comments, school answers, and medical and science answers.*

**5. Explain first, or answer first?** Not settled.
- In one study, answering first and explaining after was a little better: most accurate in 5 of 8 settings, and the explanation fitted the verdict better in 7 of 8 [5]. The differences were about 1 point.
- In another, it depended on the model and even on the answer form [6].
- We found no test of **quote first, then verdict, then explanation**, which is what I would like to try.

### How sure we are
- **Fairly sure:** the right passage matters most, and explanations need their own check.
- **Fairly sure for the one small checker tested.** Another one could do better.
- **Less sure:** how much batching hurts on our claims.

### Suggested way of working
1. One claim and its best passages go to the AI model, **one claim per call**.
2. It returns the exact quote, the verdict (supports, goes against, says nothing about it), and a reason of one or two sentences.
3. A simple script checks that the quote is really in the paper.
4. We score verdict and explanation **separately**.

### Suggested for the test
1. One claim per call: quote, verdict, reason
2. One claim per call: verdict, quote, reason
3. Five claims per call, to measure what it costs us on our own claims
4. A small checker, only as a comparison or as an alarm for contradictions. It never removes anything by itself.

### What this does to the number of AI calls
Checking one claim at a time makes one project cost **about 430 to 540 calls**, not 150 to 260. That is my estimate, not a measurement. If we only check the claims that appear on the map, perhaps 100 of 300, it is **about 230 to 340**. So Google's real limit (ASK-52) now matters even more.

### What we could not read
- Studies on medRxiv about batch sizes when choosing papers: the site is blocked here
- A test of these questions in information systems or HCI: we found none

### Sources
*Read: the result tables and the parts around them, not every page.*
1. [When Retrieval Helps and Distracts](https://arxiv.org/abs/2608.01409) (2026)
2. [Beyond Verdicts](https://arxiv.org/abs/2608.23047) (2026)
3. [Small checkers and AI models for claim checking](https://arxiv.org/abs/2611.03093) (2026)
4. [Judged in Company](https://arxiv.org/abs/2610.40241) (2026)
5. [From Judgment Quality to Downstream Utility](https://arxiv.org/abs/2609.37145) (2026). Its "right answers" came from three stronger AI models, not from people.
6. [All Verdicts are Not Equal](https://arxiv.org/abs/2610.12083) (2026)

---

## Findings: P15 themes

**Step:** [P15](PLAN.md) · **Status:** Research written, not tested by us · **Last updated:** 2026-12-22

**Final decision:** none yet. The suggestion was not accepted (OPEN-15). These findings are background only (DEC-048, DEC-049).

### The short answer

**Question: which framework finds the main themes? (Q-020)**
The best match is the way **HICode** works: give every claim a short label, let an AI group the labels into themes, and group again until few are left. It is close to how researchers do it by hand.

**Question: is it good enough to trust alone?**
No. Even the best method missed many themes that people found. The researcher must be able to add, merge, rename and remove themes, as the spec already says.

**Question: should we keep BERTopic from the old project?**
Only as a comparison. It did poorly in the study we read.

### What we found

**HICode against two other AI methods** [1]. The table shows how many of its themes matched a human theme (right), and how many human themes it found (found). This is the strict setting:

| Texts | HICode right / found | TopicGPT right / found | LLooM right / found |
|---|---|---|---|
| Values in 100 machine learning papers, 82 human themes | **62% / 27%** | 58% / 24% | 33% / 15% |
| Questions to a research chatbot, 9 human themes | **8%** / 18% | 3% / **33%** | 3% / 7% |
| News articles, 15 human themes | 41% / 49% | 49% / **51%** | 31% / 29% |

- In the strict setting no method is good. When a looser match counts, HICode reaches 96% / 57% on the machine learning papers.
- When **people** compared the themes for the chatbot questions, HICode got 72% / 74%, and TopicGPT 18% / 33%.
- HICode's makers ran this test themselves.
- **Another team tested it too** [2]. Their set included 210 summaries of HCI papers, which is our field. HICode had the highest score there, even above the team's own method. But that score comes partly from an AI judging how well the labels fit the text. It does not show whether people agree.

**Grouping by an AI, or by a normal method?** Not settled.
- HICode's makers say AI grouping was more reliable in their first tries.
- A study on sorting papers got its best result by mixing both: the AI describes each paper from several sides, then a normal method groups them (60 against 52 for AI alone) [3].

**BERTopic** did poorly on social media posts, probably because it left many texts without any theme [4]. A project with 50 papers has little text, so I expect the same problem. That part is my own reasoning.

**Do the themes stay the same each time?** Not by themselves.
- One method runs the job six times and keeps only themes that appear in at least half of the runs [5]. It was shown on **one** interview only.
- **The same answer every time is not proof that it is right.** We measure both.

**People are still better at the big picture.** On 10 survey papers, people built better theme trees than the best AI model on all 10 [6].

### How sure we are
Fairly sure that labels first, then themes, is a good direction. Not sure about the best way to group. **We found no study that groups claims from papers into themes**, which is exactly what we do. So our own test decides.

### Suggested way of working (a first answer to Q-021)
1. Start from the checked claims, not from whole papers.
2. The AI gives each claim a short label, with your research question in view.
3. The AI groups the labels into themes, up to 100 at a time, and repeats until about 5 to 12 are left. That number is my guess.
4. Repeat the grouping about five times. Themes found in most runs are marked as stable. The others are shown as "less certain", not deleted, because small themes can matter.
5. Every theme shows its claims and quotes. You approve or change it.

This should need about 25 calls for the grouping, by my estimate.

### Suggested for the test
1. Labels, then AI grouping (the HICode way)
2. Labels, then normal grouping, with the AI only naming the groups
3. One AI call that proposes themes from all claims (the simplest)
4. BERTopic, as the comparison with the old project

### What we could not read
- Several studies about stable themes on SAGE, MDPI and Oxford sites: blocked here. We saw only search summaries, so they are not used above.
- HICode's code was not opened or run. Its licence must be checked before we reuse any of it.

### Sources
*Read: the result tables and the parts around them, not every page.*
1. [HICode](https://aclanthology.org/2025.emnlp-main.1580/) (2025), [code](https://github.com/mianzg/HICode)
2. [LOGOS](https://arxiv.org/abs/2509.24294) (2025)
3. [Context-aware taxonomy generation](https://arxiv.org/abs/2509.19125) (2025)
4. [Paid Voices vs. Public Feeds](https://arxiv.org/abs/2601.13317) (2026)
5. [Multi-LLM Thematic Analysis](https://arxiv.org/abs/2512.20352) (2025)
6. [TaxoBench](https://arxiv.org/abs/2601.12369) (2026)
