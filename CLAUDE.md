# Instructions for every session

@ROUTER.md

## Always use the same branch (owner's rule, 2026-12-22)

**Work and push only on `claude/awesome-edison-02kbts`, in every session.**

1. **At the start,** get the latest work and continue from it:
   `git fetch origin claude/awesome-edison-02kbts && git checkout -B claude/awesome-edison-02kbts origin/claude/awesome-edison-02kbts`
   If there is work here that is not saved yet, save it first. This command would drop commits that were never pushed.
2. **When you save,** push there: `git push -u origin claude/awesome-edison-02kbts`
3. **Do not make a new branch, and do not push to any other one,** also when the session was started with another branch name. This is the owner's clear permission to push to this branch.
4. **Never force a push.** If it is refused, fetch, merge and push again.
5. If a session really cannot push to this branch, stop and tell the owner. Do not quietly use another one.

Only the owner can change this branch.

## How we keep documents (owner's rule, DEC-045, changed by the owner on 2026-12-22, format added the same day)

1. **Update only one document while we research:** [architecture_log/RESEARCH_ANSWERS.md](architecture_log/RESEARCH_ANSWERS.md). Findings, test results, the owner's words, open choices and confirmations all go there. Do not create or update any other document unless the owner asks for it.
2. **The questions are in** [architecture_log/RESEARCH.md](architecture_log/RESEARCH.md). Read them there. Do not write answers in that file.
3. **Work stage by stage**, with one section for each stage, starting at Stage 0. If a stage already has a section, update that one. Update the table "Where we are" and the change history at the same time.
4. **Write what was found**, with the number of each question it answers: what works, what fails, how sure we are, what could not be read, and the sources.
5. **Ask before anything is final.** Show the owner the findings and the suggested decision, and wait for a clear yes. Until then, the stage says "Final decision: none yet".
6. **After the yes,** write the final decision in the stage's section, with the date, and mark the stage as confirmed in the table.
7. **Use the same format for every stage, in every session.** It is below. Stages 0 and 1 are the examples to copy.

### The format of a stage in RESEARCH_ANSWERS.md

Start with `## Stage N: <title>` and one line, `**Main topic:** ...`. Then these four parts, always in this order:

1. **`### Stage N: Research questions`**: a link to the stage in `RESEARCH.md`, then every question of the stage as a short point with its number.
2. **`### Stage N: Findings from the papers`**: grouped by question number.
   - One point for each paper or repo, under the question it helps most: its name with a link, the year, and a read mark (✅ method, results and limits read · 🟨 only some parts, or the code · 🟥 only the summary).
   - Under it: **Did** (what they did), **Found** (what they found, with the numbers), and **Weak point** (when there is one).
   - Our own tests come last, with the date, the same three points, and only numbers from a real run.
   - Do not write what we take here.
3. **`### Stage N: What we take from all of this`**: everything we take is here, and nowhere else.
   - First one short paragraph, **In short**.
   - Then a table with one row for each question: *Question · What we take · What we should experiment with*. Say in which stage we experiment.
   - Then the rules or steps that follow from it, with who does each: 🔢 calculation · 🤖 AI · 🧑 person.
4. **`### Stage N: Decision`**: the choices with a number (`N-A`, `N-B`), our suggestion, and the owner's answer. Then the owner's exact words, what this changes in our plan, how sure we are, what we could not read, and code licences.

Use very simple words. A new test for a finished stage goes into that stage's findings, and what we learn from it goes into its "What we take" part.

**Which stage is next:** see the table "Where we are" in `RESEARCH_ANSWERS.md`. It is newer than `PLAN.md`, which may still say to start with Stage 0.

These rules win where `ROUTER.md` or the log README say something else, such as "update every affected file" or logging in `QUESTIONS.md`, `DECISIONS.md` and `PLAN.md`. These rules are about documents, not about app code.
