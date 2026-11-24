# 06 Evaluation, testing and evidence

This page explains how your work is checked, what you hand in, and how it is graded. The first
thing you hand in is the thing the pipeline made after your change: a slide deck you can open, as
a PDF. The rest is the evidence that it is real and that it got better.
Read it **before** you start Page 05. Short on time? Study the
[finished example](sample-submission/README.md): it uses the same files you would hand in.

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

### Challenge task (5b): fix depth loss

| Evidence | Pass when |
| --- | --- |
| Deck rubric scores, the pass measure | `rubric-scores.md` holds the [deck rubric](ai-eval-rubrics/deck-rubric.md) scored by AI on `deck-before.pdf` and `deck-after.pdf`, same prompt, same model, with slide evidence per dimension. After total higher than before, accuracy gate `PASS` on after, and no dimension lower without an explanation |
| Depth trace, in `report.md` | One concept traced through source pack, syllabus, deck and QA report, with the step where depth drops named |
| QA report before (committed before any change) | Copied into `submission/` and committed before your first change |
| QA report after, same course | Verdict no worse, no new blocking finding, and none of the four numbers worse |
| Slide scores, per-slide evidence | 10 slides scored for depth before and after (see below). The slides you targeted go up, and none goes down without an explanation. These say which slides moved the rubric |
| Disagreements | Where your score and the QA reviewer disagree, say who you think is right and why |
| The rendered decks | `deck-before.pdf` and `deck-after.pdf` open, and each matches `deck-m01.md` at its commit: same slides, same order |
| Scored run on the designated topic, in `submission/designated/` | The [5b brief](../05-hands-on-practice/5b-challenge-brief.md) gives the prompt. A baseline deck and an improved deck, same prompt, same model, both scored with the unchanged deck rubric, with what is needed to repeat the runs in `README.md` |

The QA numbers are a guard rail, not the goal. In the sample course two of them are already at
their best (0 empty cells, 0 uncited claims), so they cannot improve. They must not get worse.

**Depth score for one slide (1 to 4):**

| Score | Meaning |
| --- | --- |
| 1 | Mentioned: the idea is named only |
| 2 | Explained: says what it is and why |
| 3 | Example: a worked example or real case |
| 4 | Limits: says when it fails, or the trade-off |

**The deck rubric decides 5b.** [`ai-eval-rubrics/`](ai-eval-rubrics/README.md) holds rubrics
for AI evaluation: you paste the rubric and the deck into a chatbot, and the AI fills in the
scorecard. The deck rubric is required for 5b, scored on `deck-before.pdf` and `deck-after.pdf`,
and its before and after totals are the pass measure in the table above. The depth score is the
per-slide evidence that explains why the rubric moved. The other three rubrics there measure
pipeline pieces that do not exist yet. They are for students who build one of those pieces as
their fix; everyone else skips them.

## 4. What you hand in

**Start with the output.** The mentor opens it first, and you should too: if it opens and looks
right, you know the pipeline ran from end to end.

| Task | File | What it is |
| --- | --- | --- |
| 5b | `deck-after.pdf` | The deck the pipeline made after your change. Copy `courses/intro-python-lists-hs/dist/02-deck/deck-m01.pdf` |
| 5b | `deck-before.pdf` | The same deck, rendered and committed before your first change |
| 5a | `quiz-after.pdf` | The quiz your agent wrote. Copy `courses/intro-python-lists-hs/dist/03-assessments/student/quiz-m01.pdf` |

The renderer writes these files. `/render <slug>` makes them, and `dist/` is not in Git, so you
copy them into `submission/` yourself. The deck is the student version, one slide per page. Hand
in the file as the renderer wrote it, and do not edit it. To make a slide better, change the
agent, rerun it, and render again.

**Then the evidence.** Put these in the same `submission/` folder:

| File | What goes in it |
| --- | --- |
| `README.md` | Which task, what you changed, the commit ID before and after |
| `qa-report-before.md` | Guided: test and checker output before. Challenge: QA report before |
| `qa-report-after.md` | The same, after |
| `slide-scores.csv` | Challenge only. Columns: `concept,before_slide,before_score,after_slide,after_score,note`. Score by concept, because slide numbers can change when the deck is rewritten |
| `report.md` | One page: the problem, what you changed, the results, what did not work, the limits of your evidence |
| `video-link.md` | Optional. Link to a 3-minute video: the output, the checks passing, and you explaining one decision |
| `ai-usage.md` | How you used AI, and one place you did not take its suggestion, and why. For 5b, include your prompt history: the main prompts and how you iterated |
| `rubric-scores.md` | 5b required. The [deck rubric](ai-eval-rubrics/deck-rubric.md) scorecard, before and after, as the AI filled it, plus your corrections. Scorecards for the other rubrics only if you built what they measure |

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

| Area | Points | Full marks when |
| --- | --- | --- |
| The output | 20 | The deck (5b) or quiz (5a) opens, came from the pipeline at your final commit, and is better where you aimed: the slides you targeted, or the three items you hand checked |
| It works | 25 | All pass conditions in section 3 are met |
| Evidence | 20 | Before is committed before the change, and the after uses the same checks on the same course |
| Explanation | 15 | The report says why the numbers moved, not only that they moved |
| Honest limits | 10 | Says what the evidence does not prove, and where the hand check and the automatic checks disagree |
| AI usage | 10 | Clear on what AI did and what you decided |

**Automatic fail:** an answer leak to students, a before report or before deck made after the
change, a scoring rubric changed to raise the score, or edited output that the agent did not
produce. That includes a deck or quiz file whose
content differs from what the renderer makes from the same commit.

**How the mentor reviews.** In this order, and you can check your own work the same way:

1. Open `deck-after.pdf` (or `quiz-after.pdf`). Does it open, and does it read like a finished
   piece of work?
2. For 5b, put `deck-before.pdf` beside it and read the slides named in `slide-scores.csv`.
3. For 5b, read `rubric-scores.md` and open two of the slides the AI cited as evidence.
4. Read `report.md` and the two QA reports for why it changed.
5. Spot check: render the deck from your final commit and compare it with the file you handed in.
   The mentor does this for some submissions, not all, so the commit ID still matters.

A good-looking deck does not earn the marks on its own. It is 20 points of 100, and the other 80
are for showing how you got there.

## 6. Finished example

[`sample-submission/`](sample-submission/README.md) is a complete set of these files, built from
the reference project's own first run: QA failed the first package, the agents fixed it, and QA
passed it on the third run. Both QA reports in it are real and unchanged, its
`deck-after.pdf` is the real rendered deck, and its `rubric-scores.md` is a real AI scoring run
on that deck. Use it as a model, or
study it directly if you do not have time for the task.
