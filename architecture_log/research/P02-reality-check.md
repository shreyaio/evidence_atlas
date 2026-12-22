# P02 research: can the plan work with free services and open papers?

**Step:** [P02](../PLAN.md) · **Status:** Research written, waiting for you (OPEN-11, OPEN-12, ASK-52) · **Date:** 2026-12-22

**How sure we are:** ✅ read on the official page, or counted by us · 🟨 from other websites only · ❓ not known yet

---

## 1. The short answer

**Yes, the plan still fits, with four conditions.**

1. **About 6 in 10 papers have full text.** The rest must be shown as "Summary only" or left out.
2. **One project a day is realistic on free AI services, not many.** People with bigger projects need their own key, as the spec already says.
3. **We must save every AI answer** and never pay for the same one twice. Otherwise testing alone uses up the free calls.
4. **We need a rule for which paper text may be sent to an AI company** (OPEN-11).

One number is still missing: Google's real daily limit for its free writing models (ASK-52). If it is much lower than reported, one project takes several days.

---

## 2. How many papers can we really read? ✅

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

---

## 3. Free AI services

| Service | Free limit | Sure? | Good to know |
|---|---|---|---|
| **Google Gemini**, writing models | About 20 calls a day for Flash and 500 for Flash-Lite | 🟨 | Google's page says these models are free, but shows the daily limit only after sign-in [1][2] |
| **Google Gemini Decision**, judging models | **10,000 calls a day**, 200 a minute, 50,000 tokens a minute | ✅ | New. See part 4 [1] |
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

### Two rules in Google's terms ✅ [8]
- **Google may use what we send on the free plan** to improve its products, and people may read it. It says not to send private or confidential text. So a researcher's unpublished PDF must never go there without a clear warning (RISK-44).
- **If the app is offered to people in the EU's wider economic area, Switzerland or the UK, only Google's paid plan is allowed** (ASK-53).

---

## 4. A new kind of AI model: decision models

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

**My suggestion (OPEN-12):** add it as **one candidate** in the tests, next to the small checkers. It is not chosen (DEC-028). It could be the writer's independent checker, but it must first show that it does not let unsupported claims through.

---

## 5. How many AI calls does one project need?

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

**If judging needed a writing model too, one project would need about 565 to 675 calls**, more than any free writing plan above allows in a day. Small checkers on our own computer, or decision models, are what make the plan possible.

---

## 6. Where papers come from

| Source | Limit | Sure? |
|---|---|---|
| **OpenAlex** with a free key | $1 of use a day. That is 1,000 searches **or** 100 PDF downloads | ✅ [14] |
| OpenAlex without a key | $0.10 a day, shared by everyone on the same network | ✅ [14] |
| OpenAlex, searches with more than 5 AND, OR or NOT | 1 a second without a key, 2 with a free key | ✅ [15] |
| **DOAJ** | 2 requests a second | ✅ [16] |
| **Semantic Scholar** with a key | 1 request a second | ✅ [17] |
| Unpaywall, CORE | Their pages did not show the limits | ❓ |

One project of 50 papers uses about a third of a day's OpenAlex allowance, mostly for PDFs. OpenAlex also offers papers already turned into structured text, which may save work in P06.

---

## 7. What publishers allow

*This is not legal advice. The publisher rules come from a university library guide [18], not from the publishers themselves.*

- **Papers behind a paywall:** Elsevier, ACM, SAGE, Springer Nature and others do not clearly allow sending the full text to an outside AI service, or ask for permission first. Taylor & Francis forbids mining with AI tools without a separate licence. IEEE forbids using content from its API to develop AI without permission.
- **Papers with a Creative Commons licence:** reuse is allowed under conditions. Always name the source. NC means not for commercial use, and ND means no changed versions. Creative Commons says linking each AI answer to its source is ideal [19]. That is exactly what our app does.
- **Free to read is not the same as free to reuse.** 53 of the 185 papers with full text had no clear open licence.

**My suggestion (OPEN-11):** send **full text to an outside AI only when the paper has a clear open licence**. For all other papers, use the summary and say so with the "Summary only" badge. This costs us about 9 full papers in every 50, but keeps the app on safe ground. PDFs that people upload themselves need their own rule later (S21).

---

## 8. What we could not read
- **Google's daily limits for Flash and Flash-Lite:** only visible after sign-in (ASK-52)
- **ACM's open access page:** the site refused automatic reading
- **AIS eLibrary:** its front page does not say which journals and conferences are free
- **Unpaywall and CORE:** limits not shown
- **GitHub:** [jev-scifact-eval](https://github.com/aleksandryessin/jev-scifact-eval) tests decision models on scientific claims. This session was not allowed to open it. Worth reading before P11.
- **The papers [10] to [13]:** I read the summaries and a few passages, not the full papers

---

## Sources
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
