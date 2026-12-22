# Research answers

**This is the one file we keep updating.** The questions are in [RESEARCH.md](RESEARCH.md). The findings, test results and your confirmations are here, one section for each stage.

## How each stage is written

*Your format, 2026-12-22. Every stage uses the same four parts, in this order:*

1. **Research questions:** the questions under this stage's main topic.
2. **Findings from the papers:** one point for each paper, under the question it helps most. Each says what they **did** and what they **found**. Our own tests come last.
3. **What we take from all of this:** what we take, what we should experiment with, and the rules that follow. All in one place.
4. **Decision:** what you confirmed, how sure we are, and what we could not read.

**Marks:** ✅ we read the method, results and limits (not every page) · 🟨 we read only some parts, or the code · 🟥 only the summary

**Who does the work:** 🔢 a calculation, the same every time if we fix the settings · 🤖 an AI model call · 🧑 a person

## Where we are

| Stage | Main topic | Status | Confirmed by you |
|---|---|---|---|
| [0](#stage-0-whole-frameworks-close-to-ours) | Whole frameworks | Finished | [**Yes, 2026-12-22**](#stage-0-decision) |
| [1](#stage-1-from-your-question-to-good-keywords) | Keywords | Finished | [**Yes, 2026-12-22**](#stage-1-decision) |
| [2](#stage-2-getting-the-papers-from-openalex-and-doaj) | Getting the papers | Finished | [**Yes, 2026-12-22**, with your changes](#stage-2-decision) |
| [3](#stage-3-ranking-the-papers-and-deciding-which-ones-to-show) | Ranking and how many to show | Finished | [**Yes, 2026-12-22**, with your changes](#stage-3-decision) |
| [4](#stage-4-reading-the-papers-and-splitting-them-up) | Reading and splitting | Finished (tests stopped early by you) | [**Yes, 2026-12-22**](#stage-4-decision) |
| [5](#stage-5-finding-the-right-passages) | Finding passages | Finished | [**Yes, 2026-12-22**](#stage-5-decision) |
| [6](#stage-6-claims-evidence-and-disagreement) | Claims, evidence, disagreement | Finished | [**Yes, 2026-12-22**](#stage-6-decision) |
| 7 | Main themes | Not started | - |
| 8 | Relationships | Not started | - |
| 9 | The map as a whole | Not started | - |
| 10 | The details section | Not started | - |
| 11 | Rules for the AI | Not started | - |
| 12 | Proving it works | Not started | - |

---

## Stage 0: Whole frameworks close to ours

**Main topic:** does a framework like ours already exist, and what can we borrow?

### Stage 0: Research questions

*Full text and searches: [RESEARCH.md, Stage 0](RESEARCH.md#stage-0-whole-frameworks-close-to-ours)*

- **0.1** Which computer-assisted grounded theory frameworks exist, and what are their steps?
- **0.2** Which systems turn papers into a graph of claims?
- **0.3** How do full literature review systems work?
- **0.4** How do AI theme frameworks work, and where does a person step in?
- **0.5** How do researchers do this by hand, and which of their rules can we turn into steps?
- **0.6** Which systems find contradictions between papers, and how?
- **0.7** Which parts are fixed calculations, and which need an AI?
- **0.8** How were whole systems tested, and where did they fail?

### Stage 0: Findings from the papers

**0.1 Computer-assisted grounded theory**

- **[Computational Grounded Theory, Nelson](https://github.com/lknelson/computational-grounded-theory) (2017) 🟨**
  - **Did:** a topic model with a fixed seed, on women's movement texts, tried with 20, 30, 40 and 50 topics. No AI calls.
  - **Found:** three steps work together: calculate patterns → a person reads the most typical texts → confirm with other calculations.
  - **Weak point:** a person must choose the number of topics.
- **[CGT revisited](https://doi.org/10.1177/20539517221080146) (2022) 🟥**
  - **Did:** criticised the method above. It wants a person much more involved.
- **[Human-in-the-loop CGT](https://arxiv.org/abs/2506.06083) (2025) ✅**
  - **Did:** about 52,000 Reddit posts. People coded a sample by hand first. Then a topic model, and a second one guided by keywords, gave main topics and subtopics. Three people judged every topic and read 550 posts. No AI calls.
  - **Found:** the model found 12 of 13 comparable human codes. The judges threw out 21 of 76 topics (27%). They agreed only "fairly" (0.21 to 0.38, where 1 is perfect). Four other versions it looked at never checked their topics from outside.
  - **Weak point:** about 15 hours for each judge.

**0.2 Papers into a graph of claims**

- **[Atlas of Human-AI Interaction](https://arxiv.org/abs/2509.25499) (2025) ✅**
  - **Did:** an AI took 308,802 claims from 31,741 papers. Each has a fixed form: an effect (increases, decreases, no effect), a comparison, or a property, and who was studied. 10 people did tasks, 5 of them with the Atlas.
  - **Found:** one thing can have many names: 54 for one kind of chatbot. Embeddings find 8 similar names, then an AI decides. A typical detailed link had only 1 paper behind it. Between bigger groups it had 6.
  - **Weak point:** experts have not checked the claims yet.

**0.3 Full literature review systems**

- **[TrialMind](https://arxiv.org/abs/2406.17755) (2024) 🟨**
  - **Did:** split the question into parts and let an AI add search words.
  - **Found:** its searches found 78% of the right studies, against 19% for a simple human search. Asking an AI about each criterion ranked papers 1.3 to 2.6 times better than embeddings.
  - **Weak point:** very many papers (over 22,000 for one group of reviews), only medical, and tested by its makers.
- **[PARIS](https://arxiv.org/abs/2611.12222) (2026) ✅**
  - **Did:** 15 AI agents do a whole review, with 3 approval points. Two own runs, no outside check.
  - **Found:** rules that were only instructions to the AI were skipped again and again. Four files gave four counts for the same papers: 114, 117, 125 and 123. In one run, the AI read only the first five or six results of most searches, and nobody was warned. One forgotten seed could change a score between runs.
- **[meta-pipe](https://arxiv.org/abs/2606.28363) (2026) ✅**
  - **Did:** a full review chain. It asks the AI twice and compares the answers.

**0.4 Themes made with AI**

- **[HICode](https://aclanthology.org/2025.emnlp-main.1580/) (2025) ✅**
  - **Did:** an AI writes labels, then groups them, 100 at a time. 3 text sets, 5 runs each. A person writes only the goal.
  - **Found:** it matched people better than two other AI methods on two of three sets. On the hardest set, two original researchers judged 72% of its themes right, and it found 74% of theirs. The two agreed only weakly.
  - **Weak point:** many AI calls, and results differ between runs.
- **[LLM-TA](https://arxiv.org/abs/2502.01620) (2025) ✅**
  - **Did:** themes from interviews. The AI criticises and redoes its own themes.
  - **Found:** mixed. The match with human themes went down a little, but the one expert liked them best.
- **[LLM-in-the-loop](https://aclanthology.org/2023.findings-emnlp.669/) (2023) ✅**
  - **Did:** a person and an AI discuss the labels until they agree.
  - **Found:** a new third person agreed much less with both. So "the person and the AI agree" is not proof.
- **[AcademiaOS](https://arxiv.org/abs/2403.08844) (2024) 🟨**
  - **Did:** AI calls for everything: codes → themes → bigger themes → a theory.
  - **Found:** a survey of 19 people. It did not test if the result is correct.

**0.5 By hand**

- **[Thematic synthesis](https://doi.org/10.1186/1471-2288-8-45) (2008) ✅**
  - **Did:** by hand, from 8 studies: 36 codes → 12 descriptive themes → 6 analytical themes.
  - **Found:** clear rules that we can copy:

    | Rule by hand | Our step |
    |---|---|
    | Only text that reports results counts as data | Mark what the paper itself adds. We go wider and keep theory too, because a theory paper may have no results. |
    | Every sentence gets at least one code | Count what fits no theme, and show it |
    | Look again at all text under one code | Check that each theme holds together |
    | Put the review question aside while making themes | Group by what the papers say, and compare with your question afterwards |
    | Look on purpose for studies that disagree | One extra search for the other side |
    | Check which study adds what | Remove one paper at a time, and see if a theme disappears |

  - **Weak point:** the last step, "analytical themes", goes beyond what the papers say. The authors call it the hardest and most debated step. They like **saturation** (stop when new papers add no new ideas) as a goal, but say it is not clear how to do it.

**0.6 Contradictions**

- **[RSCE](https://github.com/Laaksh1205/RSCE) (code) ✅**
  - **Did:** a funnel: similar claims by embeddings → small checker → AI judge. The judge also decides if two papers truly disagree or only studied different situations.
  - **Found:** the small checker was right in 54 of 62 alarms (87%), but found only 54 of 122 contradictions (44%). These are the project's own numbers, on 338 claim pairs.
  - **Weak point:** only medical, and always 25 papers.
- **[COVID-19 contradictions](https://aclanthology.org/2023.acl-short.61/) (2023) ✅**
  - **Did:** trained its own small checker on 778 claim pairs, labelled by clinically trained people.
  - **Found:** 57% of the contradictions.
- **[Nanopublications](https://doi.org/10.1109/eScience51609.2021.00010) (2021) 🟥**
  - **Did:** stored social science claims in a fixed form, and compared them.
  - **Found:** the origin of a claim helps to explain **why** two claims conflict.

**0.7 Calculation or AI**

- **[Taxonomy generation](https://aclanthology.org/2025.emnlp-main.788/) (2025) ✅**
  - **Did:** grouped papers by embeddings, top down, and compared with 156 expert theme trees in computer science. An AI wrote summaries and names.
  - **Found:** calculation plus AI beat AI alone (60 against 52). Grouping with only the papers' own abstracts was almost as good as with extra AI texts (57.1 against 57.8). That was a side test on 25 topics, run once. The usual automatic measure for the number of groups (silhouette score) did **not** help.
  - **Weak point:** a paper can be in only one group.
- **HICode** (see 0.4) says AI grouping was more reliable in early tries, but shows no numbers.

**What this means for each part:**

| Part | Is a calculation enough? | Why we think so |
|---|---|---|
| Sending searches, duplicates, counting | **Yes, always** | PARIS failed where an AI did it |
| Ranking papers | Partly | The AI ranked better in TrialMind, but that costs calls for every paper |
| Grouping into themes | **Mostly yes** | Taxonomy generation |
| Naming themes | No | All the newer methods use an AI or a person |
| Finding claims | No | Every system here used an AI or a trained model |
| Finding possible disagreements | Yes, if claims store a direction | Same idea in RSCE and nanopublications |
| Judging a relationship | No | RSCE needs its AI judge to notice different situations |

**0.8 Tests of whole systems**

- **[OpenScholar](https://arxiv.org/abs/2411.14199) (2026) ✅**
  - **Did:** answers questions from papers, with no map. The best tested system here: 16 experts, 108 questions.
  - **Found:** finding the right passage mattered most. Without its second ranking of passages, the citation score fell from 48 to 28 with its own model, and from 40 to 23 with GPT-4o (out of 100).
  - **Weak point:** it did not always find the best papers.
- **[GraphRAG](https://arxiv.org/abs/2404.16130) (2024) ✅**
  - **Did:** builds a graph with an AI, finds groups by calculation (Leiden, fixed seed), and answers from summaries.
  - **Found:** broader answers than normal RAG (preferred in 72 to 83% of comparisons). Normal RAG was more direct. An AI was the judge.
  - **Weak point:** answers come from summaries, not quotes. Invented content was not tested.
- **In general:** most systems were not tested as a whole. Usually one part was tested, often by its makers.

**Our own test:** none in this stage. All numbers come from the papers.

### Stage 0: What we take from all of this

**In short:** no existing framework does what you want from start to end, but each is strong in one part. So we combine them. We take *calculate → read → confirm* as the order, code for everything that must always happen, and one shared store of evidence. The AI only does what a calculation cannot do. What we must experiment with is mostly how to group sentences into themes, how to tell findings, theory and background apart, and how many papers to show.

| Question | What we take | What we should experiment with |
|---|---|---|
| **0.1** | The order *calculate → read → confirm* | Compare our themes with a small sample made by hand (Stage 12) |
| **0.2** | The fixed form of a claim, joining different names, and lines between **themes**, not single claims | Joining names correctly (Stage 6) |
| **0.3** | Splitting the question, a person at the important points, code for the whole search | Ranking by embeddings or by AI (Stage 3) |
| **0.4** | From small to large. You approve at the end, with a clear definition for each theme | How well people agree with our themes (Stage 12) |
| **0.5** | The six rules in the table. **Stop at descriptive themes**, because every theme must have evidence | Removing one paper at a time (Stage 7) |
| **0.6** | Find possible disagreements by **direction**. The small checker only sorts. Always store who was studied | How many contradictions we miss (Stage 6) |
| **0.7** | Calculation for searching, counting and grouping. AI for names, claims and judging. **An AI never writes the numbers** | Grouping by calculation or by AI. Leiden, HDBSCAN or Gaussian grouping (Stage 7) |
| **0.8** | Test every step alone, and also the whole chain. Compare with how much two people agree | Which passage search works best (Stage 5) |
| **No paper answers this** | The adaptive number of papers is our own part | A stopping rule. Start with [Callaghan and Müller-Hansen, 2020](https://doi.org/10.1186/s13643-020-01521-4) (Stage 3) |

**How to tell findings, theory and background apart, without an AI (to test in Stage 4):**
1. **By section heading.** Keep the abstract, results, discussion, conclusion and theory sections. Skip background and methods.
2. **By wording.** "We found" points to a finding. "We argue" or "we propose" points to theory.
3. If only the abstract is available, use that.
4. Compare this with simply using all the text.

#### Our base framework

*The steps are confirmed. No tool is chosen yet.*

| # | Step | Who | What happens | Borrowed from | Details in |
|---|---|---|---|---|---|
| 1 | **Question to keywords** | 🤖 once, 🧑 | Split the question into its parts. Give each part synonyms and words to leave out. You edit and approve. | TrialMind, PARIS | Stage 1 |
| 2 | **Search** | 🔢 | Code joins the words into searches, sends them to OpenAlex *(DOAJ removed by you, [2-B](#stage-2-decision))*, reads every results page, and logs every search. One extra search looks for papers that disagree. | PARIS (what went wrong there) | Stage 2 |
| 3 | **Clean, rank, set the limit** | 🔢 | Remove duplicates, compare summaries with the question by meaning, and find the point where more papers add little. | Duplicates: PARIS. **The limit: our own** | Stages 2, 3 |
| 4 | **You choose the papers** | 🧑 | Code waits for your click. The AI cannot approve for you. | PARIS | Stage 3 |
| 5 | **Read and split** | 🔢 | Take the text, split it into passages, and mark the sentences with what the paper itself adds: **findings and theory** (also its arguments, concepts and conclusions). Each gets the label "finding" or "theory". Skip background and methods. | Thematic synthesis, RSCE | Stage 4 |
| 6 | **Small themes** | 🔢 | Turn these marked sentences into embeddings and group them, with fixed settings. | Computational Grounded Theory | Stage 7 |
| 7 | **Main themes** | 🔢, 🤖 names only | Group small themes into main themes. Each keeps its keywords, papers and best quotes. The AI only gives a name. | Thematic synthesis, taxonomy study | Stage 7 |
| 8 | **Test the themes** | 🔢, 🧑 | Do they stay when we repeat it with small changes? Does each have enough papers? Which passages fit no theme? Then you approve, merge or remove. | Human-in-the-loop CGT | Stages 7, 12 |
| 9 | **Claims** | 🤖 once for each paper, saved | From the marked sentences: what affects what, in which direction, for whom, and the exact quote. Code checks that the quote is really in the paper. | Atlas, RSCE | Stage 6 |
| 10 | **For and against** | 🔢 | Two claims about the same thing with opposite directions are a possible disagreement. | Nanopublications, RSCE | Stage 6 |
| 11 | **Relationships** | 🔢 picks, 🤖 judges | Code picks theme pairs that share evidence. The AI gets both themes, their quotes, and our definitions with examples. It may answer "no relationship". | RSCE, Atlas | Stages 8, 11 |
| 12 | **Check the relationships** | 🔢, 🤖 | Ask again in a different order. Keep an answer only if it stays the same and its quotes are real. Otherwise mark it "uncertain". | meta-pipe (asks twice) | Stages 8, 12 |
| 13 | **Details section** | 🔢 finds, 🤖 writes | Uses **the same saved claims and quotes as the map**. New questions also search the passages. | GraphRAG, OpenScholar | Stage 10 |

**The main idea: one shared evidence store.** Steps 5 to 12 fill it. The map is a picture of it, and the details section is a text about it. Neither may contain anything that is not in the store. That is how the two stay in line, which was your question about the map and RAG.

```
 question → keywords → search → rank → YOU CHOOSE
                                           │
                                           ▼
        ┌──────────── ONE EVIDENCE STORE ────────────┐
        │ passages → themes → claims → relationships │
        └───────┬───────────────────────────┬────────┘
                ▼                           ▼
             THE MAP                 DETAILS SECTION
          (drawn from it)         (written from it + search)
```

**How we make the AI parts repeatable**
1. **Save every AI answer.** The same input gives back the saved answer, so opening a project twice shows the same map.
2. **Freeze the settings:** model version, instructions, order of the input, and the random seed of every calculation. PARIS forgot one seed, and its score could change between runs.
3. **Measure it.** Repeat the AI judgement and report how often it agrees with itself.

*Repeatable is not the same as right. An AI can be wrong the same way every time, so Stage 12 tests both.*

**How many AI calls would this need?** My estimate for 50 papers and 8 main themes: 1 for keywords, 8 for names, 50 for claims, up to 84 for relationships (28 pairs, asked 3 times), and 8 for the details. **About 150.** Groq's free plan allows 100 a day for each model, so this is tight. It is not measured.

### Stage 0: Decision

**Final decision (confirmed by you, 2026-12-22):**
- **The 13 steps are our base framework.** Each step is still tested before a tool is chosen.
- **The AI reads each paper once** to write down its claims, and the answer is saved.
- **Main themes are found by calculation, not by an AI.** The AI only gives them a name.
- **We use findings and theory**, not findings alone. Each is labelled, so a theory is never shown as tested proof.

| # | Choice | Your answer |
|---|---|---|
| **0-A** | The 13 steps are our base framework | **Yes**, with step 5 changed to findings and theory |
| **0-B** | The AI reads each paper once to write down its claims, and the answer is saved | **Yes** |

**Your words (2026-12-22):**
> "yes start and then i want you to keep updating only one document, you will update research_ansers.md it has not been created yet, you will create and then section by section update it with findings and confirmations, you can also update the claude.md command to update things in reserach.md
> start with stage 0"

> "Approve both"

> "why are you taking in consideration only the findings? [...] Why can't it be something else, like some theoretical aspect? How would you even identify that it is just findings?"

> "yes, change it to findings and theory, then record my approval. Don't start stage one."

**What this changes in our plan:** "The AI mainly for relationships" (DEC-051) was a little too narrow. No method here gets claims with a direction without an AI or a trained model. That is why 0-B adds one AI reading for each paper.

**How sure we are**
- **Fairly sure:** code for everything that can be code · one shared evidence store · small to large themes · quotes checked by code · good passage search matters most.
- **Less sure:** that grouping findings and theory sentences works on 30 to 100 papers. The studies grouped whole papers, posts or labels. **None grouped such sentences from research papers.**
- **Not known:** how often an AI judges relationships between *themes* correctly. We found no test of it.

**What we could not read**
- **CGT revisited** and **Nanopublications:** only their summaries. You allowed the sites (SAGE and VU Amsterdam), but they refuse automated readers. [CGT revisited](https://doi.org/10.1177/20539517221080146) is free to read, so you could open it and give me the PDF. It matters most, because it criticises calculated themes. A [later study](https://arxiv.org/abs/2604.03643) sums up its message the same way: a person must direct and check every calculated step.
- **Nelson's paper (2017):** the same problem. I read the code instead, which shows all three steps.
- **AutoTheme** (2026): only the summary.
- PARIS, RSCE and the others were read, not run.

**Code licences:** [Nelson](https://github.com/lknelson/computational-grounded-theory) (BSD-3) · [RSCE](https://github.com/Laaksh1205/RSCE) (MIT) · [GraphRAG](https://github.com/microsoft/graphrag) (MIT) · [OpenScholar](https://github.com/AkariAsai/OpenScholar) (Apache 2.0) · [HICode](https://github.com/mianzg/HICode) (**no licence file, so we may use the idea but not the code**)

---

## Stage 1: From your question to good keywords

**Main topic:** keywords. How does one question become a set of good, approved searches?

### Stage 1: Research questions

*Full text and searches: [RESEARCH.md, Stage 1](RESEARCH.md#stage-1-from-your-question-to-good-keywords)*

- **1.1** How should a question be broken down into its main ideas (PICO, SPIDER, or simple blocks)?
- **1.2** When does splitting one question into smaller ones find more papers?
- **1.3** What makes a keyword good, and which method picks good ones?
- **1.4** Can words that often appear together give better keywords than an AI's guess?
- **1.5** How should keywords be paired?
- **1.6** When does adding similar words help, and when does it pull the search off topic?
- **1.7** Can the first good papers teach us new keywords?
- **1.8** How do we spot words with two meanings?
- **1.9** How do we find papers for and against?
- **1.10** How should the question, the scope and your own keywords be combined, and how much should each count?
- **1.11** Search by meaning is weak at "not". How do excluded things really stay out?

### Stage 1: Findings from the papers

**1.1 Breaking down the question**

- **[Review of PICO as a search tool](https://doi.org/10.5195/jmla.2018.345) (2018) ✅**
  - **Did:** looked for studies that tested PICO (patients, treatment, comparison, outcome), a scheme made for medicine.
  - **Found:** only 3 studies, all with weak points. It could not say if PICO is better. More blocks give fewer papers.
- **[PICO and SPIDER compared](https://doi.org/10.1186/s12913-014-0579-0) (2014) ✅**
  - **Did:** one medical topic with 18 good papers, searched with each scheme.
  - **Found:** PICO found the most good papers, but returned 23,758. SPIDER returned only 239, but missed 5 of the 18.
- **[STAR](https://doi.org/10.21203/rs.3.rs-6475550/v1) (2025) ✅**
  - **Did:** changed PICO for environmental science.
  - **Found:** only examples, no test. Other experts have not reviewed it yet.

**1.2 Splitting into smaller questions**

- **[When should queries be decomposed?](https://arxiv.org/abs/2606.08577) (2026) ✅**
  - **Did:** tested splitting long questions, in the first search and in the ranking.
  - **Found:** in the first search it lowered the score by 1.6 to 4.3 points. In the ranking it raised it by 3.9 to 7.6.
- **[PruneRAG](https://arxiv.org/abs/2601.11024) (2026) ✅**
  - **Did:** splits questions that need several steps, and drops weak parts.
  - **Found:** about 5% better than the best other method on fact questions. But small questions can drift away from the real one.
- **[DORIS-MAE](https://arxiv.org/abs/2310.04678) (2023) 🟨**
  - **Did:** 100 long, complex computer science questions, and 17 search methods.
  - **Found:** all 17 did worse on them than on simple questions.

**1.3 Good keywords and how to pick them**

- **[Keyword methods on 9 text sets](https://arxiv.org/abs/2003.04628) (2020) ✅**
  - **Did:** compared many methods.
  - **Found:** none wins everywhere. Simple word counting (TF-IDF) is hard to beat. It knew no study that tests if such keywords make a good search.
- **[RaKUn 2.0](https://arxiv.org/abs/2208.07262) (2022) ✅**
  - **Did:** compared its own method with others, such as KeyBERT and YAKE, on 15 text sets.
  - **Found:** KeyBERT with its normal settings was weak, with a score of 0 on three sets.
  - **Weak point:** the authors were testing their own method.
- **[KeyBERT](https://github.com/MaartenGr/KeyBERT) (code) 🟨**
  - **Did:** picks the phrases closest in meaning to the whole text.
  - **Found:** it needs a text. One question is too short for it.
- **[UMP comparison](https://doi.org/10.1109/icsecs52883.2021.00031) (2021) 🟥**
  - **Did:** compared methods on 120 computer science papers.
  - **Found:** KP-Miner was best.

**1.4 Words that appear together, or the AI's guess**

- **[litsearchr](https://github.com/elizagrames/litsearchr) (code) 🟨**
  - **Did:** makes a simple first search, finds phrases that appear together, and keeps the best connected ones.
  - **Found:** **a person still has to group the words by hand**. Then code writes the search.
- **[Word counts or ideas](https://doi.org/10.1007/s10791-020-09381-1) (2020) ✅**
  - **Did:** built medical searches in two ways: from words in known good papers, and from the ideas in the question.
  - **Found:** neither beat the experts' search. Words from good papers were better without editing. Words from ideas were better after a person removed the bad ones. On 8 topics that raised the good papers found from 65% to 92%.
  - **Weak point:** results depend a lot on which good papers you start with.

**1.5 Pairing the words**

- **[ChatGPT for searches](https://arxiv.org/abs/2302.03495) (2023) ✅**
  - **Did:** let ChatGPT write searches for medical reviews.
  - **Found:** few wrong papers, but many good ones missed. Results changed when it was run again.
- **[Trying to repeat it](https://arxiv.org/abs/2411.14914) (2024) ✅**
  - **Did:** repeated that study.
  - **Found:** it could not get the same results. 1,771 of 11,200 searches had wrong brackets.
- **[Testing it again](https://arxiv.org/abs/2505.07155) (2025) ✅**
  - **Did:** tested newer models, checked every search, and asked again if it was broken.
  - **Found:** checking and asking again matters most. One good example paper gave 64% of the good papers. Searches from several example papers, joined, gave 74%, close to the experts' 72%, but with very many wrong papers.
- **[AutoBool](https://arxiv.org/abs/2602.00005) (2026) ✅**
  - **Did:** trained a small model to write medical searches.
  - **Found:** about 70% of the good papers, against 35% without the training.
- **[Step-by-step prompts](https://arxiv.org/abs/2602.00011) (2026) ✅**
  - **Did:** one AI call for each small step, on 81 medical reviews.
  - **Found:** 87% of the good papers, against 10% with one single prompt. Most failures came from an unclear question.
  - **Weak point:** the authors' own test. They do not say how many wrong papers came with it.
- **[How OpenAlex search works](https://help.openalex.org/api/searching) (official guide) ✅**
  - **Found:** AND, OR and NOT must be in capitals. Quotes keep a phrase together. A slow search can give an unfinished count.

**1.6 Similar words**

- **[When expansion fails](https://arxiv.org/abs/2309.08541) (2024) ✅**
  - **Did:** 11 ways to add words, on 12 text sets, with 24 search models.
  - **Found:** it helps weak search models, and usually harms strong ones.
- **[Unknown and unclear questions](https://arxiv.org/abs/2505.12694) (2025) ✅**
  - **Did:** tested AI words on topics the AI does not know, and on questions with two meanings.
  - **Found:** it fails on both. The AI prefers the most popular meaning.
- **[MILL](https://arxiv.org/abs/2310.19056) (2024) ✅**
  - **Did:** checked the AI's text against papers that were really found.
  - **Found:** that works better than the AI's words alone. A plain AI word list made the search worse (from 44.2 to 37.1).

**1.7 Learning from the first papers**

- **[ANCE-PRF](https://arxiv.org/abs/2108.13454) (2021) ✅**
  - **Did:** used the first results to improve the question.
  - **Found:** better on 34 of 54 questions, worse on 15.
- **[ColBERT-PRF](https://arxiv.org/abs/2106.11251) (2021) ✅**
  - **Did:** the same idea with another search model.
  - **Found:** best with only 3 papers. With more, it drifted.
- **[Database search and references](https://arxiv.org/abs/2307.02612) (2022) ✅**
  - **Did:** joined a search with following references in both directions.
  - **Found:** 30% more papers than the original review.
- **[Three software reviews](https://arxiv.org/abs/2004.09741) (2020) ✅**
  - **Did:** compared a search alone with a search plus references.
  - **Found:** the search alone found 43% to 80%. One round of references brought it to 90% to 100%.
- **[LitSearch](https://arxiv.org/abs/2407.18940) (2024) 🟨**
  - **Did:** compared search methods on literature questions.
  - **Found:** on broad questions, search by words found about 40% of the papers in the first 20 results. The best search by meaning found 71%.

**1.8 Words with two meanings**

- **[VERDICT](https://arxiv.org/abs/2502.10352) (2025) ✅**
  - **Did:** looked at which meanings are really in the collection, instead of letting the AI guess.
  - **Found:** 23% better on average.

**1.9 For and against**

- **[One-sided search results](https://doi.org/10.1007/978-3-031-28244-7_18) (2023) ✅**
  - **Did:** 3 debated topics, 2 search engines, neutral and one-sided questions.
  - **Found:** neutral questions were often as one-sided as the others. "Against" questions often still gave results in favour. Reordering a bigger mixed list gave a better balance.
- **[Outcomes missing from abstracts](https://doi.org/10.1186/s13643-019-1082-9) (2019) ✅**
  - **Did:** one medical topic, 28 papers.
  - **Found:** only 12 named the outcome in the title, abstract or keywords. With only those 12, the effect looked bigger (1.10 instead of 1.03). So **papers with no effect hide**.
- **[Beliefs and searching](https://doi.org/10.3389/fpsyg.2021.771948) (2021) ✅**
  - **Did:** watched how 275 people search.
  - **Found:** people with a negative belief clicked in a one-sided way. This is about people, not about search words.

**1.10 Combining question, scope and keywords**

- **[Joining versions of a search](https://arxiv.org/abs/1811.06147) (2018) ✅**
  - **Did:** joined many versions of one question, on web pages.
  - **Found:** the score rose from 0.182 with 1 version to 0.236 with 5 and 0.254 with 10. After that it hardly moved.
- **No study found** about how much weight the question, scope and keywords should get.

**1.11 "Not"**

- **[ExcluIR](https://arxiv.org/abs/2404.17288) (2024) ✅**
  - **Did:** tested search models on questions such as "X, but not Y".
  - **Found:** almost all were near guessing.
- **[NevIR repeated](https://arxiv.org/abs/2502.13506) (2025) ✅**
  - **Did:** gave models two texts, where one says "not".
  - **Found:** guessing gives 25%. Most models that search by meaning got 7% to 23%. The best checking models, which read each text after the search, got 65% to 77%.

**Our own small test (real run, OpenAlex, 2026-12-22)**

- **Did:** 4 topics and 8 published reviews, two for each topic. The papers those reviews cite are our "good papers". We counted how many each search found in titles and abstracts.
- **Found:** *(each cell: good papers found, and all papers returned)*

| Search | Remote work and productivity (83 good papers) | Gamification and motivation (161) | Advice from algorithms and trust (137) | Social media and well-being (111) |
|---|---|---|---|---|
| The whole question typed in | 0% (206) | 2% (320) | 0% (40) | 1% (1,331) |
| Two ideas, one word each | 13% (2,670) | 30% (16,748) | 3% (56,416) | 22% (16,194) |
| **Two ideas, with similar words** | **70%** (12,646) | **43%** (39,330) | **23%** (135,249) | **52%** (47,213) |
| Three ideas, with similar words | 59% (9,791) | 39% (27,962) | 18% (52,932) | 35% (26,347) |
| Only the topic, with similar words | 81% (47,610) | 53% (88,973) | 50% (6.8 million) | 72% (901,120) |

- **Many small searches or one big one?** Little difference when we looked at the same number of papers. Pairs found 55, 29, 31 and 48 good papers. One big search found 51, 40, 29 and 49. **One big search is simpler.**
- **OpenAlex's own order is not good enough.** The first 200 results of the big search held only 18, 6, 14 and 6 good papers.
- **NOT lost good papers in all 4 topics:** 58 → 49, 69 → 64, 32 → 28, 58 → 56.
- **"Not" in the search by meaning made it worse.** Papers about the unwanted subject went from 1 to 16 of 50, and from 16 to 38 of 50. Only these two topics finished, because OpenAlex limits this search for free users.
- **Only good-news words, or only bad-news words,** always found fewer good papers than the neutral search.
- **New words from 10 good papers** helped in 2 of 4 topics (26 → 36 and 53 → 62). In one it only added noise, and in one it found no useful words. It also suggested junk such as "john wiley".
- **Words with two meanings show up in the fields.** "Agent" is mostly medicine (31%). "Conversational agent" is mostly computer science (47%). "Grounded" is spread over engineering and physics. "Grounded theory" is mostly social science.
- **Weak points:** only 4 topics and one run. An AI (me) wrote the words, before looking at the good papers. Reviews also cite background papers, so 100% is not possible. A good paper that the reviews did not cite counts as a miss.

**Our second test: keywords, filters or search by meaning? (real run, OpenAlex and DOAJ, 2026-12-22)**

- **Did:** took one review, [Exploring the Impact of Remote Work on Productivity](https://openalex.org/W4404867723) (2024), which cites 46 papers. We ran each kind of search, for papers up to 2024, and measured two things. **Collecting:** how many of the 46 does it find? **First page:** how many of the first 20 are really about remote work *and* productivity? An AI (me) judged 223 titles with a short piece of the abstract, mixed together without showing which search they came from.
- **Found, in OpenAlex:**

| Search | Papers returned | Of the 46, found | Good in first 20 |
|---|---|---|---|
| **Our keywords, title + abstract** | 7,711 | **43** | 16 |
| Same, with OpenAlex's AI re-sorting | 7,711 | 43 | 18 |
| Our keywords, title only | 975 | 17 | **20** |
| Our keywords, title + abstract + tags | 10,224 | 44 | 11 |
| Our keywords, all text | 138,524 | 45 | 8 |
| Plain question, all text | 272,013 | 26 | 15 |
| **Search by meaning, plain question** | 50 (the limit) | 0 | **19** |
| Search by meaning, one good paper's abstract | 50 | 5 | 12 |
| OpenAlex tags (remote work + productivity) | 4,683 | 25 | 14 |
| OpenAlex topic label only | 216,466 | 42 | 4 |

- **Found, in DOAJ** (it holds only 12 of the 46 papers, and we found no search by meaning there):

| Search | Papers returned | Good in first 20 |
|---|---|---|
| Our keywords, title only | 81 | **17** |
| The authors' own keywords | 110 | 12 |
| Our keywords, title or abstract | 580 | 5 |
| Plain question | 4 | 1 (only 4 shown) |

- **Search by meaning found 0 of the 46, but 19 of its first 20 were good.** It found good papers that this review did not cite. So "cited by a review" alone is not a fair test.
- **Keywords and meaning bring different first pages.** The first 20 from meaning and the first 20 from title keywords shared no good paper. But 42 of the 50 papers from meaning were also somewhere in the keyword results.
- **DOAJ added little here.** Of the 28 good papers on its first pages, 26 were already in the OpenAlex keyword results.
- **Filters:** "English articles only" kept all 43. The two tags together lost 21 of the 46.
- **Sorting is not solved.** We sorted the 7,711 papers by meaning with a small free model (all-MiniLM-L6-v2). 16 of the first 20 were good, no better than OpenAlex's normal order.
- **Limits of the free service:** OpenAlex paused search by meaning several times, so our last few searches of that kind did not finish. Without a key, we can page through only the first 10,000 results.
- **Weak points:** one easy topic with clear names, and one AI judge. In our first test, the same kind of keyword search found only 23% for "advice from algorithms and trust", so search by meaning may matter more there.

### Stage 1: What we take from all of this

**In short:** the AI suggests words, code builds the search, and you approve the words. We take two ideas joined with AND, similar words joined with OR, and no "not" inside a search. Keywords alone are not enough: our best two-idea search still missed 30% to 77% of the good papers, so Stage 2 must add another way, such as following references. What we must experiment with is the number of similar words, the second round, the extra search for "against" papers, and the weights.

| Question | What we take | What we should experiment with |
|---|---|---|
| **1.1** | Simple blocks, at most two in the search. "Who" and "where" are only for ranking | Our own topics, not only these 4 |
| **1.2** | Keep the question whole. Split only if it holds two questions, and show you the split | Using the parts of the question in the ranking (Stage 3) |
| **1.3** | No keyword method for the question. A good keyword finds good papers, not too many others, and has one meaning | Simple phrase counting against KeyBERT, in the second round |
| **1.4** | Both: first the AI's words, then words from good papers. You choose | Whether the second set of words adds anything new |
| **1.5** | OR between similar words, AND between two ideas. Code writes the search | - |
| **1.6** | Similar words only in the search by words. The search by meaning gets your plain question | How many similar words: 3, 5 or 8? Always compare with none (RISK-42) |
| **1.7** | One extra round, only from papers *you* marked | New words against following references (Stage 2) |
| **1.8** | Check the fields of each word. Show you the meanings, and suggest a longer phrase | When to warn: how spread out must the fields be? |
| **1.9** | A neutral main search, and one extra search for "against" and "no effect". Tell you if few were found | **If the extra search really finds opposing papers. Not tested yet** |
| **1.10** | Your question and keywords make the blocks. Your scope helps the ranking | The weights. Start with equal ones (Stage 3) |
| **1.11** | Unwanted papers are handled after the search, where you can see them | A checking model for unwanted papers (Stage 3) |
| **Which search type** (our second test) | Use both. Keywords collect, and search by meaning adds up to 50 papers. See the list below | The same test on a harder topic: advice from algorithms and trust (Stage 2, question 2.2) |

**What we take from the second test** *(added at your request on 2026-12-22. Stage 2 tests it further before the search is final)*

1. **Collect** with our keywords in title + abstract on OpenAlex. *(The title keywords on DOAJ were removed by you in [Stage 2](#stage-2-decision).)*
2. **Add** the 50 papers from search by meaning, using the plain question.
3. **Join** the lists, remove duplicates, and sort them ourselves (Stage 3).
4. **Filter only by simple facts,** such as year, language and article type. Tags and topic labels are options you can choose. They never remove papers on their own.
5. **Test in two ways:** papers cited by a review, and a judgement of the first page. One alone can mislead us.

**What we should experiment with from the second test**

- A harder topic, where the idea has no clear name.
- Better sorting of the collected papers: a stronger model, or a second check that reads each paper (Stage 3).
- Whether DOAJ adds enough to be worth it (Stage 2).
- Whether a free OpenAlex key is enough, or the app needs a paid plan (Stage 2).
- A person as second judge, next to the AI.

#### Our rules for step 1

*This is step 1 of the 13 steps, in detail.*

| # | Who | What happens | Example |
|---|---|---|---|
| 1 | 🤖 once, saved | Split the question into two ideas: the **topic**, and **what you want to know about it**. Keep "who" and "where" separately, for ranking. If there is only one idea, use one. | *Does remote work affect productivity?* → remote work + productivity |
| 2 | 🤖 same call | Suggest about 5 to 8 similar words for each idea. Your own words are always kept, and marked as yours. | remote work: telework, telecommuting, work from home |
| 3 | 🔢 | Check every word in OpenAlex: how many papers, in which fields, and is it zero? Warn about words that are too wide or have two meanings. | "grounded" is mostly engineering. "grounded theory" is not. |
| 4 | 🧑 | You see the words with their counts. You add, remove and approve. | |
| 5 | 🔢 | Code builds three searches: **one main search**, **one extra search for "against" and "no effect"**, and **one search by meaning** that uses your plain question. | (remote work OR telework ...) AND (productivity OR performance ...) |
| 6 | 🔢 | Code checks each search: brackets, length, zero results, unfinished counts. It saves the exact search and the date. | |
| 7 | 🧑 then 🔢 | **Optional second round.** You mark 3 to 10 good papers. Code suggests new words from them. You approve them. | |
| 8 | 🔢 after the search | Things you do not want are **not** put in the search. Those papers are moved to a list, "Left out because...", and you can bring them back. | |

**AI calls:** 1 for each question. The same question gives back the saved answer.

### Stage 1: Decision

**Final decision (confirmed by you, 2026-12-22):**

| # | Choice | Your answer |
|---|---|---|
| **1-A** | The 8 rules are how a question becomes searches. This also means two ideas in a search, not three (ASK-04) | **Yes** |
| **1-B** | Papers you do not want are moved to a list you can see. They are removed strictly only if you ask for it (ASK-01) | **Yes** |
| **1-C** | If your question and your keywords do not fit together, the app asks you (ASK-06) | **Yes** |

**Your words (2026-12-22):**
> "I approve of the three main changes"

> "And also I do approve of stage 1, so you can append that as well in research answers."

**What this changes in our plan**
1. **Step 1 of the 13 steps says to give each part "words to leave out".** We still ask for them, but use them *after* the search. The 13 steps do not change.
2. **Step 2 has one extra search for papers that disagree.** That is not enough alone. Stage 3 should also check that opposing papers are not ranked too low.

**How sure we are**
- **Fairly sure:** similar words help a search by words · extra ideas lose papers · code must build the search · "not" fails in a search by meaning · a person must approve the words.
- **Less sure:** how many similar words are best · the second round · which "against" words work. Most studies are about medicine or web search, not our field.
- **Not known:** the best weights · how well the extra "against" search works for information systems.

**What we could not read**
- **[The litsearchr paper](https://doi.org/10.1111/2041-210x.13268) (2019):** the site blocks automated readers. I read its code and guide instead.
- **[The SPIDER paper](https://doi.org/10.1177/1049732312452938) (2012):** I only know it from the study that tested it.
- **UMP comparison (2021):** only the summary. **[Kim and Kan](https://doi.org/10.3115/1698239.1698242) (2009):** only skimmed.
- **[AtomRAG](https://doi.org/10.20935/acadai8242) (2026):** not read.
- **[A survey about asking the user to clarify a question](https://doi.org/10.1145/3534965):** not read. It matters for 1.8.
- The code of litsearchr and KeyBERT was read, not run.

**Code licences:** [litsearchr](https://github.com/elizagrames/litsearchr) (GPL-3: we may use the idea, but copying the code brings duties) · [KeyBERT](https://github.com/MaartenGr/KeyBERT) (MIT)

---

## Stage 2: Getting the papers from OpenAlex and DOAJ

**Main topic:** getting the papers. How do we search both sources, what do they miss, and how do we fill the gaps?

### Stage 2: Research questions

*Full text and searches: [RESEARCH.md, Stage 2](RESEARCH.md#stage-2-getting-the-papers-from-openalex-and-doaj)*

- **2.1** How complete are OpenAlex and DOAJ compared with paid databases, and how often is the abstract missing?
- **2.2** What finds more of the right papers: search by words, search by meaning, or both?
- **2.3** How much does following citations add after a keyword search?
- **2.4** How do we recognise the same paper when it comes from two sources?
- **2.5** Does using mostly open papers make the map one-sided?
- **2.6** Does a journal ranking (Q1, Q2) really say something about the quality of a paper?
- **2.7** How do we find papers that were withdrawn?

### Stage 2: Findings from the papers

**2.1 How complete the sources are, and missing abstracts**

- **[OpenAlex against Web of Science and Scopus](https://doi.org/10.1007/s11192-025-05293-3) (2025) ✅**
  - **Did:** compared 16.8 million papers from 2015 to 2022 that are in all three.
  - **Found:** the reference lists in OpenAlex are about as complete as in the two paid databases. It had fewer abstracts (87% at that time).
  - **Weak point:** data from 2023, before many abstracts were removed. It did not check if each reference points to the right paper.
- **[OpenAlex for one health review](https://doi.org/10.1002/cesm.70038) (2025) ✅**
  - **Did:** took a finished review with 131 papers from 26 sources, and tried to find them again with OpenAlex only.
  - **Found:** 128 of 131 (98%) are in OpenAlex. A keyword search found 126. After Elsevier's abstracts were removed, the same search found 123: the three lost papers had lost their abstract. Following references brought those three back. OpenAlex gave far more wrong papers than PubMed (21,747 results against 2,854).
  - **Weak point:** one health topic with clear names.
- **[59 databases compared](https://doi.org/10.1002/jrsm.1729) (2024) ✅**
  - **Did:** checked for 259 papers which references and later citations each database shows.
  - **Found:** OpenAlex had all 259 papers. It showed 68% as many later citations as Google Scholar (Scopus 66%, Web of Science 58%). Its reference lists were weaker: score 69%, against 90% for Scopus and 94% for Web of Science.
  - **Weak point:** it counts references, it does not check them one by one. This does not fully agree with the first study above, which used newer papers only.
- **[Where the abstracts went, Kramer](https://doi.org/10.59350/vy0mr-wcc38) (2024) ✅** and **[a follow-up by Aaron Tay](https://aarontay.substack.com/p/the-petrol-tank-for-ai-discovery) (2025) 🟨**
  - **Did:** counted abstracts by publisher, before and after two big publishers asked for removal. Both are blog posts by experts.
  - **Found:** Springer Nature's closed papers lost their abstracts in OpenAlex in November 2022, and Elsevier's in November 2024. Elsevier fell from about 82% with an abstract to 22.5%. What is left is only from open papers.
- **[Open journals in three databases](https://doi.org/10.1371/journal.pone.0320347) (2025) 🟨**
  - **Did:** looked for 62,701 open journals.
  - **Found:** OpenAlex has 34,217, Scopus 7,351, Web of Science 6,157. Africa and Asia are still missing more than others.
- **[Is OpenAlex good enough for counting?](https://arxiv.org/abs/2404.17663) (2024) 🟨**
  - **Found:** it holds nearly everything Scopus holds, and more, but with fewer references.
  - **Weak point:** partly written with the OpenAlex team.
- **[Languages in OpenAlex](https://arxiv.org/abs/2409.10633) (2025) 🟨**
  - **Did:** people checked 6,836 papers by hand.
  - **Found:** it covers more languages than Web of Science, but the language label is often wrong.

**2.2 Words, meaning, or both**

- **[LitSearch](https://arxiv.org/abs/2407.18940) (2024) ✅**
  - **Did:** 597 literature questions on 64,183 AI papers.
  - **Found:** on broad questions, search by words found 40% of the right papers in the first 20, the best search by meaning 71%, and with an AI re-sorting the list 75%. Using the full text did not help every time.
  - **Weak point:** only AI papers, and only 1 or 2 right papers for each question. So it tells us about a good first page, not about finding everything.
- **[Sparse Meets Dense](https://arxiv.org/abs/2401.04055) (2024) ✅**
  - **Did:** 100 questions on 1,239 medical papers.
  - **Found:** words and meaning were about equal. Both together were best.
  - **Weak point:** one small, old set.
- **[The hunt for the last relevant paper](https://doi.org/10.1080/20008066.2025.2546214) (2025) ✅**
  - **Did:** one psychology topic, eight ways of searching, 126 good papers in the end.
  - **Found:** no way found everything. Full-text search, following references, and search by meaning in OpenAlex **each found one good paper that nothing else found**. The AI-assisted steps, searching and checking together, added 10 good papers. The extra searches brought 3,822 more papers to check.
  - **Weak point:** one topic, with a very careful keyword search in up to six databases at the start.

**2.3 Following references** *(backward = the papers it cites, forward = the papers that cite it)*

- **[Automated citation searching](https://doi.org/10.1017/rsm.2024.15) (2025) ✅**
  - **Did:** 27 reviews in health, environment and social policy. Only following references, in OpenAlex and Semantic Scholar, **without** a keyword search.
  - **Found:** alone it is weak: it found 36% of the good papers (the middle review). But 2.6% of what it returned was good, against 0.8% for the normal searches. OpenAlex and Semantic Scholar were about equal.
  - **Weak point:** it started from background papers, on purpose, and not from good papers. That is the hardest case.
- **[BibliZap](https://doi.org/10.1017/rsm.2026.10079) (2026) ✅**
  - **Did:** 66 medical reviews. First a keyword search, then following references two steps deep, sorted by the number of links.
  - **Found:** good papers found rose from 75% to **91%** with only the first 500 linked papers, and to 97% with all of them (about 6,450 more to read).
  - **Weak point:** by its own makers, only medicine, and it started from all the good papers the keywords had found.
- **[CoCites, first test](https://doi.org/10.1186/s12874-015-0077-z) (2015) ✅ and [second test](https://doi.org/10.1186/s12874-020-0907-5) (2020) ✅**
  - **Did:** started from only 2 known papers, and sorted other papers by how often they are **cited together** with them. 52 and 250 medical reviews.
  - **Found:** 75% to 82% of the good papers (the middle review). It works badly for mixed topics, and misses new papers and papers nobody cites (48% found if never cited, 89% if cited over 50 times).
  - **Weak point:** by its own maker, who asked for a patent on the method.
- **[TARCiS, rules made by experts](https://doi.org/10.1136/bmj-2023-078384) (2024) ✅**
  - **Did:** experts agreed on ten rules, based on a review of the studies.
  - **Found:** follow references when a topic is **hard to search**. It is not needed for easy topics with a strong keyword search. Start from all the good papers you have. Repeat if new ones appear. Never use it alone. They know of no study that says how many starting papers are enough.
- **[Finding evidence on complex questions](https://doi.org/10.1136/bmj.38636.593461.68) (2005) 🟥**
  - **Found** (as told in TARCiS): 44% of the good papers came from reference lists, 7% from later citations, and only 25% from keywords.
- **[SnowBallSLR](https://doi.org/10.1016/j.softx.2026.103116) (2026) 🟥**
  - **Found:** calculating how many papers are still missing gave numbers that were always too low. So it is not a safe rule for stopping.
- **[citationchaser](https://github.com/nealhaddaway/citationchaser) (code) 🟨**
  - **Found:** follows references one step, through Lens.org, which needs its own key. It does not sort the results.

**2.4 The same paper from two sources**

- **[ASySD](https://doi.org/10.1186/s12915-023-01686-z) (2023) ✅ and its [code](https://github.com/camaradesuk/ASySD) 🟨**
  - **Did:** compared fixed rules with people and two other tools, on five sets of 1,845 to 79,880 records.
  - **Found:** the rules found 95% to nearly 100% of the double records, and wrongly removed almost none. People missed more (they found 95% overall). The rules compare title, authors, year, journal, pages and DOI. **Pairs it is not sure about go to a person.** From each pair it keeps the record that has an abstract.
  - **Weak point:** medicine only, by its own makers.
- **[SRA-DM](https://doi.org/10.1186/2046-4053-4-6) (2015) ✅**
  - **Did:** tested four versions of matching rules.
  - **Found:** the final one found 84% to 90% with no wrong removals. In the ASySD test, the same tool wrongly removed many papers. So a rule that is perfect on one set can fail on another.
- **[Rules for joining databases](https://doi.org/10.1093/database/bat086) (2014) ✅**
  - **Did:** compared 6,265 medical records.
  - **Found:** ID numbers alone found 727 doubles. Comparing similar titles and names found 92 more, all correct. A looser rule started to make mistakes.
- **[Deduklick](https://doi.org/10.1186/s13643-022-02045-9) (2022) 🟨**
  - **Found:** 99.5% of doubles found, no wrong removals.
  - **Weak point:** a paid product, tested by its makers.

**2.5 Open and closed papers**

- **[Who can read closed papers](https://arxiv.org/abs/2509.08299) (2025) 🟨**
  - **Did:** studied about 250 million papers, and asked researchers.
  - **Found:** 37% to 38% had made a literature review smaller because they could not get papers.
  - **Weak point:** about access for people, not about wrong conclusions.
- **[Open and closed journals in depression research](https://orbi.uliege.be/handle/2268/334356) (2025) ✅** *(a poster)*
  - **Did:** compared 199 results from open journals with 268 from closed ones.
  - **Found:** open journals had bigger studies and **smaller effects**. So a map with only one kind can look different.
  - **Weak point:** one topic, a poster, and it cannot say why.
- **[Closed papers and clinical reviews](https://doi.org/10.5281/zenodo.23349989) (2026) 🟥**
  - **Found:** says that missing closed papers can make a review one-sided. The public part has no data behind it.
- **No study found** that makes the same review twice, with and without closed papers.

**2.6 Journal ranking and quality**

- **[Impact factor and quality in psychology](https://doi.org/10.1098/rsos.220334) (2022) ✅**
  - **Did:** checked 45,144 papers for number mistakes and strength of proof, and 190 studies that were repeated by others.
  - **Found:** journal impact and citations say almost nothing about quality. Papers in higher journals had slightly fewer number mistakes, but slightly weaker proof, and were if anything **less** often confirmed when repeated.
  - **Weak point:** only parts of quality that can be counted. The repeated studies were not a fair sample.
- **[Do top journals publish more reliable work?](https://doi.org/10.3389/fnhum.2018.00037) (2018) ✅**
  - **Did:** collected the studies on this, from several fields.
  - **Found:** none shows that higher journals are clearly more reliable. Some show the opposite.
  - **Weak point:** not a systematic review, and the author is a known critic of journal ranking.
- **[Impact factor and single papers](https://doi.org/10.5435/jaaosglobal-d-17-00007) (2017) ✅**
  - **Did:** 74 bone surgery journals, 29,296 papers.
  - **Found:** 85% of papers are cited less than their journal's number suggests. A few famous papers make the number.
- **[Quality of surgery trials](https://doi.org/10.1007/s11192-013-0949-0) (2013) 🟥**
  - **Found:** 212 studies, no clear link between quality and impact factor or citations.
- **No study found** that tests Q1 and Q2 themselves. They are made from the same kind of citation numbers.

**2.7 Withdrawn papers**

- **[Withdrawn papers in seven databases](https://doi.org/10.1007/s11192-024-05034-y) (2024) ✅**
  - **Found:** OpenAlex held 79% of all withdrawn papers and notices, Web of Science and Scopus 43% each.
- **[Wrong marks in OpenAlex](https://doi.org/10.1177/01655515251322478) (2025) ✅**
  - **Found:** for three months around the start of 2024, OpenAlex marked about 2,300 good papers as withdrawn. It was fixed later.
- **[Finding withdrawn papers in health databases](https://doi.org/10.48448/7r8h-0005) (2025) 🟥**
  - **Did:** 43,544 withdrawn papers, 8 databases.
  - **Found:** no single way finds all. The databases' own marks found 94.6% in PubMed, but only 34% in PsycINFO.

**Our own tests (real runs, OpenAlex and DOAJ, 2026-12-22)**

*Harder topic: "Do people trust advice from algorithms?" We used your two reviews, [the first](https://openalex.org/W2981686111) and [the second](https://openalex.org/W3042817621). They cite 197 papers. I read the titles without knowing which search found them: only **63 are really about the topic**, and the rest is background. So we count both. (Stage 1 counted 137 for this topic, most likely only those with an abstract.) The words were written and locked before I saw the papers. The two reviews themselves were left out of every search.*

**Test 1: which search finds more?**

- **Did:** the same kinds of search as in Stage 1, for papers up to 2020. An AI (me) judged 287 titles from the first pages, mixed together. **Wide words** are single words such as *algorithm* or *automation*. **Exact phrases** are names such as *"algorithm aversion"* or *"decision aid"*. Both are joined with the words for trust.
- **Found, in OpenAlex:**

| Search | Papers returned | Of all 197 | Of the 63 on topic | Good in first 20 |
|---|---|---|---|---|
| Wide words, title + abstract | 90,625 | 37 | 32 (51%) | 15 |
| Same, with OpenAlex's AI re-sorting | 90,625 | 37 | 32 | 19 |
| Wide words, title only | 3,531 | 19 | 18 (29%) | 17 |
| Wide words, title + abstract + tags | 92,789 | 40 | 34 (54%) | 9 |
| Wide words, all text | 1,706,462 | 60 | 37 (59%) | 6 |
| Exact phrases, title + abstract | 5,718 | 22 | 20 (32%) | 18 |
| **Exact phrases, with AI re-sorting** | 5,718 | 22 | 20 | **20** |
| Plain question, all text | 48,633 | 12 | 10 | 6 |
| **Search by meaning, plain question** | 50 (the limit) | - | 4 | 15 |
| Two groups of narrow tags | 156 | - | - | 9 |
| OpenAlex topic label only | 63,919 | - | - | 5 |

- **On the easy topic of Stage 1, keywords found 96%. Here they found 51%.** The authors use many other names ("appreciation", "robots", "persuasiveness"), and 11 of the 63 have no abstract.
- **Search by meaning is good for a first page, not for collecting.** Even 15 searches (other wordings, and split by year), 600 papers in total, found only 23 of the 63. It shared only 2 good papers with the first page from keywords.
- **It also depends on the wording.** Three wordings of the question and one good paper's abstract gave 12 to 20 good papers in the first 20.
- **DOAJ was weak here.** Its best first page had 6 good papers of 12. The plain question gave 0 results.

**Test 2: following references**

- **Did:** took good papers as a start, and collected all papers they cite and all papers that cite them. One step only.
- **Found:**

| Start | On-topic papers before → after (of 63) | Extra papers |
|---|---|---|
| Best case: all 32 that keywords found | 32 → **57 (90%)** | 6,685 |
| **Real use: 44 papers marked as good on three first pages** | 9 → **50 (79%)** | 6,227 |
| Same, without the one review among them | 9 → 46 (73%) | 4,552 |
| Nobody marks anything: first 20 title results | 4 → 46 (73%) | 6,018 |

- **Both directions are needed.** In real use, backward alone added 27 and forward alone added 28.
- **How many starting papers?** On average 3 papers reached 21 of the 63, 10 reached 21, and 20 reached 43 (from 30 to 49 in five tries).
- **On the easy topic it added nothing:** 44 of 46 before, and 44 after.
- **Sorting by links works.** Of the 20 most linked papers, 14 were good. Of 40 random papers from the keyword results, only 1 or 2 were.
- **What do you get for the same amount of reading?**

| What we collect | Papers | Of the 63 on topic |
|---|---|---|
| First 1,000 of the wide keyword search | 1,000 | 20 (32%) |
| Keywords and meaning together, no references | 929 | 25 (40%) |
| **200 exact phrases + 200 title + 50 meaning + 200 most linked** | **585** | **37 (59%)** |
| The same with 300 of each | 857 | 41 (65%) |

- "Most linked" here joins two counts: direct links, and how often papers are cited together. Joined was a little better than either alone. It costs no extra searches.

**Test 3: missing abstracts**

- **Found:** 37% of all English journal papers in OpenAlex have no abstract. For 2023 to 2026 it is 18%.

| Papers from 2015 to 2026 | No abstract, open papers | No abstract, closed papers |
|---|---|---|
| **Elsevier** | 46% | **100%** |
| **Springer Nature** | 20% | **88%** |
| Wiley | 3% | 13% |
| SAGE | 3% | 12% |
| Taylor & Francis | 2% | 6% |

- **It hits our field hard.** Decision Support Systems 95%, Information & Management 93%, Computers in Human Behavior 90%. But MIS Quarterly 15%, and Journal of MIS 1%. (Papers from 2000 to 2026.)
- **It is hard to repair.** We looked at 14,765 papers without an abstract from five such Elsevier journals: 22% have an open copy, 1% are in PubMed, 0% in DOAJ.
- **They can still be found.** Of the 59 cited papers without an abstract, 58 have tags. References also reach them.

**Test 4: is DOAJ worth it?**

| | Exact phrases, algorithms | Remote work |
|---|---|---|
| Papers from DOAJ | 176 | 822 |
| Already in our OpenAlex keyword results | 150 (85%) | 685 (83%) |
| Not in OpenAlex at all | 7 (4%) | 54 (7%) |
| Of those, on topic (by title) | about 2 | about 5 to 7 |

- **DOAJ gave an abstract that OpenAlex did not have only once.** OpenAlex already marks which papers are in DOAJ.
- **For question 2.4:** the DOI alone matched 153 of 176 and 703 of 822. A clean title found 16 and 69 more.
- **Weak point:** I did not check these title matches by hand.

**Test 5: without a key, with a free key, with a paid plan**

| | No key | Free key | Paid |
|---|---|---|---|
| Free use each day | $0.10, shared by everyone on the same network | $1 | $20 for $5,000 a year. Or buy extra from $1 |
| Results we can page through | 10,000 | no limit | no limit |
| PDFs from OpenAlex | no | about 100 a day | more |
| Search by meaning | often refused | rationed | not rationed |
| **How we know** | tested, but the $0.10 and the PDFs are only read | read, not tested | read, not tested |

- **Works without a key:** single papers, reference lists, filters, search, AI re-sorting, counting by field. **Refused:** more than 10,000 results, and very long searches.
- **Search by meaning is not reliable.** Of 43 tries in 19 minutes, only 16 gave an answer. In the end it was paused completely.
- **Cost, my estimate:** about $0.05 for one project. So about 2 projects a day without a key, and about 20 with a free key. Following references is almost free (71 calls, under one cent).
- **OpenAlex's rules:** one app uses one key. Users may bring their own. The data may be used freely, also to earn money.
- **Weak point:** this server gets a much bigger free amount than a normal user. So I tested what is allowed, but not when the money runs out. I made no account, and did not use your email.

**Test 6: withdrawn papers, open papers, journal numbers**

- **Withdrawn:** I took 807 withdrawn papers from the Retraction Watch list, also very new ones. **All 802 that are in OpenAlex were marked.** In the older ones, only 48 of 196 had "RETRACTED" in the title. OpenAlex does not mark papers with an official *warning* (expression of concern).
  - **Weak point:** OpenAlex uses the same list, so we cannot see what both miss.
- **Open papers only:** we would lose 46 of the 63 on-topic papers. On the easy topic we would lose only 7 of 46. The open ones are newer (middle year 2018, against 2007). So open-only mostly loses **the older, basic papers**.
- **Journal numbers:** for the 63 papers, the journal's citation number and the paper's own citations go together only weakly (0.23, where 1 is perfect).

**Weak points of all our tests:** two topics. One AI (me) wrote the words and judged the papers. Some reworded questions for search by meaning were written after I had seen the good titles. I tried several mixes on the same topic, so 59% may be a little too good.

### Stage 2: What we take from all of this

**In short:** no single search is enough on a hard topic. We take a small mix: exact phrases, words in the title, and search by meaning for a good first page. You mark the good ones, and code follows their references once in both directions. That gave more on-topic papers from 585 papers than the first 1,000 results of a normal search. OpenAlex is our only source, because DOAJ added very little. Nothing is filtered by journal while we collect: every paper keeps its metadata, and you filter later. The biggest gap is not missing papers but **missing abstracts**, and it is worst for the big Elsevier journals in our field.

| Question | What we take | What we should experiment with |
|---|---|---|
| **2.1** | OpenAlex is complete enough to be our only source for now. Papers without an abstract stay, with a mark | Where else to get abstracts, such as Semantic Scholar. If a title and tags are enough to rank a paper (Stage 3). What a map loses without the text (Stage 4) |
| **2.2** | Both, but for different jobs: keywords collect, meaning helps the first page. The app must also work when search by meaning is down | Our own search by meaning on the collected papers (Stage 3) |
| **2.3** | One round of references, in both directions, sorted by links. Never alone | A second round. How many papers you must mark: 10, 20 or 40? More topics (Stage 12) |
| **2.4** | First the DOI, then title + year + first author. Unsure pairs are shown, not deleted. Still needed without DOAJ: for early and final versions, and for PDFs you upload | How often a title match is wrong: check 100 by hand (Stage 3) |
| **2.5** | Yes, it can. Closed papers stay in the list, and the map shows the share of open and closed papers | The same map with and without closed papers (Stage 12) |
| **2.6** | No. It is metadata on the paper, and you can filter by it later. It never removes or sorts papers on its own | Which Q1/Q2 list we may use, because OpenAlex has none (Stage 3). Better signs of quality from the paper itself: kind of study, number of people (Stages 3 and 6) |
| **2.7** | Use the mark in OpenAlex, and check again each time a project is opened | Adding the *warnings* from the Retraction Watch list |

#### Our rules for step 2

*This is step 2 of the 13 steps, and the start of step 3, in detail.*

| # | Who | What happens |
|---|---|---|
| 1 | 🔢 | Run the approved searches of Stage 1 in OpenAlex in three ways: **exact phrases** in title + abstract with AI re-sorting, words in the **title only**, and **search by meaning** with your plain question. The extra "against" search runs too. |
| 2 | 🔢 | Join the first pages (about 60 papers) and remove doubles. |
| 3 | 🧑 | You mark the good ones. **Aim for 20.** If you skip this, code starts from the first 20 title results. |
| 4 | 🔢 | Follow the references of the marked papers, **one step, backward and forward**. Sort by the number of links and by "cited together". |
| 5 | 🔢 | Collect about 200 from each list. That gives **about 600 papers for Stage 3 to rank**. **You do not go through these 600.** Stage 3 sorts them and finds where more papers add little. You see only that shorter list, and can still open the rest. This cut is about how well a paper fits, never about its journal. |
| 6 | 🔢 | Remove doubles: same DOI, or same clean title + year + first author. Keep the record with an abstract. An early version and the final version become one paper with two links. Unsure pairs are shown to you. |
| 7 | 🔢 | **Save the metadata of every paper:** journal, publisher, year, type, language, authors, universities, countries, citations, topic, open or closed, and the journal ranking when we have a list for it. Mark papers with no abstract. **No journal filter here. You filter later.** Withdrawn papers go to the list "Left out because...". |
| 8 | 🔢 | Show what came from where, and how many papers have no abstract. If references added almost nothing new, say so: the keywords were probably good enough. |
| 9 | 🔢 | Save every search, the date and the results. If search by meaning is down, go on without it and say it. |

**AI calls:** none of our own. The re-sorting and the search by meaning run at OpenAlex.

### Stage 2: Decision

**Final decision (confirmed by you, 2026-12-22, with your changes):**

| # | Choice | Decision | Your answer |
|---|---|---|---|
| **2-A** | How do we collect papers? | The 9 rules above: exact phrases, title keywords and search by meaning, then you mark about 20 good papers, then one round of references. About 600 papers go to Stage 3, not to you | **Yes** |
| **2-B** | Do we search DOAJ too? | No. OpenAlex only | **Yes, changed by you:** removed, not even as a switch |
| **2-C** | Which OpenAlex plan? | A free key for the app, and users may add their own. No paid plan for now | **Yes** |
| **2-D** | What about papers with no abstract, or closed papers? | Keep them, mark them, and show their share on the map. You can upload the PDF | **Yes** |
| **2-E** | Do we use journal rankings (Q1, Q2)? | No filter while collecting. Ranking, publisher and the rest are saved as metadata, and you filter later | **Yes, changed by you** |
| **2-F** | What about withdrawn papers? | Leave them out, in a list you can see. Check again when a project is opened | **Yes** |

**Your words (2026-12-22):**
> "I don't think filters, we want filters like whatever paper is extracted. I just want it to have the metadata of the journal ranking, the publisher, and the other metadata. We can filter it out later using that metadata. So I think that is a better idea. So yeah, and I think we should remove Doge from our search base. We can work with OpenAlex. And yeah, for no abstract papers, you can, yes, you can include them, but mark them as well for the author."

> "Approve with my changes"

*("Doge" is DOAJ.)*

**What this changes in our plan**
1. **Step 2 of the 13 steps now uses OpenAlex only.** The 13 steps stay as they are.
2. **Stage 1 suggested title keywords on DOAJ** in "What we take from the second test". That is removed. The search by meaning stays.
3. **You mark good papers once before the references are followed.** Stage 1 had this as an optional round for new keywords (rule 7). It can be the same click.
4. **Every paper carries its metadata from the start.** OpenAlex gives all of it except Q1/Q2. It only has a citation number for each journal. Stage 3 checks which ranking list we may use (ASK-08), and what a filter does with papers that have no ranking (ASK-09).
5. **A free key needs an account.** I will not make one. You would make it yourself, when we start to build.

**How sure we are**
- **Fairly sure:** abstracts are missing for closed Elsevier and most closed Springer Nature papers · references help on hard topics and must not be used alone · journal rank is not a sign of quality · DOI alone is not enough to find doubles.
- **Less sure:** the numbers 20, 200 and 600. They come from one hard topic · that we lose little without DOAJ. In other fields, countries or languages it may matter more · the cost of one project.
- **Not known:** how a free key behaves in real use · how much a map changes without closed papers · if withdrawn papers are missed by both OpenAlex and Retraction Watch.

**What we could not read**
- **SnowBallSLR (2026), Finding evidence on complex questions (2005):** you allowed the sites, but ScienceDirect and BMJ refuse automated readers. For the TARCiS rules I found a free copy.
- **Quality of surgery trials (2013):** behind a paywall, only the summary.
- **[Finding withdrawn papers in health databases](https://doi.org/10.48448/7r8h-0005) (2025):** only the long summary exists.
- **[Closed papers and clinical reviews](https://doi.org/10.5281/zenodo.23349989) (2026):** the full answer is on another website. The public file has three sentences.
- **[Eight tools for double records](https://doi.org/10.1017/rsm.2026.10100) (2026):** found late, not read. It matters for 2.4.
- **[Citation tracking, an overview of studies](https://doi.org/10.1002/jrsm.1635) (2023):** not read. TARCiS is built on it.
- **Not finished:** search by meaning split by year on the remote work topic, because OpenAlex paused the service.
- The code of citationchaser and ASySD was read, not run. Of pyalex I read the guide and parts of the code.

**Code licences:** [pyalex](https://github.com/J535D165/pyalex) (MIT) · [citationchaser](https://github.com/nealhaddaway/citationchaser) and [ASySD](https://github.com/camaradesuk/ASySD) (GPL-3: we may use the idea, but copying the code brings duties) · BibliZap and the Retraction Watch list: licence not checked yet

---

## Stage 3: Ranking the papers and deciding which ones to show

**Main topic:** sorting. How do we put the best papers on top, how many do you see, and what happens to the rest?

### Stage 3: Research questions

*Full text and searches: [RESEARCH.md, Stage 3](RESEARCH.md#stage-3-ranking-the-papers-and-deciding-which-ones-to-show)*

- **3.1** Which small embedding model compares a question with abstracts best? *(An embedding model turns a text into numbers, so code can measure how alike two texts are.)*
- **3.2** Which signals go into the ranking, and how are they combined?
- **3.3** What are good pass criteria, and can checking the title and abstract be automated?
- **3.4** How can the cut-off be calculated from the scores themselves?
- **3.5** When can we stop? Which stopping rules work, and what are good lowest and highest limits?
- **3.6** How is "nothing new" (saturation) measured in qualitative research, and can we use it?
- **3.7** How do we estimate how many good papers we missed?
- **3.8** How do we keep papers that disagree from ending up at the bottom?
- **3.9** What should each paper show, so that you can choose well?

### Stage 3: Findings from the papers

**3.1 Embedding models**

- **[SciRepEval](https://arxiv.org/abs/2211.13308) (2023) 🟨**
  - **Did:** compared models for research papers on 24 tasks. SPECTER2 comes from this work.
  - **Found:** models trained on research papers do better on average. Different kinds of tasks need different versions of the numbers.
  - **Weak point:** the authors say papers with only a title may do worse.
- **[Neural rankers for screening](https://arxiv.org/abs/2212.09017) (2022) 🟨**
  - **Did:** sorted papers for medical reviews with language models.
  - **Found:** models that were not trained for the task sorted badly. Title and abstract together were clearly better than the title alone.
  - **Weak point:** medicine only, and older models.
- **[Learning from the reviewer's marks](https://arxiv.org/abs/2407.00635) (2024) 🟨** and its [code](https://github.com/ielab/dense-screening-feedback) 🟥
  - **Did:** changed the question's numbers each time the reviewer marked a paper.
  - **Found:** as good as special methods, or better, and the model needs no new training.

**3.2 Which signals**

- **[How four search engines sort](https://doi.org/10.3390/fi11090202) (2019) 🟨**
  - **Found:** Google Scholar and Microsoft Academic were driven mostly by the number of citations. Scopus was not.
- **[Joining several ranked lists](https://arxiv.org/abs/2309.05238) (2023) 🟨**
  - **Found:** joining lists from different questions sorted better than one list.
- **[ASReview](https://arxiv.org/abs/2006.12166) (2020) 🟨 and its [code](https://github.com/asreview/asreview) 🟨**
  - **Did:** a free tool that learns from each paper you mark, and sorts again.
  - **Found:** on four finished reviews, 95% of the good papers were found after reading 8% to 33% of the list. It leaves out authors and citations on purpose, so that famous names do not win.
  - **Weak point:** tested by its makers.

**3.3 Pass criteria, and AI that checks papers**

- **[Four free AI models](https://doi.org/10.1186/s13643-024-02575-4) (2024) 🟨**
  - **Found:** they kept 82% to 98% of the good papers, but threw away only 19% to 75% of the bad ones. Small changes in the instructions changed the result a lot.
- **[GPT in three steps](https://doi.org/10.2196/52758) (2024) 🟨**
  - **Did:** two sets, 1,381 and 3,146 papers.
  - **Found:** GPT-4 kept 81% and 88% of the good papers. People kept 78% to 100%.
- **[Groups of AI models](https://arxiv.org/abs/2411.02451) (2025) 🟨**
  - **Did:** a test on 800 papers, then 119,691 papers.
  - **Found:** the best groups missed nothing, but then more than half of what they kept was still wrong.
  - **Weak point:** papers without an abstract (6.7%) were left out.
- **[AI without training](https://arxiv.org/abs/2401.06320) (2024) 🟨**
  - **Found:** it works better when the pass mark is first set on a few known papers.

**3.4 A cut-off from the scores**

- **[Where to cut a list](https://arxiv.org/abs/2404.18185) (2024) 🟨**
  - **Did:** compared 8 ways to cut a ranked list.
  - **Found:** clever cut-offs were not clearly better than simple ones. A fixed number came close.
- **[Choppy](https://arxiv.org/abs/2004.13012) (2020) 🟨**
  - **Found:** a model can learn where to cut.
  - **Weak point:** it needs many examples to train on. We have none.
- **[Where to stop reading a ranked list](https://doi.org/10.1145/1571941.1572031) (2009) 🟥**
  - **Did:** guesses from the shape of the scores where the good papers end.

**3.5 Stopping rules**

- **[Do stopping rules work?](https://pmc.ncbi.nlm.nih.gov/articles/PMC12825451/) (2026) ✅ and its [code](https://github.com/destiny-evidence/stopping-methods) 🟨**
  - **Did:** tested 15 rules on 81 sets of papers.
  - **Found:** almost all fail. "Stop after some misses in a row" found on average only about 35% of the good papers, and anything from 0% to 100%. Only one statistical rule never stopped too early, but it stops late.
  - **Weak point:** useful mostly for lists of more than 1,000 papers.
- **[The statistical rule](https://doi.org/10.1186/s13643-020-01521-4) (2020) ✅**
  - **Did:** keeps calculating the chance that too many good papers are still unseen. 21 sets of papers.
  - **Found:** it missed its goal in only 1% of the tries, and saved 17% of the reading on average.
- **[SAFE](https://doi.org/10.1186/s13643-024-02502-7) (2024) 🟨**
  - **Did:** 26 experts looked at a practical rule.
  - **Found:** stop only when four things are true together: all your key papers were found, at least 10% was read, at least twice the expected number of good papers was read, and for example the last 50 had nothing good. Then look again with another model.
  - **Weak point:** for very big lists. The authors say it may not suit a list of 500.
- **[Rules of thumb](https://arxiv.org/abs/2106.09871) (2021) 🟨 and [Point processes](https://arxiv.org/abs/2311.08597) (2023) 🟨**
  - **Did:** two more calculated rules, made for very big lists.

**3.6 Nothing new (saturation)**

- **[A simple way to measure saturation](https://doi.org/10.1371/journal.pone.0232076) (2020) ✅**
  - **Did:** three sets of interviews. Count the themes in the first 4, then see how many new ones the next 2 or 3 bring.
  - **Found:** at 5% or less new, 6 to 7 interviews had 78% to 83% of all themes. A more varied set needed 8 to 12, and had only 62% to 71%.
  - **Weak point:** interviews, not papers. "Little new" does not mean "everything found".
- **[Saturation with AI](https://arxiv.org/abs/2401.03239) (2024) 🟨**
  - **Did:** compared how fast all codes grow with how fast new codes grow.
  - **Weak point:** only two sets, and an early version.

**3.7 How many did we miss?**

- **[Capture-recapture](https://doi.org/10.1136/bmj.313.7053.342) (1996) ✅**
  - **Did:** if two separate searches find many of the same papers, few are missing.
  - **Found:** in their case about 160 papers existed, and 2 were missing.
  - **Weak point:** the number is too low when the two searches are alike.

**3.8 Papers that disagree**

- **[Fair ranking of viewpoints](https://arxiv.org/abs/2010.14531) (2021) 🟨**
  - **Did:** tested ways to measure if one viewpoint is pushed down in a list.
  - **Found:** it can be measured.
  - **Weak point:** made-up lists. It measures the problem, it does not solve it.

**3.9 What to show for each paper**

- **[Why and How](https://arxiv.org/abs/2305.17034) (2023) 🟨 and [Three levels of detail](https://arxiv.org/abs/2306.05809) (2023) 🟨**
  - **Did:** 12 and 14 people tried a tool that explains why it suggests a paper.
  - **Found:** a short reason helps. More detail should open only when you ask, because some people find it too technical.
  - **Weak point:** very few people, and the same team made the tool.

#### Our own tests (2026-12-22)

- **Topics:** "Do people trust advice from algorithms?" (hard) and "Does remote work affect productivity?" (easy).
- **Lists:** built with the Stage 2 rules: 578 and 452 papers. After joining copies with the same title, and without the 20 marked papers, 548 and 419 are left to sort.
- **How we judged:** I (an AI) marked every paper **before** I saw any sorting: fits the question, close, or no. 210 of 548 (38%) and 233 of 419 (56%) fit. As a second check, we count papers cited by a review on the topic. Those reviews were kept out of the lists.

**Test 1: ways to sort**

*Good papers in the first 20, 50 and 100.*

| Sorted by | Hard topic | Easy topic |
|---|---|---|
| No sorting (chance) | 8 · 19 · 38 | 11 · 28 · 56 |
| Times cited | 1 · 5 · 19 | 1 · 9 · 22 |
| Newest first | 10 · 23 · 43 | 15 · 38 · 71 |
| Links to the 20 marked papers | 6 · 20 · 37 | 11 · 20 · 38 |
| OpenAlex's own order, three searches joined | 17 · 39 · 66 | 20 · 47 · 93 |
| Like the question (BGE small) | 15 · 35 · 65 | 19 · 43 · 82 |
| Like the 20 marked papers (BGE small) | 18 · 39 · 73 | 19 · 47 · 80 |
| A checking model that reads question and paper together (MiniLM) | 13 · 26 · 50 | 20 · 44 · 74 |
| The same, a bigger one (BGE reranker) | 10 · 29 · 45 | 18 · 43 · 75 |
| **Mix: OpenAlex's order + like the marked papers** | **19 · 44 · 75** | **20 · 49 · 94** |

- **The mix was best or nearly best on both topics.** Each way alone was weak on one of them.
- **Sorting by citations is worse than chance.** It brings up famous papers on other subjects.
- **The model hardly matters.** We tried six small free ones in the same mix:

| Model in the mix | Hard, first 100 | Easy, first 100 | Time for 568 papers |
|---|---|---|---|
| MiniLM | 77 | 91 | 20 s |
| **BGE small** | 75 | 94 | 39 s |
| E5 small | 73 | 92 | 42 s |
| BGE base | 72 | 92 | 147 s |
| SPECTER2 (made for papers) | 78 | 89 | 175 s |
| SciNCL (made for papers) | 81 | 89 | 138 s |

- *(The time is for three versions of each text, without a graphics card, and with other work running. So it is only a rough guide.)*
- **How many papers must you mark?** For sorting, 3, 5, 10 or 20 gave about the same on average (74 on the hard topic, 92 on the easy one). With few marks, bad luck costs more: the worst try was 61 with 3 marks, and 67 with 20.
- **Sorting again after every 10 papers did not help** on lists of this size.
- **Papers cited by the review come up slowly.** The first 100 of the mix had only 10 of 31 and 6 of 14. Links bring them up faster: 16 of 31 on the hard topic, but with many papers that do not fit.

**Test 2: papers without an abstract**

- **Did:** hid the abstract of a third of the papers that have one, and sorted again (BGE small).

| Good papers with a hidden abstract, in the first 100 | Hard topic (43) | Easy topic (64) |
|---|---|---|
| With the abstract | 13 | 29 |
| Title only | 6 | 12 |
| **Title + OpenAlex tags** | 8 | 23 |

- **Papers that really have no abstract:** with title + tags, 23 of 64 good ones (36%) and 12 of 32 (38%) reach the first 100. Good papers with an abstract: 35% and 41%. So they are not pushed down much. All of them have tags.

**Test 3: where to stop**

*The mix with BGE small. "Missed" is how many of the good papers you would not see.*

| Rule | Hard topic: stops at, missed | Easy topic: stops at, missed |
|---|---|---|
| 5 misses in a row | 91, missed 68% | 242, missed 21% |
| 10 misses in a row | 360, missed 13% | 349, missed 4% |
| 20 misses in a row | 453, missed 6% | 359, missed 4% |
| Statistical rule: 95% sure to have 95% | 510, missed 1% | 365, missed 3% |
| Statistical rule: 95% sure to have 80% | 395, missed 10% | 315, missed 7% |
| "Nothing new": at most 5% new tags, two times | 160, missed 48% | 130, missed 49% |
| From the scores: like the weakest quarter of your marked papers | 103, missed 63% | 152, missed 42% |
| From the scores: two groups | 326, missed 16% | 297, missed 9% |

- **No rule is both short and complete.** To see 80% of the good papers you must go through about 300 of 548, and 244 of 419.
- **Cut-offs from the scores jump around.** A looser one, like the weakest tenth of your marked papers, stopped at 133 with BGE small and at 300 with E5 small.
- **But you do not need every paper to see the subjects.** I counted the OpenAlex tags that at least 3 good papers share. How many of them appear among the good papers above the cut?

| Papers you see | Hard topic: good papers · tags | Easy topic: good papers · tags |
|---|---|---|
| 50 | 44 · 80% | 49 · 72% |
| 100 | 75 · 93% | 94 · 89% |
| **150** | 104 · 100% | 133 · 97% |

  - **Weak point:** tags are rough. They are not the main themes. Only Stage 7 can show if a theme is lost.
- **A narrow topic, simulated:** we kept only 30 or 60 of the good papers on the hard topic. Pages of 25, at least 50 papers, and stop when fewer than a quarter of a page fits: you see about 51 and 82 papers, and find 13 and 30 good ones.

**Test 4: how many are missing?**

- **Capture-recapture does not work here.** On the easy topic, two searches said 195 good papers exist, but we already had 253. Other pairs said 368 to 763. On the hard topic, from 244 to 1,301.
- **Checking 20 random papers from the rest works a little.** After 200 papers on the hard topic, 82 good ones were left. Such a check would mostly say something between 35 and 139.

**Test 5: papers that disagree**

- **Did:** on the easy topic, I marked by abstract 17 papers that find lower productivity, 16 mixed ones, and 32 that find higher productivity.
- **Found:** they are **not** at the bottom.

| The mix with BGE small | Lower (17) | Mixed (16) | Higher (32) |
|---|---|---|---|
| Average place (0 = top, 100 = bottom) | 37 | 30 | 32 |
| In the first 100 | 8 | 7 | 15 |

- **The real problem is earlier: they were never collected.** The extra "against" search from Stage 1 (words fixed before I saw results) gave in its first 50 results:
  - **Hard topic:** 35 papers we did not have. About 31 fit, and about 20 are about people trusting a computer too much.
  - **Easy topic:** 30 papers we did not have. About 25 fit, and 5 clearly find lower productivity.
- **When we only sort them with the rest, they get lost.** Of the 20 on the hard topic, only 3 would reach the first 100, and 7 the first 150.

**Test 6: kept places on every page**

- **Did:** each page of 25 gets 20 papers from the mix, 3 of the most linked, and 2 from the "against" search.

| First 150 papers | Hard, mix only | Hard, with kept places | Easy, mix only | Easy, with kept places |
|---|---|---|---|---|
| Good papers | 104 | 103 | 133 | 130 |
| Cited by the review | 16 of 31 | 20 of 31 | 9 of 14 | 8 of 14 |
| New "against" papers | 0 | 9 of 20 | - | - |
| Papers that find lower productivity | - | - | 10 | 11 |

- **It costs almost nothing, and helps the hard topic.** On the easy topic it changes very little.
- **What the 150 are:** hard topic: 103 fit, 35 are close, 12 do not fit. Easy topic: 130, 17 and 3.

**Test 7: 100 title matches by hand**

- **Did:** took 100 random pairs with the same clean title, from 6,000 papers.
- **Found:** 64 pairs share an author's name, and all 64 look like the same work. 36 share no name: about 33 of those are **different** works, mostly with short titles such as "Telework".
- **So the title alone is wrong in about 1 of 3. Title + one shared author was never wrong, and missed about 3 pairs.** In our own two lists, 16 of 18 joined titles share an author.
- **Weak point:** these came from wide searches with many short titles, so this is a hard test. I judged from titles, authors, years and kinds of paper, not from the papers themselves.

**Test 8: journal lists**

| List | May we use it? | What it gives |
|---|---|---|
| **SCImago (Q1 to Q4)** | **Not safely.** The site refuses automated readers. Search results say non-commercial use only | Q1 to Q4 |
| **[Finland's Publication Forum](https://julkaisufoorumi.fi/en) (JUFO)** | **Yes.** Free to use if we name it (CC BY 4.0), except parts that come from others | Levels 0 to 3, through a free service without a key |
| **[Norwegian register](https://kanalregister.hkdir.no/)** | **Yes** (CC BY 4.0) | Levels 0 to 2. JUFO shows it too |

- **Experts choose these levels. They are not Q1 to Q4.** Level 3 is the highest.
- **Many good papers have no level at all:**

| Good papers | Hard topic (230) | Easy topic (253) |
|---|---|---|
| Level 3 or 2 | 75 | 36 |
| Level 1 | 53 | 50 |
| Level 0 | 4 | 19 |
| Journal not in the list, or no level | 28 | 81 |
| No journal: book, thesis, report, early version, conference | 70 | 67 |

- **A filter "level 2 and 3 only" would leave 75 of 230, and 36 of 253.**
- **Kind of study:** OpenAlex has a field for it. It was filled for 18 of 230 and 147 of 253 good papers. So it helps on some topics only.

**Test 9: a stopping rule that adapts to the topic** *(added after your question about fixed numbers)*

- **Did:** the app remembers your best page, the one where the most papers fit. It suggests stopping when a page has less than half as many. We tried it on the full recipe, with fixed kept places (3 and 2) and with places that change. A source gets one place more when its papers fit at least as well as the main list, and one less when they fit worse.
- **Found** (BGE small):

| Topic, and kept places | Papers you see | Good papers found | Good in the first 150 |
|---|---|---|---|
| Hard, fixed places | 325 | 193 | 103 |
| **Hard, changing places** | 259 | 170 | 109 |
| Easy, fixed places | 300 | 218 | 130 |
| **Easy, changing places** | 271 | 213 | 134 |

- *(The lists have 210 and 233 good papers, plus the new ones from the "against" search. The found numbers include both.)*
- **It follows the topic.** We also made small topics by removing good papers (the mix only, 100 tries each). With 30 good papers left, you see 62 to 68 papers on average, and find 15 to 22 of the 30.
- **Changing places were better:** more good papers in the first 150 on both topics. Links lost places, and the "against" search won some.
- **Weak point:** on the hard topic the stop moves with the model: 221 to 259 papers. On these two big topics the rule stops far beyond 150.

**Weak points of all our tests:** two topics, both in English. One AI (me) chose the 20 marked papers and judged all the others, from the title and the start of the abstract. No person checked it. I picked the mix and the page rule on the same two topics, so real results may be a little worse.

### Stage 3: What we take from all of this

**In short:** a simple mix sorts best: OpenAlex's own order, joined with "how much is this like the papers you marked". Citations, year and journal do not sort anything. In Stage 2 you already looked at about 60 papers and marked about 20. Now you see pages of 25. **The topic decides how many:** the app suggests stopping when a page has less than half as many good papers as your best page. The fixed numbers stay as a guide: no stop before 50 papers, and a pause at 150 where you choose. On each page, a few places are kept for well-linked papers and for papers that may disagree. You decide what stays. This is enough to see the subjects of a topic, but **it is not every good paper**. In our tests, about half of the good papers were still below the first 150. The app must say this openly.

| Question | What we take | What we should experiment with |
|---|---|---|
| **3.1** | BGE small: free, fast, and as good as bigger ones. It must be easy to swap | The same model for finding passages (Stage 5). More topics (Stage 12) |
| **3.2** | Two signals with equal weight: OpenAlex's order, and likeness to your marked papers. Links only get kept places. Never citations, year or journal | Other weights, on new topics (Stage 12) |
| **3.3** | Three simple questions, and you answer them. No AI checking for now: it changes too much with small changes, and costs calls | If one AI check of the title and abstract saves you work (Stage 11) |
| **3.4** | Do not cut by the scores: they jump around. Cut by how many papers on a page fit, compared with your own best page | Is "half" the right share? (Stage 12) |
| **3.5** | The adaptive rule leads. 50 is the lowest, and 150 is a pause, not an end. You can always stop or go on | If 150 papers give the same main themes as 300 (Stage 7) |
| **3.6** | Not as a stopping rule here: it stops while half of the good papers are unseen | "No new themes" with real themes (Stage 7) |
| **3.7** | No exact number. If you want, 20 random papers from the rest give a rough idea | - |
| **3.8** | Collect them with the "against" search, and keep places on each page: 2 at the start, never fewer than 1 | If the map shows both sides fairly (Stages 6 and 12) |
| **3.9** | A short card with one line "why you see this". More detail only when you click | A test with real users (Stage 12) |

#### Our rules for step 3

*This is step 3 of the 13 steps in detail. It starts with the list of about 600 papers from Stage 2.*

| # | Who | What happens |
|---|---|---|
| 1 | 🔢 | Join doubles: same DOI, or same clean title **and at least one shared author name**. Same title without a shared author: shown as "maybe the same", never joined. |
| 2 | 🔢 | Turn every paper into numbers with BGE small: title + abstract. No abstract: title + tags. |
| 3 | 🔢 | Make two lists: OpenAlex's own order, and likeness to your marked papers. Join them into one. If OpenAlex's order is missing, use the second list alone. If you marked nothing, use the first 20 title results as marks. |
| 4 | 🔢 | Build pages of 25. **Page 1: 20 from the mix, 3 of the most linked, 2 from the "against" search.** After each page the last two change: one place more for a source that fits at least as well as the mix, one less if it fits worse (never under 1, never over 6). |
| 5 | 🔢 | Each paper shows: title, authors, year, journal, publisher, kind of paper, open or closed, "no abstract", journal level, the start of the abstract, and one line **"why you see this"** (for example "like 3 papers you marked"). |
| 6 | 🧑 | You go through the page and take away what does not fit. The rest stays. **Three questions help:** Is it about my question? Is it a study or a theory, and not just an opinion? Is it the right group or place, if my question names one? |
| 7 | 🔢 | **Adaptive rule:** from 50 papers on, compare the last page with your best page. If it has less than half as many papers you kept, suggest stopping. **At 150, pause** and show how the last pages went. You choose: go on or stop. |
| 8 | 🔢 | Say it openly: "You saw 150 of 548. On the last page 16 of 25 still fit, so more good papers are probably below." Buttons: **show 25 more**, **check 20 random ones**, **go on**. |
| 9 | 🧑 | You say "go on". Only the papers you kept go to Stage 4. |
| 10 | 🔢 | Save the order, your choices and the rest of the list. Nothing is deleted. |

**AI calls:** none. The small model runs on our own computer.

#### Every fixed number that is left

*All of them are settings in one place, not hidden in the code. You can change each one.*

| Number | What it does | Can the topic change it? |
|---|---|---|
| 50 papers | The app does not suggest stopping before this | No, but you can stop any time |
| 150 papers | The app pauses and asks you | No, but you can go on |
| "Half of your best page" | When the app suggests stopping | Yes: it compares with your own page |
| 3 and 2 kept places, from 1 to 6 | Start of the kept places | Yes: they change after each page |
| 25 papers | Size of a page | No |
| About 20 marks, about 200 from each search (Stage 2) | How much we collect | Not yet. To test in Stage 12 |

### Stage 3: Decision

**Final decision (confirmed by you, 2026-12-22, with your changes):**

| # | Choice | Decision | Your answer |
|---|---|---|---|
| **3-A** | How do we sort? | OpenAlex's order + likeness to your marked papers, with BGE small. Never by citations, year or journal | **Yes** |
| **3-B** | How many papers do you see? | The adaptive rule decides. The fixed numbers stay as a guide: 50 is the lowest, 150 is a pause | **Yes, changed by you:** more weight on the adaptive rule, keep the fixed numbers too |
| **3-C** | Do we keep places for linked papers and for papers that may disagree? | Yes: 3 and 2 on the first page, then they change with what you keep | **Yes** |
| **3-D** | Who decides what stays? | You. A paper stays unless you take it away. No AI checking for now | **Yes** |
| **3-E** | Which journal list? | The Finnish and Norwegian levels, as metadata. No Q1/Q2 from SCImago. Papers without a level are marked "no level known". A filter first tells you how many papers it would hide, and shows papers without a level as their own group | **Yes** |
| **3-F** | How do we join doubles? | Same DOI, or same title + a shared author. This makes the Stage 2 rule (title + year + first author) a little looser, because early and final versions have different years | **Yes** |

**Your words (2026-12-22):**
> "are there any hard coded values?like values of papers that a human sees or anything like that coz thats not good"

> "keep the fixed numbers as well, but yeah more attention to adaptive rule"

> "Approve Stage 3"

**What this changes in our plan**
1. **The filter shows levels 0 to 3, not Q1 and Q2.** That answers ASK-08 (which list) and ASK-09 (papers without a ranking).
2. **The "against" search of Stage 1 becomes important.** It feeds 2 places on every page.
3. **Marking 20 papers stays (2-A).** For sorting alone, 5 would be nearly enough. The 20 are needed to follow references well.
4. **Stage 4 reads about 70 to 170 papers** if you stop by 150: the 20 you marked and what you kept. On a big topic, if you go on, it can be close to 300. Stage 4 must plan for that.

**How sure we are**
- **Fairly sure:** sorting by citations is bad · the mix is better than one signal alone · the choice of small model matters little · simple stopping rules are not safe · the title alone is not enough to find doubles.
- **Less sure:** the numbers 25, 50, 150 and "half", and the changing places. They come from two topics · the kept places: they helped the hard topic, not the easy one · title + tags for papers without an abstract.
- **Not known:** if a main theme is lost below 150 · if a person would mark the papers as I did · how it works for other fields and languages · how long a page takes you.

**What we could not read**
- **SCImago:** the site refuses automated readers. What I say about its rules comes from search results.
- **[Where to stop reading a ranked list](https://doi.org/10.1145/1571941.1572031) (2009):** only the summary is free.
- **['Unsatisfactory Saturation'](https://doi.org/10.1177/1468794112446106) (2012):** the publisher refused.
- **[Boosting and capture-recapture](https://doi.org/10.1016/j.jclinepi.2011.03.008) (2011):** closed.
- **[CSMeD](https://arxiv.org/abs/2311.12474) (2023), a collection of 325 finished reviews:** only the summary. It could be useful for Stage 12.
- **Papers marked 🟨:** I read the method and the main results, not every page. Of the repos I read the guides, and did not run them.

**Code licences:** BGE small, BGE base, BGE reranker, E5 small and SciNCL (MIT) · MiniLM, SPECTER2 and ASReview (Apache-2.0) · the SPECTER2 part for questions shows no licence on its page · stopping-methods (AGPL-3: we may use the idea, but copying the code brings duties) · dense-screening-feedback: no licence file found

---

## Stage 4: Reading the papers and splitting them up

**Main topic:** reading. How do we get clean text out of a paper, know what is a finding and what is background, and cut it into passages that lead back to the right page?

### Stage 4: Research questions

*Full text and searches: [RESEARCH.md, Stage 4](RESEARCH.md#stage-4-reading-the-papers-and-splitting-them-up)*

- **4.1** Which tool reads research PDFs best, including two columns and tables?
- **4.2** How do we tell the Results from the Background, even when headings are unclear?
- **4.3** Which way of splitting works best on academic text, and with which passage size?
- **4.4** How do we give a passage its context back (title, section, the text around it)?
- **4.5** What do we lose when only the abstract can be read?
- **4.6** Is it worth reading figures and tables, or are the captions enough?

### Stage 4: Findings from the papers

**4.1 Reading PDFs**

- **[Ten PDF tools compared](https://arxiv.org/abs/2410.09871) (2024) 🟨**
  - **Did:** compared 10 tools on many kinds of documents.
  - **Found:** PyMuPDF and pypdfium were best in general. All simple tools were weaker on research papers and patents. Nougat, an AI reader, was better there.
  - **Weak point:** mostly PDFs made on a computer, not scans.
- **[Ten tools on arXiv papers](https://arxiv.org/abs/2303.09957) (2023) 🟨**
  - **Did:** compared 10 tools on 500,000 pages of research papers.
  - **Found:** GROBID was best (paragraphs 0.90, sections 0.74, where 1 is perfect). PyMuPDF got 0.51 for paragraphs. Tables were hard for all: the best got 0.47.
- **[Tables in PDFs](https://arxiv.org/abs/2511.16134) (2025) 🟨**
  - **Did:** compared tools for tables on 86,000 pages.
  - **Found:** Docling was strong (about 0.7 to 0.99), GROBID weak. Tables are still hard.

**4.2 Findings or background**

- **[A trained model for sentence types](https://doi.org/10.18653/v1/d19-1383) (2019) 🟨**
  - **Did:** trained a model to say what each sentence in an abstract does (background, method, result).
  - **Found:** 83 to 93 on three sets, where 100 is perfect. People agreed with each other in only 75% of the cases.
  - **Weak point:** only abstracts, not full papers.
- **[The same with a large AI](https://doi.org/10.18653/v1/2024.findings-emnlp.944) (2024) 🟨**
  - **Did:** let a large AI give one sentence more than one label.
  - **Weak point:** needs a large AI, and again only abstracts.

**4.3 Splitting**

- **[36 ways to split](https://arxiv.org/abs/2603.06976) (2026) 🟨**
  - **Did:** compared 36 ways in 6 fields, with 5 models.
  - **Found:** groups of whole paragraphs were best (0.459). A size that adapts came second (0.441). Cutting after a fixed number of letters was worst (under 0.244).
  - **Weak point:** an AI was the judge.
- **[Is splitting by meaning worth it?](https://arxiv.org/abs/2410.13070) (2024) 🟨**
  - **Found:** no. The gain is too small for the extra work.
- **[Passage size](https://arxiv.org/abs/2505.21700) (2025) 🟨**
  - **Found:** short passages (64 to 128 tokens) are good for short facts, long ones (512 to 1,024) for answers that are spread out. *(A token is a piece of a word.)*
  - **Weak point:** checked only by matching words.

**4.4 Giving context back**

- **[Reconstructing Context](https://arxiv.org/abs/2504.19754) (2025) 🟨**
  - **Did:** compared context written by an AI with "late chunking" (the model reads a long text first, and splits after).
  - **Found:** AI context helps, but needs about 20 GB on a graphics card. Late chunking was mixed, and much worse with one model (0.630 down to 0.503).
- **[Late chunking](https://arxiv.org/abs/2409.04701) (2024) 🟨**
  - **Weak point for us:** it needs a model that can read long texts. BGE small reads only 512 tokens.

**4.5 Abstract or full text**

- **[Do abstracts match the full report?](https://doi.org/10.1186/s12874-017-0459-5) (2017) 🟨**
  - **Did:** put together 17 studies about this.
  - **Found:** abstracts did not match the full report in 39% of the cases (middle value, from 4% to 78%). Serious differences: 19% (from 5% to 45%).
  - **Weak point:** medicine.
- **[Abstracts and full texts are different](https://doi.org/10.1186/1471-2105-11-492) (2010) 🟨**
  - **Found:** full texts have longer sentences and many more brackets. Many tools that work on abstracts work much worse on full texts.
  - **Weak point:** biology and medicine only.

**4.6 Figures and tables**

- **[CharXiv](https://arxiv.org/abs/2406.18521) (2024) 🟨**
  - **Did:** asked AI models hard questions about charts from research papers.
  - **Found:** the best AI was right in 47% of the cases, the best open one in 29%, people in 80%.
- **[Contextualized table extraction](https://arxiv.org/abs/2302.01451) (2023) 🟨**
  - **Did:** made a collection of 75,000 pages with 35,000 tables. Useful for a later test, no answer to our question.

#### Our own tests (2026-12-22)

- **Topics:** the two from Stage 3: "Do people trust advice from algorithms?" (hard) and "Does remote work affect productivity?" (easy).
- **Judge:** an AI (me) made every judgement by hand below. **No person checked it.**
- **Only tools that fit free hosting**, as you asked. We used Render's free plan as the measure: 512 MB of memory and a tenth of a processor. **BGE small is the only text model.**
- **You stopped the tests before all were done.** What is missing is listed under the decision.

**Test 1: how many papers can we read?** *(120 good papers for each topic)*

| | Hard topic | Easy topic |
|---|---|---|
| OpenAlex says there is an open copy | 76 | 74 |
| Has an abstract in OpenAlex | 87 | 107 |
| **Has an abstract, after asking Semantic Scholar, Europe PMC and Crossref too** | **101** | **110** |
| No open copy, only an abstract (OpenAlex alone) | 25 | 36 |
| No open copy and no abstract (OpenAlex alone) | 19 | 10 |
| The same, after asking the three others | 14 | 9 |

- **Semantic Scholar helps most with missing abstracts:** it gave 12 of the 46 that were missing. All three together gave 17.
- **They give almost no new full texts:** one possible copy for 90 papers without an open link.
- **"Open" does not mean "we can download it".** We really got 16 PDFs on the hard topic and 2 on the easy one. Many sites refuse automated readers, and many others were blocked in this test room. In a random sample of 40 open papers, 3 downloaded, 12 were refused, and 25 were not tried. **So the real share is not known.**
- **Europe PMC gives some papers as clean text with real headings**, so no PDF is needed. It said this for 12 of the 197 papers we asked about. It was slow: we opened 2, and some of the others gave no answer in time.

**Test 2: which tool reads best?** *(22 PDFs: one and two columns, a thesis, old scans. Plus a book of 307 pages.)*

| Tool | Reading order right (18 checks) | Words cut at the line end, per 10,000 | Memory | Time per paper |
|---|---|---|---|---|
| **Our own reader (rules on top of PyMuPDF)** | **18** | 0.2 | about 60 MB | 0.04 to 0.22 s |
| PyMuPDF | 17 | 67 | 60 MB | 0.1 to 0.25 s |
| pypdfium2 | 17 | 0 | 23 to 27 MB | 0.03 to 0.12 s |
| pypdf | 17 | 104 | 39 to 73 MB | 0.11 to 0.89 s |
| PyMuPDF4LLM | 16 | 0.5 | 341 to 426 MB | 2.4 to 10 s |
| Poppler | 10 | 0.1 | 18 MB | 0.01 to 0.4 s |
| pdfplumber | 3 | 90 (and it glues words together) | up to 239 MB | 1 to 3 s |

- **Under free-hosting limits:** our reader needs 1.4 to 1.6 s and 67 MB for a paper. PyMuPDF4LLM needed 87 s and 382 MB for one paper of 8 pages.
- **GROBID and Docling do not fit free hosting.** GROBID used 3.6 GB of memory after one paper. Docling was never run: the install alone is over 4 GB.
- **Headings:** our reader found 325 of the 337 headings that publishers put in their own PDFs (96%), 323 of them on the right page.
- **Weak point:** we made the rules while looking at these papers. On 12 papers it had not seen, the result looked good, but one had table cells as headings and its references were not separated. A thesis gave many false headings.
- **References:** they are taken out of the text as blocks, but not cut into single references. OpenAlex already has reference lists.
- **Text inside a figure sometimes ends up in a paragraph** ("80% 70% 60% ..."). This is not solved.
- **Old scans:** with hidden text they can be read, but the headings are poor. A scan that is only a picture gives nothing with any of these tools.
- **Tesseract (reads text from pictures) worked on 3 pages of such a scan:** about 2 s a page, 88 to 97 MB, readable text with small mistakes. Not tested under free-hosting limits.

**Test 3: findings, theory or background, without an AI**

- **Did:** I labelled 240 random sentences from 8 papers before any rule ran. Then the rules were fixed, and tried on 100 new sentences from 10 other papers. "Good" is a finding, the paper's own theory, or a limit.

| Way | First 240: good ones kept · kept ones that are good | 100 new ones: good ones kept · kept ones that are good |
|---|---|---|
| Use all text | 100% · 46% | 100% · 47% |
| Section heading only | 82% · 59% | 83% · 58% |
| Wording only ("we found", "we argue") | 96% · 64% | 87% · 54% |
| **Section + wording** | 89% · 76% | **74% · 65%** |
| Very careful: throw away only when both say no | 100% · 54% | 98% · 51% |
| BGE small, trained on 700 abstracts | 37% · 60% | not tried |

- **On new papers, the best rules lose 1 of 4 good sentences.** The exact label was right in 73% of the first set, and 60% of the new set.
- **The careful way is safe, but almost useless:** it takes away only 14% and 9% of the sentences.
- **Unclear headings:** in the first set, the kept sentences were good in 84% of the cases with a clear heading, and 58% with an unclear one. In the new set there was no such drop (14 of 23 and 21 of 31).
- **Theory papers were hardest.** They have few normal headings, and theory and background sound alike.

**Test 4: ways to split** *(28 papers, 40 questions written in other words than the paper uses)*

| Way | Makes sense alone (of 15, judged without knowing the way) | Right passage in the first 5 | In the first 10 | Ends in the middle of a sentence |
|---|---|---|---|---|
| Every 200 words, 40 words overlap | 0 | 18 of 40 | 25 of 40 | 90% |
| One paragraph, cut at 200 words | 6 | 15 | 21 | 12% |
| **Whole paragraphs, size from the paper** | **11** | **18** | **26** | **6%** |
| By meaning (BGE small) | 12 | 13 | 21 | 4% |

- **For finding a passage, the ways are close.** With 40 questions, these differences can be luck. **For reading a passage, whole paragraphs are clearly better than fixed cuts.**
- **Size:** the middle passage has 100 words, the longest 350. Each paper sets its own size.
- **Looking inside the right paper only**, the right passage was in the first 10 for 30 of 40.
- **So search by meaning alone misses about 1 of 3 passages.** That is work for Stage 5.

**Test 5: giving context back** *(same passages, same questions, BGE small)*

| What BGE reads | First 5 | First 10 |
|---|---|---|
| **The passage alone** | 18 of 40 | **26 of 40** |
| Title + passage | 19 | 19 |
| Title + section + passage | 19 | 23 |
| Title + section + sentence before + passage | 15 | 21 |
| Single sentences, then show the paragraph | 19 | 22 |

- **Adding context did not help to find passages, and may hurt.** All passages of one paper start to look alike.

**Test 6: does each passage lead back to its page?** *(2,010 passages)*

- **All have paper, section and page.** For 1,881 (94%) the first words were found on the kept page. 21 (1%) pointed to a wrong page. For 108 (5%) this simple check could not find the words.
- **233 passages (12%) end on a later page.** So we must keep the first **and** the last page.

**Test 7: abstract or full text** *(12 papers: I read the abstract, and parts of the results and discussion)*

- **The main result was in the abstract in all 12.** "No effect" results were often there too.
- **Limits were in none of the 12.** The words "limitation" and "threats" were never near the start, but are in all 12 full texts.
- **In 4 of the 12, something important was only in the full text:**
  - A link was weak (0.17), but the abstract only says "significant positive".
  - Home working was worse in general, but the text names an exception at one company.
  - The abstract says flexible work lowers performance. The text also says the effect is not significant.
  - Most developers (85%) showed no difference. The abstract only says it varies.

**Test 8: are captions enough?** *(23 figures and tables)*

- **The caption alone told the result in 0 of 23.** It only says what the figure is about.
- **The text of the paper told the main message in 21 of 23.**
- **In about half (11), some exact numbers were only in the figure or table.**
- **Tables:** PyMuPDF found all 6 tables on 4 pages, with the right cells. But it took up to 375 MB, which is close to the free limit.

**Test 9: how long does a project take?** *(reading, splitting and BGE small. Without download time.)*

| If all papers have a full text | 70 papers | 170 papers | 300 papers |
|---|---|---|---|
| This 4-core computer | about 2 min | about 4 min | about 7 min |
| Free hosting (a rough guess) | about 1 hour | about 2 hours | about 4 hours |

- **How we got this:** on this computer we ran 28 papers: 1.4 s each, with 80 passages on average. Under free-hosting limits we ran only 3 papers: 17, 16 and 47 s. The rest is multiplied. Free hosting could be half as long or one and a half times as long.
- **Memory was fine:** 190 to 230 MB under free-hosting limits.
- **We use a smaller file of the same BGE small.** It is about 3 times faster, and put the same passage first for 36 of 40 questions.

### Stage 4: What we take from all of this

**In short:** we read PDFs with our own small set of rules on top of a light tool. It fits free hosting, and heavy tools do not. We keep whole paragraphs together, and the paper sets the size. Every passage remembers its paper, section and pages. **We do not throw text away because a rule thinks it is background:** on new papers the rules lose 1 of 4 good sentences. They only add a label, and the AI decides later. Captions are never enough, but the text around a figure mostly is. A paper with only an abstract still helps, but its limits and exceptions are missing, so the app must say so.

| Question | What we take | What we should experiment with |
|---|---|---|
| **4.1** | Our own light reader. Europe PMC's clean text first, when it exists. Tesseract for scans that are only pictures | More papers it has not seen, and Tesseract under free limits (Stage 12) |
| **4.2** | Section + wording give a label: finding, theory, background, method, limit. A label never deletes anything | If the AI labels better while it reads the paper (Stage 6) |
| **4.3** | Whole paragraphs inside one section. The size comes from the paper | Searching by words and by meaning together (Stage 5) |
| **4.4** | BGE reads the passage alone. Title, section and the text around it are saved next to it, for you and for the AI | If the AI makes fewer mistakes with this context (Stage 6) |
| **4.5** | Use the abstract when there is nothing else, with a clear badge. Never say "this paper has no limits" from an abstract | If abstract-only papers pull the themes in a wrong direction (Stage 7) |
| **4.6** | The text that talks about a figure, plus its caption. No AI for pictures. Tables are read only when they are needed | Reading a table when a claim needs the exact number (Stage 6) |

#### Our rules for reading and splitting

*It starts with the papers you kept in Stage 3.*

| # | Who | What happens |
|---|---|---|
| 1 | 🔢 | For each paper, look for a free and legal copy: Europe PMC's clean text, then the open links from OpenAlex. If a site refuses, we do not try to get around it. |
| 2 | 🔢 | No abstract in OpenAlex: ask Semantic Scholar, Europe PMC and Crossref. |
| 3 | 🔢 | Give every paper a badge: **full text**, **abstract only**, or **nothing to read**, with the reason. |
| 4 | 🧑 | **Your part:** look at the list of papers without a full text. If you have a PDF, for example from your library, you can add it. You can also skip this. |
| 5 | 🔢 | Read the PDF: order, headings, pages. Take out page headers and references. Captions are kept apart. |
| 6 | 🔢 | A page without text is a scan: read it with Tesseract, and mark it "scan, may have mistakes". |
| 7 | 🔢 | Put whole paragraphs together, never across two sections, and never cut a sentence. |
| 8 | 🔢 | Save with each passage: paper, section, **first and last page**, its place in the paper, and its label. A click opens the source on that page. |
| 9 | 🔢 | BGE small turns each passage into numbers. Save the result at once, so that work is not lost when the free server sleeps. |
| 10 | 🔢 | Show what was skipped: "12 pages read, 3 tables not read". |

**AI calls:** none.

**What happens to papers we cannot read?** They stay in your project. With an abstract, they count as "abstract only". With nothing, they are shown in the list and never used as evidence.

#### Every fixed number that is left

| Number | What it does | Does it adapt to the paper? |
|---|---|---|
| Passage size | A passage is full at about the paper's own middle paragraph (three quarters of it is enough). The top is twice the middle one, or the paper's longest tenth | **Yes** |
| 350 words | No passage is longer, because BGE small reads at most 512 tokens | No. It comes from the model |
| 25 words | Shorter paragraphs do not count when we measure the middle one | No |
| Body text size and font | Everything is compared with this: headings are bigger or different, footnotes are smaller | **Yes**, measured in each paper |
| 5% bigger, 7% smaller | From when a line counts as a heading, or as small print | It compares with the paper's own size |
| 14 words | The longest heading line | No |
| 15% of the pages, at least 2 | A line that comes back this often at the edge is a page header | It follows the number of pages |
| Top 12% and bottom 10% of a page | Where we look for page headers | It follows the page size |
| 15% of the text on each side | From when a page counts as two columns | It follows the page |

*There are a few more small distances inside the reader, for example how close two pieces of a heading must be. All of them go into one settings file.*

### Stage 4: Decision

**Final decision (confirmed by you, 2026-12-22):**

| # | Choice | Decision | Your answer |
|---|---|---|---|
| **4-A** | Which tool reads the PDFs? | Our own light rules on top of PyMuPDF, and easy to swap. **Please note its licence (AGPL):** if people use the app online, its code must be open to them. If you want to keep the code closed later, we rebuild the rules on pypdfium2, which has a free licence | **Yes** |
| **4-B** | What do we do with background text? | Keep everything. The rules only add a label, and never delete | **Yes** |
| **4-C** | How do we split? | Whole paragraphs inside one section, with a size from the paper | **Yes** |
| **4-D** | How does a passage get its context? | Save title, section, pages and neighbours next to it. BGE reads the passage alone | **Yes** |
| **4-E** | Papers without a full text? | Keep them with a clear badge. You can add your own PDF. Papers with nothing to read are never evidence | **Yes** |
| **4-F** | Figures and tables? | No AI for pictures. Use the caption and the text about it. Read a table only when an exact number is needed | **Yes** |

**Your words (2026-12-22):**
> "just use tools which will also support deployemnt in free tier"

> "i think its gonna be BGE only"

> "Okay, stop this here and just tell me from whatever you have done, what is the finding, and just log things. You don't have to run full blown experiments."

> "Approve Stage 4"

**What this changes in our plan**
1. **GROBID and Docling are out**, because they do not fit free hosting.
2. **Semantic Scholar, Europe PMC and Crossref are used only to fill gaps.** Finding papers stays with OpenAlex alone, as you confirmed in Stage 2.
3. **Free hosting is slow for big projects.** Reading must run in the background and go on where it stopped.
4. **ASK-36 (read pictures or only captions?) is answered** by 4-F: captions and the text about them, no AI for pictures.

**How sure we are**
- **Fairly sure:** heavy tools do not fit free hosting · fixed cuts give passages that do not make sense alone · captions alone are not enough · limits are missing in abstracts · rules alone cannot throw text away safely.
- **Less sure:** how well our reader works on new papers · that context does not help BGE (40 questions) · the times on free hosting (3 papers).
- **Not known:** how many open papers really download · Tesseract under free limits · books, theses and other languages in general · if a person would judge as I did.

**What we did not finish, because you stopped the tests**
- The download test for the random sample of 40 open papers. 25 were not tried.
- A check by a person, and a bigger test of our reader on new papers.

**What we could not read**
- **[Beyond genes, proteins, and abstracts](https://doi.org/10.1016/j.jbi.2009.11.001) (2009)**, **[Text extraction benchmark](https://doi.org/10.1109/jcdl.2017.7991564) (2017)** and **[Chunking on academic texts](https://doi.org/10.1109/acit69831.2026.11700108) (2026):** not read.
- **[Graph-aware late chunking](https://arxiv.org/abs/2603.22633) (2026):** downloaded, but not read.
- **Sites that refused or were blocked:** PMC (asks if you are a person), ScienceDirect, SAGE, Oxford, parts of AIS, MDPI's file server, and many university sites.
- **Papers marked 🟨:** I read the method and main results, not every page.

**Code licences:** PyMuPDF and PyMuPDF4LLM (AGPL-3, or a paid licence) · pypdfium2 (BSD and Apache-2.0) · pypdf (BSD) · pdfplumber, onnxruntime and BGE small (MIT) · Tesseract and tokenizers (Apache-2.0) · Docling (MIT)

---

## Stage 5: Finding the right passages

**Main topic:** searching inside the papers you kept. How do we bring the right passages back, best first, for and against, without an AI call?

### Stage 5: Research questions

*Full text and searches: [RESEARCH.md, Stage 5](RESEARCH.md#stage-5-finding-the-right-passages-shared-by-the-map-and-the-details-section)*

- **5.1** What is the best way to combine search by words with search by meaning?
- **5.2** Which small embedding models are good enough without a graphics card? *(You chose BGE small, so we only ask if it is good enough.)*
- **5.3** Is a second, more careful ranking worth its time?
- **5.4** How do we find passages that go against a claim?
- **5.5** Why do embeddings confuse opposites, and what fixes it?
- **5.6** Should we search in passages, in sentences, or in single claims?
- **5.7** How do we avoid getting ten passages from the same paper?

### Stage 5: Findings from the papers

**5.1 Words and meaning together**

- **[BEIR](https://arxiv.org/abs/2104.08663) (2021) 🟨**
  - **Did:** compared 10 search methods on 18 sets from many fields.
  - **Found:** plain word search (BM25) is hard to beat on new subjects. Most search-by-meaning models did worse than BM25 there. BM25 plus a second ranking was 11% better than BM25 on average.
  - **Weak point:** English only, and older models than BGE.
- **[How to join two searches](https://arxiv.org/abs/2210.11934) (2022) 🟨**
  - **Did:** compared joining the *places* in two lists (called RRF) with joining the *scores*.
  - **Found:** joining the scores was a little better, with a weight of 0.6 to 0.8 for meaning. But that weight has to be chosen. RRF also changes with its own number.

**5.2 Small models**

- **[MMTEB](https://arxiv.org/abs/2502.13595) (2025) 🟨**
  - **Did:** more than 500 tests in over 250 languages.
  - **Found:** the biggest model is not always the best. The best public one had 560 million parameters, while others have billions.
- **[Arctic-Embed](https://arxiv.org/abs/2405.05374) (2024) 🟨**
  - **Did:** trained five small models, from 22 to 334 million parameters.
  - **Found:** good training examples helped more than simply using more data.
- **[BGE](https://arxiv.org/abs/2309.07597) (2023) 🟨**
  - **Did:** the paper behind our model. It comes in small (24 million parameters), base and large.
  - **Weak point:** the paper is mostly about the Chinese models. We use the English one.

**5.3 A second ranking**

- **[Small checking models against large AI](https://arxiv.org/abs/2403.10407) (2024) 🟨**
  - **Did:** compared small models that read the question and the text together with large AI models such as GPT-4.
  - **Found:** the small ones stay very competitive, and cost much less. How much it helps depends on the set.
- **[A large AI sorts the list](https://arxiv.org/abs/2305.02156) (2023) 🟨**
  - **Found:** it sorts better than older ways without training. But it needs AI calls, and we do not want those here.

**5.4 Passages against a claim**

- **[Negation is not semantic](https://arxiv.org/abs/2603.17580) (2026) 🟨**
  - **Did:** searched for medical texts for and against a claim, in five ways.
  - **Found:** plain word search found the supporting texts (0.927, where 1 is perfect) but not the opposing ones (0.109). The most complicated way was worst (0.023). Best was: separate searches for and against, search by words, then a filter for words such as "no" and "not", then a small model that checks for contradiction (0.810 and 0.750).
  - **Weak point:** one small set of 188 claims, and medicine only.
- **[Conflicting evidence](https://arxiv.org/abs/2504.13079) (2025) 🟨**
  - **Found:** AI models are bad at this when all texts are put into one question. The best one was right in only about a third of the cases. Letting an AI read each document alone, and comparing after, worked better.
- **[Conflicting sources in fact-checking](https://arxiv.org/abs/2505.17762) (2025) 🟨**
  - **Found:** AI models trust weak sources too easily. Telling them about the source helps.
  - **Weak point:** news, not research.

**5.5 Opposites**

- **[NevIR](https://arxiv.org/abs/2305.07614) (2023) 🟨**
  - **Did:** asked search models to sort two texts that differ only by a "not".
  - **Found:** guessing gives 25%. Models like BGE got 7% to 11%, so worse than guessing. Models that read question and text together got 22% to 51%.
- **[Opposites and "not"](https://doi.org/10.18653/v1/2022.blackboxnlp-1.20) (2022) 🟨**
  - **Did:** tested about 100 models on sentences such as "I am not guilty" and "I am innocent".
  - **Found:** small general models were far below guessing (2% to 10%, guessing gives 33%). Models trained to check "does A follow from B" did better.
- **Why it happens:** these models learn which texts are about the *same subject*. "Increases" and "decreases" are used in the same kind of sentence.

**5.6 Passages, sentences or claims**

- **[Dense X Retrieval](https://doi.org/10.18653/v1/2024.emnlp-main.845) (2024) 🟨**
  - **Did:** compared searching in passages, sentences and single facts.
  - **Found:** single facts were best, on five sets of questions.
  - **Weak point:** Wikipedia only, and an AI model must first rewrite every text into facts. It is weak when an answer needs more than one place.

**5.7 Not ten from one paper**

- **[Variety helps the AI](https://arxiv.org/abs/2502.09017) (2025) 🟨** and **[DF-RAG](https://arxiv.org/abs/2601.17212) (2026) 🟨**
  - **Did:** chose passages that fit the question but are not alike (called MMR).
  - **Found:** more of the needed facts are found, and answers improve by 4 to 10 points on hard questions.
  - **Weak point:** the right amount of variety changes from question to question. DF-RAG needs an AI to choose it.

#### Our own tests (2026-12-22)

- **Kept small, as you asked.** 28 open papers from our two topics, cut into 2,010 passages with the Stage 4 rules.
- **78 questions:** the 40 from Stage 4, and 38 new ones from other papers. The new ones matter most, because we had not used them to choose anything.
- **A hit means:** we found the *exact* passage the question was made from. Another passage may also be a good answer, but it counts as a miss.
- **Judge:** an AI (me) wrote the questions and marked the passages. **No person checked it.**

**Test 1: words, meaning, or both?**

| Search | First 5 | First 10 | First 20 |
|---|---|---|---|
| Words only (BM25) | 37 of 78 | 42 | 52 |
| Meaning only (BGE small) | 38 | 53 | 61 |
| **Both, places joined (RRF)** | **51** | **57** | **68** |

- **Both together is clearly better** in the first 5 and the first 20. That is very unlikely to be luck. In the first 10, the step from meaning alone to both is small and can be luck.
- **The same on the new questions:** first 5: 18, 20 and 27 of 38.
- **How we join hardly matters.** Joining scores with a weight of 0.6 to 0.8 for meaning gave 58 to 59 in the first 10. Joining places gave 57 with both numbers we tried (60 and 10). Joining places needs no weight, so we take that.
- **7 of 78 passages were not even in the first 50.**

**Test 2: a second ranking** *(a small model, MiniLM, reads the question and the passage together)*

| | First place | First 5 | First 10 | Extra time here | Extra time on free hosting |
|---|---|---|---|---|---|
| Without | 22 of 78 | 51 | 57 | - | - |
| It sorts the first 20 again | 29 | 59 | 62 | 1 to 2 s | **5 to 15 s** |
| It sorts the first 50 again | 29 | 57 | 61 | about 3 s | not measured |

- **It helps a little, mostly at the very top.** Sorting 50 again was not better than 20.
- **On free hosting it is too slow** for someone who waits.

**Test 3: for and against** *(4 claims. I marked 79 passages: for, against, both, or neither.)*

- **BGE cannot tell opposites apart.** In 8 of 10 cases, the *opposite* sentence was closer to the claim than a sentence with the *same* meaning. Example: "People trust algorithms more than humans" and the reverse are 0.99 alike.
- **So a claim and its reverse bring back almost the same list:** 6, 9, 6 and 8 of the first 10 were the same.
- **The good side: one search already brings both sides.** For the 4 claims together, the first 10 held:

| Search | For | Against | Both sides in one passage | Neither |
|---|---|---|---|---|
| The claim | 13 | 6 | 8 | 13 |
| The reverse claim | 9 | 6 | 8 | 17 |
| Half and half | 12 | 5 | 9 | 14 |
| The claim + words such as "however", "not", "decrease" | 10 | 7 | 11 | 12 |

- **Searching for the reverse did not find more against.** The extra words may help a little, but with 4 claims this can be luck.
- **A third of the passages say nothing for or against.** They are only about the subject.
- **The best passage is not always the paper's own finding.** One paper found *no* sign that people avoid algorithms. For the claim "people avoid algorithms", its best passage was a sentence about what *other* papers say. So the app would show it on the wrong side.

**Test 4: passages or sentences?**

| Search by meaning in | First 5 | First 10 |
|---|---|---|
| Passages | 38 of 78 | 53 |
| Sentences | 40 | 47 |
| Words + passages | 51 | 57 |
| Words + sentences | 45 | 54 |
| Words + passages + sentences | 51 | 60 |

- **Sentences alone are not better.** Adding them to the rest may help a little, but this can be luck. It also means 5 times more texts to turn into numbers (10,155 against 2,010).
- **Single claims were not tested:** an AI must write them first. That is Stage 6.

**Test 5: one paper fills the list**

- **It really happens.** For our questions, one paper held on average 6 of the first 10 places, and sometimes all 10. For the claim "remote work has a positive effect on job performance", the first 10 came from only 2 papers.
- **A strict limit is bad for exact questions.** With at most 2 passages for each paper, the hits in the first 10 fell from 57 to 39.
- **Grouping by paper loses nothing.** The papers are sorted by their best passage. **The right paper was first for 56 of 78 questions, and in the first 5 for all 78.**
- **For the 4 claims,** the first 10 now show 10 papers each, instead of 5, 5, 5 and 2. Papers that go against the claim, or show both sides: 12 instead of 10.
- **Weak point:** only 28 papers, half of them on each topic. With 170 papers it will be harder.

**Test 6: how long does a search take?** *(14,070 passages, about as many as 170 papers. We copied our list 7 times.)*

| | This 4-core computer | Free hosting |
|---|---|---|
| Start once | about 1 s | about 14 s |
| **One search (words + meaning)** | **0.15 s** | **0.5 to 0.6 s** |
| Second ranking of 20 | 1 to 2.3 s | 4.6 to 15 s |
| Memory, with both models | 289 MB | 285 MB (512 allowed) |

- **No special database is needed** for one project of this size.

### Stage 5: What we take from all of this

**In short:** we search by words **and** by meaning, and join the two lists. It is clearly better than one alone, needs no AI, and takes about half a second on free hosting. The results are **grouped by paper**, so one paper can never fill the page. **The search only finds what is *about* a claim. It cannot say if a passage is for or against.** BGE sees opposites as nearly the same. So for and against must be decided later, by reading the passage (Stage 6).

| Question | What we take | What we should experiment with |
|---|---|---|
| **5.1** | BM25 and BGE small, joined by their places in the list (RRF) | The same on a third topic (Stage 12) |
| **5.2** | BGE small is good enough together with word search. Alone it is not | - |
| **5.3** | Not on free hosting. It is a switch, ready for a bigger server | If it is worth it when nobody waits, for example while the map is built (Stage 6) |
| **5.4** | One search for the claim, then sort for and against by reading. Do not trust a search for the reverse | Extra words such as "however" and "not" (Stage 6) |
| **5.5** | Never use likeness to decide if two claims agree | A small model that checks for contradiction, against the AI (Stage 6) |
| **5.6** | Search in passages. Mark the best sentence inside, so you see why it was found | Searching in the claims the AI writes (Stage 6) |
| **5.7** | Group by paper. The best passage is open, the others are folded | How many papers to show for each claim (Stage 6) |

#### Our rules for finding passages

*Used in two places: when the map is built, and when you ask something in the details section.*

| # | Who | What happens |
|---|---|---|
| 1 | 🔢 | The question or claim is searched by words in all passages (BM25). |
| 2 | 🔢 | The same text is turned into numbers with BGE small, and compared with all passages. |
| 3 | 🔢 | Join both lists by their places. |
| 4 | 🔢 | Group by paper. The paper with the best passage comes first. |
| 5 | 🔢 | Show each paper once: its best passage, with section and page. "More from this paper" opens the rest. |
| 6 | 🔢 | Show the label from Stage 4 (finding, theory, background, method, limit). **If the best passage is background, also show the paper's best finding,** so that we do not mix up its own result with what it says about others. |
| 7 | 🔢 | Papers with only an abstract are searched too, with their badge. |
| 8 | 🔢 | Never write "for" or "against" here. Stage 6 decides that. |
| 9 | 🧑 | **Your part:** nothing is required. In the details section you can type your own question, open more passages, and click to the page. |

**AI calls:** none.

*Rule 6 is an idea from Test 3. We have not tested it.*

#### Every fixed number that is left

| Number | What it does | Does it adapt? |
|---|---|---|
| 60 in the joining rule (RRF) | How much the first places count more than later ones | No. But 10 gave about the same |
| 10 papers at a time | How many papers you see before "show more" | No. Nothing is hidden, you can always go on |
| 20 passages | Only if the second ranking is switched on | No |
| The two built-in numbers of BM25 (1.5 and 0.75) | How much repeated words and long passages count | It compares with the average passage of your project |

*There is no weight between words and meaning, no lowest score, and no limit for each paper.*

### Stage 5: Decision

**Final decision (confirmed by you, 2026-12-22):**

| # | Choice | Decision | Your answer |
|---|---|---|---|
| **5-A** | How do we search? | By words (BM25) and by meaning (BGE small) together, joined by their places | **Yes** |
| **5-B** | A second ranking? | Off, because it is too slow on free hosting. It stays a switch for a bigger server | **Yes** |
| **5-C** | How do we find both sides? | One search brings passages about the claim. For or against is decided in Stage 6 by reading, never by likeness | **Yes** |
| **5-D** | What do we search in? | Passages. The best sentence is marked | **Yes** |
| **5-E** | How do we stop one paper from filling the list? | Group by paper. No strict limit | **Yes** |

**Your words (2026-12-22):**
> "start Stage 5 here with that prompt"

> "Approve Stage 5"

**What this changes in our plan**
1. **Stage 6 gets a harder job:** it must decide for and against. About a third of the found passages say nothing for or against, so it must be able to say "neither".
2. **"This paper says" and "this paper writes about others" must be kept apart** in Stage 6. If not, a paper lands on the wrong side.
3. **No database for searching is needed** for one project on free hosting.

**How sure we are**
- **Fairly sure:** both searches together are better than one · BGE cannot tell opposites apart (our test and two papers say the same) · one paper often fills the list · the second ranking is too slow on free hosting.
- **Less sure:** that searching for the reverse is useless (only 4 claims) · that sentences do not help · how well grouping works with 170 papers.
- **Not known:** other topics and languages · if a person would mark for and against as I did · if rule 6 works.

**What we could not read**
- **[Comparing search for AI answers](https://doi.org/10.1109/punecon67554.2025.11379254) (2025)** and **[Beyond Redundancy](https://openalex.org/W7113598051) (2025):** not read.
- **Papers marked 🟨:** I read the summary, the main results and the limits, not every page. I did not run their code.

**Code licences:** BGE small (MIT) · rank-bm25 and MiniLM (Apache-2.0)

---

## Stage 6: Claims, evidence and disagreement

**Main topic:** claims. What is one claim, how do we keep its direction and conditions, how do we tell a paper's own finding from one it quotes, and how do we say honestly how solid the evidence is?

### Stage 6: Research questions

*Full text and searches: [RESEARCH.md, Stage 6](RESEARCH.md#stage-6-claims-evidence-and-disagreement)*

- **6.1** What counts as one claim, and how are claims pulled out of papers?
- **6.2** How do we keep the direction and conditions of a claim, such as "only in small teams"?
- **6.3** How do we tell a paper's own finding from something it only cites?
- **6.4** How do we merge the same claim when two papers word it differently?
- **6.5** How do we check that a quote really backs the claim?
- **6.6** How do we recognise two claims that contradict each other?
- **6.7** Is it a real conflict, or did the papers study different people, methods or situations?
- **6.8** How do other fields rate how solid the evidence is? This gives us the rules for our five labels.
- **6.9** How should papers for and against be counted when there are no numbers to combine?

### Stage 6: Findings from the papers

**6.1 What counts as one claim**

- **[SciClaim](https://aclanthology.org/2021.emnlp-main.381/) (2021) ✅**
  - **Did:** two NLP researchers marked up 901 sentences from social and behaviour science, PubMed and CORD-19 papers. 12,738 labels in 20,070 words, the densest set of its kind. One **sentence** is the unit: each sentence becomes a small graph.
  - **Found:** exact-match agreement between the two people was useless as a measure, because tiny choices about where a span starts change many other spans. They dropped it and used consensus, a rewritten schema, and re-marking of 250 shared examples instead.
  - **Their numbers** (a trained model, averaged over 5 runs, where 100 is perfect): the plain parts are easy, the meaning-bearing parts are hard.

    | Part of a claim | F1 | How often it appears |
    |---|---|---|
    | factor (the variable) | 90.6 | 2,756 |
    | association (the linking phrase) | 90.3 | 1,290 |
    | evidence (a named study or method) | 91.0 | 230 |
    | magnitude ("significantly") | 88.0 | 613 |
    | **epistemic (believed, assumed, observed)** | **80.5** | 299 |
    | **qualifier (the conditions)** | **77.0** | 360 |
    | arg0 / arg1 (what affects what) | 77.2 / 78.7 | 1,325 / 1,384 |
    | comp_to (compared with what) | 62.8 | 187 |
    | subtype | 36.0 | 156 |

  - **Weak point:** one sentence only. A claim spread over two sentences is not covered.
- **[Entity-anchored claim extraction](https://arxiv.org/abs/2610.40196) (2026) ✅**
  - **Did:** 50 full papers on sentiment analysis. 43 of them gave 4,171 candidate sentences (each naming a task, dataset or method). They **sampled 300**, taking more from the abstract, conclusion and results, and fewer from the introduction, related work and methods, "which often contain procedural descriptions, standard definitions, and generic contribution statements that fall outside our claim definition". Four people marked them, 60 shared for agreement.
  - **Their definition:** a claim is "a contestable and verifiable assertion about one or more scientific entities". A sentence counts if it asserts something about an entity's "performance, capabilities, limitations, comparative advantages, or intrinsic properties".
  - **Found:** of the 300 sentences, **113 carried a claim** and gave 199 structured records. People agreed well (Krippendorff α = 0.80). Three AI models voting together reached α = 0.78 to 0.82 against the people, and F1 0.889 on the core part. Their 1,487 machine-made claims trained small models that **beat** models trained on the small human set.
  - **How they did it:** three passes. (1) A "paper card": title, abstract, introduction, headings and conclusion go in, and the AI writes down the paper's main claims, methods and datasets. (2) Each sentence is judged inside its section, so "we" and "our model" can be resolved. (3) A plain code step replaces "we" and "our model" with the real method name from the card.
  - **Weak point:** by design it only sees sentences that name a typed entity, so claims without one are missed. One field, one case study.
- **[Claim Matching Beyond English](https://aclanthology.org/2021.acl-long.347/) (2021) ✅**
  - **Did:** 5,066 messages in five languages, marked by three native speakers each.
  - **Found, and this is the important one for us:** people agreed only **κ 0.30 to 0.63** on *"does this contain a claim at all"*, but **κ 0.64 to 0.91** on *"are these two claims the same"*. The authors say plainly that deciding whether something is a claim "is harder than determining the similarity of the statements".
- **[The Detection of Contradictory Claims in Biomedical Abstracts](https://etheses.whiterose.ac.uk/15893/) (2016, a full 184-page thesis) ✅** — read after you allowed the site. **This is the most useful single source in the stage, because it shows what makes the judgement reliable.**
  - **Did:** built a marked-up corpus from systematic reviews. One person wrote a **closed yes/no question** for each review (in PICO form: population, intervention, comparator, outcome). Then **two other people**, both with an advanced degree in a medical field and working in medicine, each picked **the single best claim sentence** in every study abstract *with respect to that question*, gave it an **assertion value** (yes/no), and marked it causal or evaluative.
  - **Found — the number that changes our design:** when the judgement is anchored to a closed question, people agree **very well**.

    | Task | Observed agreement | Kappa |
    |---|---|---|
    | Is this sentence the paper's claim, for this question? | 0.98 | **0.88** |
    | Does the claim answer yes or no to the question? | 0.97 | **0.94** |

    The author's own comment on the second: "This high score indicates that the problem is well defined."
  - **Compare with the unanchored versions:** Claim Matching got κ 0.30 to 0.63 for "is this a claim" with no question, and an earlier protein study quoted in the same thesis got **κ 0.37 among biologists** for judging contradiction between two bare sentences.
  - **Found:** only **239 of 2,789 abstract sentences (about 9%) were claims**, and **85% of the answers sat in the Conclusions section**. Their rule for finding them: the explicit heading, or signal words such as "In conclusion", "We found that", "Our work suggests"; fall back to the results section; **if no sentence answers the question, drop that paper from that question.**
  - **Found:** predicting the yes/no value reached **F 0.83** against a 0.68 baseline (calling everything yes), and the best features were just **negation, direction words and sentiment** — adding n-grams did not help.
  - **Found:** the people were warned in advance that study populations may be incompatible, or may use different words for the same thing. That is handled when the **question** is written, not afterwards.
  - **Weak point:** if a claim neither asserts nor denies the question, their guidelines tell the annotator to record **"no"**. That throws away the "neither" case, which Stage 5 says we must keep. We would not copy that.
- **[Diagnosing the limits of large language models for structured scientific evidence extraction](https://doi.org/10.1007/s00799-026-00449-9) (2026) ✅**
  - **Did:** 52 full papers across five fields (9 to 11 each), a fixed schema, and today's best commercial and open models. Two outside people checked the model that did the grading (they agreed with each other 93%, κ 0.906; the grading model agreed with them 85%, κ 0.80).
  - **Found:** a clear ladder, and it is bad news for big claim forms.

    | Task | F1 |
    |---|---|
    | Pull out **one** field (population, variable, method...) | 65.5 and 64.0 |
    | Bind several fields into **one correct record** | 42.7 and 42.5 |
    | Compute a number over all the records (exact answer) | 39.0, and 2.3 for the method-centred set |

  - **Found:** small mistakes early on stop the later answer from ever being right ("error amplification"). Using a bigger model gave uneven gains and did not remove the problem.

**6.2 Direction and conditions**

- **SciClaim** (above) keeps direction as an attribute on the linking phrase: **sign+** (F1 92.6) and **sign-** (81.3), plus causation (46.2, but only 5 test cases), correlation (90.9), comparison (83.2) and "indicates" (80.2). It keeps conditions as a separate **qualifier** entity, which is its weakest entity at 77.0.
- **LLM limits** (above) publishes the schema it used. It is close to what you asked for, and **conditions are a field of their own**:

  | Their field | What it holds |
  |---|---|
  | Population | the people or unit studied |
  | Geolocation | country or region |
  | Sample Size | the main reported number |
  | Independent Variable (+ unit) | what does the affecting |
  | Dependent Variable (+ unit) | what is affected |
  | Association Method | the statistical model |
  | **Conditions** | **"optional contextual qualifier for an association estimate"** |
  | Effect Size | the reported estimate |

- **Entity-anchored** (above) uses a **closed list of 13 predicates** in four families: comparisons (outperforms, underperforms, is-comparable-to), changes (improves, degrades, achieves), where it applies (generalizes-to, fails-on, is-suited-for, is-standard-for), and cost (requires, is-more-efficient-than), plus OTHER.
- **[CERQual paper 5, adequacy](https://doi.org/10.1186/s13012-017-0692-7) (2018) ✅** says a claim that explains or sets conditions needs **more and richer** data than a plain descriptive one, because "when a review finding is complex or explanatory, e.g. when it suggests associations between different factors, you are less likely to have confidence in that finding if it is based on data that is too superficial".

**6.3 The paper's own finding, or one it cites**

- **[SciCite](https://aclanthology.org/N19-1361/) (2019) ✅**
  - **Did:** 9,159 marked citation contexts from computer science and medicine, plus a 1,861 test set marked by a trained expert. 850 crowd workers, each sentence marked 3.74 times on average.
  - **Found:** three plain categories work (background, method, result comparison), macro F1 **84.0**. On the older six-category set it was only 67.9. An expert re-marked 100 and agreed with the crowd **86%** of the time.
  - **The detail that matters to us:** they deliberately **delete the citation markers** from the sentences, "to not make the second task artificially easy by only detecting citation markers". In other words, the marker is a strong and cheap signal — so cheap that they had to remove it to make the task hard.
- **Entity-anchored** (above) makes this the **first** decision for every claim: `own_claim` or `reported_claim`. For a reported claim, the person also links it to its citation marker.
- **SciClaim** has a separate **evidence** entity for "an explicit mention of a study, theory, or methodology supporting an association", F1 91.0.

**6.4 Merging the same claim worded differently**

- **Claim Matching** (above) gives a usable definition: two items are "Very Similar" when **one fact-check could serve both**, and "Somewhat Similar" when one would partly serve both. People agreed on this well (κ 0.64 to 0.91). The lesson for us: define "the same claim" by *what one piece of evidence can cover*, not by how alike the words are.
- **Atlas of Human-AI Interaction** (read in Stage 0) found **54 different names for one kind of chatbot**. Its method is a funnel: embeddings propose about 8 neighbours, then an AI decides. Embeddings never decide alone.
- **Stage 5 of this project** found that BGE small puts a claim and its reverse at 0.99 alike, and that in 8 of 10 cases the *opposite* sentence was closer than a sentence with the same meaning.

**6.5 Does the quote really back the claim**

- **[SciFact-Open](https://aclanthology.org/2022.findings-emnlp.347/) (2022) ✅**
  - **Did:** took claim checking out of its easy setting (about 5,000 abstracts, the right one usually present) and into a 500,000-abstract setting, pooling the top predictions of four systems and marking them.
  - **Found:** the best system fell from **F1 72.5 to 52.4**. The paper's headline is "at least 15 F1" lost.
  - **Found, and this is the key number for us:** for 206 claim/abstract pairs they also recorded how the claim and the evidence line up. **91 of 206 (44%) did not match in how specific they were**: 53 where the evidence was *more specific* than the claim, 18 where it was *more general*, 20 only closely related. Their example: the claim says "teaching hospitals provide better care", the evidence says teaching centres prolong survival in gynaecological cancer.
  - **Found:** of the 81 claims with at least two pieces of evidence, **16 (20%) had evidence both for and against**.
- **[ARSJoint](https://aclanthology.org/2021.emnlp-main.290/) (2021) ✅**
  - **Did:** one model doing all three jobs together: find the abstract, pick the justifying sentence, decide the stance.
  - **Found:** picking the right sentence *and* labelling it correctly reached only about **F1 55 to 57** for the best systems of the day (sentence level, selection + label). Abstract-level labelling with the right rationale reached about 60 to 62.
- **[allenai/scifact](https://github.com/allenai/scifact) (the repository and its data format) ✅** — read after you allowed GitHub.
  - **How their evidence is actually stored:** evidence hangs off a **document**, not off a passage. Each document holds one or more "rationales", and each rationale is a list of **sentence numbers** plus one label, `SUPPORT` or `CONTRADICT`. There is no `NOINFO` entry: a document with no evidence simply does not appear.
  - **Their note on the file format, which matches our counting rule exactly:** "the labels for all rationales within a single abstract will be the same". **One paper gets one side for one claim.**
  - **How their claims were made:** by rewriting **citation sentences** into single atomic claims. Their example claim cites three documents, and people found evidence in only two of them — so **a paper being cited for a claim does not mean the paper contains the evidence.**
  - **Does not fit free hosting:** every model in the repository is `roberta_large`, `scibert`, `roberta_base` or `biomed_roberta_base`, and the best pipeline uses `roberta_large` twice.
- **[Laaksh1205/RSCE](https://github.com/Laaksh1205/RSCE) (the repository, read first-hand this time) ✅**
  - **How they check a quote:** the AI must return a verbatim `quote_anchor`. They compute a **fuzzy partial ratio** against the paper body: **85 or more = verified, 70 to 85 = flagged and penalised, under 70 = dropped**. The thresholds are in their `src/config.py` as `quote_anchor_pass_threshold: 85.0` and `quote_anchor_flag_threshold: 70.0`.
  - **We tested that rule against our own, and it fails** (Test 1b below). A fuzzy score of 85 cannot catch a quote with one "not" added.

**6.6 Recognising a contradiction**

- **[Detecting Contradictory COVID-19 Drug Efficacy Claims](https://aclanthology.org/2023.acl-short.61/) (2023) ✅**
  - **Did:** 1,000 claim pairs marked by clinically trained people (nurses and a biomedical researcher). Two warm-up rounds first: 64 pairs (Fleiss κ 0.83), then 75 pairs (κ 0.84) with better guidelines. Then each pair was marked by **one** person, because each takes a long time.
  - **How they picked pairs to even look at**, with no AI: both claims had to name one of 7 drugs, be close to a topic word (mortality, effective treatment, toxicity), and have **non-zero sentiment of equal or opposite sign**.
  - **Found:** the mix is lopsided — 610 neutral (61%), 266 entail (27%), **118 contradiction (12%)**.
  - **Found:** their best trained model reached **F1 0.690 with contradiction recall 0.571**, so it misses over 4 in 10. Most simpler baselines "perform near chance". A model shown only one claim of the pair still got F1 0.485, which warns that part of the signal is in the wording, not the comparison.
  - **In use:** from 5,336 pairs across 50 papers, it flagged 322 contradictions, ranked by the model's own confidence, for a person to read.
- **RSCE, from its own repository ✅** (in Stage 0 we had these numbers second-hand; now they are first-hand, with the confusion matrix)
  - **Their funnel, and why:** "Running an LLM over all possible pairs of claims in a 25-paper corpus grows quadratically ($O(N^2)$), which is expensive and slow." So: embeddings (all-MiniLM-L6-v2, local) → FAISS picks the top-K cross-paper pairs → a **DeBERTa-v3-large checking model** scores them on CPU → only pairs scoring **0.70 or more for contradiction** go to an AI judge. At that threshold a whole 25-paper run sends about **15 pairs** to the AI.
  - **Their measured numbers**, on the SciFact dev set, N = 338 claim–evidence pairs, threshold 0.7:

    | | Measured |
    |---|---|
    | Precision on contradictions | **87.1%** (54 of 62) |
    | Recall on contradictions | **44.3%** (54 of 122) |
    | F1 | 58.7% |
    | Confusion matrix | TP 54 · FP 8 · FN 68 · TN 208 |

    Raising the threshold to 0.99 drops recall to about **34%**. They say openly it is "deliberately tuned for a high-precision operating point".
  - **Their cost:** about $0.008 for each pair the AI judges, and a 25-paper run under $0.20 in total.
  - **Does not fit free hosting either:** DeBERTa-v3-large is far too big for 512 MB. Their small embedding model would fit; their checking model would not.
- **SciFact-Open** (above): 20% of claims with more than one piece of evidence had both sides.

**6.7 Real conflict, or different studies**

- **SciFact-Open** (above) is the best measured answer we found: **44% of claim/evidence pairs differ in how specific they are**. Most apparent disagreement is a mismatch of scope, not a true conflict.
- **RSCE ✅** puts this exact problem at the centre of its design. Its AI judge exists to "verify contradiction authenticity, weeding out false positives arising from study designs or population discrepancies (e.g. human trials vs in-vitro mouse models)", and it sorts every conflict it keeps into **one of six contradiction types** from a closed list. So the pattern in working code is: **code finds candidates by direction, an AI decides whether the scope matches, and the answer is one of a fixed set of reasons.**
- **The contradiction thesis ✅** solves it earlier still: because every claim is judged against **one closed question** with a stated population, two papers that studied different people never become a pair in the first place. Their annotators were told what to do when populations are incompatible *while writing the question*.
- **[CERQual paper 4, coherence](https://doi.org/10.1186/s13012-017-0691-8) (2018) ✅** separates two cases and names them:
  - for a **descriptive** finding, data that does not fit the main pattern are **"outliers"**;
  - for an **explanatory** finding, data that clash with the explanation are **"disconfirming cases"**.
  - Their rule: "When a review finding can offer a cogent explanation for these conflicting data, we would **not** consider this a threat to coherence." So a conflict that the claim's own conditions already explain is not a conflict.
  - They also warn about a third case: "plausible alternative descriptions, interpretations or explanations could be used to synthesise the underlying data" and have not been looked at.
  - They say review authors must **go looking** for data that challenge their findings, citing a paper titled "Desperately seeking dissonance".
- **Nanopublications** (Stage 0): where a claim came from helps explain *why* two claims conflict.
- **What we could not find:** a method paper for information systems. `RESEARCH.md` already marked this search as weak, and our own searches returned reviews of single topics, not methods. **This question has the thinnest paper support of the nine.**

**6.8 How other fields rate how solid evidence is**

- **GRADE-CERQual, papers 1 to 5 ✅** (paper 6, relevance, could not be opened; see below). This is the clearest set of rules we have found anywhere in the project.
  - **Four parts**, each judged on its own: methodological limitations · **coherence** (how clear and cogent the fit is between the data and the finding) · **adequacy** (richness and quantity of data) · relevance (how well the data fit the question's people, phenomenon and setting).
  - **Four words of concern** for each part, in their exact wording: "No or very minor concerns ... that are unlikely to reduce confidence" · "Minor concerns ... that may reduce confidence" · "Moderate concerns ... that will probably reduce confidence" · "Serious concerns ... that are very likely to reduce confidence".
  - **Four confidence levels:** high ("it is highly likely that the review finding is a reasonable representation"), moderate ("it is likely"), low ("it is possible"), very low ("it is not clear whether").
  - **How you get from the four parts to one level, in their words:**
    - "All review findings start off by default as **'high confidence'** and are then **'rated down'** by one or more levels ... if there are concerns regarding any of the CERQual components."
    - "Typically, the overall assessment of confidence should be **rated down by at least one level for each component for which you have identified serious concerns**."
    - "Where concerns in relation to a component are minor or moderate, it may not be necessary to rate down. However, if there are a number of such concerns, it may be appropriate to **rate down by one level to represent two or more** of these concerns."
    - Every part carries **equal weight**, "because there is no evidence to suggest that the components should not be given equal importance".
    - Do not count the same worry twice: "avoid downgrading a review finding twice for the same concern across components".
  - **They refuse to turn it into a score:** "We do **not** recommend attempting to numerically score assessments for each component as this may give a false sense of precision regarding these assessments."
  - **No fixed number of studies.** Paper 5 says plainly: "There are **no fixed rules** regarding what constitutes sufficiently rich data or an adequate quantity of data", and any judgement "is always relative and is judged according to 'what you are expecting the data to do'". Their own worked examples:

    | What they had | What they concluded |
    |---|---|
    | 25 studies, 10 shallow but 9 detailed | minor concerns |
    | 4 studies, thin data, but a simple descriptive finding | moderate concerns |
    | 2 studies, superficial, and an explanatory finding | serious concerns |
    | 2 studies, thin, finding was unexpected | serious concerns |

  - They add that an **unexpected** claim, or one about a little-studied topic, needs *more* data than an ordinary one.
  - **They say a person must do it:** at least two members of the review team, through discussion. "Because CERQual assessments are judgements, there is likely to be variation across assessors."
- **[Automated Evidence Synthesis ... CogTale Platform: A Validation Study](https://doi.org/10.1007/s41465-026-00372-6) (2026) ✅**
  - **Did:** ran an automated evidence platform against three published Cochrane reviews, and compared 18 outcomes on five criteria.
  - **Found:** the **direction** of the effect reproduced almost perfectly, but the **confidence label did not**.

    | What was compared | Agreement with the published review |
    |---|---|
    | Direction of the estimate | **17 of 18 (94.4%)** |
    | Replication, lenient rule | 16 of 18 (88.9%) |
    | Effect size in the same category (small/medium/large) | 13 of 18 (72.2%) |
    | Replication, strict rule | 11 of 18 (61.1%) |
    | **GRADE certainty label identical** | **7 of 18 (38.9%)** |
    | GRADE certainty off by one category | 7 of 18 (38.9%) |
    | GRADE certainty substantially different | 4 of 18 (22.2%) |

**6.9 Counting papers for and against**

- **[SWiM](https://doi.org/10.1136/bmj.l6890) (2020) ✅**
  - **Did:** the reporting rules for reviews that cannot combine numbers.
  - **Found:** "vote counting based on direction of effect" needs **only the direction** — no effect size, no variance, no p value. But it answers only one question: **"Is there any evidence of an effect?"** Not how big, not the average. SWiM says this plainly: "if the standardised metric is direction of effect, and vote counting is used, the question will ask 'is there any evidence of an effect?' rather than 'what is the average intervention effect?'"
  - They warn that with vote counting, judging consistency for a certainty rating "may be difficult".
- **[The effect direction plot revisited](https://doi.org/10.1002/jrsm.1458) (2020) ✅** — the most directly useful paper for us in this stage.
  - **Did:** redid a Cochrane housing review under the 2019 Cochrane Handbook rules, and rebuilt the effect direction plot.
  - **Found, from Cochrane chapter 12:** vote counting based on effect direction is acceptable, but **vote counting by statistical significance, and vote counting based on subjective rules, are not acceptable**. Statistical significance was therefore **removed** from their method.
  - **Their rule inside one study:** if all outcomes point the same way, report that direction; if **70% ("a clear majority")** point the same way, report that direction; if under 70%, report "no clear effect / conflicting findings".
  - **Across studies:** a two-tailed **sign test** against the null that the true share favouring the intervention is 0.5. Studies with conflicting direction are **left out of the test but still shown on the plot**.
  - **Their real numbers:**

    | Outcome | for | against | conflicting | sign test p |
    |---|---|---|---|---|
    | Housing condition | 9 | 0 | 1 | 0.0039 |
    | General health | 5 | 1 | 1 | 0.2188 |
    | Respiratory health | 5 | 1 | 4 | 0.2188 |

    So **5 for against 1 against is not strong evidence** by this standard.
  - **Their warnings:** the sign test is weak when there are few studies, and weaker still because conflicting studies are dropped. Their own example: 20 studies, 11 conflicting, 8 positive, 1 negative — the test runs on 9 of 20 and "will arguably misrepresent the synthesis". They also say not to call patterns "statistically significant", and not to use the sign test at all if publication bias is suspected.
  - **What the plot shows:** an arrow for each study and outcome (up, down, or sideways for mixed), **arrow size = sample size** (over 300 · 50 to 300 · under 50), **row colour = study quality** (green, amber, red), and a small number beside the arrow for how many outcomes it stands for.

#### Our own tests (2026-12-22)

- **Small on purpose, as you asked.** No full experiments. All of these run in plain Python with **no model at all**, so nothing here needs a key, a graphics card or more than a few MB of memory.
- **The set:** the old test files from Stages 4 and 5 were gone, so we rebuilt a small one with the Stage 4 rules. **9 open papers**, 4 on the hard topic (advice from algorithms and trust) and 5 on the easy one (remote work and productivity), cut into **873 passages**. We tried for 16 and got 9: PMC and two other sites refused automated readers for the rest. The 9 are the same two topics as Stages 3 to 5.
- **Judge:** an **AI (me)** wrote every "gold" label below by hand, before running any rule. **No person has checked any of it.** Where a number compares a rule with "my labels", that is a comparison with an AI's reading, not with the truth.
- **A real AI model was not used in any test.** I did not ask you for a key, because everything here could be answered without one. The one thing that genuinely needs a second model is marked in the table at the end.

**Test 1: can code check that a quote is really in the paper, word for word?** *(83 cases)*

| Kind of case | n | Passed the check | Should |
|---|---|---|---|
| A real quote, copied exactly | 30 | **30** | pass |
| The same quote retyped cleanly (ﬁ → fi, broken words joined) | 13 | **13** | pass |
| A real quote with one "not" added | 10 | **0** | FAIL |
| A real quote with two digits changed | 10 | **0** | FAIL |
| A real quote put under the wrong paper | 10 | **0** | FAIL |
| A quote with words dropped and one added | 10 | **0** | FAIL |

- **Nothing slipped through, and nothing honest was rejected.** 83 of 83 correct.
- **But a plain string search is not enough.** 13 of the 43 true quotes (**30%**) matched only after normalising: PDF ligatures (ﬁ, ﬂ), curly quotes, dashes, and words split across a line end. A check that only did `quote in paper` would have **wrongly rejected 3 of every 10 honest quotes**.
- **What this does not test:** whether the quote actually *backs* the claim. That is a different job, and the papers say it is much harder (SciFact-Open 52.4 F1, ARSJoint about 56).

**Test 1b: is a fuzzy quote check good enough?** *(the same 9 papers, 40 cases)*

RSCE, a working project, verifies a quote with a **fuzzy** score: 85 or more is verified, 70 to 85 is flagged, under 70 is dropped. We ran the same rule on our own fakes.

| Case | n | Fuzzy score | What RSCE's rule says |
|---|---|---|---|
| A real quote | 10 | 100.0 | verified ✅ |
| One "not" added | 10 | 96.6 to 97.5 | **verified** ❌ |
| Two digits changed | 10 | 96.6 to 99.2 | **verified** ❌ |
| Words dropped and one added | 10 | 85.8 to 91.4 | **verified** ❌ |

- **A fuzzy threshold of 85 passed every fake we made.** Adding one "not" to a 20-word quote barely moves the score, because 19 of the 20 words still match.
- **Our strict rule caught all 30 of those same fakes** and still accepted every honest quote, because it normalises the text first instead of loosening the comparison.
- **So we do not copy the fuzzy rule.** Normalise hard, then match exactly. Fuzzy matching is the wrong tool for a check whose whole job is to catch a changed word.

**Test 2: can code tell the paper's own claim from one it only cites?** *(60 sentences from the 9 papers)*

I labelled 60 random sentences first, then ran a rule using citation markers, first-person cues and result numbers.

| My label (an AI) | code said OWN | code said CITED | code said NEITHER | total |
|---|---|---|---|---|
| OWN | 5 | 0 | 18 | 23 |
| CITED | 0 | **8** | 3 | 11 |
| NEITHER | 3 | 1 | 22 | 26 |

- **The "cited" side works.** When the code said CITED it was right **89%** of the time, and it caught **73%** of the cited claims. A citation marker really is a cheap, reliable signal, exactly as SciCite implies by deleting it.
- **The "own" side fails.** It caught only **22%** of the paper's own findings. Most of them carry no first-person cue at all: *"By industry, the information and communications industry is the highest."* · *"The mean frequency of WFH implementation was 3.67 days per week."*
- **The one good thing: the code never swapped the two.** Not one own claim was called cited, and not one cited claim was called own. It fails by saying "I don't know", which is the safe way to fail.
- **So:** code can mark "this is someone else's claim". It cannot find "this is the paper's own claim". That must come from the AI's one reading, as Stage 0 decided.

**Test 3: can word rules say for / against / both / neither?** *(30 claim–passage pairs, 3 claims)*

| My label (an AI) | FOR | AGAINST | BOTH | NEITHER | total |
|---|---|---|---|---|---|
| FOR | 1 | 0 | 2 | 0 | 3 |
| AGAINST | 0 | 2 | 1 | 0 | 3 |
| BOTH | 0 | 0 | 3 | 1 | 4 |
| NEITHER | 0 | 3 | 3 | 14 | 20 |

- **20 of 30 agree (67%).** With 30 pairs this could easily be luck in either direction.
- **The side was never flipped.** No "for" was called "against" and no "against" was called "for". The mistakes are **false alarms**: 6 of the 20 passages that say nothing were given a side.
- **20 of 30 passages (67%) say nothing for or against the claim.** Stage 5 found about a third; here it is worse, because the search was by words only and some page headers were not stripped (below). Either way, **"neither" is the most common answer**, which matches the COVID contradiction paper (61% neutral).
- **A fault we found by accident, and it matters:** for the claim *"Working from home lowers employee productivity"*, **7 of the top 10 passages were the running page header of one paper** — *"Effects of Working from Home on Employee Productivity, Journal of Academic Research for Humanities 3(2)"* — because the header contains the claim's words. Our Stage 4 reader did not strip that header from this paper. One unstripped header can take over a whole claim's evidence.

**Test 4: can likeness tell "same claim, other words" from "the opposite claim"?** *(12 pairs, taken from the real papers)*

We used plain word overlap, because it needs no model. Stage 5 already showed BGE fails at this; this asks whether anything cheap works.

| | n | overlap, lowest to highest | middle |
|---|---|---|---|
| Same claim, different words | 6 | 0.08 to 0.62 | 0.21 |
| Opposite claims | 6 | 0.00 to 0.56 | **0.40** |

- **Opposite claims scored *higher* than the same claim worded differently.** The best single cut-off got 67% of 12 pairs right, barely above a coin flip.
- **Two pairs tied exactly at 0.08:** *"Hybrid work lowered quitting"* against *"Attrition rates **dropped** by one third"* (same) and against *"Attrition rates **rose** by one third"* (opposite). No threshold can ever separate those two.
- **With 12 pairs this is an illustration, not a measurement.** But it points the same way as Stage 5 and as two published papers, so we are fairly sure of the direction.

**Test 5: do the five labels come out of a rule you can read?** *(4 claims from our papers)*

We wrote the rule from CERQual (start high, rate down) and Cochrane chapter 12 (count direction, never significance) and printed every step. One example, exactly as the code printed it:

```
CLAIM C1: Working from home lowers employee productivity   kind=descriptive breadth=broad
   evidence links: 3; the paper's own finding: 3; only cited: 0
   counted by PAPER, not by passage: for=['B3'] against=['B1'] both/unclear=['B7']
   sign test on 1 for vs 1 against: p = 1.0000
     -> caution only: this split could be chance. It never sets the label
   RULE 4: 50% of the papers that take a side are for it, under the clear majority
           of 70% -> Disputed
  >>> LABEL: Disputed
```

- **It works, and every line is readable.** No score, no hidden weight, no "the AI felt".
- **Running it found a real fault in our own design.** On the first version, one single paper pointing the other way was enough to label a claim **"Contradicted"**. We added a guard: *one paper can never produce "Disputed" or "Contradicted"*; with one deciding paper the label is **Thin** and the card names that paper. This is the kind of mistake the papers warn about — the effect direction plot paper says the sign test "will arguably misrepresent the synthesis" when the numbers are small.
- **We also learned the five labels are not one ladder.** CERQual has four levels of one thing (confidence). Ours mix two different things: **Disputed** and **Contradicted** are about *direction*, while **Well supported**, **Thin** and **Not enough evidence** are about *strength*. So the rule has to run in two steps — direction first, then rate down — and it cannot be a single four-rung ladder.

**Test 6: how many AI calls, and does it fit a free plan?**

Our 9 papers gave **97 passages each** on average (36 to 252). A cheap word filter, with no model, keeps **321 of 873 (37%)** as possibly carrying a claim, in **45 ms for the whole set** — about 36 candidate passages a paper.

| | 70 papers | 170 papers | 300 papers |
|---|---|---|---|
| Claims: one call a paper, saved (DEC 0-B) | 70 | 170 | 300 |
| Plus a "paper card" pass, if we add it | +70 | +170 | +300 |
| Sides: **one call for each claim–paper pair** | **4,200** | **10,200** | **18,000** |
| Sides: one call for each claim, 10 papers inside | 420 | 1,020 | 1,800 |

- **This is the hard limit of the whole stage.** Groq's free plan allows about 100 calls a day for each model (from Stage 0, not re-measured). **Even the cheapest version — 70 papers, 490 calls — needs five free days.**
- **So for and against cannot be an AI call.** The only version that fits is the one Stage 0 already pointed at: the AI reads each paper **once**, writes the direction into the claim, and "for or against" is then worked out by **code** from the stored directions. That costs **zero extra calls**.
- **Not measured:** how long a real call takes, and whether a free plan gives enough tokens for a whole paper. Both need a key, which we have not asked for.

### Stage 6: What we take from all of this

**In short:** a claim is **one sentence's worth of meaning**, written into a small fixed form, and small is the point: the best models today bind several fields into one correct record only about **43%** of the time, so a big form would mostly be wrong. The biggest lesson of the stage is about *how to ask*: judged in the abstract, "is this a claim" and "do these two disagree" are unreliable (κ 0.30 to 0.63, and κ 0.37 between biologists), but **judged against one closed question, the same people reach κ 0.88 and κ 0.94**. So we never ask the AI about a claim on its own; we always ask it about a claim *with respect to something*. The AI reads a paper once and writes down the direction. **"For or against" is then worked out by code from the stored directions, not by a new AI call** — anything else breaks the free plan at 70 papers. Code can prove a quote is in the paper (83 of 83 in our test), but cannot prove it backs the claim. Code can spot "this is someone else's claim" from a citation marker (89% right), but cannot find the paper's own claim (22%). For the labels we copy CERQual almost exactly: **start at "well supported" and rate down**, with the reason written out; and we copy Cochrane's rule that **counting by statistical significance is not allowed**. The one number the field agrees on is that most apparent disagreement is not disagreement: **44% of claim/evidence pairs differ only in how specific they are**.

| Question | What we take | What we should experiment with |
|---|---|---|
| **6.1** | One claim = one assertion, anchored to one sentence, in a **small** fixed form. **Every question we put to the AI is anchored**: "what does this paper answer to *this*?", never "find the claims". Candidate sentences come from the conclusion first, then the results, then the abstract | Whether a two-pass "paper card" is worth one extra call a paper (Stage 11) |
| **6.2** | Direction and conditions are **fields of their own**, from a closed list. The AI fills them; code never guesses them | Whether conditions can be filled well enough to be shown. It is the weakest field in every paper we read (SciClaim 77.0) |
| **6.3** | The AI marks **own** or **cited** while it reads, as its first decision. Code adds a "cited" flag from citation markers, and **never removes** anything | Whether our 73% recall on "cited" holds on more papers (Stage 12) |
| **6.4** | Two claims are the same when **one piece of evidence could serve both**. Embeddings propose neighbours, they never decide. **Opposite directions can never merge, whatever the likeness** | How many names one thing really gets on our topics |
| **6.5** | Code checks the quote is in the paper, after normalising ligatures and line breaks, then matching **exactly**. **No fuzzy threshold** — we measured that RSCE's 85 passes every fake. **Whether it backs the claim is a separate, weaker judgement** and is shown as such | A small checking model against the AI, if you want it (needs a key) |
| **6.6** | A possible disagreement is **two claims on the same thing with opposite stored directions**. Never from likeness. "Neither" is the most common answer and must be allowed. Expect to **miss roughly half**: every measured system sits at 44 to 57% recall, so the app must say so | How many real contradictions we miss (Stage 12) |
| **6.7** | Before calling it a conflict, compare the **conditions**. CERQual's rule: if the claim's own conditions explain the clash, it is not a conflict. When they differ, say *which* way they differ, from a short closed list, as RSCE does with its six types | **Still our weakest question. No method paper for our own field** — what we have is one working project and one medical thesis |
| **6.8** | CERQual's ladder: start at the top, rate down one level for each serious concern, one more for two or more smaller ones, equal weight, never score it numerically, always write the reason | Whether your reading of a label matches the rule's (Stage 12) |
| **6.9** | Count **papers, not passages**, by direction only. A clear majority is 70%. Show a sign test as a caution, never as the decision. Conflicting papers are left out of the test but **always shown** | Whether 70% suits our field |

#### Our rules for steps 9 and 10

*These are steps 9 and 10 of the 13 steps, in detail. They start with the passages from Stage 4 and the search from Stage 5.*

| # | Who | What happens |
|---|---|---|
| 1 | 🔢 | A cheap word filter marks which passages may carry a claim. In our set it keeps 37% of them, in 45 ms. **It only marks; it never deletes**, as in Stage 4. |
| 2 | 🤖 **once a paper, saved** | The AI reads the paper's marked passages and writes out its claims in the fixed form below. One call. The same paper gives back the saved answer. |
| 3 | 🔢 | For every claim, code checks the quote **is in that paper, word for word**, after normalising ligatures, curly quotes, dashes and words broken at a line end. Normalise hard, then match **exactly**; **never a fuzzy score**, which passes a flipped "not" (Test 1b). A claim whose quote fails is **dropped, and counted on the "what we skipped" list**. |
| 4 | 🔢 | Code checks the page: the quote's first words must be on the page the claim names (the Stage 4 check, 94% in that test). |
| 5 | 🔢 | Code adds a **"cited" flag** when the passage holds a citation marker, and compares it with what the AI said. If the two disagree, the claim is shown with a warning, not deleted. |
| 6 | 🔢 | Claims are grouped: BGE small proposes near neighbours **only as candidates**. Two claims may be joined only if, in addition, **the subject and object agree and the directions agree**. **Opposite directions are never joined, at any likeness.** |
| 7 | 🔢 | A possible disagreement is recorded when two claims share a subject and object but store **opposite directions**. No AI call. **One paper gives one side for one claim**, as in SciFact's own data format, so a talkative paper cannot count twice. |
| 8 | 🔢 | Before it is called a disagreement, code compares the stored **conditions, people and place**. If they differ, it is shown as **"studied different situations"**, not as a conflict. |
| 9 | 🔢 | The label is worked out by the printed rule (below), counting **papers, not passages**. Every step is kept and shown behind "how was this found?". |
| 10 | 🧑 | **Your part:** you see each claim with its quote, its direction, its conditions, its own/cited badge and its label. You can dispute any of them, and your dispute is stored next to it. **On conflicts you decide** whether it is a real conflict or different situations. |

**The fixed form of a claim** *(kept deliberately small, because binding many fields into one record is where models fail)*

| Field | What it holds | Where it comes from |
|---|---|---|
| subject | what does the affecting | 🤖 |
| object | what is affected | 🤖 |
| direction | up · down · no effect · mixed | 🤖, from a closed list |
| relation | causes · is associated with · compares · predicts | 🤖, from a closed list |
| who | the people or unit studied | 🤖 |
| conditions | "only in small teams", "after seeing it err" | 🤖, may be empty |
| quote | the exact words | 🤖, **then checked by code** |
| page | first and last page | 🔢 from Stage 4 |
| source | **own finding** or **cited from others** | 🤖, cross-checked by code |
| belief | observed · argued · hypothesised | 🤖, from a closed list |

**The rule for the five labels** *(direction first, then rate down)*

1. No paper states it as its own finding → **Not enough evidence**.
2. Only **one** paper decides → **Thin**, and the card names that paper. One paper never makes "Disputed" or "Contradicted".
3. More papers against than for → **Contradicted**.
4. Papers take both sides and the "for" share is under 70% → **Disputed**.
5. Otherwise the direction holds. Start at **Well supported** and rate down:
   - one level for each part with **serious** concerns;
   - one more level if there are **two or more** minor or moderate concerns;
   - two levels down or more → **Thin**.
   The four parts, from CERQual: **paper strength** · **fit** (papers that report both sides) · **enough evidence** (papers, judged against how broad and how explanatory the claim is) · **closeness** (do the papers' people and conditions match the claim's).
6. A **sign test** on the for/against counts is shown as a caution when the split could be chance. **It never sets the label**, and the app never writes "statistically significant".

#### Every fixed number that is left

| Number | What it does | Can the topic or claim change it? |
|---|---|---|
| **70% for a clear majority** | Under it, both sides present → Disputed | No. It comes from the effect direction plot paper, step 1c. **Yours to change** |
| 2 papers for a plain descriptive claim | The lowest "enough evidence" before a concern | **Yes**: ×1 narrow, ×1.5 normal, ×2.5 broad claim |
| 4 papers for an explanatory or conditional claim | The same, for claims that explain or set conditions | **Yes**, the same multipliers. CERQual gives no number at all, so these are **ours**, not borrowed |
| "two or more smaller concerns cost one level" | The rate-down step | No. CERQual's own wording |
| 1 deciding paper | Below this, no Disputed and no Contradicted | No |
| 10 papers for each claim | How many the side-judging sees, from Stage 5 | No |
| p = 0.05 for the caution note | When the app warns the split could be chance | No, and it is only a note |
| 5 words | The window size when a quote is checked piece by piece | No |

*CERQual says plainly not to turn these into a score, and we do not: the numbers choose **which sentence of explanation** is shown, and the explanation is always shown with the label.*

### Stage 6: Decision

**Final decision: agreed by you on 2026-12-22.** Your words: *"Approve Stage 6"*. All seven choices, 6-A to 6-G, are confirmed as suggested, with no changes.

| # | Choice | Suggestion | Your answer |
|---|---|---|---|
| **6-A** | What is one claim, and what do we store? | One assertion anchored to one sentence, in the small 10-field form above. Fields come from closed lists where possible | **Yes, 2026-12-22** |
| **6-B** | How is "for or against" decided? | **By code, from the directions the AI already stored.** No AI call for it. An AI call only when you click "check this" | **Yes, 2026-12-22** |
| **6-C** | How is a quote checked? | Code normalises the text, then needs an **exact** match. **No fuzzy threshold.** A failed quote drops the claim and is counted. Whether it *backs* the claim is shown as a weaker, separate judgement | **Yes, 2026-12-22** |
| **6-D** | How are the same claims merged? | Subject, object and direction must all agree. Embeddings only propose. **Opposites never merge** | **Yes, 2026-12-22** |
| **6-E** | Real conflict or different situations? | Conditions are compared first. If they differ, it is shown as "studied different situations", and **you** decide | **Yes, 2026-12-22** |
| **6-F** | How are the five labels reached? | The printed rule above: direction first, then CERQual's rate-down, with the reason always shown. Papers are counted, never passages | **Yes, 2026-12-22** |
| **6-G** | Do we count with a sign test? | Yes, but only as a caution note next to the label, never as the decision, and never called "significant" | **Yes, 2026-12-22** |

**What this changes in our plan**
1. **Step 10 of the 13 steps is now pure code.** It was already marked 🔢, and Test 6 shows why that is the only version that fits a free plan.
2. **Step 5 gets one more job:** the Stage 4 reader must strip running page headers properly. Test 3 found one unstripped header taking 7 of the top 10 places for a claim.
3. **Step 9 now has a quote check that normalises the text**, not a plain string search. Without it, 30% of honest quotes would be thrown away.
4. **Stage 7 inherits a warning:** a claim's label must not be recomputed per passage. Counting passages instead of papers would make a single talkative paper look like agreement.

**How sure we are**
- **Fairly sure:** code can prove a quote is in a paper · a plain string search is not enough, and a **fuzzy** one is worse · citation markers find cited claims but nothing finds own claims · likeness can never separate a claim from its opposite · counting by statistical significance is not allowed · most apparent disagreement is a difference of scope · an AI call for every claim–paper pair does not fit a free plan · **anchoring the question is what makes the judgement reliable** (κ 0.88 and 0.94 anchored, against 0.30 to 0.63 and 0.37 unanchored) · we will miss roughly half of the real contradictions.
- **Less sure:** the 70% majority, and our 2 and 4 paper starting points. 70% comes from one public health paper; the 2 and 4 are **ours**, with no paper behind them · that word rules never flip a side (30 pairs) · that 37% of passages carry a claim (9 papers).
- **Not known:** how well an AI fills the **conditions** field on our topics. Every paper we read says it is the weakest field, and we have not tested it, because that needs a key · whether a person would label for/against as I did · how long a real call takes and whether a free plan's token limit fits a whole paper · whether 9 papers behave like 170.

**What an AI judged, and what a person judged**
- **Every "gold" label in Tests 2, 3 and 4 was written by an AI (me).** No person has checked one of them. So "67% agreement" means "a rule agreed with an AI's reading 67% of the time", not "the rule is 67% right".
- **Tests 1, 5 and 6 need no judgement.** They are code against code, or arithmetic.
- **Nothing in the Findings section is my own reading reported as a result.** Every number there is the paper's own.

**What we could not read**
- **Cochrane Handbook chapter 12**, the book that actually sets the vote counting rules. You allowed `training.cochrane.org`, but it sends readers on to `www.cochrane.org`, which is still not allowed. **What we have about Cochrane's rules is second hand**, from the two papers that quote it. If you allow `www.cochrane.org` we can read the chapter itself.
- **CERQual paper 6 (relevance)**: the one part of the CERQual series we could not open. We have the other five.
- **[Automatic identification of potentially contradictory claims](https://doi.org/10.1109/bibm.2015.7359808) (2015)**: behind an IEEE paywall, no open copy. It is by the same author as the 2016 thesis, which we did read in full.
- **[Using Large Language Models for Hypotheses and Claims Extraction](https://doi.org/10.1145/3701716.3717752) (2025)**: you allowed `dl.acm.org`, but we ran out of this session before reading it.
- **The `effdir` repository** (the effect direction plot template) returned nothing for either branch name, so only its paper was read.
- **Read after you allowed the sites:** the 2016 contradiction thesis in full, and the `allenai/scifact` and `RSCE` repositories (their README, data schema and settings file, not their full source).
- **SciClops (2021)** and **MuSciClaims (2025)**: downloaded, skimmed, not read closely. They are about checking news against papers, which is not our job.
- **Papers marked ✅** here: we read the method, the results and the limits, not every page.

**Code licences:** rank-bm25 and rapidfuzz (Apache-2.0 / MIT) · pymupdf (AGPL-3, already noted in Stage 4) · [RSCE](https://github.com/Laaksh1205/RSCE) (MIT, as recorded in Stage 0) · [allenai/scifact](https://github.com/allenai/scifact) (Apache-2.0) · the `effdir` template: not checked, the repository returned nothing · SciClaim, SciCite, SciFact and SciFact-Open are datasets, and their terms were not checked because we did not download them.

---

## Change history

| Date | Change |
|---|---|
| 2026-12-22 | File created. Stage 0 written, with a first draft of our framework. |
| 2026-12-22 | Stage 0 confirmed by you. Step 5 now uses findings and theory, not findings alone. |
| 2026-12-22 | Stage 1 written: findings, our own small test and suggested rules. |
| 2026-12-22 | Stage 1 confirmed by you: 1-A, 1-B and 1-C. |
| 2026-12-22 | The whole file reorganised in your format: questions, findings paper by paper, what we take, decision. |
| 2026-12-22 | Stage 1: second test added (keywords, filters, search by meaning, DOAJ), with what we take from it. |
| 2026-12-22 | Stage 2 written: findings, our own tests on a harder topic, and suggested choices 2-A to 2-F. Waiting for your yes. |
| 2026-12-22 | Stage 2 confirmed by you: 2-A to 2-F, with your changes. DOAJ removed, no journal filters while collecting, metadata saved for every paper. |
| 2026-12-22 | Stage 3 written: findings, our own tests on two topics, and suggested choices 3-A to 3-F. Waiting for your yes. |
| 2026-12-22 | Stage 3 changed after your question: the adaptive stopping rule leads, the fixed numbers stay as a guide (3-B). Test 9 and a list of every fixed number added. The other choices wait for your yes. |
| 2026-12-22 | Stage 3 confirmed by you: 3-A to 3-F, with your change to 3-B (the adaptive rule leads, the fixed numbers stay as a guide). |
| 2026-12-22 | Stage 4 written: findings, our own tests (stopped early by you), and suggested choices 4-A to 4-F. Only tools for free hosting, and only BGE small. Waiting for your yes. |
| 2026-12-22 | Stage 4 confirmed by you: 4-A to 4-F. |
| 2026-12-22 | Stage 5 written: findings, our own small tests, and suggested choices 5-A to 5-E. Waiting for your yes. |
| 2026-12-22 | Stage 5 confirmed by you: 5-A to 5-E. |
| 2026-12-22 | Stage 6 written: findings from the papers, six small code-only tests, and suggested choices 6-A to 6-G. Waiting for your yes. |
| 2026-12-22 | Stage 6 extended after you allowed five sites: the 2016 contradiction thesis read in full, and the `allenai/scifact` and `RSCE` repositories read first-hand. Added Test 1b, which shows RSCE's fuzzy quote check passes every fake we made. Still waiting for your yes. |
| 2026-12-22 | Stage 6 confirmed by you: 6-A to 6-G, with no changes. |
