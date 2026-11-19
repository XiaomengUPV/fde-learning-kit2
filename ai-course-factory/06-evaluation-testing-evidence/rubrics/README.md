# Scoring rubrics

Four optional instruments for scoring a course package by hand, beyond the 1 to 4 depth score
on [Page 06, section 3](../README.md#3-what-each-task-must-show). The depth score stays the main
measure for 5b. Use these when you want a fuller picture of a deck, when a mentor asks for one,
or when you want to say precisely what the pipeline does and does not check.

Adapted from "Course-Agnostic Lecture Deck and Teaching Storyboard Evaluation Framework",
version 1.0, 2026-11-18.

**What this is, and is not.** A proposed expert-review and quality-control framework. It is not a
validated psychometric instrument, not a measure of student learning by itself, and not an
official rubric from any university. The dimensions, weights, 0 to 4 anchors, and metrics come
from an instructional-design evaluation. The references at the end support the underlying
teaching principles, not these exact weights or cutoffs.

## The four files

Keep four questions separate. Each has its own file.

| Layer | Question | File | What it cannot tell you | Usable today |
| --- | --- | --- | --- | --- |
| **A. Planned instruction** | Does the plan specify a coherent, teachable lesson? | [storyboard-rubric.md](storyboard-rubric.md) | Whether the slides, notes, or live lesson work | Mostly not. The pipeline has no storyboard stage. You can score the blueprint's lesson plan, and most rows come out U |
| **B. Realized instruction** | Does the delivered deck implement sound instructional design? | [deck-rubric.md](deck-rubric.md) | Whether students learned or can transfer the material | Yes, in full |
| **C. Transformation fidelity** | Did the plan's teaching obligations survive into the deck? | [fidelity-metrics.md](fidelity-metrics.md) | Whether the plan was sound to begin with | By hand, about 5 of 8 metrics. This is the formal version of the 5b depth trace |
| **D. Workflow and outcomes** | Does the process save effort and improve learning? | [workflow-metrics.md](workflow-metrics.md) | Causal attribution without a comparison design | Partly, by hand: your own time and rework. Nothing about learners |

Required inputs for any of them: the approved outcomes and scope, the target learner and
prerequisites, the time budget, the source pack, the plan (blueprint or syllabus), the deck
markdown, and the rendered PDF. A student PDF alone does not show speaker notes, so mark anything
you cannot see **U (unverified)** rather than assuming it is absent.

## Where the gates fall in this pipeline

The framework assumes three review gates. They map onto the pipeline like this:

```text
Approved outcomes + source pack
          |
          v
Plan: syllabus and blueprint (lesson plan per module)
          |
   Gate A = Gate 1. Storyboard rubric and preflight checks, if you have a storyboard.
            Today the human approves the syllabus here.
          |
          v
Deck markdown + speaker notes
          |
   Gate B = check_package.py, then /qa. Fidelity metrics and the obligation trace.
          |
          v
Rendered deck (student and instructor PDFs)
          |
   Gate C = Gate 2. Deck rubric, accuracy gate, a teaching run-through.
          |
          v
Teach-ready package, then classroom use and outcome measurement, when there is a cohort
```

[Page 02, section 3.3](../../02-business-problem-architecture/README.md#33-the-evidence-chain-and-quality-evaluation)
describes the three kinds of checker that run at Gate B and Gate C: a script, a model, and you.

**Reviewer procedure**, in order:

1. Freeze the outcomes and the artifact versions (commit IDs).
2. Define the critical obligations and where the evidence for each one lives.
3. Score D1 to D8 independently of any other reviewer, with slide or page evidence, a diagnosis,
   and a fix for each dimension.
4. Run the accuracy gate and, if there is a plan to check, the preflight checks, as separate
   decisions.
5. Trace every must-keep obligation into the deck and the notes.
6. Resolve disagreements and unavailable evidence. Record U where you could not look.
7. Do a full teaching run-through.
8. Record time, rework, and learner outcomes where you can.

**Release principle.** A high total score never overrides a critical factual error, a missing
required outcome, or a failed non-negotiable teaching obligation. The framework sets no universal
pass mark (such as 80 of 100). Set and calibrate thresholds for the audience and the risk.

## Using them in 5b

Score before and after, the way `slide-scores.csv` does. Fill the scorecard in
[deck-rubric.md](deck-rubric.md) once on `deck-before.pdf` and once on `deck-after.pdf`, with the
deck markdown open for the notes. Put the two filled scorecards, and the obligation trace if you
did one, in `submission/rubric-scores.md`. It is an optional hand-in, and Page 06 lists it. Your
report should still say why the numbers moved, not only that they moved.

## Evaluation record

Fill this once per review and put it at the top of `rubric-scores.md`.

| Field | Entry |
| --- | --- |
| Course and module | |
| Learner profile and prerequisites | |
| Approved outcomes and source pack version | |
| Format and time budget | |
| Plan version, deck version, notes available? | |
| Reviewer(s) and date | |
| Evidence limitations | |
| Accuracy gate (`PASS` / `CONDITIONAL PASS` / `FAIL`) | |
| Plan gate (`APPROVE` / `REVISE` / `BLOCK`), if a plan was scored | |
| Release decision and open blockers | |

## How to report a number

Every metric in these files is proposed and configurable. Set a baseline, say what the unit and
the denominator are, then pick a threshold. A high percentage can sit beside poor teaching if the
obligations behind it were trivial.

Every number you report carries: the metric name; the unit; the numerator and the denominator;
the inclusion and exclusion rule; the artifact version; who measured it and how; the count of
unverified items; the date; and the limitations. For time and cost, give the breakdown. For a
before and after comparison, list everything that changed between the two: prompt, model, slide
count, review process, source material.

## Guardrails

- **Do not assume causal attribution.** If the plan, the prompt, the slide count, and the review
  time all changed, a better outcome cannot be credited to the plan alone. Hold the source
  material, model, prompt, time budget, and reviewer criteria as steady as you can, and take more
  than one run or review when you can afford it.
- **Do not equate a polished deck with a teachable lesson.** The unit that matters is a teaching
  function: an explanation, a reasoning step, a demonstration, a prediction, a correction, a
  comparison, or a transfer.
- **Do not equate a completed plan with a completed deck.** Inspect planned and realized evidence
  separately.
- **Do not infer absence from media you cannot see.** Speaker notes, animations, and spoken
  teaching moves are U when you cannot check them.
- **Do not call a 100-point rubric result "percentage of student learning."** That claim needs
  observed learner outcomes and a study design.
- **Do not treat the references as endorsement of these weights.** They support the design
  principles. The scoring model is a proposal.

## References

Listed in the source framework as accessed on 2026-11-18. Not independently re-verified for this
copy.

- [R1] Yale Poorvu Center, Effective lecturing: https://poorvucenter.yale.edu/teaching/teaching-resource-library/effective-lecturing
- [R2] Yale Poorvu Center, Preparing a lecture: https://poorvucenter.yale.edu/teaching/teaching-resource-library/preparing-a-lecture
- [R3] Carnegie Mellon Eberly Center, Lectures: https://www.cmu.edu/teaching/designteach/design/instructionalstrategies/lectures.html
- [R4] University of Waterloo, Selecting and organizing course content: https://uwaterloo.ca/centre-for-teaching-excellence/catalogs/tip-sheets/selecting-and-organizing-course-content
- [R5] University of Delaware, Instructional design and Merrill's first principles: https://www1.udel.edu/edtech/design/modules/01-models.html
- [R6] Carnegie Mellon, Align assessments, objectives, instructional strategies: https://www.cmu.edu/teaching/assessment/basics/alignment.html
- [R7] Quality Matters, Higher ed course design rubric: https://ftp.qualitymatters.org/qa-resources/rubric-standards/higher-ed-rubric
- [R8] University of Waterloo, PowerPoint: https://uwaterloo.ca/centre-for-teaching-excellence/catalogs/tip-sheets/powerpoint
- [R9] Yale Poorvu Center, Rubrics: https://poorvucenter.yale.edu/teaching/teaching-resource-library/rubrics
- [R10] Cornell Center for Teaching Innovation, Measuring student learning: https://teaching.cornell.edu/teaching-resources/assessment-evaluation/measuring-student-learning
