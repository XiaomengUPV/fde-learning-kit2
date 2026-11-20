# Fidelity metrics (for AI evaluation)

**Can you use this now? Partly.** Five of the eight metrics work by hand from the plan and the
deck. The other three need slide IDs and must-keep tags that the pipeline does not write yet.
**If you build those as your 5b fix, score the deck with this file, then with the
[deck rubric](deck-rubric.md). If you do not, skip this file.** Your one-concept depth trace is
the hand version of it.

Measures whether the plan's teaching obligations survived into the deck: layer C in the
[rubrics README](README.md). The framework assumes a storyboard as the plan. In this pipeline
the plan is the blueprint's Lesson plan plus the source pack (current `AI-course-factory`), or
the syllabus topic table plus the source pack (`AI-course-factory-reference`). The 5b depth
trace, one concept followed from source pack to syllabus to deck, is the hand version of exactly
this. These metrics are what you get when you trace every obligation, not one.

**What you can do today, by hand.** List the obligations yourself from the plan: each topic at
its depth mark, each chunk's concept, example, mistake, and check, each claim the module relies
on, each required output. Then find each one in the deck markdown and the notes. CCR, TMP, RSR,
UCC, and NF work on that list. TRR, SJF, and VFF need a plan that names transitions, slide jobs,
and visual functions. Without a storyboard, record them **U**.

## The metrics

| Metric | Definition | What to inspect |
| --- | --- | --- |
| Critical content retention (CCR) | Must-keep obligations implemented, divided by all must-keep obligations | Required outputs, distinctions, evidence, constraints, conclusions |
| Teaching move preservation (TMP) | Critical teaching moves implemented, divided by all planned critical moves | The predict, discuss, reveal, feedback sequence. Here, each chunk's check before its answer |
| Reasoning step retention (RSR) | Essential reasoning or comparison steps shown, divided by all required steps | Intermediate logic, contrasts, derivations, justifications |
| Transition realization rate (TRR) | Planned transitions implemented in slides or **verified** notes, divided by all planned transitions | Explanatory bridges, not "next topic" wording |
| Slide-job fidelity (SJF) | Each slide's cognitive job classified Retained, Partial, or Lost | Whether the intended task survives, even if wording or layout changed |
| Unsupported claim count (UCC) | Count of claims added or materially changed with no support | New assertions, invented results, altered numbers or qualifications |
| Notes fidelity (NF) | Required notes items verified in the speaker notes, divided by all required notes items | Explanations, sources, limitations, demonstration cues. U if the notes are not available |
| Visual function fidelity (VFF) | Each required visual classified Retained, Partial, or Lost against its specified function | Whether a comparison, process, causal model, or timeline still does its job |

## Classifying each obligation

- **R, retained:** the essential teaching obligation is implemented.
- **P, partial:** the facts remain but the key explanation or action is weakened.
- **L, lost:** the essential obligation is absent.
- **U, unverified:** the evidence is not available, so no conclusion.

For the percentage metrics, say how you handled partials (counted as kept, as lost, or as half),
and never count U as a failure by default. Report the **verified denominator** and the number of
U items beside every ratio, so a high retention figure cannot hide what was not checked.

Measure teaching obligations, not text overlap. A slide can keep every keyword and lose its
function: for example, it shows the answer before the learner has been asked to predict it.

## Obligation trace

One row per obligation. This is the formal version of the 5b trace table.

| Unit ID | Planned obligation | Criticality | Plan evidence | Deck or notes evidence | Status (R/P/L/U) | Required correction |
| --- | --- | --- | --- | --- | --- | --- |
| | | Must-keep / Other | | | | |
| | | Must-keep / Other | | | | |
| | | Must-keep / Other | | | | |

## What the pipeline checks today

5b runs on the reference repo, so the middle column is yours; the right column is for
anyone working on the newer `AI-course-factory`.

| Metric | Reference repo (5b) | Current AI-course-factory |
| --- | --- | --- |
| CCR | The alignment matrix, at outcome level only (outcome to slides, quiz items, lab steps; `ALIGN-EMPTY`). QA "depth marks bind" samples three topics. The 5b depth trace, by hand | The same, plus QA 6, which compares the deck's chunks with the Lesson plan and reports any chunk missing or added. That is a chunk-level CCR without the number |
| TMP | None inside the deck | `DECK-SHAPE` requires each chunk to have a concept, an example, and a check, so the pattern itself is enforced. QA 6 confirms each check tests its own chunk, and the QA Numbers table reports "check slides that miss their chunk, per deck". QA 8 confirms the recall slide asks the learner to retrieve the earlier skill |
| RSR | Nearest: QA worked example soundness re-derives each verdict from its requirement | The same (QA 5) |
| TRR | None | QA 8 confirms each bridge slide names what the next module adds |
| SJF | None | None |
| UCC | QA claim spot check: "uncited claims out of sampled" in the Numbers table; `SP-UNRESOLVED` for IDs that do not exist | The same (QA 4) |
| NF | QA notes substance: five notes sampled per deck | The same (QA 11) |
| VFF | None beyond the mechanical `SVG-*` rules | The same, plus `SVG-TEXT-FIT` and `SVG-BUSY`, still mechanical |

## If you build this (a 5b option)

Building this is a valid 5b fix. It needs the storyboard stage described in
[storyboard-rubric.md](storyboard-rubric.md#if-you-build-this-a-5b-option): must-keep tags and a slide
ID on every deck slide. With those in place:

- **Script-computable**, in `scripts/check_package.py`: CCR (each `must_keep` phrase or `SP-` ID
  found on its slide or in its notes); UCC (`SP-` IDs cited on a slide but absent from that
  slide's `evidence_reference`); NF (each `notes_only` item found in the notes). All three go in
  the `metrics` block.
- **Judgment**, as a new `qa-reviewer` check, "Storyboard fidelity": TMP, RSR, TRR, SJF, and VFF
  with R, P, L, or U per slide, written to `qa/fidelity-trace.md` from a new
  `templates/fidelity-trace.md` (the obligation trace above). The QA report's Numbers table gains
  CCR and TMP rows.
- **A cheaper interim step**, with no storyboard: turn QA 6's "chunks missing or added" into a
  number (chunk-level CCR) and report `DECK-SHAPE` role coverage per chunk as a ratio (TMP).
