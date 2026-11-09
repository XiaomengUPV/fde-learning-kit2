# 06 Evaluation, testing and evidence

This page explains how your work is checked, what evidence you hand in, and how it is graded.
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
(`courses/intro-python-lists-hs/qa/qa-report.md`), so you need only one QA run, after your
change. If you can afford one more, run `/qa` once on the unchanged course first: the difference
between the two reports shows how much the numbers move by chance.

## 3. What each task must show

### Guided task (5a): rebuild the quiz agent

| Evidence | Pass when |
| --- | --- |
| Agent tests, before and after | Before: `test_exactly_the_expected_agents` fails. After: all pass |
| Checker, after your agent runs | No blocking `QUIZ-*`, `KEY-*`, `WALL-LEAK` or `TA-ANSWER-LEAK` findings |
| Hand check | Three quiz items and their key entries reviewed, with your notes |

### Challenge task (5b): fix depth loss

| Evidence | Pass when |
| --- | --- |
| Depth trace, in `report.md` | One concept traced through source pack, syllabus, deck and QA report, with the step where depth drops named |
| QA report before (committed before any change) | Copied into `submission/` and committed before your first change |
| QA report after, same course | Verdict no worse, no new blocking finding, and none of the four numbers worse |
| Slide scores, the main measure | 10 slides scored for depth before and after (see below). The slides you targeted go up, and none goes down without an explanation |
| Disagreements | Where your score and the QA reviewer disagree, say who you think is right and why |

The QA numbers are a guard rail, not the goal. In the sample course two of them are already at
their best (0 empty cells, 0 uncited claims), so they cannot improve. They must not get worse.

**Depth score for one slide (1 to 4):**

| Score | Meaning |
| --- | --- |
| 1 | Mentioned: the idea is named only |
| 2 | Explained: says what it is and why |
| 3 | Example: a worked example or real case |
| 4 | Limits: says when it fails, or the trade-off |

## 4. What you hand in

Put these in the `submission/` folder of your repo:

| File | What goes in it |
| --- | --- |
| `README.md` | Which task, what you changed, the commit ID before and after |
| `qa-report-before.md` | Guided: test and checker output before. Challenge: QA report before |
| `qa-report-after.md` | The same, after |
| `slide-scores.csv` | Challenge only. Columns: `concept,before_slide,before_score,after_slide,after_score,note`. Score by concept, because slide numbers can change when the deck is rewritten |
| `report.md` | One page: the problem, what you changed, the results, what did not work, the limits of your evidence |
| `video-link.md` | Link to a 3-minute video: the checks passing, and you explaining one decision |
| `ai-usage.md` | How you used AI, and one place you did not take its suggestion, and why |

Then submit: your repo link, the final commit ID, and a short reflection (3 to 5 sentences: what
you would do next with one more day).

## 5. Grading

A person grades your work. No agent grades it.

| Area | Points | Full marks when |
| --- | --- | --- |
| It works | 30 | All pass conditions in section 3 are met |
| Evidence | 25 | Before is committed before the change, and the after uses the same checks on the same course |
| Explanation | 20 | The report says why the numbers moved, not only that they moved |
| Honest limits | 15 | Says what the evidence does not prove, and where the hand check and the automatic checks disagree |
| AI usage | 10 | Clear on what AI did and what you decided |

**Automatic fail:** an answer leak to students, a before report made after the change, or edited
output that the agent did not produce.

## 6. Finished example

[`sample-submission/`](sample-submission/README.md) is a complete set of these files, built from
the reference project's own first run: QA failed the first package, the agents fixed it, and QA
passed it on the third run. Both QA reports in it are real and unchanged. Use it as a model, or
study it directly if you do not have time for the task.
