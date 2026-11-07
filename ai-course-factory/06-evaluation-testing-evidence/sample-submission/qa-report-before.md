---
course: intro-python-lists-hs
stage: qa
module: n/a
author: qa-reviewer
date: 2026-11-03
outcomes: all
---

# QA report: intro-python-lists-hs

## Verdict

FAIL

Script checker: pass, 0 blocking findings, 1 minor (HEADING-CASE at `02-deck/deck-m01.md:272`, a false positive, see QA-13). Blocking issues: 2. Minor: 11.
Previous run: first run.

Two blocking findings, both in worked-example soundness: a quiz item whose stated requirement does not decide its verdict (QA-1), and three deck slides that judge the planted defect without stating the requirement on the page (QA-2). Everything else is minor.

## Numbers

| Measure | This run | Previous |
| --- | --- | --- |
| Empty alignment cells | 0 | first run |
| Uncited claims out of sampled | 1 uncited and 2 mismatched, out of 14 sampled (all minor) | first run |
| Longest abstract slide run, per deck | m01: 2 (script figure) | first run |
| Narration gap per module, minutes | m01: 0.8 (2448 note words against a 2340 budget) | first run |

## Issues

| ID | Location | Severity | Description | Owner |
| --- | --- | --- | --- | --- |
| QA-1 | `03-assessments/student/quiz-m01.md` Question 5 (and its key entry) | blocking | The stated requirement ("ends with four songs and no error") does not decide the fix the key demands. Changing the list title to "Blue Windows" also gives four songs and no error. The page never says the four starting titles are fixed. The item also attributes this wording to the lab's expected-output block, which is six output lines and says neither phrase. Fix: state on the item that the four starting titles are the specification and may not be edited, or quote the six expected lines, so that correcting the `remove()` name is the only passing change. | assessment-designer |
| QA-2 | `02-deck/deck-m01.md` slides 10, 11, 12 | blocking | These slides judge the starter's `remove("Blue Windows")` wrong and the corrected name right, but no requirement appears on the slide. The source of truth is only in the notes (slide 11 notes: "The specification lists Blue Window"), and slide 11 names "specification" without quoting it. Fix: put the requirement on each slide, for example "Spec: the four titles are fixed; four songs remain, no error", and name its source (the lab's expected-output block). | deck-writer |
| QA-3 | `02-deck/deck-m01.md` slide 20 | minor | The "real output" half of the required worked example is a hand trace, disclosed in the visual ("traced by hand, not a captured run"). That disclosure is honest. But the verdict "six of six lines match, so playlist.py passes" compares the spec with the author's own derivation. Reword to "predicted to match" until someone runs it. | deck-writer |
| QA-4 | `03-assessments/student/quiz-m01.md` Q5 and Q7 | minor | The syllabus contract says Q5 must use output someone captured by running the starter. Q5 describes the screen in words and Q7 shows a hand-traced output. Both are honest and avoid the SP-U1 message text. No item shows real captured output. Needs a human run of the starter, or a Gate 2 waiver. | assessment-designer |
| QA-5 | `04-labs/lab-m01.md` Steps 0 and 5 | minor | STYLE requires every step to carry Starting state, Task, Prediction, Action, Evidence, Interpretation, Recovery, and Why this matters. Step 0 has only Purpose, Time, actions, and Pass or Fail. Step 5 has Purpose, Time, and actions. Add the missing fields or record a Gate 2 decision that setup and debrief steps are exempt. | lab-engineer |
| QA-6 | `04-labs/lab-m01.md` "Requirement it violates" paragraph | minor | It says the expected-output block "says the four starting titles are in the starter, one song is added, one song is removed". The block is six output lines. Rephrase so the starter's four titles and the block are named as two separate parts of the specification. | lab-engineer |
| QA-7 | `03-assessments/instructor/ta-feedback-pack-m01.md` Q1, Q4, Q7 rows and hints for Steps 2 and 3 | minor | No literal answer, answer letter, or solution appears, but several prompts steer a student to the answer in one step: the Q1 staircase analogy points to the value, the Q7 "requirement and the first output line side by side" names the deciding line, the Step 3 "which of the two does the specification treat as fixed" names the fix side, and the Step 2 "what did you print there" names the cause. Soften each to a question that does not name the deciding feature. | assessment-designer |
| QA-8 | Deck slides 7 and 9 notes; lab Step 0 | minor | Slide 9 notes say later songs shift left after a removal with no SP ID (the mechanism is only in SP-1.8, a secondary source). Slide 7 cites SP-1.4 for "adds to the end", but SP-1.4 covers in place and returns `None`, while SP-0.6 says "end". Lab Step 0 cites SP-0.15 (a Chromebook Linux page) for "administrator settings decide what you can install" on any school device, which is wider than the entry supports. | deck-writer, lab-engineer |
| QA-9 | Deck slide 2 (bullet 3 and notes); lab Step 3 task | minor | "Loop" is used on slide 2 before slide 13 defines it, and the syllabus does not list it as prerequisite knowledge. The lab says "exception type" in Step 3 while every other place says "error type", and "exception" is never defined. "Specification" is defined only by use on slide 1. Add a one-line definition at first use. | deck-writer, lab-engineer |
| QA-10 | `02-deck/deck-m01.md` notes | minor | Notes total 2448 words against the 2340 budget, about 0.8 minutes of extra narration in an 18 minute block. Trim about 110 words, or accept the overrun at Gate 2. | deck-writer |
| QA-11 | `04-labs/lab-m01.md` Steps 1 and 3 Evidence | minor | Evidence says "the last line of the error starts with `ValueError`" and with `IndexError`. This is the normal terminal layout, but Path B browser editors were not checked and may show errors differently. Add "in a browser editor the error may appear in a panel; find the error type in it". | lab-engineer |
| QA-12 | `03-assessments/student/quiz-m01.md` Question 6 | minor | "The final `playlist.py` has a loop ... over the four-song list from Question 1" mixes two lists. In the final file the loop runs over Sunrise Walk, Paper Planes, Night Bus, Garden Song, where the second item is not "Blue Window". The answer holds as written, but say "a loop over the Question 1 list" and drop "final". | assessment-designer |
| QA-13 | `02-deck/deck-m01.md:272` | minor | Script HEADING-CASE flag. The title holds song titles, which are proper nouns, so sentence case is satisfied. No fix needed. Recorded so the script rule can be tuned. | none |

