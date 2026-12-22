# Architecture log

This folder records how we design Evidence Atlas: every question, every decision, and every change of mind. For a map of all files, see [ROUTER.md](../ROUTER.md).

| File | What it holds |
|---|---|
| [PLAN.md](PLAN.md) | The steps in priority order, what is done, and how we score |
| [RESEARCH.md](RESEARCH.md) | The only file for research: the research questions with a search for each, what we found, and test results |
| [QUESTIONS.md](QUESTIONS.md) | Every question you ask, in your own words, with its status |
| [DECISIONS.md](DECISIONS.md) | What we agreed, why, and what it replaced. Also the choices still waiting for you. |
| [SECTIONS.md](SECTIONS.md) | The project divided into sections, and what each must settle |

The product itself is described in [EVIDENCE_ATLAS_SPEC.md](../EVIDENCE_ATLAS_SPEC.md). That file says **what** we build. This folder says **how**.

**No new files** (DEC-045). Update one of the files above. If a new one really seems needed, Claude asks you first.

**New here? Read in this order:** the spec, then [PLAN.md](PLAN.md), then [the research questions](RESEARCH.md), then [DECISIONS.md](DECISIONS.md).

## Rules for keeping it up to date

1. **Log first, answer second.** A new question gets a number before it is discussed.
2. **Your words stay as you wrote them.** Any interpretation goes in a separate line.
3. **Only you make a decision "Agreed".** A recommendation stays "Proposed" until you say yes.
4. **Nothing is deleted.** When a decision changes, the old one is marked "Replaced by DEC-xxx" and the new one says why.
5. **Everything is linked.** A question points to its section and decision, and a decision points back.
6. **Every change updates all affected files in the same commit**: the question, the decision, the section, and the product spec if the product changes.
7. **Simple language.** A technical term is explained the first time it appears in a file.

## Documentation protocol

### From a test to a confirmed part

0. **Research the step first** (DEC-043). Start from the questions of its stage in [RESEARCH.md](RESEARCH.md), and write the findings at the bottom of that file, with the number of each question they answer.
1. **Plan the test.** In the step's section in `RESEARCH.md`, add "Test EXP-001" with the "Before running" part of the format below, including the pass mark.
2. **Run it.** Fill in "After running", with failures too.
3. **Propose.** Add a row under "Waiting for you" in `DECISIONS.md` (`OPEN-xx`), linking to the test.
4. **You say yes, no or change.** Nothing below happens without a yes.
5. **Cross off**, all in one commit:

| Where | What to change |
|---|---|
| `DECISIONS.md` | Add the `DEC-xxx` row under "Agreed". In the `OPEN` row, add "**Approved, see DEC-xxx**" |
| `RESEARCH.md` | Write the final decision at the top of the step's section, and add a line to the change history |
| `PLAN.md` | Change `[ ]` to `[x]`, link the decision under "Result", and write the confirmed choice in the step |
| `QUESTIONS.md` | Overview and entry: status "Answered", with the answer and decision. Same for each `ASK` it settles. For a `RISK`, add how it is handled |
| `SECTIONS.md` | Update the section's status |
| `../EVIDENCE_ATLAS_SPEC.md` | Only if the product itself changes |

Before ticking a step, check that every item on its "Closes" line is answered, or parked with a reason.

### Where other things go

| What happened | Where it goes |
|---|---|
| You ask or suggest something | `QUESTIONS.md`: a new `Q`, plus your message word for word |
| You state a rule or requirement | The same, plus a `DEC` row |
| Claude needs something from you | `QUESTIONS.md`: a new `ASK` |
| A possible problem is noticed | `QUESTIONS.md`: a new `RISK` |
| A decision changes | The old one becomes "Replaced by DEC-xxx". Reopen the step in `PLAN.md` and correct its section in `RESEARCH.md` |
| A test fails or shows nothing | It stays in `RESEARCH.md`, marked Finished. The step stays open |
| A file is added (only after your yes) or moved | `ROUTER.md` |

A new `Q`, `ASK` or `RISK` also gets a place in `PLAN.md`: on a step's "Closes" line, or in part 6.

### Format of one stage in RESEARCH.md

```
## Findings: Stage x name (steps Pxx)
**Questions answered:** x.1, x.2
**Status:** · **Last updated:**
**Final decision:** none yet / what was decided (DEC-xxx), only after your yes
### The short answer
### What we found        (works, fails, how sure)
### What we could not read
### Test EXP-xxx         (only when a test was run)
### Sources
```

**One test (EXP-xxx).** *Before running:* the question it answers · the 3 to 5 options, always with the simple one · what stays the same · which questions are used, never the locked ones before P19 · the measure and pass mark. *After running:* the command · one table with scores, speed, memory and AI calls · good and bad examples with the real text · who checked them · limits · the proposal.

### Format of one confirmed choice in PLAN.md

```
- **Confirmed:** what we use, with version and settings (date, DEC-xxx, EXP-xxx)
- **Score:** compared with the simple version
- **Rejected, and why:** · **Known limits:**
```

## How one section gets finished

1. Collect all questions for the section.
2. Lay out the realistic options, with one recommendation.
3. You choose, and the decision is logged.
4. Check it against the sections it touches.
5. Mark the section "Settled". It can be reopened later.

## Numbering

`S05` section · `Q-001` your question · `DEC-001` decision · `OPEN-01` a choice waiting for you · `ASK-01` a question from me to you · `RISK-01` a problem to watch · `P01` step in the plan · `R1` research step in [RESEARCH.md](https://github.com/shreyaio/evidence_atlas/blob/2189fd1bb4b9a6e6cb56396100d191ed38decf34/architecture_log/RESEARCH.md#findings-foundation) · `7.3` research question 3 of Stage 7 in [RESEARCH.md](RESEARCH.md) · `EXP-001` test · `B-44` mistake in the old project

## Moving to the new repository

**Done on 2026-12-22.** The files were copied from the old `CGT_Agentic` repository into this one, `evidence_atlas`. From now on, only the copies here are kept up to date. The list below is kept as a record.

Copy these, keeping the same folder layout so the links between them still work:

| Copy | What it is |
|---|---|
| `EVIDENCE_ATLAS_SPEC.md` | What we are building |
| `UNDERSTANDING.md` | Part A: what we carry over. Part B: how the old project worked. |
| `PRODUCT_DIRECTION_V2.md` | Background: why this idea was chosen |
| `architecture_log/` (the whole folder) | Questions, decisions, sections, and the `sections/` folder inside it |

**Do not copy:** the old code, the old `README.md`, `CGT_V2_Fixes.md` or `PRODUCT_DIRECTION.md`. What matters from them is already in Part A.

**Do not delete the old repository.** The original plans exist only in its history.

The new repository needs its own short `README.md`. We write it after the first research results, so it only claims what is true.
