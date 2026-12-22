# Research answers

**This is the one file we keep updating.** The questions are in [RESEARCH.md](RESEARCH.md). The answers, test results and your confirmations are here, one section for each stage.

**Your words (2026-12-22):**
> "yes start and then i want you to keep updating only one document, you will update research_ansers.md it has not been created yet, you will create and then section by section update it with findings and confirmations, you can also update the claude.md command to update things in reserach.md
> start with stage 0"

## Where we are

| Stage | Status | Confirmed by you |
|---|---|---|
| [0 Whole frameworks](#stage-0-whole-frameworks-close-to-ours) | Finished: findings and our base framework | **Yes, 2026-12-22.** [What you confirmed](#what-you-confirmed) |
| [1 Keywords](#stage-1-from-your-question-to-good-keywords) | Findings ready, with a suggestion | **Not yet.** [What waits for you](#what-waits-for-you) |
| 2 Getting the papers | Not started | - |
| 3 Ranking and how many to show | Not started | - |
| 4 Reading and splitting | Not started | - |
| 5 Finding passages | Not started | - |
| 6 Claims, evidence, disagreement | Not started | - |
| 7 Main themes | Not started | - |
| 8 Relationships | Not started | - |
| 9 The map as a whole | Not started | - |
| 10 The details section | Not started | - |
| 11 Rules for the AI | Not started | - |
| 12 Proving it works | Not started | - |

**Who does the work, in every table below:** 🔢 a calculation, the same every time if we fix the settings · 🤖 an AI model call · 🧑 a person

---

## Stage 0: Whole frameworks close to ours

**Questions:** [0.1 to 0.8](RESEARCH.md#stage-0-whole-frameworks-close-to-ours) · **Last updated:** 2026-12-22

**Final decision (confirmed by you, 2026-12-22):**
- **The 13 steps below are our base framework.** Each step is still tested before a tool is chosen.
- **The AI reads each paper once** to write down its claims, and the answer is saved.
- **Main themes are found by calculation, not by an AI.** The AI only gives them a name.
- **We use findings and theory**, not findings alone. Each is labelled, so a theory is never shown as tested proof.

### The short answer

**No existing framework does what you want from start to end.** Each one is strong in one part. So our base framework is a combination, and every step below names where it comes from.

**Five things we learned that shape the design:**

1. **Repeatable themes are possible, but a group made by calculation is not automatically a real theme.** In the closest study to your idea, three people threw out 21 of 76 calculated topics (27%). So we calculate the themes, then test them, and then you approve them.
2. **Rules that exist only as instructions to an AI get skipped.** The makers of PARIS checked their own two runs and found this again and again. Anything that must always happen has to be done by code.
3. **An AI must never write the numbers.** In one PARIS run, four files gave four different counts for the same papers: 114, 117, 125 and 123.
4. **The usual small checker for contradictions misses more than half of them.** RSCE's found 54 of 122. It can sort the list, but it must not decide what is dropped.
5. **None of them calculates how many papers to show.** Your adaptive threshold would be our own part. It needs the most care, in Stage 3.

### Our base framework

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

### The methods compared

| Method | Finds themes or structure with | Uses AI calls for | Person steps in | Tested how | Main weakness |
|---|---|---|---|---|---|
| [Computational Grounded Theory](https://github.com/lknelson/computational-grounded-theory) (2017) 🟨 | 🔢 topic model with a fixed seed, tried with 20, 30, 40 and 50 topics | Nothing | Picks the number of topics, reads the top texts | One study of women's movement texts | A person must choose the number of topics |
| [CGT revisited](https://doi.org/10.1177/20539517221080146) (2022) 🟥 | Criticises the method above | - | Much more than above | - | Not read in full |
| [Human-in-the-loop CGT](https://arxiv.org/abs/2506.06083) (2025) ✅ | 🔢 topic model, then a second one guided by keywords, which gives main topics and subtopics | Nothing | Codes a sample first, judges every topic, reads 550 posts | About 52,000 Reddit posts, 3 judges | About 15 hours for each judge |
| [Thematic synthesis](https://doi.org/10.1186/1471-2288-8-45) (2008) ✅ | 🧑 line-by-line codes → descriptive themes → analytical themes | Nothing | Everything | 8 studies: 36 codes → 12 themes → 6 final themes | By hand |
| [HICode](https://aclanthology.org/2025.emnlp-main.1580/) (2025) ✅ | 🤖 labels, then 🤖 groups them, 100 labels at a time | Everything | Writes the goal | 3 text sets, 5 runs each | Many calls, and results differ between runs |
| [Taxonomy generation](https://aclanthology.org/2025.emnlp-main.788/) (2025) ✅ | 🔢 Gaussian grouping of embeddings, top down | Summaries and names | - | 156 expert theme trees, computer science | A paper can be in only one group |
| [Atlas of Human-AI Interaction](https://arxiv.org/abs/2509.25499) (2025) ✅ | 🤖 and 🔢 merge names, then build a tree | Choosing papers, claims, merging, tree | Explores it | 10 people did tasks, 5 of them with the Atlas | Its makers have not yet had experts check the claims |
| [Nanopublications](https://doi.org/10.1109/eScience51609.2021.00010) (2021) 🟥 | - (compares claims stored in a fixed form) | Not known | Not known | Social science studies | Not read in full |
| [GraphRAG](https://arxiv.org/abs/2404.16130) (2024) ✅ | 🔢 finds groups in a graph (Leiden, fixed seed) | Building the graph, summaries, answers | - | An AI compared the answers | Answers come from summaries, not from quotes |
| [OpenScholar](https://arxiv.org/abs/2411.14199) (2026) ✅ | - (answers questions, no map) | Writing, improving and checking its answer | - | 16 experts, 108 questions | Did not always find the best papers |
| [PARIS](https://arxiv.org/abs/2611.12222) (2026) ✅ | 🤖 and 🔢 mixed | 15 AI agents | 3 approval points | 2 own runs, no outside check | Skipped rules, drifting counts |
| [RSCE](https://github.com/Laaksh1205/RSCE) (code) ✅ | - (pairs of claims, no themes) | Claims, final judgement, report | - | 338 claim pairs, only the small checker | Biomedical only, always 25 papers |

✅ read: the method, results and limits · 🟨 code read, paper blocked · 🟥 only the summary

**Four more that helped:** [TrialMind](https://arxiv.org/abs/2406.17755) (search and choosing papers), [meta-pipe](https://arxiv.org/abs/2606.28363) (full review chain), [LLM-TA](https://arxiv.org/abs/2502.01620) (themes from interviews), and [COVID-19 contradictions](https://aclanthology.org/2023.acl-short.61/) (a small trained checker).

### Answers to the eight questions

#### 0.1 Which computer-assisted grounded theory frameworks exist, and what are their steps?

- **The original (Nelson):** calculate patterns → a person reads the most typical texts → confirm the patterns with other calculations.
- **The 2025 version adds what was missing.** People first code a small sample by hand. The calculated topics are then compared with it. Of 13 comparable human codes, the topic model found 12 and missed one.
- **It also compares four other versions.** None of them checked the topics from outside, and one relied almost only on the computer.
- **AcademiaOS** does it all with AI calls: codes → themes → bigger themes → a theory. It was tested with a survey of 19 people, not for correctness.

**What we take:** the order *calculate → read → confirm*, and comparing with a small hand-made sample.

#### 0.2 Which systems turn papers into a graph of claims?

- **Atlas** is the closest. From 31,741 papers it took 308,802 claims. Each claim has a fixed form: an effect (increases, decreases, no effect), a comparison, or a property. It also stores who was studied.
- **The same thing has many names.** Atlas found 54 names for one kind of chatbot. It uses embeddings to find 8 similar names, then an AI decides if they are the same.
- **Single links are weak.** At the most detailed level, a typical link had **one** paper behind it. Between bigger groups it had 6. So our lines should connect **themes**, and open to the single claims.

**What we take:** the form of a claim, merging names, and lines between themes.

#### 0.3 How do full literature review systems work?

- **All follow the same chain:** question → searches → choose papers → take out facts → write. The better ones stop for a person.
- **TrialMind** splits the question into parts and lets the AI add terms. Its searches found 78% of the right studies on average, against 19% for a simple human-made search. But it collected very many papers to do that (over 22,000 for one group of reviews), it is medical, and its makers ran the test.
- **PARIS shows how a search fails without a warning:** in one run, the AI read only the first five or six results of most searches, and saved short paraphrases instead of the real summaries. Everything after that was built on them.

**What we take:** splitting the question, a person at the important points, and code for the whole search.

#### 0.4 How do AI theme frameworks work, and where does a person step in?

- **The usual way:** cut the text up → short labels → group the labels → name the themes.
- **HICode matched people better** than two other AI methods on two of three text sets. On the hardest set, two of the original researchers judged 72% of its themes right, and it found 74% of theirs. The two agreed only weakly with each other.
- **LLM-TA:** letting the AI criticise and redo its own themes gave mixed results. The measured match with human themes went down a little, but the one expert liked them best.
- **LLM-in-the-loop:** a person and an AI discuss the labels until they agree. A new third person then agreed much less with both of them. So "the person and the AI agree" is not proof.

**What we take:** small to large, and you approve at the end. Approval needs a clear definition for each theme.

#### 0.5 Which rules from doing it by hand can we turn into steps?

From thematic synthesis:

| Rule by hand | Our step |
|---|---|
| Only text that reports results counts as data | Mark what the paper itself adds. We go wider than this rule and keep theory too, because a theory paper may have no results. |
| Every sentence gets at least one code | Count what fits no theme, and show it |
| Look again at all text under one code | Check that each theme holds together |
| Put the review question aside while making themes | Group by what the papers say, and compare with your question afterwards |
| Look on purpose for studies that disagree | One extra search for the other side |
| Check which study adds what | Remove one paper at a time, and see if a theme disappears |

- **The last step, "analytical themes", goes beyond what the papers say.** The authors call it the hardest and most debated step. I suggest we **stop at descriptive themes**, because every theme must have evidence.
- They also name **saturation** (stop when new papers add no new ideas) as a better goal than finding everything. They say it is not yet clear how to do that in practice.

#### 0.6 Which systems find contradictions, and how?

- **RSCE uses a funnel:** similar claims by embeddings → small checker → AI judge. The AI also decides whether two papers truly disagree or only studied different people or situations.
- **Its small checker** was right in 54 of 62 alarms (87%), but found only 54 of 122 contradictions (44%). These are the project's own numbers, on medical claims.
- **The COVID-19 study** trained its own small checker. It found 57% of the contradictions. The data for it was 778 pairs of claims, labelled by clinically trained people.
- **Nanopublications** use the origin of a claim to explain **why** two claims conflict.

**What we take:** find possible disagreements by **direction** (increases against decreases), use the small checker only for sorting, and always store who was studied, so that we can explain a conflict.

#### 0.7 Which parts are fixed calculations, and which need an AI?

| Part | Calculation is enough? | Why we think so |
|---|---|---|
| Sending searches, duplicates, counting | **Yes, always** | PARIS failed where an AI did it |
| Ranking papers | Partly | Asking an AI about each criterion ranked 1.3 to 2.6 times better than embeddings in TrialMind. That costs calls for every paper. |
| Grouping into themes | **Mostly yes** | See below |
| Naming themes | No | All the newer methods use an AI or a person |
| Finding claims | No | Every system here used an AI or a trained model |
| Finding possible disagreements | Yes, if claims store a direction | Same idea in RSCE and nanopublications |
| Judging a relationship | No | RSCE needs its AI judge to notice different situations |

**Good news for your idea of repeatable themes.** The taxonomy study tried grouping papers with **only their own summaries (abstracts) and embeddings**, and again with extra AI-written texts. The match with the experts' groups was almost the same: **57.1 against 57.8** out of 100. *This was a side test on 25 topics, run once, and an AI still wrote the group names.*

**Not settled: grouping by calculation or by AI?** HICode's makers found AI grouping more reliable in early tries, but show no numbers. The taxonomy study found that calculation plus AI beat AI alone (60 against 52). We test both in Stage 7.

**How many groups?** The usual automatic measure (silhouette score) did **not** help in the taxonomy study. The fixed-seed graph method (Leiden) does not need the number in advance, though it has settings of its own. So it is a candidate next to HDBSCAN and Gaussian grouping.

#### 0.8 How were whole systems tested, and where did they fail?

- **Most were not tested as a whole.** Usually one part was tested, often by the makers.
- **OpenScholar is the best tested.** Removing its second ranking of passages hurt citations the most: from 48 to 28 with its own model, and from 40 to 23 with GPT-4o (out of 100). So, in this test, **finding the right passage mattered more than polishing the answer.**
- **GraphRAG** gave broader answers than normal RAG (preferred in 72 to 83% of comparisons). Normal RAG was more direct. An AI was the judge. The test did not measure invented content.
- **People also disagree about themes.** In the human-in-the-loop study, agreement was only "fair" (0.21 to 0.38, where 1 is perfect). So 100% is not a realistic goal for our themes.

**What we take:** test every step alone, and also the whole chain. Compare with how much two people agree.

### Where the findings disagree with our plan

1. **"The AI mainly for relationships" (DEC-051) is a little too narrow.** No method here gets claims with a direction and conditions without an AI or a trained model. I suggest one AI reading for each paper, saved forever.
2. **Themes can be repeatable, but not trusted blindly.** That is why step 8 exists.
3. **The adaptive number of papers has no ready example here.** The PARIS paper points to statistical rules for when to stop screening ([Callaghan and Müller-Hansen, 2020](https://doi.org/10.1186/s13643-020-01521-4)). That is where Stage 3 can start.

### How sure we are

- **Fairly sure:** code for everything that can be code · one shared evidence store · small to large themes · quotes checked by code · good passage search matters most.
- **Less sure:** that grouping findings and theory sentences works on 30 to 100 papers. The studies grouped whole papers, posts or labels. **None grouped such sentences from research papers.** We also do not know yet how well we can tell findings, theory and background apart.
- **Not known:** how often an AI judges relationships between *themes* correctly. We found no test of it.
- **None of this is tested by us.** The numbers come from the papers.

### What we could not read

- **CGT revisited** and **Nanopublications:** only their summaries. You allowed the sites (SAGE and VU Amsterdam), but they refuse automated readers. [CGT revisited](https://doi.org/10.1177/20539517221080146) is free to read, so you could open it in your browser and give me the PDF. It matters most, because it criticises calculated themes. A [later study](https://arxiv.org/abs/2604.03643) sums up its message the same way as we do: a person must direct and check every calculated step.
- **Nelson's paper (2017):** the same problem. I read her code instead, which shows all three steps.
- **AutoTheme** (2026): only the summary.
- PARIS, RSCE and the others were read, not run.

### What you confirmed

| # | Choice | Your answer |
|---|---|---|
| **0-A** | The 13 steps are our base framework | **Yes**, with step 5 changed to findings and theory |
| **0-B** | The AI reads each paper once to write down its claims, and the answer is saved | **Yes** |

**Your words (2026-12-22):**
> "Approve both"

> "why are you taking in consideration only the findings? [...] Why can't it be something else, like some theoretical aspect? How would you even identify that it is just findings?"

> "yes, change it to findings and theory, then record my approval. Don't start stage one."

**How we would identify them, without an AI (to test in Stage 4):**
1. **By section heading.** Keep the abstract, results, discussion, conclusion and theory sections. Skip background and methods.
2. **By wording.** "We found" points to a finding. "We argue" or "we propose" points to theory.
3. If only the abstract is available, use that.
4. Compare this with simply using all the text.

### Sources

*Read: the method, results and limits, not every page or appendix.*

- **In full or nearly:** [Thematic synthesis](https://doi.org/10.1186/1471-2288-8-45)
- **Main parts:** [Human-in-the-loop CGT](https://arxiv.org/abs/2506.06083) · [HICode](https://aclanthology.org/2025.emnlp-main.1580/) · [Taxonomy generation](https://aclanthology.org/2025.emnlp-main.788/) · [Atlas](https://arxiv.org/abs/2509.25499) · [GraphRAG](https://arxiv.org/abs/2404.16130) · [OpenScholar](https://arxiv.org/abs/2411.14199) · [PARIS](https://arxiv.org/abs/2611.12222) · [meta-pipe](https://arxiv.org/abs/2606.28363) · [COVID-19 contradictions](https://aclanthology.org/2023.acl-short.61/) · [LLM-in-the-loop](https://aclanthology.org/2023.findings-emnlp.669/) · [LLM-TA](https://arxiv.org/abs/2502.01620)
- **Some parts only:** [TrialMind](https://arxiv.org/abs/2406.17755) · [AcademiaOS](https://arxiv.org/abs/2403.08844)
- **Code, licence checked in the project:** [Nelson](https://github.com/lknelson/computational-grounded-theory) (BSD-3) · [RSCE](https://github.com/Laaksh1205/RSCE) (MIT) · [GraphRAG](https://github.com/microsoft/graphrag) (MIT) · [OpenScholar](https://github.com/AkariAsai/OpenScholar) (Apache 2.0) · [HICode](https://github.com/mianzg/HICode) (**no licence file, so we may use the idea but not the code**)

---

## Stage 1: From your question to good keywords

**Questions:** [1.1 to 1.11](RESEARCH.md#stage-1-from-your-question-to-good-keywords) · **Last updated:** 2026-12-22

**Final decision: none yet.** Everything below is a finding or a suggestion. It waits for your yes.

### The short answer

**The AI should suggest words. Code should build the search. You should approve the words.** No method we read is good enough alone.

**Five things we learned:**

1. **Similar words help the most.** In our test, adding them found 1.4 to 8 times as many good papers as one word for each idea.
2. **Use two ideas in a search, not three or more.** Every extra idea joined with AND loses good papers.
3. **An AI should not write the finished search.** In one study, 1,771 of 11,200 searches written by AI had wrong brackets, and results changed between runs.
4. **"Not" does not work in a search by meaning.** Asking for "not about schools" gave *more* papers about schools.
5. **Keywords alone are not enough.** Our best normal search still missed 30% to 77% of the good papers. Stage 2 must add another way to find papers, such as following references.

### Our suggested rules

*This is step 1 of the 13 steps, in detail. Nothing here is final.*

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

### Our own small test

**This is a real run, on OpenAlex, on 2026-12-22.** We took 4 topics and 8 published reviews, two for each topic. The papers those reviews cite are our "good papers". Then we counted how many each search found in titles and abstracts.

*Each cell: good papers found (all papers returned).*

| Search | Remote work and productivity (83 good papers) | Gamification and motivation (161) | Advice from algorithms and trust (137) | Social media and well-being (111) |
|---|---|---|---|---|
| The whole question typed in | 0% (206) | 2% (320) | 0% (40) | 1% (1,331) |
| Two ideas, one word each | 13% (2,670) | 30% (16,748) | 3% (56,416) | 22% (16,194) |
| **Two ideas, with similar words** | **70%** (12,646) | **43%** (39,330) | **23%** (135,249) | **52%** (47,213) |
| Three ideas, with similar words | 59% (9,791) | 39% (27,962) | 18% (52,932) | 35% (26,347) |
| Only the topic, with similar words | 81% (47,610) | 53% (88,973) | 50% (6.8 million) | 72% (901,120) |

**What else we tested:**

- **Many small searches or one big one?** Little difference when we looked at the same number of papers. Pairs found 55, 29, 31 and 48 good papers. One big search found 51, 40, 29 and 49. **One big search is simpler.**
- **OpenAlex's own order is not good enough.** The first 200 results of the big search held only 18, 6, 14 and 6 good papers. We need our own ranking (Stage 3).
- **Leaving words out with NOT lost good papers in all 4 topics:** 58 → 49, 69 → 64, 32 → 28, 58 → 56.
- **"Not" in the search by meaning made it worse.** Papers about the unwanted subject went from 1 to 16 of 50, and from 16 to 38 of 50. Only these two topics finished, because OpenAlex limits this search for free users.
- **Learning new words from 10 good papers** helped in 2 of 4 topics (26 → 36 and 53 → 62). In one topic it only added noise. In one it found no useful words. It also suggested junk such as "john wiley". **So a person must choose.**

**Limits of this test:** only 4 topics and one run. An AI (me) wrote the words, before looking at the good papers. Reviews also cite background papers, so 100% is not possible. A good paper that the reviews did not cite counts as a miss.

### Answers to the eleven questions

**1.1 How to break down a question?**
- **Works:** simple blocks, one for each idea. More blocks give fewer papers.
- **Weak:** PICO (patients, treatment, comparison, outcome) is made for medicine. A review found only 3 studies that tested it, and could not say it is better. SPIDER missed 5 of 18 good papers in one test. STAR is new and shows only examples, not a test.
- **We suggest:** simple blocks, at most two in the search.

**1.2 When does splitting into smaller questions help?**
- **Works:** for *ranking* the papers. There it raised the score by 3.9 to 7.6 points. It can also help when one answer needs several steps.
- **Fails:** for the *first search*. There it lowered the score by 1.6 to 4.3 points, and small questions can drift away from yours.
- **We suggest:** keep the question whole. Split it only if it really holds two questions, and show you the split.

**1.3 What is a good keyword, and which method picks them?**
- **A good keyword** finds good papers, does not bring too many others, and has one meaning. This is our own description.
- **No method wins everywhere.** In a test on 9 sets of texts, simple word counting (TF-IDF) was hard to beat. KeyBERT was weak with its normal settings: it scored 0 on three sets in one study. The authors of that study were testing their own method against it.
- These methods take words *from a text*. One question is too short for them. They can only help on papers already found.
- **None of these studies tested if the words make a good search.**
- **We suggest:** none of them for the question. For the second round, start with simple counting of phrases.

**1.4 Words that appear together, or the AI's guess?**
- **Neither wins alone.** In a study with medical searches, words from known good papers were better when nobody edited them. Words from people's ideas were better after a person removed the bad ones. Neither beat the original search made by experts.
- litsearchr, the tool in your list, finds phrases that appear together. But **a person still has to group them by hand**.
- **We suggest:** both. First the AI's words, then words from good papers, and you choose.

**1.5 How to pair the words?**
- **Works:** OR between similar words, AND between ideas. This answers ASK-04: **two ideas, not three**.
- **Fails:** letting an AI write the whole search. One group reported few wrong papers, but many good ones missed. A second group could not repeat the results. Newer models do better, and good example papers help a lot: searches from several of them together found 74% of the good papers, close to the 72% of experts, but with many wrong papers too.
- **We suggest:** the AI gives only lists of words. Code adds the brackets, AND and OR.

**1.6 When do similar words help, and when do they harm?**
- **Help:** in a search by words. See our test.
- **Harm:** in a good search by meaning. There they often add noise. AI words also fail when the AI does not know the topic, or the question has two meanings.
- **We suggest:** similar words only in the search by words. The search by meaning gets your plain question. This is our answer to RISK-42, and we keep testing with and without.

**1.7 Can the first papers teach us better words?**
- **Yes, sometimes.** One study won on 34 of 54 questions, but lost on 15. Another was best with only 3 papers. With more, it drifted.
- **The danger:** if the first papers are wrong, the new words are wrong too.
- **We suggest:** one round only, from papers *you* marked, never from the top results alone.
- **For Stage 2:** following references did better than new words. In three software reviews the search found 43% to 80% of the papers, and one round of following references brought it to 90% to 100%.

**1.8 Words with two meanings?**
- **Works:** look at what is really in the collection, instead of asking the AI to guess. One study gained 23% this way.
- **We tried a free check:** the share of papers by field. "Agent" is mostly medicine (31%). "Conversational agent" is mostly computer science (47%).
- **We suggest:** if the fields do not fit, show you the meanings with example titles, and suggest a longer phrase.

**1.9 How to find papers for and against?**
- A neutral question can still give one-sided results. In one study even "against" questions often gave papers in favour.
- **Papers with no effect hide.** In one medical topic, only 12 of 28 papers named the outcome in the title, abstract or keywords. The effect looked bigger when the others were missed (1.10 instead of 1.03).
- **Good-news words or bad-news words alone always found fewer papers** than the neutral search in our test.
- **We suggest:** keep "increase" and "harm" out of the main search. Use one extra search with words such as "no effect", "no significant difference" and "decrease". Tell you if few opposing papers were found. *We have not tested how well this extra search works.*

**1.10 How to join your question, scope and own keywords? What weight for each?**
- Joining several versions of a search helps. Most of the gain came from the first 5 to 10 versions, but that was a test on web pages.
- **We found no study about the weights.** So we do not suggest numbers.
- **We suggest:** your question and keywords make the blocks. Your scope helps the ranking, and does not cut papers from the search. Start with equal weights and test them in Stage 3. If your question and your keywords do not fit together, the app asks you.

**1.11 How to say what you do not want?**
- **Fails:** "not" in a search by meaning. Almost all such models were near guessing in one study. In another, most scored *below* guessing.
- **Risky:** NOT in a search by words. A good paper can mention the unwanted word once.
- **Better:** let a checking model read the papers one by one, after the search. The best scored 65% to 77%, where guessing gives 25%. That is still not safe enough to delete papers.
- **We suggest:** rule 8 above. Nothing disappears without you seeing it.

### Where the findings disagree with our plan

1. **Step 1 of the 13 steps says to give each part "words to leave out".** We should still ask for them, but use them *after* the search. The 13 steps do not change.
2. **Step 2 says one extra search for papers that disagree.** The findings support this, but it is not enough alone. Stage 3 should also check that opposing papers are not ranked too low.

### How sure we are

- **Fairly sure:** similar words help a search by words · extra ideas lose papers · code must build the search · "not" fails in a search by meaning · a person must approve the words.
- **Less sure:** how many similar words are best · the second round · which "against" words work. Most studies are about medicine or web search, not our field.
- **Not known:** the best weights · how well the extra "against" search works for information systems.
- **Still to prove:** all of this again with your own topic, when we have a proper test set.

### What we could not read

- **The litsearchr paper (2019):** the site blocks automated readers. I read its code and guide instead.
- **The SPIDER paper (2012):** I only know it from the study that tested it.
- **UMP comparison of keyword methods (2021):** only the summary. **Kim and Kan (2009):** only skimmed.
- **AtomRAG (2026):** not read.
- **A survey about asking the user to clarify a question:** not read. It matters for 1.8.
- The code of litsearchr and KeyBERT was read, not run.

### What waits for you

| # | Choice | We suggest |
|---|---|---|
| **1-A** | The 8 rules are how a question becomes searches | **Yes** |
| **1-B** | Things you do not want: remove them strictly, or move them to a list you can see? (ASK-01) | **Move them to a list.** Strict only if you ask for it. |
| **1-C** | If your question and your keywords do not fit together, who wins? (ASK-06) | **The app asks you.** |

### Sources

*Read: the method, results and limits, not every page or appendix.*

- **Breaking down the question:** [PICO review](https://doi.org/10.5195/jmla.2018.345) · [PICO and SPIDER compared](https://doi.org/10.1186/s12913-014-0579-0) · [STAR](https://doi.org/10.21203/rs.3.rs-6475550/v1) (not checked by reviewers yet) · [When to split a question](https://arxiv.org/abs/2606.08577) · [PruneRAG](https://arxiv.org/abs/2601.11024)
- **Keywords:** [Keyword methods on 9 sets](https://arxiv.org/abs/2003.04628) · [RaKUn 2.0](https://arxiv.org/abs/2208.07262)
- **Building the search:** [Word counts or ideas](https://doi.org/10.1007/s10791-020-09381-1) · [ChatGPT for searches](https://arxiv.org/abs/2302.03495) · [Trying to repeat it](https://arxiv.org/abs/2411.14914) · [Testing it again](https://arxiv.org/abs/2505.07155) · [AutoBool](https://arxiv.org/abs/2602.00005) · [Step-by-step prompts](https://arxiv.org/abs/2602.00011) · [How OpenAlex search works](https://help.openalex.org/api/searching)
- **Similar words and learning:** [When expansion fails](https://arxiv.org/abs/2309.08541) · [Unknown and unclear questions](https://arxiv.org/abs/2505.12694) · [MILL](https://arxiv.org/abs/2310.19056) · [ANCE-PRF](https://arxiv.org/abs/2108.13454) · [ColBERT-PRF](https://arxiv.org/abs/2106.11251) · [Database search and references](https://arxiv.org/abs/2307.02612) · [The three software reviews](https://arxiv.org/abs/2004.09741) · [Joining versions](https://arxiv.org/abs/1811.06147)
- **Meanings, sides and "not":** [VERDICT](https://arxiv.org/abs/2502.10352) · [One-sided search results](https://doi.org/10.1007/978-3-031-28244-7_18) · [Outcomes missing from abstracts](https://doi.org/10.1186/s13643-019-1082-9) · [ExcluIR](https://arxiv.org/abs/2404.17288) · [NevIR repeated](https://arxiv.org/abs/2502.13506)
- **Code:** [litsearchr](https://github.com/elizagrames/litsearchr) (GPL-3: we may use the idea, but copying the code brings duties) · [KeyBERT](https://github.com/MaartenGr/KeyBERT) (MIT)

---

## Change history

| Date | Change |
|---|---|
| 2026-12-22 | File created. Stage 0 written, with a first draft of our framework. |
| 2026-12-22 | Stage 0 confirmed by you. Step 5 now uses findings and theory, not findings alone. |
| 2026-12-22 | Stage 1 written: findings, our own small test and suggested rules. Waits for your yes. |
