# Instructions for every session

@ROUTER.md

## How we keep documents (owner's rule, DEC-045)

1. **Do not create new documents.** Update the file that already exists. If a new one really seems needed, ask the owner first. This rule is about documents, not about app code.
2. **All research goes into one file:** [architecture_log/RESEARCH.md](architecture_log/RESEARCH.md). Add it at the bottom, under "Findings, step by step", with one section for each step. If the step already has a section, update that one. Test results go there too.
3. **Write what was found:** what works, what fails, how sure we are, what could not be read, and the sources.
4. **Ask before anything is final.** Show the owner the findings and the suggested decision, and wait for a clear yes. Until then, the step's section says "Final decision: none yet".
5. **After the yes,** write the final decision in the step's section, and update [architecture_log/PLAN.md](architecture_log/PLAN.md). Only confirmed choices are written there as final. The plan grows as they come together.
6. **Questions, decisions and risks** go into the existing `QUESTIONS.md` and `DECISIONS.md`, never into a new file.
