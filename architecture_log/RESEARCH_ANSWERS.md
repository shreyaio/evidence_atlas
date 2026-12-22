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
| 3 | Ranking and how many to show | Not started | - |
| 4 | Reading and splitting | Not started | - |
| 5 | Finding passages | Not started | - |
| 6 | Claims, evidence, disagreement | Not started | - |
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
