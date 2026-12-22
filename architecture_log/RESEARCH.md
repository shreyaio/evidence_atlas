# Research plan: what we study before we test

**Status:** Agreed (DEC-043, DEC-044) · **Last updated:** 2026-12-22

[PLAN.md](PLAN.md) says what we test and in which order. This file says what we must **find out first**, so we test the best options and not only the ones we happen to know.

---

## 1. How we research one step

1. **Study widely.** Read papers, GitHub projects and official documentation on every topic of the step.
2. **Write it down** in `research/Pxx-short-name.md`: what works, what fails, for whom, how sure we are, and what we did not read. Always with links.
3. **Make a short list.** At most 3 to 5 options go on to the test, each with a reason. The others are listed with why they were left out.
4. **Test them on our own questions**, as described in PLAN.md.
5. **You decide.** Only then is the step confirmed.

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
| P05.11 | **What OpenAlex can really do.** Exact phrases, words near each other, which fields are searched, and the longest search allowed. Also DOAJ. Known: searches with more than 5 AND, OR or NOT are limited to 1 or 2 a second ([P02](research/P02-reality-check.md)). | 🟨 |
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
| P12.4 | **Reason first, or answer first?** Does copying the quote *before* judging it give better judgements? | ⬜ |
| P12.5 | **Fixed answer forms.** Do strict forms reduce quality? What do we do when an answer breaks the form? | ⬜ |
| P12.6 | **Same answer each time.** Settings, repeating the question, and voting. Is it worth the extra calls? | ⬜ |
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
| **P02** Reality check · 🟨 [findings](research/P02-reality-check.md) | Limits of each free AI service and data source, now and what they did when limits changed · how many papers in our field are open · what publishers allow · quality of ready-parsed text |
| **P03** Answer key | How experts mark evidence, claims and themes · how many questions give a trustworthy score · how to mark alone without fooling yourself · which review papers and public tests we can use · when two themes count as the same |
| **P04** Simple chain | The plainest respected choice for each step · which records to keep so a test can be repeated · how RSCE is built |
| **P06** Reading papers | Two columns, tables, figures, footnotes, scanned pages · finding Methods and Results · page numbers for quotes · hidden text |
| **P07** Splitting and rebuilding | Splitting by size, sentence, paragraph, section and meaning · overlap · adding title and section · small passages for searching and larger ones for reading · fixing "it" and "they" when a passage stands alone |
| **P08** Search in papers | Small models that run without a GPU, for general and for scientific text · different instructions for questions and passages · word search settings · ways to merge · whether to search passages, claims, or both |
| **P09** Correct order | Small ranking models, and AI models as rankers · how many passages to re-rank · Results before background remarks · avoiding ten passages from one paper |
| **P10** Opposing evidence | Words and forms of disagreement, with and without "not" · opposite findings, no effect, and different conditions · why search models confuse opposites · avoiding one-sided results |
| **P11** Checker | Which small checkers fit scientific text · sentence or passage · how sure it must be · training our own small checker · checking numbers and directions |
| **P13** Claims | What counts as one claim · own finding or quoted from others · conditions, direction, people, method · merging the same claim in other words · exact quotes |
| **P14** Labels | How medicine and social science rate evidence · counting papers, not passages · small and weak studies · real conflict or different situations |
| **P15** Themes | How researchers find themes by hand · BERTopic, simpler grouping, and AI models · how many themes · names people understand · same themes every time · small but important themes |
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

## Sources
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
| 2026-12-22 | Created, with a first look at keywords and AI instructions |
