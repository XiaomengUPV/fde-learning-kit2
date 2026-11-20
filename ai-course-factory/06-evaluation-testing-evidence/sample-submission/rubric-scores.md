# Rubric scores: intro-python-lists-hs, module 1

The [deck rubric](../ai-eval-rubrics/deck-rubric.md), filled by an AI on `deck-after.pdf`, the
way [Page 06, section 3](../README.md#3-what-each-task-must-show) asks for in 5b. This example
holds one scorecard, the **after**, because the sample has no `deck-before.pdf`. Your file holds
two, scored the same way.

**How this was made.** One run. The AI was Claude (Fable 5.1), working in Claude Code on
2026-11-20. It was given the rubric file, the student PDF (`deck-after.pdf`, 22 slides), the deck
markdown with the speaker notes (`courses/intro-python-lists-hs/02-deck/deck-m01.md` in the
reference repo), and the prompt from
[the rubric README](../ai-eval-rubrics/README.md#how-to-run-a-rubric-with-ai). A chatbot run with
the same inputs is the same procedure. The slide numbers cited below were checked against the
PDF.

## Evaluation record

| Field | Entry |
| --- | --- |
| Course and module | `intro-python-lists-hs`, M01 (the only module), 22 student slides |
| Learner profile and prerequisites | High school, grades 9 to 10. Can run a short Python program with `print()` and variables; has not met lists (syllabus) |
| Approved outcomes and source pack version | LO-1 to LO-5; syllabus and source pack dated 2026-11-03 |
| Format and time budget | One 60-minute session; 18 minutes of narration, 2340-word budget |
| Plan version, deck version, notes available? | Syllabus 2026-11-03; `deck-m01.md` at reference repo commit `a3fb6b7`; notes read from the markdown, yes |
| Reviewer(s), model used, and date | Claude (Fable 5.1) in Claude Code, one run, 2026-11-20 |
| Evidence limitations | No code was run; outputs traced by hand. The instructor PDF was not opened. One scoring run, so run-to-run variance is unknown. No before deck, so no comparison |
| Accuracy gate | `PASS` |
| Plan gate | Not scored. There is no storyboard; the plan is the syllabus topic table |
| Release decision and open blockers | Not this file's call. The QA report says `PASS WITH FIXES`, with QA-4 open |

## Deck scorecard, after

| ID | Weight | Score / 4 | Evidence (slide, note) | Diagnosis and fix |
| --- | ---: | ---: | --- | --- |
| D1 Narrative coherence | 20% | 3.5 | Slide 1 states the start and end state of `playlist.py` and that five lab steps get there. Slides 2 to 21 add one piece each, in build order: the list (2, 3), index (4 to 6), append (7, 8), remove (9), the planted failure and its fix (10 to 12), the loop (13, 14), the counter (15 to 17), the finished file (19), the worked example (20), the capstone (21). Notes end with forward pointers: 12, "the numbered list in the next steps will let us check the survivors"; 14, "Predict what we need to add" | The bridges live in the notes; the slides carry no "why now". Slide 18, the trap, sits between the counter (17) and the finished file (19) and breaks the build for one slide. Fix: one bridge bullet on 13 and 19, and move 18 after 21 |
| D2 Knowledge integration | 15% | 3.5 | Concepts are reused, not listed. Index returns on 6 (past the end), 9 (items shift left), 13 (the loop gives items, not indexes), 15 (the counter starts at 1 where the index starts at 0). Slide 22 pairs the terms learners confuse: index and count, item and loop variable, IndexError and ValueError. One file grows across the whole deck | Slide 2's fourth bullet, a CSTA standard code, is an isolated fact that means nothing to a 15-year-old. Fix: move it to the notes |
| D3 Instructional depth | 15% | 3 | Why and how are present for every explain topic: 4 (index as distance from the start), 7 (in place, returns None), 9 (exact equality, first match, ValueError), 17 (three counter designs, only one matches the spec). Limits are stated: 12 notes, "does not prove the right song left"; 20, "traced by hand, not a captured run"; 21, "your own titles, unchecked" | Eight slides are code only (3, 5, 6, 8, 12, 14, 16, 19). On the PDF their why is absent; it lives in the notes. A learner who missed the talk sees syntax and no reason. This is where depth drops. Fix: one bullet of why, or the expected output, under each code block |
| D4 Examples and application | 15% | 3.5 | Three complete worked examples with input, steps, judgment and output: the planted failure (10 fails, 11 diagnoses, 12 repairs, all against the same spec line), the three counter designs (17), and the finished file against the six expected lines (20). The same four songs throughout | The output of the code on 5, 8, 12, 14 and 16 is in the notes, not on the slide, so the example's last step is invisible on the PDF until slide 20. Fix: an output box under each |
| D5 Learning alignment | 10% | 4 | Every slide names its outcome in the footer. Slide 21 maps lab steps 1 to 5 to what each builds. The QA alignment matrix has 0 empty cells: each of LO-1 to LO-5 has slides, a quiz item and a lab step, for example LO-5 has slides 10 to 12, Q5 and lab step 3 | None needed |
| D6 Scaffolding and practice | 10% | 2.5 | The predict-then-reveal moves exist only in the notes: 8, "Predict before you run: what is the first song now?"; 10, "ask the room to commit to an answer first"; 14, "Predict what we need to add". Practice is in the lab (five steps) and transfer in quiz Q8, not in the deck | On the slides the answer comes before the ask. Slide 10's title says the song "is not in the list" above the code the learner is meant to diagnose; 11's title gives the conclusion; 17 shows all three designs with their outputs. Fix: a question slide, or a title that asks, before 10 and 17, and one check slide per chunk |
| D7 Cognitive load and visual design | 10% | 3 | At most four short bullets per slide. Diagrams show a mechanism, not decoration: 7 (append, with None handed back), 11 (symptom, check, conclusion), 15 (the counter loop), 18 (B removed, C skipped), 20 (spec beside trace) | Text overflows its boxes on 4 and 13 (song titles wider than their cells, borders cut through the words) and on 22 (two glossary definitions run into the slide-number column and read "valslide 9" and "passlide 13"). Slide 22's bullets repeat four rows of its own table. Fix: shorter labels or wider cells on 4 and 13; a wider table on 22, and drop its bullets |
| D8 Instructor readiness | 5% | 3 | Notes on all 22 slides, 80 to 150 spoken words each, each naming a wrong answer and how to judge. Narration 2337 words against a 2340 budget (QA report). Cues to the room on 8, 10, 14. Scored from the markdown; a PDF-only reviewer must write U here | No captured run of the code and no rehearsal record; slide 20 and the QA report both say so. Fix: one captured run of `playlist.py` pasted into the notes of 20, which also closes QA-4 |
| **Weighted total** | **100%** | **82.5 / 100** | **Evidence complete: yes, notes read** | **No blocker from the rubric. The accuracy gate is below** |
| Accuracy gate | | `PASS` | See the next table | |

Arithmetic: D1 17.5 + D2 13.125 + D3 11.25 + D4 13.125 + D5 10 + D6 6.25 + D7 7.5 + D8 3.75
= 82.5.

## Accuracy gate

| Check | Result | Evidence |
| --- | --- | --- |
| Claims and sourcing | Pass | Every factual slide cites an `SP-` ID (2, 4, 7, 9, 13, 18). The checker reports that every ID resolves, and the QA report's spot check found 14 of 14 sampled claims supported. This reviewer did not open the source pack URLs; it checked the Python behaviour itself, below |
| Technical and process correctness | Pass | Traced by hand: `songs[4]` on four items raises `IndexError` (6); `append` returns `None` (7); `remove("Blue Windows")` matches nothing and raises `ValueError` before either print runs (10); the three counter designs print 0 to 3, 2 to 5 and 1 to 4 (17); the finished file prints the six expected lines (20); removing B while the loop stands on B skips C (18) |
| Example provenance | Pass | Slide 20 labels its right column "traced by hand, not a captured run". Slide 10's notes say the error message text is not quoted because nobody has captured it (SP-U1) |
| Inference and limits | Pass | Slide 12's notes: the pass "does not prove the right song left, only that the count fell by one" |
| Approved learning contract | Pass | LO-1 to LO-5 all taught. Nothing from the syllabus's out-of-scope list appears: no `enumerate`, `range`, `if` or slicing |

Verdict: `PASS`. No verification item is open from this review. The one open item in the package
is the QA report's QA-4, no captured output in the quiz, which is a quiz finding, not a deck one.

## Other notes

- Three fixes would move the score most, in this order: show the ask before the answer on 10, 11
  and 17 (D6); put the expected output under the code on 5, 8, 12, 14 and 16 (D3, D4); fix the
  text overflow on 4, 13 and 22 (D7).
- The number on its own says little. The weights are unvalidated, this is one run, and there is
  no before score. A student's file has a before and an after from the same prompt and model,
  and the report says why they differ.
- Where this reviewer and the QA report disagree: nowhere on facts. The QA report scores no
  dimensions, so there is nothing to compare on the rubric.
