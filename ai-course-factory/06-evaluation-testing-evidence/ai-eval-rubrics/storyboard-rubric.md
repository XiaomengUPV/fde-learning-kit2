# Storyboard rubric (for AI evaluation)

**Can you use this now? No.** The pipeline has no storyboard stage, so there is nothing to score.
**If you build a storyboard stage as your 5b fix, score the storyboard with this file, then score
the deck with the [deck rubric](deck-rubric.md). If you do not, skip this file.** The steps are
under "If you build this" at the end.

Scores the plan for a lesson before any slide is written: layer A in the
[rubrics README](README.md). The framework calls this plan a teaching storyboard, one entry per
slide saying what the slide is for, why it comes now, what it must keep, and what teaching move it
makes.

**The pipeline has no storyboard stage.** The nearest thing is the plan the curriculum architect
writes. In the current `AI-course-factory`, that is the **Lesson plan** in
`01-syllabus/blueprint.md`: two to five chunks per module, each with a concept, an example, a
mistake if any, and a check. In `AI-course-factory-reference`, it is the topic table in
`01-syllabus/syllabus.md`: topic, depth mark, minutes, lab step or quiz item. You can score that
as the plan. Expect most preflight rows and some dimensions to come out **U** or not applicable,
and record them so: a plan that never set out to specify a transition has not failed at it. Use
the full rubric when a 5b fix adds a planning step to a template, or when you draft a storyboard
by hand to compare against the deck.

## Dimensions, planned-quality evidence

