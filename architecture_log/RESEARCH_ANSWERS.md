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
| 2 | Getting the papers | Not started | - |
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
| 2 | **Search** | 🔢 | Code joins the words into searches, sends them to OpenAlex and DOAJ, reads every results page, and logs every search. One extra search looks for papers that disagree. | PARIS (what went wrong there) | Stage 2 |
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

1. **Collect** with our keywords in title + abstract on OpenAlex, plus title keywords on DOAJ.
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

## Change history

| Date | Change |
|---|---|
| 2026-12-22 | File created. Stage 0 written, with a first draft of our framework. |
| 2026-12-22 | Stage 0 confirmed by you. Step 5 now uses findings and theory, not findings alone. |
| 2026-12-22 | Stage 1 written: findings, our own small test and suggested rules. |
| 2026-12-22 | Stage 1 confirmed by you: 1-A, 1-B and 1-C. |
| 2026-12-22 | The whole file reorganised in your format: questions, findings paper by paper, what we take, decision. |
| 2026-12-22 | Stage 1: second test added (keywords, filters, search by meaning, DOAJ), with what we take from it. |
