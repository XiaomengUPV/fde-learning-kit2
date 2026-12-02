# 06 Evaluation, testing and evidence

This page explains how your work is checked, what you hand in, and how it is graded. The first
thing you hand in is the thing the pipeline made after your change: a slide deck you can open, as
a PDF. The rest is the evidence that it is real and that it got better.
Read it **before** you start Page 05. The [finished example](sample-submission/README.md) shows
the shape of evidence, but is not a substitute for your own submission.

## 1. The idea: before and after

An AI system gives a different answer each run, so "it looks fine" is not evidence. You prove a
change worked the way an engineer would:

1. **Measure before.** Run the checks on the project as it is. Save the results. Commit.
2. **Make your change.**
3. **Measure after,** with the same checks on the same course.
4. **Compare,** and explain what got better, what did not, and why.
5. **Check by hand.** Automatic checks miss things. Read some of the output yourself.

Think of a doctor taking your blood pressure before and after a new medicine. The checks are the
machine. Your own reading is the doctor double-checking it.

## 2. The checks this project already has

| Check | What it tells you | Cost |
| --- | --- | --- |
| `python -m unittest scripts/test_agents.py` | Every agent file has the right shape | Free |
| `python scripts/check_package.py <slug> --through <stage>` | Mechanical rules: files present, quiz and key match, no answer leaks, lab times add up, citations resolve | Free |
| `/qa <slug>` | The QA reviewer agent's judgement: alignment matrix, claim spot check, worked examples, level fit. Writes `qa/qa-report.md` | Uses tokens |
| The [deck rubric](ai-eval-rubrics/README.md), run in a chatbot | AI judgment on eight teaching dimensions, with the slides it used as evidence. Writes nothing in the repo: you save the scorecard in `submission/rubric-scores.md` | Chatbot tokens, outside the repo |

The QA report has a **Numbers** table with "This run" and "Previous" columns. That table is your
before and after:

| Measure | Better when |
| --- | --- |
| Empty alignment cells | Lower. Any empty cell is blocking |
| Uncited claims out of sampled | Lower |
| Longest abstract slide run, per deck | Lower (fewer slides in a row without an example) |
| Narration gap per module, minutes | Closer to zero |

The verdict at the top is `PASS`, `PASS WITH FIXES`, or `FAIL`.

**Runs cost tokens.** Run the free checks as often as you like. Run AI agents only when you have
changed something. For the Challenge, the "before" QA report is already in the reference repo
(`courses/intro-python-lists-hs/qa/qa-report.md`), so the practice path needs only one QA run, after your
change. The scored run on the designated topic is separate: two full pipeline runs. If you can afford one more, run `/qa` once on the unchanged course first: the difference
between the two reports shows how much the numbers move by chance.

## 3. What each task must show

### Guided task (5a): rebuild the quiz agent

| Evidence | Pass when |
| --- | --- |
| Agent tests, before and after | Before: `test_exactly_the_expected_agents` fails. After: all pass |
| Checker, after your agent runs | No blocking `QUIZ-*`, `KEY-*`, `WALL-LEAK` or `TA-ANSWER-LEAK` findings |
| Hand check | Three quiz items and their key entries reviewed, with your notes |
| The rendered quiz | `quiz-after.pdf` opens, and matches the quiz markdown at your final commit |

### Challenge task (5b): workflow improvement

All directions submit the designated-topic evidence below. Directions B and C also complete the
Python lists practice path; A and D may skip it and instead submit a baseline and evidence for
their chosen change. Students who submitted under the old rules keep those rules.