## Judgment checks

1. **Alignment:** Matrix at `qa/alignment-matrix.md`. Five outcomes, every cell filled, empty cells 0. No orphan slides or items. Lab Step 0 covers no outcome by design. The `mention` topic (slide 18) has no lab step or quiz item.

2. **Claim spot check:** 14 claims sampled. 11 supported, 3 flagged (all minor, QA-8).
   - Slide 2, SP-0.12, CSTA 3A-AP-14: supported (quoted standard). The pack notes the wording comes from a secondary source.
   - Slide 4, SP-1.1, first index is 0: supported.
   - Slide 5, SP-1.3, `len()` is 4 for four songs: supported.
   - Slide 6, SP-1.2, index 4 raises `IndexError`: supported.
   - Slide 7, SP-1.4, `append()` in place and returns `None`: supported. "Adds to the end" is mis-cited, see QA-8.
   - Slide 9, SP-0.6 and SP-1.5, `remove()` by value, first match, `ValueError`: supported.
   - Slide 9 notes, "songs behind it shift left": uncited, flagged.
   - Slide 13, SP-0.5 and SP-1.6, the loop gives items in order: supported.
   - Slide 18, SP-1.8, "can be tricky to get right" and the skip: supported.
   - Lab Context, SP-0.12, one list replaces four variables: supported.
   - Lab primary tooling, SP-0.1, Python 3.15.2: supported.
   - Lab, SP-0.2 and SP-0.3, same list operations in 3.11 to 3.15: supported (the pack states this inference).
   - Lab Step 0, SP-0.14, `python` command on Windows: supported.
   - Lab Step 0, SP-0.15, school device installs: over-generalised, flagged.

3. **Worked example soundness:**
   - **Slide 17, counter designs.** Requirement on the page: "Specification: the numbers run 1 to 4" (SVG and last bullet). Source: a written specification, the lab's expected-output block. Boundary: start 0 with add after gives 0 to 3, start 1 with add before gives 2 to 5, start 1 with add after gives 1 to 4. I traced each and the verdicts follow. The notes' extra case (start 0, add before, gives 1 to 4) also checks out. Pass.
   - **Slide 20, finished file against the output.** Requirement on the page: the six-line expected block (SVG). Source: the same specification. I traced the code by hand: 4 items, plus one is 5, minus Blue Window is 4, first song Sunrise Walk, numbers 1 to 4. The verdict follows. The output is a hand trace, not a capture, and says so. See QA-3.
   - **Slides 10 to 12, the planted defect.** The verdict is correct (the name has one extra s, the list is right, the two prints never run). But no requirement is quoted on any of the three slides. Blocking, QA-2.
   - **Lab Step 3, planted defect.** Requirement stated before the learner runs anything, in "Planted defect" and "Source of truth" (written specification: the expected-output block and the four starting titles). Layout check: in the starter, the Step 1 comment sits below the Step 3 `remove()` comment. So when the commented `remove("Blue Windows")` line is made live, both prints are below it and nothing prints, which matches the Evidence and the Debrief. The append sits above, which matches the Step 2 task. After the fix, the output is `Songs: 4`, `First song: Sunrise Walk`, which I confirmed by hand. The capstone expected output is also correct: Garden Song last, Blue Window gone, numbered 1 to 4. The paraphrase of the block is loose, see QA-6. Pass otherwise.
   - **Quiz Q1 to Q4, Q6, Q7, Q8.** Each verdict follows from the stated facts. Q4: `remove(1)` on a list of strings matches nothing, so `ValueError`. Q7 states the requirement on the page (count from 1), the hand-traced output is labelled as such, and the boundary (starts at 0, not 1) decides B. Q8 states the exact output on the page. I traced the list: three items, plus Science quiz, minus Math worksheet gives Read chapter 3, Essay draft, Science quiz, count 3. Pass.
   - **Quiz Q5.** Verdict on the error type, the line number (3), and why nothing prints is sound. The "what to change" part is not decided by the stated requirement. Blocking, QA-1.

