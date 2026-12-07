# Report: fixing the first QA failure

## The problem

The pipeline produced a one-module course, Intro to Python lists for high school. The first QA
review returned **FAIL** with 2 blocking findings, both about worked examples:

- **QA-1:** quiz Question 5 stated a requirement that did not decide the answer the key wanted.
- **QA-2:** slides 10, 11 and 12 judged the starter code wrong without stating the requirement on
  the slide. The requirement was only in the speaker notes.

It also listed 11 minor findings, among them two mis-cited claims and one uncited claim, the word
"loop" used before it was defined, notes about 110 words over the time budget, and a slide 20
verdict that called a hand trace a pass.

## What changed

The QA reviewer named an owner for each finding, and those agents fixed them:

- **Deck:** a `Spec:` line and a `Source:` line on slides 10, 11 and 12, "loop" defined on slide
  2, the slide 7 citation corrected, the slide 20 verdict changed to "predicted to match; the lab
  run confirms", and notes trimmed.
- **Quiz and TA pack:** Questions 5 and 6 reworded, and hints that pointed at the deciding feature
  softened.
- **Lab:** four wording fixes: the requirement paragraph, an over-wide claim about school
  devices removed, "exception" changed to "error", and the evidence lines.
- **House style:** QA-5 (setup and debrief steps lacked the full step fields) was settled by
  changing `STYLE.md` to exempt those two steps, not by adding fields. A rule change is a
  legitimate fix, but say so plainly, as here.

A second QA run still failed, with 1 blocking finding: slide 11 had the same gap in a new form
(QA-14). After that fix, the third run passed.

## Results

| Measure | Before (run 1) | After (run 3) |
| --- | --- | --- |
| Verdict | FAIL | PASS WITH FIXES |
| Blocking findings | 2 | 0 |
| Minor findings | 11 | 2 |
| Empty alignment cells | 0 | 0 |
| Uncited or mismatched claims, of 14 sampled | 3 | 0 |
| Longest abstract slide run | 2 | 2 |
| Narration gap, minutes | 0.8 over | 0.02 under |

**Hand check, 10 slides, depth 1 to 4:** 3 went up, 7 stayed the same, none went down. The average
rose from 3.1 to 3.4. The gains are on slides 10, 12 and 20, where the requirement, or the limit of
the evidence, is now on the slide.

**Where the hand check and QA disagree:** QA counts slide 11 as fixed, but its depth score did not
change. The spec line was added, and the three candidate causes moved from the slide into the
notes. The slide is clearer, not deeper.

## What did not work

- The first round of fixes missed the same problem on a second slide, so it took three QA runs.
- QA-4 is still open: no quiz item shows output captured from a real run of `playlist.py`. It was
  waived at Gate 2. Only running the program closes it.

## Limits of this evidence

- One course, one module, one topic.
- The QA reviewer is an AI. It was not rerun on unchanged files, so we do not know how much its
  numbers move by chance.
- Empty alignment cells were already 0, so that number could not show a gain, and the abstract
  slide run did not move. Only two of the four numbers could show a change.
- The depth scores come from one reader. See `ai-usage.md` for how they were made.
- The fixes were made by the pipeline's agents, not by a student.

## With one more day

Rerun QA once on the unchanged final files to see how much the numbers move by chance, and run
`playlist.py` to close QA-4.
