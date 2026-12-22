# Router: where everything is

Read this first in every session. It only points to files. It does not repeat them.

**The project:** Evidence Atlas turns a research question into a map of what the papers say, with the evidence for every point. There is no app code yet. We are planning and proving the base.

**What to do now:** open the board in [PLAN.md](architecture_log/PLAN.md). The first step without a tick is the current one. Then read "Waiting for you" in [DECISIONS.md](architecture_log/DECISIONS.md).

## Which file to open

| You need | Open |
|---|---|
| The current step, the order of work, how we score | [architecture_log/PLAN.md](architecture_log/PLAN.md) |
| How to write something down, and in which format | [architecture_log/README.md](architecture_log/README.md) |
| What was agreed, and what waits for the owner | [architecture_log/DECISIONS.md](architecture_log/DECISIONS.md) |
| The owner's questions and exact words, open questions, risks | [architecture_log/QUESTIONS.md](architecture_log/QUESTIONS.md) |
| What a part of the project must settle | [architecture_log/SECTIONS.md](architecture_log/SECTIONS.md), then its file in `architecture_log/sections/` if there is one |
| First evidence on retrieval, and research steps R1 to R8 | [architecture_log/sections/S00-foundation.md](architecture_log/sections/S00-foundation.md) |
| What to study before testing a step (keywords, AI protocols and all other parts) | [architecture_log/RESEARCH.md](architecture_log/RESEARCH.md), then the step's file in `architecture_log/research/` if there is one |
| Similar papers and GitHub projects, and what we learn from them | [architecture_log/sections/S00-similar-work.md](architecture_log/sections/S00-similar-work.md) |
| Test results | `architecture_log/experiments/` |
| What the product does for a researcher | [EVIDENCE_ATLAS_SPEC.md](EVIDENCE_ATLAS_SPEC.md) |
| What we keep from the old project, and its known mistakes | [UNDERSTANDING.md](UNDERSTANDING.md), Part A. Part B only for details of the old code. |
| Why this idea was chosen (background) | [PRODUCT_DIRECTION_V2.md](PRODUCT_DIRECTION_V2.md) |
| The confirmed architecture | `ARCHITECTURE.md`, created when the first part is confirmed |

`QUESTIONS.md` and `UNDERSTANDING.md` are long. Search them by number, such as `Q-041` or `B-44`, instead of reading them whole.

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
