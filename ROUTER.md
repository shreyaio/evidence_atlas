# Router: where everything is

Read this first in every session. It only points to files. It does not repeat them.

**The project:** Evidence Atlas turns a research question into a map of what the papers say, with the evidence for every point. There is no app code yet. We are planning and proving the base.

**What to do now:** read ["Next session starts here"](architecture_log/PLAN.md#next-session-starts-here) in PLAN.md. If it is gone, use the board there: the first step without a tick is the current one. Then read "Waiting for you" in [DECISIONS.md](architecture_log/DECISIONS.md).

## Which file to open

| You need | Open |
|---|---|
| The current step, the order of work, how we score | [architecture_log/PLAN.md](architecture_log/PLAN.md) |
| How to write something down, and in which format | [architecture_log/README.md](architecture_log/README.md) |
| What was agreed, and what waits for the owner | [architecture_log/DECISIONS.md](architecture_log/DECISIONS.md) |
| The owner's questions and exact words, open questions, risks | [architecture_log/QUESTIONS.md](architecture_log/QUESTIONS.md) |
| What a part of the project must settle | [architecture_log/SECTIONS.md](architecture_log/SECTIONS.md) |
| **All research:** the research questions in the order the app works, a tested search for each, what we found (at the bottom), and test results | [architecture_log/RESEARCH.md](architecture_log/RESEARCH.md) |
| What the product does for a researcher | [EVIDENCE_ATLAS_SPEC.md](EVIDENCE_ATLAS_SPEC.md) |
| What we keep from the old project, and its known mistakes | [UNDERSTANDING.md](UNDERSTANDING.md), Part A. Part B only for details of the old code. |
| Why this idea was chosen (background) | [PRODUCT_DIRECTION_V2.md](PRODUCT_DIRECTION_V2.md) |
| The confirmed choices | [architecture_log/PLAN.md](architecture_log/PLAN.md). A separate `ARCHITECTURE.md` is made only at the end (P20), if the owner says yes. |

`QUESTIONS.md` and `UNDERSTANDING.md` are long. Search them by number, such as `Q-041` or `B-44`, instead of reading them whole. In `RESEARCH.md`, go straight to the stage, such as `Stage 7`, or to one question, such as `7.3`. Findings from before 2026-12-22's change are linked at its bottom.

**If two files disagree:** the newest agreed decision wins, then the spec, then the plan. Point out the conflict and fix it. Do not pick one silently.

## Rules that always apply

1. **Log first, answer second.** Keep the owner's words exactly as written.
2. **Only the owner makes something "Agreed".** Until then it is "Proposed".
3. **No tool is chosen without a test** (DEC-028). Tool names in older files are candidates.
4. **No app screens until the base is proven** (DEC-031).
5. **Never report a score that did not come from a real run.** Write down failures too.
6. **Update every affected file in the same commit**, using the checklist in the [log README](architecture_log/README.md#documentation-protocol).
7. **Work on a branch, not on `main`.**
8. **Simple language**, and no private data or keys: this repository is public.
