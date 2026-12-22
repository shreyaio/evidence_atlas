# Research: the questions we must answer, and how to search for them

> **This is the only file for research** (DEC-045). It holds the questions for our base framework, in the order the app works, each with a search you can run. Answers go at the bottom, under [Findings](#findings-step-by-step).

**Status:** Questions written, none answered yet · **Last updated:** 2026-12-22

You asked for the old content to be removed and replaced by these questions (DEC-050). The old findings are not lost: [last version before the change](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md).

---

## The whole flow

This is the skeleton of our framework. Research fills in **how** each stage works. Nothing here is a chosen method.

| Stage | Goes in | Comes out | Steps in the [plan](PLAN.md) |
|---|---|---|---|
| [0. Whole frameworks close to ours](#stage-0-whole-frameworks-close-to-ours) | Other people's complete methods | One comparison table, and a first draft of ours | P00 |
| [1. From your question to good keywords](#stage-1-from-your-question-to-good-keywords) | Your question, scope, and optional keywords | Approved searches, for and against | P05 |
| [2. Getting the papers from OpenAlex and DOAJ](#stage-2-getting-the-papers-from-openalex-and-doaj) | Approved searches | Papers with title, abstract and link, without doubles | P02, P05 |
| [3. Ranking the papers and deciding which ones to show](#stage-3-ranking-the-papers-and-deciding-which-ones-to-show) | Found papers | A ranked list with an adaptive cut-off. You pick, and the rest is left out. | P05 |
| [4. Reading the papers and splitting them up](#stage-4-reading-the-papers-and-splitting-them-up) | The papers you picked | Passages with section and page | P06, P07 |
| [5. Finding the right passages (shared by the map and the details section)](#stage-5-finding-the-right-passages-shared-by-the-map-and-the-details-section) | Passages | The right passages, best first, for and against | P08, P09, P10 |
| [6. Claims, evidence and disagreement](#stage-6-claims-evidence-and-disagreement) | The right passages | Checked claims with quotes and labels | P11, P13, P14 |
| [7. The main themes](#stage-7-the-main-themes) | Claims and passages | Main themes with keywords, citations and evidence | P15 |
| [8. Relationships between themes](#stage-8-relationships-between-themes) | Main themes | Links with a type and a quote, or "no link" | P16 |
| [9. The map as a whole](#stage-9-the-map-as-a-whole) | Themes and links | A map we can judge and update | P16, P17 |
| [10. The details section, and how it stays in line with the map](#stage-10-the-details-section-and-how-it-stays-in-line-with-the-map) | The map and the passages | The details section, in line with the map | P17, P18 |
| [11. Rules and instructions for the AI](#stage-11-rules-and-instructions-for-the-ai) | All AI jobs | One written protocol for each job | P12 |
| [12. Proving that it works](#stage-12-proving-that-it-works) | Every stage | Scores, and the place where mistakes begin | P03, P19 |

**What is already fixed, so we do not research it again**
- Finding evidence uses embeddings and retrieval strategies, not a model call for everything (DEC-049). It must run without a graphics card (DEC-005).
- Finding themes should be as repeatable as possible. The AI model is mainly for the relationships, and its answers must be repeatable too (DEC-051).
- The number of papers shown adapts to each search, within sensible limits (DEC-052).
- The search also looks for papers that disagree (DEC-053).
- Every judgement by an AI comes with a reason (DEC-046). Every theme has citations and evidence (DEC-013). No link is ever invented (DEC-014).
- We test first in information systems and human-computer interaction (DEC-041).

---

## How to use the searches

**There are 109 questions.** Under each one:
- **From** says who asked it. *You* means your message of 2026-12-22. *Q, ASK, RISK, S, P* and *DEC* point to our log. *Claude* means I added it.
- **The grey box** is the search. Copy it as it is.
- **Results** is how many papers it found in OpenAlex on 2026-12-22, looking in titles and abstracts.
- **Start with** names papers from the first 8 results. I chose them **by title**. I have not read them, so they are a place to begin, not an answer.

**Where to run a search**
1. **OpenAlex** (tested): put the search at the end of this address. The browser shows plain data, not a nice page.
   ```text
   https://api.openalex.org/works?select=title,publication_year,doi&filter=title_and_abstract.search:
   ```
2. **Ask Claude:** "run search 7.3 and read the best five".
3. **Google Scholar** (not tested): use it as a second look. Long searches may have to be shortened there.
4. **GitHub:** each stage has its own searches for code. Paste them into the search bar on github.com.

**Two rules for reading**
- **Start with Stage 0.** Whole methods come before single parts (DEC-048). The other stages then fill the gaps that Stage 0 leaves open.
- **For every paper, write down the same things:** the steps, what each step uses (embeddings, another calculation, or an AI model call), how it was tested, on which kind of text, what failed, and whether we can use it without a graphics card.

---

## Stage 0: Whole frameworks close to ours

**Done when:** we have one table that compares their full methods, step by step, and shows which parts we borrow.

**On GitHub:** `computational grounded theory` · `thematic analysis llm` · `topic:systematic-reviews`

### Whole methods to compare first

*I read only the summaries (abstracts), so the steps below are what the authors say about themselves. The full papers come next.*

| Method | Its steps, in short | Why it matters to us |
|---|---|---|
| [Computational Grounded Theory](https://doi.org/10.1177/0049124117729703) (2017) · [code](https://github.com/lknelson/computational-grounded-theory), BSD-3 | 1. Find patterns with unsupervised learning. 2. A person reads deeply and refines them. 3. Confirm the patterns with more calculations. | The closest to your idea of computer-assisted grounded theory. Mostly calculation. |
| [Computational grounded theory revisited](https://doi.org/10.1177/20539517221080146) (2022) | Criticises the method above. It says clusters are not automatically natural groups of meaning, and that indirect checking is not enough. | A warning for our theme stage |
| [Human-in-the-loop computational grounded theory](https://doi.org/10.1177/20539517251347598) (2025) | Machine learning finds patterns, and the researcher keeps control of the process. Tested on Reddit posts. | Shows where a person can approve |
| [Thematic synthesis](https://doi.org/10.1186/1471-2288-8-45) (2008) | 1. Code the text line by line. 2. Build descriptive themes. 3. Build analytical themes. | How people do this by hand, from small to large themes |
| [HICode](https://doi.org/10.18653/v1/2025.emnlp-main.1580) (2025) · [code](https://github.com/mianzg/HICode), no licence shown | 1. An AI model labels the text. 2. The labels are grouped in levels until themes appear. | Small themes first, then main themes. Uses many model calls. |
| [Context-aware taxonomy generation](https://doi.org/10.18653/v1/2025.emnlp-main.788) (2025) | 1. An AI model summarises each paper from several sides. 2. The summaries become embeddings. 3. They are clustered into a hierarchy. | Mixes AI and clustering, on research papers. Has 156 expert-made theme trees for testing. |
| [Atlas of Human-AI Interaction](https://arxiv.org/abs/2509.25499) (2025) | Pull out claims, merge the same things, build a taxonomy, build a graph. Every claim links to its source. | The closest map, and in our first field |
| [Nanopublications for contradictory claims](https://doi.org/10.1109/eScience51609.2021.00010) (2021) | Store each claim in a fixed form with its origin, then use that origin to explain why claims conflict. | Explains **why** papers disagree, on social science studies |
| [GraphRAG](https://arxiv.org/abs/2404.16130) (2024) · [code](https://github.com/microsoft/graphrag), MIT | 1. An AI model builds a graph from the text. 2. Closely linked groups get a summary. 3. Answers are written from those summaries. | The main example of a map and answers on one shared base |
| [OpenScholar](https://doi.org/10.1038/s41586-025-10072-4) (2026) · [code](https://github.com/AkariAsai/OpenScholar), Apache 2.0 | Find passages in 45 million open papers, write an answer with citations, then improve it with its own feedback. | A strong example for the details section |
| [PARIS](https://arxiv.org/abs/2611.12222) (2026) | 15 AI agents run a full literature review. Fixed Python code does the search and the scoring. A person approves at 3 points. | Shows how to split the work between AI and fixed code |
| [RSCE](https://github.com/Laaksh1205/RSCE), code only, MIT | Question, papers, claims with a checked quote, pairs of similar claims, a small checker, an AI judge, a graph. | The nearest complete chain we found earlier. Biomedical papers only. |

**What this comparison must give us:** a first draft of our own framework, with the best step from each method and the reason for choosing it.

**0.1 Which computational or computer-assisted grounded theory frameworks exist, and what are their exact steps from raw text to theory?**<br>
From: You · Results: 112

```text
"computational grounded theory" OR "computer-assisted grounded theory" OR "automated grounded theory"
```

Start with: [Computational Grounded Theory: A Methodological Framework](https://doi.org/10.1177/0049124117729703) (2017) · [Computational grounded theory revisited: From computer-led to computer-assisted text analysis](https://doi.org/10.1177/20539517221080146) (2022) · [A novel, human-in-the-loop computational grounded theory framework for big social data](https://doi.org/10.1177/20539517251347598) (2025) · [AcademiaOS: Automating Grounded Theory Development in Qualitative Research with Large Language Models](https://doi.org/10.48550/arxiv.2403.08844) (2024)

**0.2 Which systems turn papers into a graph of claims or findings, and what does each step use?**<br>
From: You · DEC-048 · Results: 16

```text
"knowledge graph" AND claims AND (papers OR literature) AND (sensemaking OR contradictions OR "claim extraction")
```

Start with: [Atlas of Human-AI Interaction: An Interactive Knowledge Graph for Research Sensemaking at Scale](https://doi.org/10.48550/arxiv.2509.25499) (2025)

**0.3 How do end-to-end literature review systems work, from the question to the finished synthesis?**<br>
From: You · DEC-048 · Results: 109

```text
("literature review" OR "systematic review") AND ("large language models" OR LLM) AND (pipeline OR "end-to-end") AND (retrieval OR screening) AND synthesis
```

Start with: [meta-pipe: An LLM-agent pipeline for end-to-end automated systematic review and meta-analysis](https://doi.org/10.48550/arxiv.2606.28363) (2026) · [PARIS: A multi-agent LLM framework for end-to-end, PRISMA-guided systematic literature reviews with...](https://doi.org/10.48550/arxiv.2611.12222) (2026) · [Accelerating clinical evidence synthesis with large language models](https://doi.org/10.1038/s41746-025-01840-7) (2025)

**0.4 How do frameworks that find themes with AI work, and where does a person step in?**<br>
From: You · Q-020 · Results: 635

```text
("thematic analysis" OR "qualitative coding" OR "open coding") AND ("large language models" OR LLM) AND (framework OR pipeline)
```

Start with: [LLM-in-the-loop: Leveraging Large Language Model for Thematic Analysis](https://doi.org/10.18653/v1/2023.findings-emnlp.669) (2023) · [LLM-TA: An LLM-Enhanced Thematic Analysis Pipeline for Transcripts from Parents of Children with...](https://doi.org/10.48550/arxiv.2502.01620) (2025) · [AutoTheme: A Multi-Agent Framework for Inductive Thematic Analysis with LLMs](https://doi.org/10.24251/hicss.2026.214) (2026)

**0.5 How do researchers do this by hand (thematic synthesis), and which of their rules can we turn into steps?**<br>
From: Claude · Results: 706

```text
"thematic synthesis" AND ("descriptive themes" OR "analytical themes") AND methods
```

Start with: [Methods for the thematic synthesis of qualitative research in systematic reviews](https://doi.org/10.1186/1471-2288-8-45) (2008) · [Conducting a thematic synthesis](https://doi.org/10.1002/9781119843252.ch10) (2026)

**0.6 Which systems find contradictions between papers, and how?**<br>
From: You · RISK-39 · Results: 204

```text
contradictory AND claims AND (literature OR papers) AND (biomedical OR scientific) AND (detecting OR identifying)
```

Start with: [Using Nanopublications to Detect and Explain Contradictory Research Claims](https://doi.org/10.1109/escience51609.2021.00010) (2021) · [Detecting Contradictory COVID-19 Drug Efficacy Claims from Biomedical Literature](https://doi.org/10.18653/v1/2023.acl-short.61) (2023)

**0.7 Which parts of these systems are fixed calculations (embeddings, clustering), and which parts need an AI model call?**<br>
From: You · DEC-049 · Results: 16

```text
("topic modeling" OR "text clustering") AND "large language models" AND embeddings AND ("cluster labels" OR "topic labels" OR "topic descriptions")
```

Start with: [TeC: A Novel Method for Text Clustering with Large Language Models Guidance and Weakly-Supervised...](https://doi.org/10.1609/icwsm.v18i1.31419) (2024) · [TMCAS: Efficient Large Language Model-Assisted Topic Modeling for Civil Aviation Safety Reports](https://doi.org/10.3390/electronics15153462) (2026)

**0.8 How were whole systems tested, and what did they fail at?**<br>
From: Claude · S22 · Results: 70

```text
("literature review" OR "scientific literature") AND (benchmark OR evaluation) AND ("deep research" OR "retrieval-augmented") AND citations
```

Start with: [Synthesizing scientific literature with retrieval-augmented language models](https://doi.org/10.1038/s41586-025-10072-4) (2026)

---

## Stage 1: From your question to good keywords

**Done when:** we can write down the exact rules that turn one question into a set of approved searches.

**On GitHub:** [elizagrames/litsearchr](https://github.com/elizagrames/litsearchr) · [MaartenGr/KeyBERT](https://github.com/MaartenGr/KeyBERT) · `keyword extraction unsupervised`

**1.1 How should a question be broken down into its main ideas? Which scheme fits our field (PICO, SPIDER, or simple concept blocks)?**<br>
From: You · Results: 343

```text
(PICO OR SPIDER OR facets) AND "search strategy" AND (framework OR tool) AND ("qualitative" OR "research question")
```

Start with: [Beyond PICO: The SPIDER Tool for Qualitative Evidence Synthesis](https://doi.org/10.1177/1049732312452938) (2012) · [The impact of patient, intervention, comparison, outcome (PICO) as a search strategy tool on literature...](https://doi.org/10.5195/jmla.2018.345) (2018) · [STAR: a transposition of the PICO framework to environmental sciences, engineering and beyond](https://doi.org/10.21203/rs.3.rs-6475550/v1) (2025)

**1.2 When does splitting one question into smaller questions find more papers?**<br>
From: Claude · S03 · Results: 203

```text
("query decomposition" OR "sub-questions" OR "subqueries") AND retrieval AND "large language models"
```

Start with: [PruneRAG: Confidence-Guided Query Decomposition Trees for Efficient Retrieval-Augmented Generation](https://doi.org/10.1145/3774904.3792103) (2026) · [AtomRAG: atomic query decomposition for multi-hop retrieval-augmented generation](https://doi.org/10.20935/acadai8242) (2026)

**1.3 What makes a keyword good, and which method picks good ones (KeyBERT, YAKE, TextRank and others)?**<br>
From: You · Q-094 · Results: 42

```text
("keyword extraction" OR "keyphrase extraction") AND unsupervised AND (scientific OR abstracts) AND (comparison OR evaluation)
```

Start with: [An Experimental Comparison of Unsupervised Keyphrase Extraction Techniques for Extracting Significant...](https://doi.org/10.1109/icsecs52883.2021.00031) (2021) · [Re-examining automatic keyphrase extraction approaches in scientific articles](https://doi.org/10.3115/1698239.1698242) (2009)

**1.4 Can words that often appear together in papers give us better keywords than an AI model's guess?**<br>
From: You · Q-094 · Results: 61

```text
("keyword co-occurrence" OR "co-occurrence network") AND "search strategy" AND "systematic review"
```

Start with: [An automated approach to identifying search terms for systematic reviews using keyword co‐occurrence networks](https://doi.org/10.1111/2041-210x.13268) (2019)

**1.5 How should keywords be paired: pairs, three together, blocks joined with AND and OR, or many small searches?**<br>
From: You · Q-094, ASK-04 · Results: 37

```text
"Boolean query" AND "systematic review" AND (formulation OR construction OR generation)
```

Start with: [A comparison of automatic Boolean query formulation for systematic reviews](https://doi.org/10.1007/s10791-020-09381-1) (2020) · [Reassessing Large Language Model Boolean Query Generation for Systematic Reviews](https://doi.org/10.1145/3726302.3730329) (2025) · [AutoBool: Reinforcement-Learned LLM for Effective Automatic Systematic Reviews Boolean Query Generation](https://doi.org/10.18653/v1/2026.eacl-long.68) (2026)

**1.6 When does adding similar words help, and when does it pull the search off topic?**<br>
From: You · RISK-42 · Results: 55

```text
"query expansion" AND ("large language models" OR LLM) AND (drift OR fail OR harm OR hurt)
```

Start with: [LLM-based Query Expansion Fails for Unfamiliar and Ambiguous Queries](https://doi.org/10.1145/3726302.3730222) (2025) · [MILL: Mutual Verification with Large Language Models for Zero-Shot Query Expansion](https://doi.org/10.18653/v1/2024.naacl-long.138) (2024)

**1.7 Can the first good papers teach us new keywords for a second search?**<br>
From: Claude · S03 · Results: 307

```text
("pseudo-relevance feedback" OR "relevance feedback") AND (dense OR neural) AND retrieval
```

Start with: [Improving Query Representations for Dense Retrieval with Pseudo Relevance Feedback](https://doi.org/10.1145/3459637.3482124) (2021) · [Pseudo-Relevance Feedback for Multiple Representation Dense Retrieval](https://doi.org/10.1145/3471158.3472250) (2021)

**1.8 How do we spot words with two meanings before searching? In the old project, "grounded" brought in dementia papers.**<br>
From: Claude · UNDERSTANDING.md 2.3 · Results: 54

```text
("ambiguous queries" OR "query ambiguity") AND (retrieval OR search) AND (disambiguation OR clarification)
```

Start with: [Agentic Verification for Ambiguous Query Disambiguation](https://doi.org/10.18653/v1/2026.findings-acl.1932) (2026) · [How to Approach Ambiguous Queries in Conversational Search: A Survey of Techniques, Approaches, Tools, and...](https://doi.org/10.1145/3534965) (2022)

**1.9** How do we word a search so that it finds papers for **and** against, and not only good news?
<br>From: You · RISK-04, ASK-10 · Results: 9

```text
("confirmation bias" OR "viewpoint bias") AND ("search queries" OR "search results") AND (diversity OR neutral OR opposing)
```

Start with: [Viewpoint Diversity in Search Results](https://doi.org/10.1007/978-3-031-28244-7_18) (2023) · [Characterizing the Influence of Confirmation Bias on Web Search Behavior](https://doi.org/10.3389/fpsyg.2021.771948) (2021)

**1.10 How should the question, the scope and your own keywords be combined, and how much should each count?**<br>
From: Q-003 to Q-005, ASK-05 · Results: 26

```text
("multi-query" OR "query variations" OR "query fusion") AND retrieval AND fusion AND (effectiveness OR ranking)
```

Start with: [Boosting Search Performance Using Query Variations](https://doi.org/10.1145/3345001) (2019) · [Retrieval Consistency in the Presence of Query Variations](https://doi.org/10.1145/3077136.3080839) (2017)

**1.11 Search by meaning is weak at "not". How do we make sure that things you excluded really stay out?**<br>
From: Q-006, ASK-01 · Results: 46

```text
(negation OR exclusion) AND (retrieval OR retrievers) AND (queries OR instructions) AND (neural OR dense)
```

Start with: [ExcluIR: Exclusionary Neural Information Retrieval](https://doi.org/10.1609/aaai.v39i12.33451) (2025) · [Reproducing NevIR: Negation in Neural Information Retrieval](https://doi.org/10.1145/3726302.3730294) (2025)

---

## Stage 2: Getting the papers from OpenAlex and DOAJ

**Done when:** we know how to search both sources, what they miss, and how to fill the gaps.

**On GitHub:** [J535D165/pyalex](https://github.com/J535D165/pyalex) · `openalex literature search` · `citation snowballing`

**2.1 How complete are OpenAlex and DOAJ compared with paid databases, and how often is the abstract missing?**<br>
From: S02 · Results: 324

```text
OpenAlex AND (coverage OR completeness) AND (Scopus OR "Web of Science")
```

Start with: [Reference coverage analysis of OpenAlex compared to Web of Science and Scopus](https://doi.org/10.1007/s11192-025-05293-3) (2025) · [Geographical and disciplinary coverage of open access journals: OpenAlex, Scopus, and WoS](https://doi.org/10.1371/journal.pone.0320347) (2025)

**2.2 With only a question and keywords, what finds more of the right papers in OpenAlex and DOAJ: search by words, search by meaning, or both?**<br>
From: You · S03 · Results: 93

```text
("scientific document" OR "scientific literature" OR "scholarly") AND retrieval AND (dense OR embeddings) AND benchmark
```

Start with: [LitSearch: A Retrieval Benchmark for Scientific Literature Search](https://doi.org/10.18653/v1/2024.emnlp-main.840) (2024) · [Sparse Meets Dense: A Hybrid Approach to Enhance Scientific Document Retrieval](https://doi.org/10.48550/arxiv.2401.04055) (2024)

**2.3 How much does following citations add after a keyword search?**<br>
From: Claude · P05 · Results: 911

```text
(snowballing OR "citation searching" OR "citation chasing") AND "systematic review" AND (recall OR sensitivity OR effectiveness)
```

Start with: [Automated citation searching in systematic review production: A simulation study](https://doi.org/10.1017/rsm.2024.15) (2025) · [Effectiveness and efficiency of search methods in systematic reviews of complex evidence: audit of primary...](https://doi.org/10.1136/bmj.38636.593461.68) (2005) · [SnowBallSLR: saturation-aware and reproducible citation searching for systematic reviews](https://doi.org/10.1016/j.softx.2026.103116) (2026)

**2.4 How do we recognise the same paper when it comes from two sources?**<br>
From: S02 · Results: 473

```text
(deduplication OR "duplicate records") AND bibliographic AND ("systematic review" OR databases)
```

Start with: [Better duplicate detection for systematic reviewers: evaluation of Systematic Review...](https://doi.org/10.1186/2046-4053-4-6) (2015) · [Rule-based deduplication of article records from bibliographic databases](https://doi.org/10.1093/database/bat086) (2014)

**2.5 Does using mostly open papers make the map one-sided?**<br>
From: RISK-43 · Results: 63

```text
(paywalled OR paywall) AND ("systematic review" OR "meta-analysis" OR evidence) AND bias
```

Start with: [Causal evidence of racial and institutional biases in accessing paywalled articles and scientific data](https://doi.org/10.48550/arxiv.2509.08299) (2025) · [How does the inability to access paywalled content affect the quality of a literature review in clinical...](https://doi.org/10.5281/zenodo.23349989) (2026)

**2.6 Does a journal ranking (Q1, Q2) really say something about the quality of a paper?**<br>
From: Q-009, ASK-08, ASK-09 · Results: 105

```text
(quartile OR "journal rank" OR "journal impact factor") AND (predict OR correlation) AND ("methodological quality" OR "study quality")
```

Start with: [Methodological quality in clinical trials and bibliometric indicators: no evidence of correlations](https://doi.org/10.1007/s11192-013-0949-0) (2013) · [The Journal Impact Factor of Orthopaedic Journals Does not Predict Individual Paper Citation Rate](https://doi.org/10.5435/jaaosglobal-d-17-00007) (2017)

**2.7 How do we find papers that were withdrawn?**<br>
From: S02 · Results: 158

```text
retracted AND ("systematic reviews" OR "evidence synthesis") AND (detection OR identify OR citing) AND database
```

Start with: [Evaluating Approaches for Identifying Retracted Articles and Retraction Notices in Systematic Review Searching](https://doi.org/10.48448/7r8h-0005) (2025)

---

## Stage 3: Ranking the papers and deciding which ones to show

**Done when:** we have a ranking rule, a pass rule, and a cut-off that adapts to each question.

**On GitHub:** [asreview/asreview](https://github.com/asreview/asreview) · `active learning systematic review screening`

**3.1 Which small embedding model compares a question with abstracts best?**<br>
From: You · Q-082 · Results: 4

```text
(SPECTER OR SciBERT OR SciNCL) AND "document representation" AND scientific
```

Start with: [SciRepEval: A Multi-Format Benchmark for Scientific Document Representations](https://doi.org/10.18653/v1/2023.emnlp-main.338) (2023)

*Weak search: only 4 results. Also search the name of a model you know, such as SPECTER2.*

**3.2 Which signals should go into the ranking: similarity, keyword matches, citations, year? How are they combined?**<br>
From: You · Q-004 · Results: 19

```text
("citation counts" OR recency) AND relevance AND ranking AND ("scientific papers" OR "scientific articles" OR "academic search")
```

Start with: [Ranking by Relevance and Citation Counts, a Comparative Study: Google Scholar, Microsoft Academic, WoS and...](https://doi.org/10.3390/fi11090202) (2019)

**3.3 What are good pass criteria? How do reviewers decide from the title and abstract, and can that be automated?**<br>
From: You · S03 · Results: 222

```text
"large language models" AND ("title and abstract screening" OR "abstract screening") AND (criteria OR eligibility)
```

Start with: [Title and abstract screening for literature reviews using large language models: an exploratory study in...](https://doi.org/10.1186/s13643-024-02575-4) (2024) · [Human-Comparable Sensitivity of Large Language Models in Identifying Eligible Studies Through Title and...](https://doi.org/10.2196/52758) (2024) · [High-performance automated abstract screening with large language model ensembles](https://doi.org/10.1093/jamia/ocaf050) (2025)

**3.4 How can the cut-off be calculated for each search from the scores themselves, instead of one fixed number?**<br>
From: You · Results: 46

```text
("ranked list truncation" OR "score distribution" OR "cutoff prediction") AND retrieval AND (threshold OR truncation)
```

Start with: [Where to stop reading a ranked list? threshold optimization using truncated score distributions](https://doi.org/10.1145/1571941.1572031) (2009) · [Ranked List Truncation for Large Language Model-based Re-Ranking](https://doi.org/10.1145/3626772.3657864) (2024) · [Choppy: Cut Transformer for Ranked List Truncation](https://doi.org/10.1145/3397271.3401188) (2020)

**3.5 When can we stop, because new papers no longer add much? Which stopping rules work, and what are sensible lowest and highest limits?**<br>
From: You · Results: 41

```text
("stopping rule" OR "stopping criteria" OR "stopping methods") AND ("technology-assisted review" OR "systematic review" OR screening) AND recall
```

Start with: [Statistical stopping criteria for automated screening in systematic reviews](https://doi.org/10.1186/s13643-020-01521-4) (2020) · [Heuristic stopping rules for technology-assisted review](https://doi.org/10.1145/3469096.3469873) (2021) · [Stopping Methods for Technology-assisted Reviews Based on Point Processes](https://doi.org/10.1145/3631990) (2023)

**3.6 How is saturation measured in qualitative research? Can we use the same idea for "no new themes"?**<br>
From: You · Results: 1,901

```text
("data saturation" OR "theoretical saturation" OR "thematic saturation") AND (measure OR assess) AND qualitative AND (sample OR method)
```

Start with: [A simple method to assess and report thematic saturation in qualitative research](https://doi.org/10.1371/journal.pone.0232076) (2020) · [‘Unsatisfactory Saturation’: a critical exploration of the notion of saturated sample sizes in qualitative...](https://doi.org/10.1177/1468794112446106) (2012)

**3.7 How do we estimate how many good papers we missed?**<br>
From: Claude · S03 · Results: 58

```text
("capture-recapture" OR "estimating recall") AND ("systematic review" OR "literature search" OR "technology-assisted review")
```

Start with: [Use of the capture-recapture technique to evaluate the completeness of systematic literature searches: Table 1](https://doi.org/10.1136/bmj.313.7053.342) (1996) · [Boosting qualifies capture–recapture methods for estimating the comprehensiveness of literature searches...](https://doi.org/10.1016/j.jclinepi.2011.03.008) (2011)

**3.8 How do we keep papers that disagree from ending up at the bottom of the list?**<br>
From: You · RISK-04 · Results: 224

```text
("viewpoint diversity" OR "perspective diversity" OR "diverse perspectives") AND (retrieval OR ranking OR "search results")
```

Start with: [Assessing Viewpoint Diversity in Search Results Using Ranking Fairness Metrics](https://doi.org/10.1145/3468507.3468515) (2021)

**3.9 What should each paper show, so that you can choose well?**<br>
From: Q-016, ASK-12, ASK-13 · Results: 184

```text
("explanation" OR "explainable") AND ("paper recommendation" OR "scientific literature" OR "research papers") AND (recommender OR recommendation) AND user
```

Start with: [Justification vs. Transparency: Why and How Visual Explanations in a Scientific Literature Recommender System](https://doi.org/10.3390/info14070401) (2023) · [Interactive Explanation with Varying Level of Details in an Explainable Scientific Literature Recommender...](https://doi.org/10.1080/10447318.2023.2262797) (2023)

---

## Stage 4: Reading the papers and splitting them up

**Done when:** every passage has clean text, a section, a page and enough context to stand alone.

**On GitHub:** [grobidOrg/grobid](https://github.com/grobidOrg/grobid) · `chunking rag benchmark` · `scientific pdf parsing`

**4.1 Which tool reads research PDFs best, including two columns and tables?**<br>
From: S04 · Results: 26

```text
(PDF AND extraction) AND ("scientific articles" OR "academic papers" OR "scholarly documents") AND (benchmark OR evaluation) AND (GROBID OR tools)
```

Start with: [A Benchmark and Evaluation for Text Extraction from PDF](https://doi.org/10.1109/jcdl.2017.7991564) (2017) · [A Comparative Study of PDF Parsing Tools Across Diverse Document Categories](https://doi.org/10.48550/arxiv.2410.09871) (2024)

**4.2 How do we tell the Results from the Background, even when headings are unclear?**<br>
From: S04, S05 · Results: 41

```text
("argumentative zoning" OR "rhetorical role" OR "sequential sentence classification" OR IMRaD) AND scientific AND classification
```

Start with: [Pretrained Language Models for Sequential Sentence Classification](https://doi.org/10.18653/v1/d19-1383) (2019) · [Multi-label Sequential Sentence Classification via Large Language Model](https://doi.org/10.18653/v1/2024.findings-emnlp.944) (2024)

**4.3 Which way of splitting works best on academic text, and with which passage size?**<br>
From: You · Q-082 · Results: 443

```text
chunking AND "retrieval-augmented generation" AND (strategies OR segmentation) AND (comparison OR evaluation)
```

Start with: [Evaluating Chunking Strategies for Retrieval-Augmented Generation on Academic Texts](https://doi.org/10.1109/acit69831.2026.11700108) (2026) · [Reconstructing Context: Evaluating Advanced Chunking Strategies for Retrieval-Augmented Generation](https://doi.org/10.1007/978-3-032-02899-0_1) (2025)

**4.4 How do we give a passage its context back (title, section, the text around it)?**<br>
From: Q-082 · Results: 60

```text
("contextual retrieval" OR "late chunking" OR "parent document" OR "decontextualization") AND (chunk OR passage) AND retrieval
```

Start with: [Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models](https://doi.org/10.48550/arxiv.2409.04701) (2024) · [Graph-Aware Late Chunking for Retrieval-Augmented Generation in Biomedical Literature](https://doi.org/10.48550/arxiv.2603.22633) (2026)

**4.5 What do we lose when only the abstract can be read?**<br>
From: Q-057, DEC-023 · Results: 8

```text
(abstracts AND "full text") AND ("information extraction" OR "text mining") AND (comparison OR versus) AND (articles AND biomedical)
```

Start with: [The structural and content aspects of abstracts versus bodies of full text journal articles are different](https://doi.org/10.1186/1471-2105-11-492) (2010) · [Beyond genes, proteins, and abstracts: Identifying scientific claims from full-text biomedical articles](https://doi.org/10.1016/j.jbi.2009.11.001) (2009)

*Weak search: only 8 results, and all biomedical.*

**4.6 Is it worth reading figures and tables, or are the captions enough?**<br>
From: ASK-36, RISK-23 · Results: 34

```text
(tables OR figures OR charts) AND ("scientific papers" OR "scientific documents") AND ("multimodal" OR "table extraction") AND benchmark
```

Start with: [CharXiv: Charting Gaps in Realistic Chart Understanding in Multimodal LLMs](https://doi.org/10.52202/079017-3609) (2024) · [CTE: A Dataset for Contextualized Table Extraction](https://doi.org/10.48550/arxiv.2302.01451) (2023)

---

## Stage 5: Finding the right passages (shared by the map and the details section)

**Done when:** the right passages come back, best first, for and against, without an AI model call.

**On GitHub:** [beir-cellar/beir](https://github.com/beir-cellar/beir) · `hybrid search reranking bm25`

**5.1 What is the best way to combine search by words with search by meaning?**<br>
From: You · S05 · Results: 169

```text
("hybrid retrieval" OR "hybrid search") AND BM25 AND dense AND (fusion OR "reciprocal rank fusion")
```

Start with: [Evaluating Lexical, Dense, and Hybrid Retrieval Pipelines for RAG](https://doi.org/10.1109/punecon67554.2025.11379254) (2025)

**5.2 Which small embedding models are good enough without a graphics card?**<br>
From: Q-082, DEC-005 · Results: 273

```text
("text embedding" OR "embedding models") AND (benchmark OR MTEB) AND (compact OR small OR efficient) AND retrieval
```

Start with: [MMTEB: Massive Multilingual Text Embedding Benchmark](https://doi.org/10.48550/arxiv.2502.13595) (2025) · [Arctic-Embed: Scalable, Efficient, and Accurate Text Embedding Models](https://doi.org/10.48550/arxiv.2405.05374) (2024)

**5.3 Is a second, more careful ranking worth its time?**<br>
From: S05 · Results: 54

```text
(reranking OR "re-ranking") AND "cross-encoder" AND ("large language models" OR LLM) AND (listwise OR comparison)
```

Start with: [A Thorough Comparison of Cross-Encoders and LLMs for Reranking SPLADE](https://doi.org/10.48550/arxiv.2403.10407) (2024) · [Zero-Shot Listwise Document Reranking with a Large Language Model](https://doi.org/10.48550/arxiv.2305.02156) (2023)

**5.4 How do we find passages that go against a claim?**<br>
From: You · S05 · Results: 119

```text
("contradictory evidence" OR "refuting evidence" OR "counter-evidence" OR "conflicting evidence") AND retrieval AND (claims OR "language models")
```

Start with: [Retrieval-Augmented Generation with Conflicting Evidence](https://doi.org/10.52202/087201-0417) (2025) · [Resolving Conflicting Evidence in Automated Fact-Checking: A Study on Retrieval-Augmented LLMs](https://doi.org/10.24963/ijcai.2025/1073) (2025)

**5.5 Why do embeddings confuse opposites, and what fixes it?**<br>
From: S05, P10 · Results: 97

```text
negation AND (embeddings OR "sentence transformers" OR retrieval) AND (antonym OR contradiction OR understanding) AND semantic
```

Start with: [Negation is Not Semantic: Diagnosing Dense Retrieval Failure Modes for Trade-offs in Contradiction-Aware...](https://doi.org/10.48550/arxiv.2603.17580) (2026) · [It Is Not Easy To Detect Paraphrases: Analysing Semantic Similarity With Antonyms and Negation Using the...](https://doi.org/10.18653/v1/2022.blackboxnlp-1.20) (2022)

**5.6 Should we search in passages, in sentences, or in single claims?**<br>
From: P08 · Results: 11

```text
("retrieval granularity" OR propositions OR "atomic facts") AND "dense retrieval"
```

Start with: [Dense X Retrieval: What Retrieval Granularity Should We Use?](https://doi.org/10.18653/v1/2024.emnlp-main.845) (2024)

**5.7 How do we avoid getting ten passages from the same paper?**<br>
From: P09 · Results: 36

```text
("maximal marginal relevance" OR diversity) AND ("retrieval-augmented generation" OR "passage retrieval") AND redundancy
```

Start with: [Beyond Redundancy: Embedding-Aware Novelty Reranking in Retrieval-Augmented Generation](https://openalex.org/W7113598051) (2025)

---

## Stage 6: Claims, evidence and disagreement

**Done when:** every claim has a checked quote, a direction, its conditions, and a label we can explain.

**On GitHub:** [allenai/scifact](https://github.com/allenai/scifact) · `scientific claims knowledge graph` · `claim verification scientific`

**6.1 What counts as one claim, and how are claims pulled out of papers?**<br>
From: S06 · Results: 14

```text
("claim extraction" OR "scientific claims") AND (scientific AND papers) AND (extraction OR extracting) AND "language models"
```

Start with: [Using Large Language Models for Hypotheses and Claims Extraction from Scientific Literature](https://doi.org/10.1145/3701716.3717752) (2025) · [Towards Full-Text Scholarly Argument Mining using Entity-Anchored Claim Extraction](https://doi.org/10.48550/arxiv.2610.40196) (2026)

**6.2 How do we keep the direction and conditions of a claim, such as "only in small teams"?**<br>
From: S06, DEC-039 · Results: 90

```text
"scientific claims" AND (qualifiers OR conditions OR context OR direction OR causal) AND (extraction OR schema OR representation)
```

Start with: [Extracting Fine-Grained Knowledge Graphs of Scientific Claims: Dataset and Transformer-Based Results](https://doi.org/10.18653/v1/2021.emnlp-main.381) (2021) · [Representing Contested Scientific Claims as Structured, Scoped, Independently-Grounded Hypotheses](https://doi.org/10.5281/zenodo.21207217) (2026)

**6.3 How do we tell a paper's own finding from something it only cites?**<br>
From: S06 · Results: 268

```text
("citation function" OR "citation intent" OR "scientific discourse") AND classification AND (background OR results)
```

Start with: [Structural Scaffolds for Citation Intent Classification in Scientific Publications](https://doi.org/10.18653/v1/n19-1361) (2019)

**6.4 How do we merge the same claim when two papers word it differently?**<br>
From: S06 · Results: 25

```text
("claim matching" OR "claim clustering" OR "claim normalization" OR "cross-document coreference") AND (similar OR equivalent OR paraphrase)
```

Start with: [Claim Matching Beyond English to Scale Global Fact-Checking](https://doi.org/10.18653/v1/2021.acl-long.347) (2021) · [Zero-shot and Few-shot Learning with Instruction-following LLMs for Claim Matching in Automated Fact-checking](https://doi.org/10.48550/arxiv.2501.10860) (2025)

**6.5 How do we check that a quote really backs the claim?**<br>
From: Q-026, RISK-08 · Results: 99

```text
("scientific claim verification" OR SciFact) AND (evidence AND retrieval)
```

Start with: [SciFact-Open: Towards open-domain scientific claim verification](https://doi.org/10.18653/v1/2022.findings-emnlp.347) (2022) · [Abstract, Rationale, Stance: A Joint Model for Scientific Claim Verification](https://doi.org/10.18653/v1/2021.emnlp-main.290) (2021)

**6.6 How do we recognise two claims that contradict each other?**<br>
From: You · S07 · Results: 36

```text
"contradictory claims" AND (detection OR identify) AND (biomedical OR scientific OR research)
```

Start with: [The Detection of Contradictory Claims in Biomedical Abstracts](https://openalex.org/W2574669284) (2016) · [Automatic identification of potentially contradictory claims to support systematic reviews](https://doi.org/10.1109/bibm.2015.7359808) (2015)

**6.7 Is it a real conflict, or did the papers study different people, methods or situations?**<br>
From: S07, DEC-039 · Results: 69

```text
("conflicting findings" OR "inconsistent findings" OR "contradictory findings") AND ("information systems" OR technology) AND ("literature review" OR "meta-analysis") AND (context OR moderators)
```

Start with: [Machinelike or Humanlike? A Literature Review of Anthropomorphism in AI-Enabled Technology](https://doi.org/10.24251/hicss.2021.493) (2021)

*Weak search: mostly single topics, not methods. Read how those reviews explain the differences.*

**6.8 How do other fields rate how solid the evidence is? This gives us the rules for our five labels.**<br>
From: S07 · Results: 1,011

```text
(CERQual OR "GRADE approach") AND (confidence OR certainty) AND evidence AND qualitative
```

Start with: [Applying GRADE-CERQual to qualitative evidence synthesis findings: introduction to the series](https://doi.org/10.1186/s13012-017-0688-3) (2018) · [Applying GRADE-CERQual to qualitative evidence synthesis findings—paper 2: how to make an overall CERQual...](https://doi.org/10.1186/s13012-017-0689-2) (2018)

**6.9 How should papers for and against be counted when there are no numbers to combine?**<br>
From: S07 · Results: 1,619

```text
"synthesis without meta-analysis" OR "vote counting based on direction of effect" OR "effect direction plot"
```

Start with: [Synthesis without meta-analysis (SWiM) in systematic reviews: reporting guideline](https://doi.org/10.1136/bmj.l6890) (2020) · [The effect direction plot revisited: Application of the 2019 Cochrane Handbook guidance on alternative...](https://doi.org/10.1002/jrsm.1458) (2020)

---

## Stage 7: The main themes

**Done when:** the same papers always give the same themes, each with evidence, and we can show what was missed.

**On GitHub:** [MaartenGr/BERTopic](https://github.com/MaartenGr/BERTopic) · [chtmp223/topicGPT](https://github.com/chtmp223/topicGPT) · [mianzg/HICode](https://github.com/mianzg/HICode) · `topic:topic-modeling embeddings`

**7.1** What makes something a **main** theme? How many papers, how central, how important for the question?
<br>From: You · Q-021 · Results: 455

```text
("thematic analysis" AND themes) AND ("good practice" OR "common problems" OR trustworthiness OR "quality criteria") AND qualitative AND (guide OR guidelines)
```

Start with: [Using thematic analysis in qualitative research](https://doi.org/10.1016/j.glmedi.2025.100198) (2025) · [A Practical Guide to Collaborative Qualitative Data Analysis](https://doi.org/10.1123/jtpe.2017-0084) (2017)

**7.2 How are main themes made: by joining small themes step by step, or directly?**<br>
From: You · Q-020 · Results: 37

```text
(hierarchical AND taxonomy) AND ("large language models" OR clustering) AND (papers OR "scientific literature") AND (generation OR construction)
```

Start with: [Context-Aware Hierarchical Taxonomy Generation for Scientific Papers via LLM-Guided Multi-Aspect Clustering](https://doi.org/10.18653/v1/2025.emnlp-main.788) (2025) · [TaxoAdapt: Aligning LLM-Based Multidimensional Taxonomy Construction to Evolving Research Corpora](https://doi.org/10.18653/v1/2025.acl-long.1442) (2025)

**7.3 Which clustering method fits: HDBSCAN, Gaussian mixture, k-means or agglomerative?**<br>
From: You · Q-082 · Results: 270

```text
(HDBSCAN OR "Gaussian mixture" OR agglomerative OR "k-means") AND clustering AND ("sentence embeddings" OR "text embeddings" OR "BERT embeddings")
```

Start with: [Topic Detection Based on Sentence Embeddings and Agglomerative Clustering with Markov Moment](https://doi.org/10.3390/fi12090144) (2020) · [SemBERT: Semantic BERT Embeddings and HDBSCAN Clustering for Unsupervised Log Parsing and Template Mining...](https://doi.org/10.32604/cmc.2026.085032) (2026)

*Weak search: mostly small studies on one dataset. We will probably need our own test.*

**7.4 Is grouping through a similarity network (Leiden, Louvain) better than clustering points?**<br>
From: Claude · Results: 72

```text
(Leiden OR Louvain OR "community detection") AND ("similarity graph" OR "semantic network" OR embeddings) AND (documents OR texts) AND topics
```

Start with: [Graph2topic: an opensource topic modeling framework based on sentence embedding and community detection](https://doi.org/10.48550/arxiv.2304.06653) (2023) · [Topic Is Not Agenda: A Citation-Community Audit of Text Embeddings](https://doi.org/10.48550/arxiv.2605.07158) (2026)

**7.5 Must the embeddings be made smaller first (UMAP), and does that change the themes?**<br>
From: Claude · UNDERSTANDING.md, Stage 4 · Results: 38

```text
(UMAP AND HDBSCAN) AND BERTopic AND (parameters OR hyperparameter OR sensitivity OR stability)
```

Start with: [Mapping the AI Frontier: Semantic Topic Modeling and BERTopic Parameter Optimization— An Analysis of arXiv...](https://doi.org/10.6025/ijclr/2026/17/4/193-226) (2026) · [BCDNM-HPO: Balancing Coherence, Diversity, and Target Noise in GPU-Accelerated BERTopic](https://doi.org/10.25080/jnpt5736) (2026)

*Weak search: mostly studies that use BERTopic, not studies that test its settings.*

**7.6 Do these methods work with only 30 to 100 papers, and with short texts such as claims?**<br>
From: Claude · RISK-03 · Results: 34

```text
"topic modeling" AND ("short text" OR "document length" OR "small corpus" OR "small datasets") AND BERTopic AND (LDA OR comparison)
```

Start with: [A Topic Modeling Comparison Between LDA, NMF, Top2Vec, and BERTopic to Demystify Twitter Posts](https://doi.org/10.3389/fsoc.2022.886498) (2022) · [Experiments on Generalizability of BERTopic on Multi-Domain Short Text](https://doi.org/10.48550/arxiv.2212.08459) (2022)

**7.7 How do we decide how many themes there are?**<br>
From: ASK-24 · Results: 482

```text
("number of topics" OR "number of clusters") AND (selecting OR determining OR optimal) AND ("topic model" OR "text clustering")
```

Start with: [A heuristic approach to determine an appropriate number of topics in topic modeling](https://doi.org/10.1186/1471-2105-16-s13-s8) (2015) · [An adaptive method for determining the optimal number of topics in topic modeling](https://doi.org/10.7717/peerj-cs.2723) (2025)

**7.8 How are the keywords of a theme chosen?**<br>
From: You · Results: 27

```text
("topic representation" OR "topic words" OR "cluster keywords") AND ("c-TF-IDF" OR "class-based TF-IDF" OR KeyBERT)
```

Start with: [BERTopic: Neural topic modeling with a class-based TF-IDF procedure](https://doi.org/10.48550/arxiv.2203.05794) (2022)

*Weak search: apart from the BERTopic paper, mostly studies that only use it.*

**7.9 What are the rules for a good theme name: a few words, or a sentence?**<br>
From: You · Q-024, ASK-17 · Results: 223

```text
("topic labeling" OR "topic labelling" OR "cluster labeling") AND ("large language models" OR automatic) AND (human OR evaluation)
```

Start with: [Evaluating Large Language Models for Narrative Topic Labeling](https://doi.org/10.18653/v1/2025.nlp4dh-1.25) (2025) · [Automatic Generation of Topic Labels](https://doi.org/10.1145/3397271.3401185) (2020)

**7.10 How do we find themes where papers disagree?**<br>
From: You · Results: 627

```text
("opposing viewpoints" OR "contrastive opinion" OR "controversial topics" OR "contrastive viewpoints") AND ("topic model" OR summarization OR mining)
```

Start with: [Mining contrastive opinions on political texts using cross-perspective topic model](https://doi.org/10.1145/2124295.2124306) (2012) · [Summarizing Contrastive Viewpoints in Opinionated Text](https://openalex.org/W1569041844) (2010)

**7.11 How do we get the same themes every time?**<br>
From: You · RISK-02 · Results: 28

```text
("topic stability" OR "topic model stability" OR "consensus clustering" OR reproducibility) AND ("topic modeling" OR "topic models") AND runs
```

Start with: [Measuring LDA topic stability from clusters of replicated runs](https://doi.org/10.1145/3239235.3267435) (2018)

**7.12 How do we keep small but important themes, and what happens to text that fits nowhere?**<br>
From: You · Q-030, RISK-03 · Results: 83

```text
("rare topics" OR "minority topics" OR "small clusters" OR outliers) AND ("topic modeling" OR "text clustering") AND (detection OR discovery)
```

Start with: [Two-stage hierarchical topic discovery for scientometric analysis: addressing outlier rates in neural...](https://doi.org/10.1007/s11192-026-05915-4) (2026) · [Constrained Non-negative Matrix Factorization for Guided Topic Modeling of Minority Topics](https://doi.org/10.18653/v1/2025.emnlp-main.1802) (2025)

**7.13 What should a theme hold (keywords, claims, citations, for and against), and how do we pick its best passages?**<br>
From: You · Q-025, Q-026 · Results: 110

```text
("representative documents" OR "representative passages" OR "representative sentences") AND (cluster OR topic) AND (selecting OR selection OR extractive)
```

Start with: [Selection of Representative Documents for Clusters in a Document Collection.](https://openalex.org/W48953001) (2003) · [What to Read Next? Challenges and Preliminary Results in Selecting Representative Documents](https://doi.org/10.1007/978-3-319-99133-7_19) (2018)

**7.14 How do we check that a theme is right?**<br>
From: You · Q-022 · Results: 22

```text
("topic coherence" OR "word intrusion") AND ("human judgment" OR "human evaluation") AND "topic models"
```

Start with: [Is Automated Topic Model Evaluation Broken?: The Incoherence of Coherence](https://doi.org/10.48550/arxiv.2107.02173) (2021) · [Exploring Topic Coherence over Many Models and Many Topics](https://openalex.org/W2130324521) (2012)

**7.15 How do we check that no large part of the chosen papers was missed?**<br>
From: You · Q-023 · Results: 18

```text
("topic coverage" OR "coverage of topics" OR "reference topics") AND ("topic models" OR "topic modeling") AND (evaluation OR measure)
```

Start with: [A Topic Coverage Approach to Evaluation of Topic Models](https://doi.org/10.1109/access.2021.3109425) (2021) · [You Don’t Need Much Text to Run a Topic Model, but Beware](https://doi.org/10.2139/ssrn.4802326) (2024)

---

## Stage 8: Relationships between themes

**Done when:** every line on the map has a defined type and a quote, and "no link" is a normal answer.

**On GitHub:** `relation extraction llm`

**8.1 Which types of links do we need, and how is each one defined?**<br>
From: You · S08 · Results: 550

```text
("relation types" OR "semantic relations" OR ontology) AND ("scientific claims" OR "scholarly argumentation" OR "scientific discourse" OR "citation typing")
```

Start with: [CiTO, the Citation Typing Ontology](https://doi.org/10.1186/2041-1480-1-s1-s6) (2010)

*Weak search: broad results. Many are about language, not about papers.*

**8.2 What can we learn from argument mining, which already marks "supports" and "attacks"?**<br>
From: Claude · Results: 21

```text
("argument mining" OR "argumentation mining") AND ("scientific articles" OR "scientific publications" OR "scientific papers")
```

Start with: [Full-Text Argumentation Mining on Scientific Publications](https://doi.org/10.18653/v1/2022.wiesp-1.7) (2022) · [Argumentation Mining in Persuasive Essays and Scientific Articles from the Discourse Structure Perspective.](https://openalex.org/W2407946349) (2014)

**8.3 How do we pick the pairs worth checking by calculation, so the AI does not judge every pair?**<br>
From: DEC-049 · Results: 100

```text
("pairwise comparison" OR "candidate generation" OR blocking) AND "large language models" AND (cost OR efficient) AND (matching OR relations)
```

Start with: [Cost-Efficient RAG for Entity Matching with LLMs: A Blocking-based Batch Processing Framework](https://doi.org/10.1145/3856323) (2026) · [Cost-Effective Entity Matching With Large Language Models and Diversity-Aware Example Selection](https://doi.org/10.1109/access.2026.3708863) (2026)

**8.4 What should the AI get to judge a link: label, definition, both themes, their keywords, quotes, examples?**<br>
From: You · Q-029 · Results: 29

```text
("relation extraction" OR "text annotation") AND "large language models" AND (codebook OR definitions OR guidelines) AND (prompt OR "few-shot")
```

Start with: [Grasping the Essentials: Tailoring Large Language Models for Zero-Shot Relation Extraction](https://doi.org/10.18653/v1/2024.emnlp-main.747) (2024) · [Navigating the Risks of Using Large Language Models for Text Annotation in Social Science Research](https://doi.org/10.1177/08944393251366243) (2025)

**8.5 How do we get the same answer from the AI each time?**<br>
From: You · Results: 1,522

```text
("large language models" AND (nondeterminism OR "non-determinism" OR "output consistency" OR reproducibility)) AND (temperature OR deterministic)
```

Start with: [Non-Determinism of "Deterministic" LLM Settings](https://doi.org/10.48550/arxiv.2408.04667) (2024) · [Non-Determinism of “Deterministic” LLM System Settings in Hosted Environments](https://doi.org/10.18653/v1/2025.eval4nlp-1.12) (2025)

**8.6 How do we make "no link" and "I am not sure" easy answers for the AI?**<br>
From: Q-030 to Q-032, RISK-06, RISK-07 · Results: 825

```text
("none of the above" OR "no relation" OR abstention OR "no_relation") AND ("large language models" OR "relation extraction")
```

Start with: [Know Your Limits: A Survey of Abstention in Large Language Models](https://doi.org/10.1162/tacl_a_00754) (2025)

**8.7 How is every link tied to a quote in a paper?**<br>
From: You · DEC-013 · Results: 89

```text
("knowledge graph construction" OR "relation extraction") AND "large language models" AND (provenance OR traceable OR "evidence-grounded")
```

Start with: [Large language models in biomedical knowledge graph construction and evaluation](https://doi.org/10.1007/s44163-026-02666-2) (2026) · [LLM-ETKG: Event-Centric and Evidence-Grounded Knowledge Graph Construction for Cyber Threat Intelligence](https://doi.org/10.1007/978-981-92-6837-5_3) (2026)

**8.8 How do we avoid saying "causes" when a paper only shows a connection?**<br>
From: P16, RISK-05 · Results: 15

```text
("causal claims" OR "causal language") AND ("correlational" OR observational) AND (press OR abstracts OR papers) AND (NLP OR classifier OR "language model" OR exaggeration)
```

Start with: [Measuring Correlation-to-Causation Exaggeration in Press Releases](https://doi.org/10.18653/v1/2020.coling-main.427) (2020) · [The association between exaggeration in health related science news and academic press releases:...](https://doi.org/10.1136/bmj.g7015) (2014)

**8.9 How do we check the links the AI gives, and how far can another AI do the checking?**<br>
From: You · Q-032 · Results: 150

```text
("LLM-as-a-judge" OR "self-consistency" OR "LLM annotators") AND (agreement OR reliability) AND human AND (validation OR validating)
```

Start with: [Validating LLM-as-a-Judge Systems under Rating Indeterminacy](https://doi.org/10.52202/085713-3751) (2025) · [Diagnosing the Reliability of LLM-as-a-Judge via Item Response Theory](https://doi.org/10.48550/arxiv.2602.00521) (2026)

---

## Stage 9: The map as a whole

**Done when:** we know how to judge, update and simplify the finished map.

**On GitHub:** `mind map llm papers` · `literature review knowledge graph llm`

**9.1 How have others built mind maps or concept maps from many documents?**<br>
From: Q-019 · Results: 115

```text
("concept map" OR "mind map" OR "causal map") AND (generation OR extraction OR mining) AND ("multi-document" OR "large language models" OR "text mining")
```

Start with: [Causal Maps for Multi-Document Summarization](https://doi.org/10.1109/bigdata50022.2020.9377731) (2020) · [An Automatic Construction of Concept Maps Based on Statistical Text Mining](https://doi.org/10.1007/978-3-319-30162-4_3) (2016)

**9.2 How do we judge a whole graph: is it correct, and is it complete?**<br>
From: You · Results: 54

```text
("knowledge graph" AND (quality OR refinement)) AND (completeness AND correctness) AND evaluation
```

Start with: [Knowledge graph refinement: A survey of approaches and evaluation methods](https://doi.org/10.3233/sw-160218) (2016) · [KGrEaT: A Framework to Evaluate Knowledge Graphs via Downstream Tasks](https://doi.org/10.1145/3583780.3615241) (2023)

**9.3 How can papers be added later without the whole map changing?**<br>
From: S20 · Results: 333

```text
("knowledge graph" OR taxonomy OR "topic model") AND (incremental OR evolving OR updating) AND (documents OR papers) AND "large language models"
```

Start with: [iText2KG: Incremental Knowledge Graphs Construction Using Large Language Models](https://doi.org/10.1007/978-981-96-0573-6_16) (2024)

**9.4 How many themes and lines can a map have before people stop understanding it?**<br>
From: S15, RISK-24 · Results: 663

```text
("mind map" OR "concept map" OR "node-link") AND (readability OR usability OR "cognitive load") AND (size OR nodes OR layout) AND evaluation
```

Start with: [On the Readability of Graphs Using Node-Link and Matrix-Based Representations: A Controlled Experiment and...](https://doi.org/10.1057/palgrave.ivs.9500092) (2005) · [Node, Node-Link, and Node-Link-Group Diagrams: An Evaluation](https://doi.org/10.1109/tvcg.2014.2346422) (2014)

---

## Stage 10: The details section, and how it stays in line with the map

**Done when:** we can choose between one shared base and two separate lanes, with reasons.

**On GitHub:** [microsoft/graphrag](https://github.com/microsoft/graphrag) · [HKUDS/LightRAG](https://github.com/HKUDS/LightRAG) · `rag citations scientific papers`

**10.1 One shared base with two arms, or two separate systems? For which questions does a graph help?**<br>
From: You · Q-041 · Results: 92

```text
(GraphRAG OR "graph-based RAG" OR "graph retrieval-augmented generation") AND (comparison OR versus OR evaluation) AND (global OR summarization)
```

Start with: [RAG vs. GraphRAG: A Systematic Evaluation and Key Insights](https://doi.org/10.1145/3770855.3817575) (2026) · [When to use Graphs in RAG: A Comprehensive Analysis for Graph Retrieval-Augmented Generation](https://doi.org/10.48550/arxiv.2506.05690) (2026)

**10.2 Should the AI get the finished map, the passages (RAG), or both, to write the details?**<br>
From: You · Q-042 · Results: 310

```text
("knowledge graph" AND "retrieval-augmented generation") AND (consistency OR hallucination OR faithfulness) AND (hybrid OR vector)
```

Start with: [Domain-Specific Retrieval-Augmented Generation Using Vector Stores, Knowledge Graphs, and Tensor Factorization](https://doi.org/10.1109/icmla61862.2024.00258) (2024) · [From vectors to knowledge graphs: A comprehensive analysis of modern retrieval-augmented generation...](https://doi.org/10.1016/j.cosrev.2026.100925) (2026)

**10.3 How do we notice when the details say something different from the map?**<br>
From: You · RISK-16 · Results: 12

```text
("factual consistency" OR faithfulness) AND (summary OR summarization) AND (inconsistency OR inconsistencies) AND (detection OR evaluation) AND NLI
```

Start with: [AlignScore: Evaluating Factual Consistency with A Unified Alignment Function](https://doi.org/10.18653/v1/2023.acl-long.634) (2023) · [Q2: : Evaluating Factual Consistency in Knowledge-Grounded Dialogues via Question Generation and Question...](https://doi.org/10.18653/v1/2021.emnlp-main.619) (2021)

**10.4 How does every sentence get its own source?**<br>
From: S12, DEC-018 · Results: 75

```text
("attributed text generation" OR "citation generation" OR "attributed question answering") AND "large language models"
```

Start with: [Attributed Question Answering: Evaluation and Modeling for Attributed Large Language Models](https://doi.org/10.48550/arxiv.2212.08037) (2022) · [Effective Large Language Model Adaptation for Improved Grounding and Citation Generation](https://doi.org/10.18653/v1/2024.naacl-long.346) (2024)

**10.5 How are both sides shown fairly when papers disagree?**<br>
From: S12, DEC-018 · Results: 525

```text
("multi-document summarization" OR "retrieval-augmented generation") AND (conflicting OR contradictory OR "knowledge conflicts") AND (sources OR evidence)
```

Start with: [Seeing through the Conﬂict: Transparent Knowledge Conﬂict Handling in Retrieval-Augmented Generation](https://doi.org/10.1609/aaai.v40i40.40740) (2026) · [ConflictRAG: Detecting and Resolving Knowledge Conflicts in Retrieval Augmented Generation](https://doi.org/10.48550/arxiv.2605.17301) (2026)

**10.6 Which fixed form should the details have (claim, disputes, findings, citations, evidence)?**<br>
From: You · Q-043 · Results: 30

```text
("literature review tables" OR "aspect-based summarization" OR "structured summarization") AND scientific
```

Start with: [ACLSum: A New Dataset for Aspect-based Summarization of Scientific Publications](https://doi.org/10.18653/v1/2024.naacl-long.371) (2024) · [arXiv2Table: Toward Realistic Benchmarking and Evaluation for LLM-Based Literature-Review Table Generation](https://doi.org/10.18653/v1/2026.acl-long.346) (2026)

**10.7 In what order should evidence appear: closest, strongest, or for and against side by side?**<br>
From: Q-084, ASK-47 · Results: 26

```text
("evidence ranking" OR "ranking evidence" OR "evidence quality") AND (retrieval OR "question answering") AND (convincing OR "study design" OR hierarchy)
```

Start with: [Optimizing scholarly literature search: a comparative study of relevance and evidence quality across...](https://doi.org/10.1108/idd-02-2026-0049) (2026)

*Weak search: few close matches.*

**10.8 How does the app know that the papers do not hold the answer, and say so?**<br>
From: S12, S14 · Results: 58

```text
("sufficient context" OR "insufficient evidence" OR unanswerable) AND "retrieval-augmented generation" AND (abstain OR abstention OR refuse)
```

Start with: [Sufficient Context: A New Lens on Retrieval Augmented Generation Systems](https://doi.org/10.48550/arxiv.2411.06037) (2025)

---

## Stage 11: Rules and instructions for the AI

**Done when:** each AI job has a short tested protocol, and we know which jobs need no AI at all.

**On GitHub:** [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) · `llm structured output`

**11.1 What does a good protocol contain, and how much does the wording change the result?**<br>
From: You · Q-040, Q-048 · Results: 60

```text
("large language models" AND "text annotation") AND (prompt OR instructions OR codebook)
```

Start with: [Prompt stability scoring for text annotation with large language models](https://doi.org/10.1017/psrm.2026.10159) (2026) · [Prompt selection matters: enhancing text annotations for social sciences with large language models](https://doi.org/10.1007/s42001-025-00388-6) (2025)

**11.2 How many examples should it have, which ones, in which order? Do wrong examples help?**<br>
From: You · Q-048 · Results: 17

```text
"in-context learning" AND demonstrations AND ("order sensitivity" OR "example ordering" OR "negative examples" OR "label bias")
```

Start with: [Addressing Order Sensitivity of In-Context Demonstration Examples in Causal Language Models](https://doi.org/10.18653/v1/2024.findings-acl.386) (2024) · [C-ICL: Contrastive In-context Learning for Information Extraction](https://doi.org/10.18653/v1/2024.findings-emnlp.590) (2024)

**11.3 Should the AI give its reason before or after its answer?**<br>
From: DEC-046 · Results: 41

```text
"large language models" AND ("explanation" OR reasoning) AND ("before the answer" OR "after the answer" OR "answer order" OR "reasoning order" OR "output order")
```

Start with: [Order Matters in Hallucination: Reasoning Order as Benchmark and Reflexive Prompting for Large-Language-Models](https://doi.org/10.48550/arxiv.2408.05093) (2024)

**11.4 Is the reason the AI gives its real reason?**<br>
From: RISK-22, RISK-47 · Results: 162

```text
("unfaithful" OR "faithfulness") AND (explanations OR rationales) AND "large language models" AND ("chain-of-thought" OR self-explanations)
```

Start with: [Are self-explanations from Large Language Models faithful?](https://doi.org/10.18653/v1/2024.findings-acl.19) (2024) · [Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://doi.org/10.52202/075280-3275) (2023)

**11.5 Does forcing a strict answer form make the answers worse?**<br>
From: RISK-09, ASK-22 · Results: 582

```text
("structured output" OR "constrained decoding" OR "format restrictions" OR "JSON schema") AND "large language models" AND (performance OR quality)
```

Start with: [Let Me Speak Freely? A Study On The Impact Of Format Restrictions On Large Language Model Performance.](https://doi.org/10.18653/v1/2024.emnlp-industry.91) (2024) · [The Structured Output Benchmark: A Multi-Source Benchmark for Evaluating Structured Output Quality in...](https://doi.org/10.48550/arxiv.2604.25359) (2026)

**11.6 Can several judgements share one call without changing the answers?**<br>
From: RISK-46 · Results: 68

```text
("batch prompting" OR "batch size") AND "large language models" AND (accuracy OR degradation) AND (screening OR classification OR annotation OR prompting)
```

Start with: [Batch Size Effects on Mid‐2025 State‐of‐the‐Art Large Language Model Performance in Automated Title and...](https://doi.org/10.1002/cesm.70082) (2026)

**11.7 Which jobs can a small or free model do, and which need a stronger one?**<br>
From: DEC-005, S10 · Results: 130

```text
("small language models" OR "model routing" OR cascade) AND "large language models" AND cost AND (classification OR routing) AND quality
```

Start with: [Cost-Performance Adaptive Large Language Model Routing for Multi-task Scenarios](https://doi.org/10.1007/978-981-92-3734-0_14) (2026)

*Weak search: mostly about saving cost, not about research work.*

**11.8 How do we stop hidden orders inside a paper from controlling the AI?**<br>
From: S13 · Results: 967

```text
"prompt injection" AND ("scientific papers" OR "peer review" OR "indirect prompt injection")
```

Start with: [Defending Against Indirect Prompt Injection Attacks With Spotlighting](https://doi.org/10.48550/arxiv.2403.14720) (2025) · [Benchmarking and Defending against Indirect Prompt Injection Attacks on Large Language Models](https://doi.org/10.1145/3690624.3709179) (2025)

**11.9 How do we stop the AI from simply agreeing with a leading question?**<br>
From: S14, RISK-11 · Results: 517

```text
sycophancy AND "large language models" AND (evaluation OR mitigation OR opinions)
```

Start with: [Sycophancy in Large Language Models: Causes and Mitigations](https://doi.org/10.1007/978-3-031-92611-2_5) (2025)

---

## Stage 12: Proving that it works

**Done when:** we can score every stage, and know which one caused a mistake.

**On GitHub:** [princeton-nlp/LitSearch](https://github.com/princeton-nlp/LitSearch) · [vibrantlabsai/ragas](https://github.com/vibrantlabsai/ragas)

**12.1 Can published review papers serve as our answer key for papers and themes?**<br>
From: ASK-28, P03 · Results: 23

```text
("taxonomy generation" OR "survey generation" OR "outline generation") AND ("survey papers" OR "human-written" OR expert) AND (benchmark OR dataset)
```

Start with: [SurGE: A Benchmark and Evaluation Framework for Scientific Survey Generation](https://doi.org/10.1145/3805712.3808598) (2026) · [TaxoAlign: Scholarly Taxonomy Generation Using Language Models](https://doi.org/10.18653/v1/2025.emnlp-main.1536) (2025)

**12.2 How are themes found by AI compared with themes found by people?**<br>
From: Q-022, RISK-01 · Results: 45

```text
"thematic analysis" AND ("large language models" OR ChatGPT) AND human AND (agreement OR overlap OR "Jaccard" OR kappa) AND themes
```

Start with: [Inductive thematic analysis of healthcare qualitative interviews using open-source large language models:...](https://doi.org/10.1016/j.cmpb.2024.108356) (2024) · [Evaluating ChatGPT in Qualitative Thematic Analysis With Human Researchers in the Japanese Clinical...](https://doi.org/10.2196/71521) (2025)

**12.3 How do we mark an answer key fairly when only one or two people do it?**<br>
From: ASK-44, RISK-32 · Results: 106

```text
("inter-annotator agreement" OR "intercoder reliability" OR "inter-rater reliability") AND ("qualitative research" OR "qualitative coding") AND (guidelines OR practices)
```

Start with: [Intercoder Reliability in Qualitative Research: Debates and Practical Guidelines](https://doi.org/10.1177/1609406919899220) (2020)

**12.4 How many test questions are enough?**<br>
From: RISK-32 · Results: 38

```text
("small samples" OR "statistical significance") AND "information retrieval" AND evaluation AND (topics OR queries) AND test
```

Start with: [Statistical Significance Testing in Information Retrieval: An Empirical Analysis of Type I, Type II and...](https://doi.org/10.1145/3331184.3331259) (2019) · [Test Collection Based Evaluation of Information Retrieval Systems](https://doi.org/10.1561/1500000009) (2010)

**12.5 How do we find out which step caused a mistake?**<br>
From: RISK-35 · Results: 263

```text
("retrieval-augmented generation" OR RAG) AND ("component-wise" OR "error analysis" OR "failure modes" OR "error attribution") AND (pipeline OR modular)
```

Start with: [Diagnosing RAG Failures: A Taxonomy of Failure Modes in Retrieval-Augmented Generation](https://doi.org/10.2139/ssrn.7439478) (2026) · [A Systematic Taxonomy of Failure Modes in Retrieval-Augmented Generation Systems](https://doi.org/10.18653/v1/2026.trustnlp-main.27) (2026)

**12.6 Do test questions written by an AI give false results?**<br>
From: RISK-40 · Results: 86

```text
("synthetic queries" OR "synthetic test collections" OR "LLM-generated queries") AND retrieval AND (bias OR evaluation)
```

Start with: [Synthetic Test Collections for Retrieval Evaluation](https://doi.org/10.1145/3626772.3657942) (2024) · [Towards Understanding Bias in Synthetic Data for Evaluation](https://doi.org/10.1145/3746252.3760908) (2025)

**12.7 How much does seeing the app's answer first change what a person marks as right?**<br>
From: RISK-37, ASK-48 · Results: 15

```text
("automation bias" OR "anchoring") AND (annotators OR annotation) AND ("AI suggestions" OR "model suggestions" OR "LLM suggestions" OR "pre-annotation" OR "pre-labeling")
```

Start with: [Supplementary materials for "Correction or Anchoring? LLM Pre-Annotation and Human Term Annotation in a...](https://doi.org/10.5281/zenodo.24836828) (2026)

*Weak search: few close matches. The first one is only supporting material.*

---

## Questions only you can answer

Research cannot settle these, but the stages above need them. They are in [QUESTIONS.md](QUESTIONS.md).

| Stage | Question | No. |
|---|---|---|
| 1 | Is your scope a strict rule, or a preference that only lowers the rank? | ASK-01 |
| 1 | May the app suggest similar keywords, or only search yours? | ASK-02 |
| 1 | Is a keyword pair always two words, or can it be three or more? | ASK-04 |
| 3 | When you leave a paper out, is it forgotten, or kept on a "left out" list? If it is forgotten, the map cannot tell you that you removed the opposing side. | ASK-54 |
| 7 | Is a theme a short name, a sentence, or both? | ASK-17 |
| 7 | Do you approve the themes before the app looks for links? | ASK-18 |
| 7 | Does the app decide how many themes there are, or can you choose? | ASK-24 |
| 10 | What comes first in the details: the closest, the strongest, or for and against side by side? | ASK-47 |
| 11 | What is Google's free daily limit for you? | ASK-52 |
| 12 | Who marks the right answers, and how much time is there? | ASK-28, ASK-44 |

## Left out on purpose

These are in our log, but they do not shape the base framework. They come later (DEC-031).

- **Screens and daily use:** live view, how the map looks, zooming, forks, notes, likes, exports (Q-010 to Q-018, Q-027, Q-028, Q-033 to Q-035, Q-058 to Q-069)
- **Your own relationship types** (Q-044 to Q-046), and **learning from corrections** (Q-036 to Q-039, Q-049 to Q-055)
- **Your own instructions on top of ours** (Q-056)
- **App framework, storage and sign-in** (Q-047, OPEN-03, OPEN-04). These do not change whether the right evidence is found.

---

# Findings, step by step

*Answers go here, one section for each stage, with the number of the question they answer. The format is in the [log README](README.md#format-of-one-stage-in-researchmd).*

**None yet for the questions above.**

**Earlier findings,** in the [last version before 2026-12-22's change](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md). The decisions that came from them still hold.

| Earlier section | What it holds | Useful for |
|---|---|---|
| [Foundation](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-foundation) | Why the old framework is not enough | All stages |
| [P00 similar work](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p00-similar-work) | 15 papers and 11 GitHub projects, with licences | Stages 0, 5, 6 |
| [P02 reality check](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p02-reality-check) | How many papers are open, free AI limits, publisher rules | Stages 2, 11 |
| [P08 search](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p08-search-in-papers) and [P09 second ranking](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p09-second-ranking) | Words, meaning, or both, and small models | Stage 5 |
| [P11 checker](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p11-the-checker) | How well AI checks a claim and explains it | Stages 6, 11 |
| [P15 themes](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-p15-themes) | HICode, TopicGPT and BERTopic compared | Stage 7 |

## Change history
| Date | Change |
|---|---|
| 2026-12-22 | First versions: research topics for each step, then findings for P00, P02, P08, P09, P11 and P15. See the earlier version linked above. |
| 2026-12-22 | Content replaced by 109 research questions in 13 stages, each with a tested search (DEC-050) |
