# Rubrics for AI evaluation

A rubric here is a scoring sheet you hand to an AI together with the thing to score, and the AI
fills it in. It is the "model judgment" layer from
[Page 02, section 3.3](../../02-business-problem-architecture/README.md#33-the-evidence-chain-and-quality-evaluation),
written out as a rubric. **No agent in the pipeline runs these today.** You run them yourself,
in one of the two ways below.

Three things to know before you read any further:

- **The mentor grades your submission. The AI scores your deck.** The AI's score is evidence you
  hand in, not your grade. Page 06, section 5, says how the mentor uses it.
- **One of the four files is usable now and required for 5b: the deck rubric.** Its AI scorecards
  support the mentor's review; they do not decide whether 5b passes.
- **The other three measure pipeline pieces that do not exist yet.** Building one of those pieces
  is a valid 5b fix. If you build it, score it with its rubric. If you do not, skip those three
  files.

## How to run a rubric with AI

**In a chatbot.** This is the way the kit expects, and the way these rubrics were tested.

1. Open ChatGPT, Claude, or a similar chatbot. Start a fresh chat.
2. Paste the whole rubric file, for example [deck-rubric.md](deck-rubric.md).
3. Attach `deck-before.pdf`, and paste the deck markdown (`courses/<slug>/02-deck/deck-m01.md`) so
   the AI can see the speaker notes. Supply the syllabus, source pack, quiz and lab when needed
   for alignment or accuracy; mark unavailable evidence U rather than guessing.
4. Paste the prompt below. Save the reply as the "before" scorecard in
   `submission/rubric-scores.md`.
5. Repeat in a **new chat**, same prompt, same model, same rubric, for `deck-after.pdf`. Save it
   as the "after" scorecard.
6. Read the slide numbers the AI gives as evidence and open them in the deck. Strike or correct
   anything it got wrong, and say in `report.md` what you changed and why.
7. If you can afford it, score each deck twice. The difference between two runs of the same deck
   shows how much the score moves on its own.

The prompt:

```text
You are scoring a lecture deck with the rubric below. Score every dimension 0 to 4.
For each dimension give: the score, the slide numbers that are your evidence, one
sentence of diagnosis, and one fix. Write U, not a number, for anything you cannot see.
Then run the accuracy gate and give PASS, CONDITIONAL PASS or FAIL, with reasons.
Fill in the scorecard table exactly as it appears in the rubric. Do not add dimensions.
The deck is the attached PDF. The speaker notes are in the pasted markdown.

<paste the whole rubric file here>
```

**In the pipeline.** Optional, and more work. Add a rubric mode to the `qa-reviewer` agent that
fills the scorecard into `qa/deck-scores.md`. The section "If you build this" in
[deck-rubric.md](deck-rubric.md#if-you-build-this-a-5b-option) says how. That is a valid 5b fix
on its own.

**Two filled examples.** [example.md](example.md) shows two real chatbot runs on a four-module
course, before and after a pipeline change, trimmed to what to copy and what to be careful
about. [`sample-submission/rubric-scores.md`](../sample-submission/rubric-scores.md) is the deck
rubric filled on the sample deck itself, in the shape your own file takes.

## Which rubric, and when

| File | What it measures | Can you use it now? | In 5b |
| --- | --- | --- | --- |
| [deck-rubric.md](deck-rubric.md), layer B | The delivered deck: slides, notes, diagrams | **Yes**, with the supporting materials needed for each dimension | **Required.** Score before and after as evidence for mentor review |
| [storyboard-rubric.md](storyboard-rubric.md), layer A | A per-slide plan written before the deck | No. The pipeline has no storyboard stage | Only if you build a storyboard stage as your fix. Otherwise skip it |
| [fidelity-metrics.md](fidelity-metrics.md), layer C | Whether the plan's teaching obligations survived into the deck | Partly, by hand. In full only with slide IDs and must-keep tags | Only if you build those. Otherwise skip it; your one-concept depth trace is the hand version |
| [workflow-metrics.md](workflow-metrics.md), layer D | Time, rework, reviewer agreement, learner outcomes | Your own time and rework only | Optional. Never required |

Use layers A, C or D when relevant to your chosen direction. The mentor determines the 5b result
using [Page 06](../README.md#5-grading), not an AI score alone.

## Using the deck rubric in 5b

Score `deck-before.pdf` and `deck-after.pdf` with the deck rubric, the same way each time, and put
both scorecards in `submission/designated/rubric-scores.md`. For directions B and C also save the
sample-course scorecards in `submission/rubric-scores.md`. Explain lower dimensions and verify
the AI's citations. The mentor checks accuracy concerns; a `CONDITIONAL PASS` does not itself
determine the grade.

Report all eight raw scores and the slide evidence, not only the total. The weights are a first
version and have not been validated, so a move of one or two points means little; say so in your
report. Your report should still say why the numbers moved, not only that they moved.

## The fine print

Everything below is for scoring by hand, for checking what the AI did, or for saying precisely
what the pipeline does and does not check. You do not need it to pass 5b.

Adapted from "Course-Agnostic Lecture Deck and Teaching Storyboard Evaluation Framework",
version 1.0, 2026-11-18.

**What this is, and is not.** A proposed expert-review and quality-control framework. It is not a
validated psychometric instrument, not a measure of student learning by itself, and not an
official rubric from any university. The dimensions, weights, 0 to 4 anchors, and metrics come
from an instructional-design evaluation. The references at the end support the underlying
teaching principles, not these exact weights or cutoffs.

Keep the four layers' questions separate. Each has its own file, and each has something it
cannot tell you:

| Layer | Question | What it cannot tell you |
| --- | --- | --- |
| **A. Planned instruction** | Does the plan specify a coherent, teachable lesson? | Whether the slides, notes, or live lesson work |
| **B. Realized instruction** | Does the delivered deck implement sound instructional design? | Whether students learned or can transfer the material |
| **C. Transformation fidelity** | Did the plan's teaching obligations survive into the deck? | Whether the plan was sound to begin with |
| **D. Workflow and outcomes** | Does the process save effort and improve learning? | Causal attribution without a comparison design |

Required inputs for any of them: the approved outcomes and scope, the target learner and
prerequisites, the time budget, the source pack, the plan (blueprint or syllabus), the deck
markdown, and the rendered PDF. A student PDF alone does not show speaker notes, so mark anything
you cannot see **U (unverified)** rather than assuming it is absent.

### Where the gates fall in this pipeline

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

### Reviewer procedure

If you score by hand, or want to check what the AI did, in order:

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

### Evaluation record

Fill this once per review and put it at the top of `rubric-scores.md`.

| Field | Entry |
| --- | --- |
| Course and module | |
| Learner profile and prerequisites | |
| Approved outcomes and source pack version | |
| Format and time budget | |
| Plan version, deck version, notes available? | |
| Reviewer(s), model used, and date | |
| Evidence limitations | |
| Accuracy gate (`PASS` / `CONDITIONAL PASS` / `FAIL`) | |
| Plan gate (`APPROVE` / `REVISE` / `BLOCK`), if a plan was scored | |
| Release decision and open blockers | |

### How to report a number

Every metric in these files is proposed and configurable. Set a baseline, say what the unit and
the denominator are, then pick a threshold. A high percentage can sit beside poor teaching if the
obligations behind it were trivial.

Every number you report carries: the metric name; the unit; the numerator and the denominator;
the inclusion and exclusion rule; the artifact version; who measured it and how; the count of
unverified items; the date; and the limitations. For time and cost, give the breakdown. For a
before and after comparison, list everything that changed between the two: prompt, model, slide
count, review process, source material.

### Guardrails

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

### References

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