| Evidence | What the mentor checks |
| --- | --- |
| Designated topic | Before and after student PDFs, generated course files and AI scorecards, with workflow and artifact commits and repeat instructions as specified in the [brief](../05-hands-on-practice/5b-challenge-brief.md#the-scored-run) |
| Visible teaching | For full output marks, the improved student PDF provides an explanation, a worked example and an exercise for each main topic, and shows at least one substantive visible teaching improvement. The report identifies relevant pages and explains what changed |
| Workflow and checks | A focused change, the unchanged workflow commit recorded before the change, relevant checks, and an explanation of verified issues, limitations and differences between runs |
| Direction evidence | A: storyboard and its scorecard; B: evaluation and revision evidence; C: fidelity or depth trace; D: experiment design, results and time/cost measures where available |

The mentor scores the submission using section 5. AI scores and accuracy verdicts are supporting
evidence, not an automatic pass or fail. The mentor investigates material accuracy or safety
concerns and can request corrections or verification before making a final decision.

**Additional practice evidence for B and C:**

| Evidence | What the mentor checks |
| --- | --- |
| Deck rubric scores | `rubric-scores.md` holds before and after AI scorecards with slide evidence, using the same prompt and model. Explain disagreements and missing evidence; score changes are not by themselves a pass rule |
| Depth trace, in `report.md` | One concept traced through source pack, syllabus, deck and QA report, with the step where depth drops named |
| QA report before (committed before any change) | Copied into `submission/` and committed before your first change |
| QA report after, same course | Record the verdict and all four numbers. Investigate blocking findings and resolve verified issues; explain false positives, any worse verdict or number, and what a human checked |
| Slide scores, per-slide evidence | Score 10 concepts for depth before and after (see below); explain changes, including any drop or unchanged target. These help the mentor inspect the slides |
| Disagreements | Where your score and the QA reviewer disagree, say who you think is right and why |
| The rendered decks | `deck-before.pdf` and `deck-after.pdf` open, and each matches `deck-m01.md` at its commit: same slides, same order |

The QA numbers are a guard rail, not the grade. In the sample course two are already at their best
(0 empty cells, 0 uncited claims). Investigate regressions and unresolved blocking findings; a
change in an AI-generated number alone does not decide the result. Explain any finding you believe
is a false positive with evidence for the mentor to review.

**Depth score for one slide (1 to 4):**

| Score | Meaning |
| --- | --- |
| 1 | Mentioned: the idea is named only |
| 2 | Explained: says what it is and why |
| 3 | Example: a worked example or real case |
| 4 | Limits: says when it fails, or the trade-off |

**The deck rubric supports review.** [`ai-eval-rubrics/`](ai-eval-rubrics/README.md) gives the
AI scoring instructions. Supply both the PDF and the deck Markdown, with other evidence needed
to assess the dimension; mark missing evidence U. The mentor reads the visible slides and decides
the final grade, taking the AI scorecards and their limitations into account.

## 4. What you hand in

**Start with the output.** The mentor opens it first, and you should too: if it opens and looks
right, you know the pipeline ran from end to end.

| Task | File | What it is |
| --- | --- | --- |
| 5b | `designated/deck-after.pdf` | The student deck from the improved designated-topic run |
| 5b | `designated/deck-before.pdf` | The student deck from the unchanged workflow run |
| 5b B/C | `deck-before.pdf`, `deck-after.pdf` | The sample-course decks from steps 1 to 7 |
| 5a | `quiz-after.pdf` | The quiz your agent wrote. Copy `courses/intro-python-lists-hs/dist/03-assessments/student/quiz-m01.pdf` |

The renderer writes these files. `/render <slug>` makes them, and `dist/` is not in Git, so you
copy them into `submission/` yourself. The deck is the student version, one slide per page. Hand
in the file as the renderer wrote it, and do not edit it. To make a slide better, change the
agent, rerun it, and render again.

**Then the evidence.** Put these in the same `submission/` folder:

| File | What goes in it |
| --- | --- |
| `README.md` | Which task, what you changed, the commit ID before and after |
| `qa-report-before.md`, `qa-report-after.md` | Guided: test and checker output. Challenge B/C: sample-course QA reports before and after |
| `slide-scores.csv` | Challenge B/C. Columns: `concept,before_slide,before_score,after_slide,after_score,note`. Score by concept, because slide numbers can change when the deck is rewritten |
| `report.md` | One page: the problem, what you changed, the results, what did not work, the limits of your evidence |
| `video-link.md` | Optional. Link to a 3-minute video: the output, the checks passing, and you explaining one decision |
| `ai-usage.md` | How you used AI, and one place you did not take its suggestion, and why. For 5b, include your prompt history: the main prompts and how you iterated |
| `rubric-scores.md` | 5b B/C: the sample-course AI scorecards and your corrections. All 5b directions also submit designated-topic scorecards in `designated/rubric-scores.md` and direction-specific evidence |

For 5b A/D, record relevant checks and direction-specific evidence in `report.md` or clearly
linked files under `submission/`; the sample-course QA reports and slide scores are not required.

**Then submit.**

1. Push everything to your repo on GitHub, including the `submission/` folder.
2. Add `AzurePartners` as a collaborator, so a mentor can open your private repo. On GitHub, open
   your repo, then **Settings**, **Collaborators**, **Add people**, and type `AzurePartners`.
3. Fill in the [hand-in form](https://forms.gle/YkC7uzLZuwVbCZVFA). It asks for your repo link,
   the final commit ID, a short reflection (3 to 5 sentences: what you would do next with one
   more day), and a few short questions about you and the kit.

Changed something after you submitted? Push it and fill in the form again. The mentor reviews your
latest submission. Other students cannot see your answers.

## 5. Grading

A mentor, a person, grades your submission. No agent grades it. The AI scores your **deck** with
the rubric; that score is evidence you hand in, and the mentor reads it the way they read a QA
report.

For 5b, a submission passes with **at least 60 of 100 points**, the required evidence, no
unresolved material accuracy errors or safety blockers, and none of the automatic-fail conditions
below. The mentor reviews the visible designated
PDF and checks concerns raised by the AI or other evidence; a `CONDITIONAL PASS` alone is not an
automatic failure. New-rule submissions rank by the mentor's total score; the mentor reviews ties.
The two students who submitted under the old rules remain assessed under those rules.

| Area | Points | Full marks when |
| --- | --- | --- |
| The output | 20 | For 5b, the designated deck opens, matches its source, and shows the visible teaching and improvement described in section 3. For 5a, the generated quiz opens, matches its source, and the three hand-checked items are sound |
| It works | 25 | For 5a, the checks in section 3 pass. For 5b, the workflow and relevant checks support the result and verified blocking issues have been resolved |
| Evidence | 20 | For 5a, the failing baseline and after checks are recorded. For 5b, the unchanged workflow commit and comparable before/after evidence are recorded |
| Explanation | 15 | The report says why the numbers moved, not only that they moved |
| Honest limits | 10 | Says what the evidence does not prove, and where the hand check and the automatic checks disagree |
| AI usage | 10 | Clear on what AI did and what you decided |

**Automatic fail:** an answer leak to students, a baseline falsely presented as predating the
change, a scoring rubric changed to raise the score, or edited output that the agent did not
produce. For 5a and the 5b B/C sample-course practice, a required before report or deck made after
the change is also an automatic fail. The designated baseline may be generated later from the
unchanged workflow commit if its actual provenance is recorded. Edited output includes a deck or
quiz whose content differs from what the renderer makes from the same artifact commit.

**How the mentor reviews.** In this order, and you can check your own work the same way:

1. Open `designated/deck-after.pdf` (or, for 5a, `quiz-after.pdf`). Does it open, and does it read like a finished
   piece of work?
2. For 5b, compare the designated before and after PDFs, and read the visible explanations, examples and exercises.
3. For 5b, read the designated scorecards and open two slides the AI cited; review any accuracy concerns and direction-specific evidence.
4. Read `report.md` and the relevant QA and direction evidence for why it changed.
5. Spot check: render the deck from the recorded artifact commit and compare it with the file
   handed in. The mentor does this for some submissions, not all, so the commit ID still matters.

A good-looking deck does not earn the marks on its own. It is 20 points of 100, and the other 80
are for showing how you got there.

## 6. Finished example

[`sample-submission/`](sample-submission/README.md) is a complete set of these files, built from
the reference project's own first run: QA failed the first package, the agents fixed it, and QA
passed it on the third run. Both QA reports in it are real and unchanged, its
`deck-after.pdf` is the real rendered deck, and its `rubric-scores.md` is a real AI scoring run
on that deck. Use it as a model for evidence, not as a replacement for a submission.