4. **Level fit:** Slide 7 notes explain `None` as "nothing was handed back" with a concrete wrong-answer example, which fits grades 9 to 10. Slide 15 notes build the counter from the learner's known `count = count + 1` and trace pass one by hand, which fits. Slide 2's bullet "CSTA 3A-AP-14 asks for this" is a standards code that means nothing to a 14 year old and belongs in the notes only, a small mismatch.

5. **Vocabulary:** Against the syllabus prerequisites (print, variables, indented blocks, error line numbers, `count = count + 1`):
   - "loop" is used on slide 2 before slide 13 defines it (QA-9).
   - "exception" in lab Step 3 is never defined (QA-9).
   - "specification" is defined only by use on slide 1 (QA-9).
   - "string", "function", "method", "comment", "None", "in place", and "counter" are each defined at first use.
   - The glossary lists ten terms with first slides. I found no mismatch beyond the "loop" case.

6. **Notes substance:** Seven notes sampled.
   - Slide 4: "To judge any answer, point at the first title and ask how many titles come before it. The answer is the index." Supplies why it is true (distance from the start) and how to judge. Also names the wrong answer, `songs[1]`.
   - Slide 9: "remove compares the value you give with each item from the front, using exact equality." Supplies why, plus two named wrong answers (`remove(1)`, a missing song is harmless).
   - Slide 11: "The check that separates them is to compare the quoted name with the list, letter by letter, and with the specification." Supplies how to judge, ruling out three causes one at a time.
   - Slide 15: "Judge the design by the last line: its number should equal the count, 4." Supplies how to judge, plus why start at 1.
   - Slide 17: "Both wrong versions look tidy, and neither raises an error. Only the written specification catches them." Supplies what students get wrong, and why only the spec decides.
   - Slide 22: "Two pairs get confused most. First, index and count." Supplies what students get wrong.
   - Slide 14: restates the printed output and adds the indent rule and why Garden Song is last. Thin, but it does add why. Not a finding.
   None restates its bullets without adding substance.

7. **Student and instructor wall:** Pass. Searched the deck, lab, and student quiz for "instructor", "quiz-m01-key", "ta-feedback", and the instructor path: no matches. The student quiz carries no answers. The TA pack contains no literal answers, solutions, or answer letters. It does lean toward the answer in places (QA-7).

8. **Depth marks bind:** Three topics checked. The `mention` topic (removal in a loop) has no lab step and no quiz item (lab Step 5 lists it as not covered). The `practise` topic "Debug the ValueError" names Step 3 and Q5, and Step 3 does it. The `practise` topic "Print every song numbered" names Step 4, and Step 4 does it. Pass.

9. **Capstone continuity:** Pass. Seven of eight quiz items name `playlist.py` or the playlist, and Q8 is the declared transfer item. The lab starts from the starter (prints `setup ok`) and each Starting state matches the prior step's end. The syllabus end state (six lines), the lab Expected output, deck slide 20, and the lab's finished file describe the same artifact. The finished file on slide 19 and in the lab have the same code (the lab adds comments and blank lines).

10. **Unexecuted labs:** Pass. All six steps carry "Unexecuted teaching sample: no one has run this step." Evidence blocks are written as expected results, and none is presented as captured. The SP-U1 message text is not quoted in the lab, deck, or quiz: Q5 and slides 6 and 10 give only the error type and the line. Browser-editor behaviour is declared unchecked in Step 0 (see QA-11 for one gap).

## What I did not check

I did not run the starter or any lab step. All output judgements above come from reading the code and tracing it by hand.
