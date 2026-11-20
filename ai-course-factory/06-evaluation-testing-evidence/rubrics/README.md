# Deck rubric (optional)

A fuller way to score a deck than the 1 to 4 depth score on
[Page 06, section 3](../README.md#3-what-each-task-must-show). Use it in 5b if you want to show
more than the depth score.

**It does not change your grade.** Your grade comes from
[Page 06, section 5](../README.md#5-grading). The depth score stays the main measure for 5b.

Adapted from "Course-Agnostic Lecture Deck and Teaching Storyboard Evaluation Framework",
version 1.0, 2026-11-18. The weights below are a first version and may change.

## What to open

- The deck markdown, `courses/<slug>/02-deck/deck-mNN.md`. It has the slides and the `Notes:`
  blocks.
- The rendered PDF in `dist/02-deck/`. It shows what a learner sees.

If you cannot see something, write **U** (could not check). Do not score it 0 or 4 on a guess.

## The four parts

Each part checks one thing. The "Not here" column says what belongs to another part, so one weak
spot loses points only once.

| Part | Weight | Question | Not here |
| --- | ---: | --- | --- |
| A. Order and flow | 25 | Do the topics come in a sensible order, and does each one build on the one before? | Whether each topic is explained well (B). Practice questions (C) |
| B. Depth and examples | 35 | For each main idea, does the deck say why and how it works, show a full worked example, and say when it fails? | The order of topics (A). Slide layout (D) |
| C. Practice and alignment | 25 | Does each learning outcome have slides that teach it and a question or task that tests it? Is the question asked before the answer is shown? | How deep the teaching slides go (B) |
| D. Clear slides | 15 | Can a learner read each slide easily: not crowded, clear headings, diagrams that show something? | What the slides say (B) |

Teacher notes are not scored. They are not in the PDF, so most reviewers cannot see them. If
you read them in the markdown, add a line about them under "Other notes".

## Scores

Score each part 0 to 4. 0 means missing, 2 means it works in some places and breaks in others,
4 means it works across the whole deck. The 1 and 3 examples below use the sample course, Intro
to Python lists. Score against them so two people give the same deck the same score.

| Part | A 1 looks like | A 3 looks like |
| --- | --- | --- |
| A. Order and flow | Topics are a list of features (`append`, slicing, `sort`, loops) with no reason for the order. A later slide uses an idea that has not been taught yet | The deck starts from one problem (keeping a list of scores) and each topic adds one step to it. One jump between topics has no link sentence |
| B. Depth and examples | Slides name a method and give its syntax. No "why", no worked example, no common mistake | Each `explain` topic has a why or how slide, a worked example with the input, the steps and the output, and one common mistake. One topic only gets a definition |
| C. Practice and alignment | One quiz at the end. Two outcomes have no question. Answers sit on the same slide as the question | Every outcome has at least one question or lab step. Most check slides ask before they show. One outcome is taught but only tested in the lab |
| D. Clear slides | Several slides are walls of text or long code. A diagram repeats the bullet points | Slides have short bullets and a clear heading. Diagrams show a step or a comparison. One or two slides are still crowded |

**Total out of 100:** for each part, `(score / 4) x weight`, then add the four. For example, 3 on
B gives `(3 / 4) x 35 = 26.25`. Always report the four scores, not only the total. Do not give a
total while a part is still U.

## Fact check, scored separately

Facts are not a fifth part. A deck with a wrong fact is not ready, whatever its total.

| Check | Passes when |
| --- | --- |
| Claims have sources | Each important claim has an `SP-` source, and the source really says it |
| Steps are correct | Code, commands and rules match the real behaviour of the tool or language |
| Made-up examples are labelled | A made-up case is not shown as a real result |
| Nothing required is dropped | Every required outcome is still covered |

Result: `PASS`, `NEEDS CHECK` (list what to check), or `FAIL`.

## Scorecard

Fill it once on `deck-before.pdf` and once on `deck-after.pdf`. Put both in
`submission/rubric-scores.md`. Every score needs its proof (the slide number) and a fix.

| Part | Weight | Score / 4 | Proof (slide) | What to fix |
| --- | ---: | ---: | --- | --- |
| A. Order and flow | 25 | | | |
| B. Depth and examples | 35 | | | |
| C. Practice and alignment | 25 | | | |
| D. Clear slides | 15 | | | |
| **Total** | **100** | **/100** | | |
| Fact check | | `PASS` / `NEEDS CHECK` / `FAIL` | | |

Other notes:

Your report should still say why the numbers moved, not only that they moved.

## What the checker already looks at

In `AI-course-factory-reference`, some of this is checked by `scripts/check_package.py` (codes
below) and by the QA reviewer. None of it gives a score.

| Part | What already checks it |
| --- | --- |
| A. Order and flow | Nothing. The deck writer is told to carry the running case, but no check confirms it |
| B. Depth and examples | A required `Mechanism:` slide (`DECK-REQUIRED`) and `Worked example:` slide; `WORKED-EXAMPLE-SOURCE`; QA "depth marks bind", "notes substance" and "worked example soundness" |
| C. Practice and alignment | `Covers:` on every slide (`SLIDE-COVERS`, `OUTCOME-UNKNOWN`); the alignment matrix (`ALIGN-EMPTY`); a required `Diagnostic sequence:` slide |
| D. Clear slides | `SLIDE-BULLETS`, `SLIDE-BULLET-WORDS`, `CODE-LENGTH`, `DECK-DENSITY`, the `SVG-*` rules |
| Fact check | `SP-UNRESOLVED`, `SP-SOURCE`; QA claim spot check. An `SP-` ID shows a source is cited, not that someone checked it |
