# Example: two AI-filled scorecards

Two real runs of the eight-dimension deck rubric, filled by a chatbot, trimmed to what a 5b
student can learn from them. They score a different, bigger course than the sample: four modules
on AI-assisted stock screening, built by the full `AI-course-factory`. For a scorecard on the
sample deck itself, in the shape your own file takes, see
[`sample-submission/rubric-scores.md`](../sample-submission/rubric-scores.md).

**What the chatbot was given.** The whole evaluation framework that the kit's rubrics are adapted
from, and a zip of the course's `dist/` folder: the student and instructor deck PDFs, the
syllabus, the labs, the quizzes and the QA report. The prompt was one line: evaluate the decks in
this zip with the framework. The model was not recorded. Record yours.

**Why there are two.** Run 1 scored the course as the pipeline first generated it. The same
course request was then rerun through an improved prompt workflow, and run 2 scored the
regenerated course. So this is a before and after of a pipeline change, which is the shape of
5b, at the scale of a whole course.

## Run 1: the course as first generated (2026-11-18)

Four student decks of 27, 25, 24 and 21 slides. The instructor decks with notes were in the zip,
so D8 was scored, not U.

| Dimension | Weight | M01 | M02 | M03 | M04 |
| --- | ---: | ---: | ---: | ---: | ---: |
| D1 Narrative coherence | 20% | 2.5 | 2.5 | 3.0 | 3.0 |
| D2 Knowledge integration | 15% | 2.5 | 3.0 | 3.0 | 3.0 |
| D3 Instructional depth | 15% | 3.0 | 3.0 | 3.5 | 3.0 |
| D4 Examples and application | 15% | 2.5 | 3.0 | 3.0 | 3.0 |
| D5 Learning alignment | 10% | 3.0 | 3.0 | 3.0 | 3.0 |
| D6 Scaffolding and practice | 10% | 2.5 | 2.0 | 2.5 | 2.0 |
| D7 Cognitive load and visual design | 10% | 1.5 | 1.5 | 1.5 | 2.0 |
| D8 Instructor readiness | 5% | 2.5 | 2.5 | 2.5 | 2.5 |
| **Weighted total / 100** | | **63.1** | **65.6** | **71.3** | **69.4** |

Mean of the four: 67.3. Accuracy gate: **FAIL for release.** Deck decision: major revision.

Three of the findings, as the chatbot cited them:

- **A displayed check that can pass wrongly.** M01 slide 23 shows a `grep` command whose quoted
  pattern is broken across two lines by the slide layout. Copied as shown, the pattern matches a
  row with the wrong quarter and the wrong value. The chatbot built a one-row test file and
  showed one match where there should be none. That is the accuracy gate's technical check,
  failed with a reproduced test rather than an opinion.
- **Core visuals unreadable.** M01 slide 22, table columns overlap; M02 slide 6, a formula and a
  command are clipped; M03 slides 7 and 8, boxes spill over each other; M04 slide 6, text runs
  outside its box. D7 at 1.5.
- **The answer before the ask.** M03 slide 19 asks students to predict which company gains from
  a weight change, with the full ranking table on the same slide. D6 at 2.0 to 2.5.

What it reported as U: the storyboard rubric and every fidelity metric, because there was no
storyboard in the zip; the time and cost metrics, because there were no logs; learner outcomes,
because there was no cohort. It said why for each one and did not fill them in.

## Run 2: the regenerated course (2026-11-19)

The same course request, regenerated through the improved workflow. Four student decks of 19,
24, 24 and 23 slides, plus the instructor decks.

| Dimension | Weight | M01 | M02 | M03 | M04 |
| --- | ---: | ---: | ---: | ---: | ---: |
| D1 Narrative coherence | 20% | 3.5 | 3.5 | 3.5 | 3.5 |
| D2 Knowledge integration | 15% | 3.0 | 3.5 | 3.5 | 3.5 |
| D3 Instructional depth | 15% | 3.0 | 3.0 | 3.5 | 3.5 |
| D4 Examples and application | 15% | 3.0 | 3.5 | 3.5 | 3.5 |
| D5 Learning alignment | 10% | 3.0 | 3.0 | 3.0 | 3.0 |
| D6 Scaffolding and practice | 10% | 2.5 | 3.0 | 2.5 | 3.0 |
| D7 Cognitive load and visual design | 10% | 2.5 | 2.5 | 2.0 | 2.5 |
| D8 Instructor readiness | 5% | 2.5 | 2.5 | 2.5 | 2.5 |
| **Weighted total / 100** | | **74.4** | **79.4** | **78.8** | **81.3** |

Mean of the four: 78.4. Accuracy gate: **CONDITIONAL PASS**, with one item listed: the source
pack's claims about real companies were not independently verified. Deck decision: still a
major revision before classroom use.

Three of the findings:

- **Text into the footer.** M01 slide 19, M02 slide 24, M03 slides 6, 9 and 19: the last rows of
  tables and glossaries run into the fixed footer and hide the key line. The pipeline's own QA
  had passed them. D7 at 2.0 to 2.5.
- **Quick checks that repeat the answer.** M01 slide 5 names the two companies that pass the
  screen; slide 6 asks the learner to find them. M03 slide 9 shows the capped and uncapped
  scores; slide 11 asks the learner to compute them. D6 at 2.5 to 3.0.
- **What it checked and what it did not.** It recomputed four pieces of example arithmetic and
  found them right, and said it had not opened the source pack's real-company claims. That is why
  the gate is conditional and not a pass.

## What moved, and what that proves

| | Run 1 | Run 2 |
| --- | ---: | ---: |
| Mean total | 67.3 | 78.4 |
| D1 narrative, range across the four modules | 2.5 to 3.0 | 3.5 |
| D6 scaffolding | 2.0 to 2.5 | 2.5 to 3.0 |
| D7 visual | 1.5 to 2.0 | 2.0 to 2.5 |
| D8 readiness | 2.5 | 2.5 |
| Accuracy gate | FAIL | CONDITIONAL PASS |

**Read the caveat before the number.** The two runs are two different generated courses from the
same request, not one deck before and after a single change. The prompt, the slide counts, the
companies, the examples and the source material all changed, and neither run was repeated, so
the AI's own run-to-run variance is unknown. The 11-point rise therefore mixes the workflow
change with everything else that changed. That is exactly the case the
[guardrails](README.md#guardrails) describe. In 5b you hold more steady: the same course, the
same deck markdown except for your one change, and the same prompt and model for both scorings.

## What to copy from these runs

- Every score comes with slide numbers. Open them before you believe the score.
- The accuracy gate is a separate verdict with its own reasons, and one reason was reproduced
  with a test, not asserted.
- Everything the AI could not measure is written as U with the missing artifact named, not
  guessed and not left blank.
- Neither run calls the score a percentage of student learning, and neither credits the rise to
  one cause.
- Both runs end with a ranked fix list. Yours goes in `report.md`.
