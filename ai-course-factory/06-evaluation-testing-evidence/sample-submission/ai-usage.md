# AI usage

## What AI did

- Claude Code read the reference project's git history and pulled out the two QA reports used
  here: the first run (`qa-report-before.md`) and the final run (`qa-report-after.md`). They are
  copied unchanged.
- Claude drafted the ten depth scores in `slide-scores.csv` by reading each slide before and after
  the fixes, and drafted `report.md` from the two reports and the scores.
- The fixes themselves were made by the pipeline's own agents (deck-writer, assessment-designer,
  lab-engineer) in the fix loop, after the QA reviewer agent found the problems.

## What a person decided

- Which run counts as before and which as after, and that the example must use real reports, not
  made-up numbers.
- Dropping a rule first planned for the Challenge: "at least two of the four QA numbers must
  improve". The Challenge starts from this course's final state, where two numbers are already at
  their best (0 empty cells, 0 uncited claims), so the rule could not be met. Page 06 now uses the
  depth scores as the main measure, and the QA numbers as a check that nothing got worse.

## Human check of the scores

**Status: pending.** A reviewer reads all ten slides before and after, confirms or changes each
score, and records any change in the note column.
