# Deck rubric (for AI evaluation)

**Use this as evidence for 5b.** Score the designated before and after decks the same way, by
AI, and put both scorecards in `submission/designated/rubric-scores.md`. The mentor decides the
grade; AI scores and accuracy verdicts do not decide it alone. The
[README](README.md#how-to-run-a-rubric-with-ai) says how to run it in a chatbot and gives the
prompt. [Page 06, section 3](../README.md#3-what-each-task-must-show) gives the pass rule.

Scores the deck the pipeline delivered: the slides, the speaker notes, and the diagrams, as
rendered. This is layer B in the [rubrics README](README.md), and the one instrument here you
can apply in full today.

**What to open.** The deck markdown, `courses/<slug>/02-deck/deck-mNN.md`, holds the slides, the
`Notes:` blocks, and the SVG. The rendered PDF in `dist/02-deck/` shows what a learner sees. A
PDF alone does not show notes or reveals, so score from the markdown, and mark anything you still
cannot see **U**.

## The eight dimensions

| ID | Dimension | Weight | Core question | Evidence to inspect in the deck |
| --- | --- | ---: | --- | --- |
| D1 | Narrative coherence | 20% | Why is the material taught in this order? Are the big transitions justified? | A central teaching question; a purposeful sequence; explicit transitions in slides or notes; returns to the argument |
| D2 | Knowledge integration | 15% | Do the concepts form a causal, procedural, comparative, or conceptual structure, not isolated facts? | Relationships shown or explained; explanatory models; concepts reused later; a problem that develops cumulatively |
| D3 | Instructional depth | 15% | Does the lesson cover what, why, how, when, and limits, at the right level for these learners? | Mechanisms, derivations, reasoning, misconceptions, counterexamples, boundary conditions |
| D4 | Examples and application | 15% | Do concrete examples show learners how to reason and act? | Worked examples with input, steps, judgment, and output, complete and followable |
| D5 | Learning alignment | 10% | Do outcomes, instruction, practice, and assessment actually line up? | A traceable path for each required outcome: the slides that teach it and the quiz item or lab step that tests it |
| D6 | Scaffolding and practice | 10% | Does the lesson move from demonstration to guided practice to independent transfer? | Prediction prompts; a question before its answer; feedback; practice; a transfer task |
| D7 | Cognitive load and visual design | 10% | Do visuals clarify, with readable hierarchy and manageable density? | Diagrams that show a mechanism; comparisons; emphasis; typography; accessibility; clutter kept down |
| D8 | Instructor readiness | 5% | Can an instructor teach this from what is here, with no extra preparation? | Notes that carry the talk; demonstration assets; timing; cues; dependencies; evidence of a rehearsal |

The weights sum to 100.

## Scoring

Rate each dimension 0 to 4:

| Score | Meaning | Minimum reading |
| --- | --- | --- |
| 0 | Absent or fundamentally flawed | The teaching function is missing or unusable |
| 1 | Fragmented | Some elements exist, but the function is not reliably achieved |
| 2 | Partial | Works in places, breaks at important points |
| 3 | Substantially functional | Coherent, explainable, instructional, with limited correctable gaps |
| 4 | Consistently integrated | Works across the lesson and supports explanation, application, transfer, and delivery |

Half points can help a diagnosis, but they do not mean the measurement is that precise. A deck
does not earn a high score for being long, short, attractive, or dense.

**Weighted total, out of 100:** for each dimension, `(score / 4) x weight`, then add the eight
results. For example, 3 of 4 on D1 contributes `(3 / 4) x 20 = 15` points.

Report all eight raw scores, not only the total. If you cannot inspect a dimension because the
evidence is not available (notes you cannot see, a demonstration that was not captured), record
**U** and name the missing artifact. Never score it 0 or 4 on a guess, and do not present the
total as complete while a U is open.

## Accuracy gate, scored separately

Accuracy is not a ninth dimension and not a bonus. It is a release gate with its own verdict.

| Check | Passes when | Needs review, or fails, when |
| --- | --- | --- |
| Claims and sourcing | Material claims carry a source with a date and scope, and a denominator where one matters | A source is missing, dated material is framed as current, or a population is confused with a sample |
| Technical and process correctness | Commands, APIs, procedures, and rules agree with the authoritative documentation for the stated version | The deck teaches wrong steps, defaults, limits, or behaviour the tool does not have |
| Example provenance | Real data, fictional cases, simulations, and hypothetical outputs are told apart | A hypothetical case is shown as an observed result |
| Inference and limits | Conclusions are proportional to what the evidence supports | One check, one sample, or a proxy is treated as proof of something broader |
| Approved learning contract | Required outcomes, scope, timing, assessment, and constraints are preserved | Required content is dropped, or scope changes without approval |

Verdict: `PASS`, `CONDITIONAL PASS` (verification items listed), or `FAIL`. A material factual
error, fabricated evidence, or an unapproved change to a required outcome blocks release. An
`SP-` ID on a slide proves that a citation exists, not that anyone checked it supports the claim.

## Deck scorecard

Copy this once for "before" and once for "after".

| ID | Weight | Score / 4 | Evidence (slide, note) | Diagnosis and fix |
| --- | ---: | ---: | --- | --- |
| D1 Narrative coherence | 20% | | | |
| D2 Knowledge integration | 15% | | | |
| D3 Instructional depth | 15% | | | |
| D4 Examples and application | 15% | | | |
| D5 Learning alignment | 10% | | | |
| D6 Scaffolding and practice | 10% | | | |
| D7 Cognitive load and visual design | 10% | | | |
| D8 Instructor readiness | 5% | | | |
| **Weighted total** | **100%** | **/100** | **Evidence complete?** | **Blockers** |
| Accuracy gate | | `PASS` / `CONDITIONAL PASS` / `FAIL` | | |

## What the pipeline checks today

None of this is scored by the pipeline. What it has is pass or fail rules in
`scripts/check_package.py` (the codes below) and judgment checks in the QA reviewer (numbered as
in its report). The two repos differ: the 5b task runs on `AI-course-factory-reference`, and the
current `AI-course-factory` has a newer deck shape. 5b runs on the reference repo, so the middle
column is yours; the right column is for anyone working on the newer `AI-course-factory`.

| Dimension | Reference repo (5b) | Current AI-course-factory |
| --- | --- | --- |
| D1 Narrative | The deck writer is told to open and close on the capstone state and to carry the running case. Nothing checks it | `DECK-SHAPE` enforces the role order (hook, objectives, recall, chunks, practice, summary, bridge, key-terms). QA 6 flags difficulty jumps. QA 8 checks the recall and bridge slides against the previous and next module |
| D2 Integration | `SP-` citations (`SP-UNRESOLVED`); QA claim spot check | The same, plus the blueprint's `Builds on` column (`PROGRESSION`) and QA 8 |
| D3 Depth | A required `Mechanism:` slide (`DECK-REQUIRED`); QA "depth marks bind" and "notes substance"; the kit's 1 to 4 depth score | A `concept` slide whose notes explain why; QA 9 depth marks and QA 11 notes substance; the depth score |
| D4 Examples | A required `Worked example:` slide; `WORKED-EXAMPLE-SOURCE`; QA worked example soundness | The `example` role; `WORKED-EXAMPLE-SOURCE`; QA 5 |
| D5 Alignment | `Covers:` on every slide (`SLIDE-COVERS`, `OUTCOME-UNKNOWN`); the alignment matrix (`ALIGN-EMPTY`) | The same |
| D6 Scaffolding | A required `Diagnostic sequence:` slide. Practice lives in the lab and quiz; nothing checks a question-before-answer inside the deck | The `mistake`, `check`, and `practice` roles; QA 6 confirms each `check` slide tests its own chunk |
| D7 Visual and load | `SLIDE-BULLETS`, `SLIDE-BULLET-WORDS`, `CODE-LENGTH`, `DECK-DENSITY` (abstract slides in a row), the `SVG-*` rules; QA vocabulary | The same without `DECK-DENSITY`, plus `SVG-TEXT-FIT`, `SVG-BUSY`, `READABILITY-SLIDE`, `LONG-SENTENCE`; QA 7 (at most three new terms per slide) and QA 10 (reading grade) |
| D8 Readiness | `NOTES-LENGTH` (80 to 150 spoken words), `NARRATION-GAP` (within 20% of the budget), the instructor PDF | The same, plus `NARRATION-CAP` |
| Accuracy gate | `SP-UNRESOLVED`, `SP-SOURCE`; QA claim spot check (ten or more); QA worked example soundness; the "reconstruction, not a capture" label; `LAB-DISCLOSURE` | The same, plus QA 2 (capstone arithmetic recomputed) |
| Weighted score | None | None |

## If you build this (a 5b option)

Adding a rubric mode to `qa-reviewer` is a valid 5b fix. Nothing scores D1 to D8 today, and the mechanical rules above cannot: they see shape, not
teaching. The smallest step is a `rubric` mode for the `qa-reviewer` agent that fills the deck
scorecard into `qa/deck-scores.md`, with the slide evidence per dimension, and a "Weighted deck
score" row in the QA report's Numbers table. One caveat from
[Page 02, section 6](../../02-business-problem-architecture/README.md#6-known-limitations): model
judgments vary between runs, and no variance has been measured. Compare two runs before you trust
a change of one or two points. [workflow-metrics.md](workflow-metrics.md) covers that under
inter-rater agreement.
