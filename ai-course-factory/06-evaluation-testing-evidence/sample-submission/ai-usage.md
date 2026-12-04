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

## Human check of the scores

**Status: pending.** A reviewer reads all ten slides before and after, confirms or changes each
score, and records any change in the note column.