The constructs and weights are the same as the deck rubric. Only the evidence differs: here you
look for what the plan **specifies**, not what the deck does. Anchors, the weighted total, and
the U rule are in [deck-rubric.md](deck-rubric.md#scoring).

| ID | Dimension | Weight | What a good plan specifies |
| --- | --- | ---: | --- |
| D1 | Narrative coherence | 20% | An overarching teaching question; the lesson's acts; a "why now" for each slide; reasoned transitions |
| D2 | Knowledge integration | 15% | The concept model, prerequisites, links between concepts, and how the running case develops |
| D3 | Instructional depth | 15% | The important explanations, mechanisms, worked reasoning, examples, and limits, written out, not named |
| D4 | Examples and application | 15% | Concrete inputs, intermediate states, decisions, outputs, and where each comes from |
| D5 | Learning alignment | 10% | A mapping from each outcome to its teaching and to its practice or assessment |
| D6 | Scaffolding and practice | 10% | Where learners predict, discuss, see the answer, get feedback, and try a transfer task |
| D7 | Cognitive load and visual design | 10% | The purpose of each visual (comparison, process, cause, timeline) and the information hierarchy |
| D8 | Instructor readiness | 5% | Instructor actions, the time budget, what the notes must hold, tools, and dependencies |

Keep the **planned score** and the deck's **realized score** apart. They are stage-specific
diagnostic ratings, not two measurements of the same thing. Do not subtract one from the other
and call the difference "what slide generation lost". Before a deck exists, D7 and D8 score the
planning only, not readability or an instructor's actual readiness.

## Preflight checks

Acceptance checks on a plan, applied before a deck is generated or approved. They are not extra
weighted dimensions.

| Check | Requirement for approval |
| --- | --- |
| Source-of-truth lock | The planned content and its outcome coverage respect the approved requirements and the evidence constraints |
| Narrative traceability | Every instructional slide has a slide job, a "why now", its key concepts, and a logical link to its neighbours. "Next: topic X" is not a rationale |
| Content payload completeness | Every required worked example has usable inputs, the essential reasoning steps, the actual output, and a right-versus-wrong contrast. "Add an example here" does not count |
| Interaction contract | When learners predict, discuss, see the answer, get feedback, and try a transfer task is specified, and content to hide until the reveal is marked |
| Evidence classification | Sources, assumptions, observed facts, hypothetical data, unmeasured values, and limitations are labelled |
| Timing and dependency feasibility | Instructor actions, demonstrations, prerequisites, and practice fit a real run-through. Adding up per-slide estimates is not enough |

Decision: `APPROVE`, `REVISE`, or `BLOCK`, with each issue named and owned. Do not approve on a
high rubric total while a critical obligation is incomplete.

## Slide contract

A rigid slide form is not required, but the teaching obligations must be inspectable. This is
the compact shape the framework proposes, one per slide:

```yaml
slide_id: "<unique id>"
slide_job: "<what the learner's mind does on this slide, not just a topic>"
why_now: "<why this follows the previous slide>"
concept_links:
  depends_on: ["<prerequisite>"]
  introduces: ["<concept>"]
  enables: ["<what this prepares the learner to do next>"]
content_payload:
  must_keep: ["<a concrete claim, example output, or reasoning step>"]
  may_condense: ["<a non-critical explanation>"]
  notes_only: ["<instructor elaboration or a reference>"]
teaching_move:
  ask_before_reveal: "<the question or prediction>"
  reveal_after: "<the answer, evidence, or contrast>"
visual_function: "<comparison | process | causality | timeline | other>"
transition_contract: "<the logical bridge to the next slide>"
evidence_reference: ["<SP- ids or citations>"]
acceptance: "<what must be verifiable in the deck or the notes>"
```

For the fidelity trace, tag items `Must-Keep`, `May-Condense`, `Notes-Only`,
`Must-Hide-Until-Reveal`, and `Source-Locked`.

## Storyboard design metrics

Measured on the plan, before generation. Define the unit and the denominator first.

| Metric | Definition | Caution |
| --- | --- | --- |
| Narrative bridge coverage (NBC) | Important section transitions with a defensible rationale, divided by all important section transitions | A filled "transition" field with no actual reason does not count |
| Slide job specificity (SJS) | Planned slides with a distinct learner-facing job and an intended change in understanding, divided by all planned slides | A filled template does not make a job meaningful |
| Concept link coverage (CLC) | Core concepts with an explicit causal, comparative, prerequisite, or application link, divided by all core concepts | Fix the concept inventory before counting |
| Worked example completeness (WEC) | Required demonstrations with a concrete input, the key steps, a judgment rationale, and an output, divided by all required demonstrations | Completeness is not validity or relevance |
| Transition justification rate (TJR) | Transitions the instructor accepts as answering "why this now?", divided by transitions that need one | Overlaps NBC; see the note below |
| Learning outcome traceability (LOT) | Required outcomes linked to planned instruction **and** to practice or assessment, divided by all required outcomes | A mapping does not make the assessment good |
| Evidence and claim traceability (ECT) | Key claims annotated with source type, citation, evidence status, and limitation, divided by all key claims | Traceability is not verification |
| Timing feasibility (TF) | Rehearsal duration against the time budget; overrun = actual minus budget | Report minutes and conditions. Slide arithmetic is not a rehearsal |

NBC and TJR are close relatives. NBC counts bridges with a substantive reason; TJR counts the
instructor's explicit acceptance. Report both only when those two judgments are made separately,
and never present the eight as eight independent outcomes.

## Storyboard scorecard

| ID | Weight | Score / 4 | Evidence (section, slide entry) | Diagnosis and fix |
| --- | ---: | ---: | --- | --- |
| D1 Narrative coherence | 20% | | | |
| D2 Knowledge integration | 15% | | | |
| D3 Instructional depth | 15% | | | |
| D4 Examples and application | 15% | | | |
| D5 Learning alignment | 10% | | | |
| D6 Scaffolding and practice | 10% | | | |
| D7 Cognitive load and visual design | 10% | | | |
| D8 Instructor readiness | 5% | | | |
| **Weighted total** | **100%** | **/100** | **Evidence complete?** | **Decision: `APPROVE` / `REVISE` / `BLOCK`** |

## What the pipeline has today

5b runs on the reference repo, so the middle column is yours; the right column is for
anyone working on the newer `AI-course-factory`.

| | Reference repo (5b) | Current AI-course-factory |
| --- | --- | --- |
| The plan | The syllabus topic table: topic, depth mark, minutes, lab step or quiz item. The deck writer sizes the slide count from the narration budget | The blueprint's Lesson plan: two to five chunks, each naming the idea, then concept, example, mistake if any, check. The checker reports `LESSON-PLAN` (minor) when it is missing or malformed. QA 6 compares the deck's chunks with it and reports any chunk missing or added |
| Slide-level jobs, "why now", teaching moves, must-keep tags | None | None |
| Preflight checks | None. The checker's syllabus rules (`TIME-BUDGET`, `DEPTH-MARK`, `SYLLABUS-ALIGNMENT`) are the nearest: timing feasibility by arithmetic, and outcome traceability at topic level | The same, plus `PROGRESSION` (each module names what it builds on) |

## If you build this (a 5b option)

This is the biggest 5b fix on offer. Steps 1, 2 and 5 are the minimum that makes the deck writer
read a storyboard; 3, 4 and 6 make it part of the pipeline. It is also the one stage the other
files' automation depends on. In dependency order:

1. **An artifact and its template.** A new `templates/storyboard-m01.md`, one slide contract per
   slide, written to `courses/<slug>/02-deck/storyboard-mNN.md`.
2. **An author.** Either extend `curriculum-architect` to expand its Lesson plan into the
   storyboard, or add a new `.claude/agents/storyboard-writer.md`. Either way, register it in
   `scripts/test_agents.py`, whose `test_exactly_the_expected_agents` lists the agents that must
   exist.
3. **A state.** A new pipeline state between Gate 1 and `in-production`, added to
   `scripts/courselib.py`, the stage guard hook `scripts/hooks/stage_guard.py`,
   `scripts/course_status.py`, and the `/continue` command.
4. **Checker rules.** Preflight codes in `scripts/check_package.py`, for example `SB-SLIDE-JOB`
   (every slide has a job and a "why now"), `SB-PAYLOAD` (every required example has input,
   steps, and output), `SB-INTERACTION` (every check has an ask and a reveal), `SB-EVIDENCE`
   (every claim carries an `SP-` ID or an evidence status), and `SB-TIMING` (slide count against
   the narration budget). NBC, SJS, WEC, LOT, and ECT become ratios in the checker's `metrics`
   block.
5. **The deck writer reads it.** `deck-writer` takes the storyboard instead of the Lesson plan as
   its contract, and writes a `Storyboard: S03` line under each slide heading, so the fidelity
   metrics can match slides to plan entries.
6. **Gate A.** No new human gate. The checker plus a storyboard mode for `qa-reviewer` stand in
   for it. The human still approves at Gate 1 and Gate 2.
