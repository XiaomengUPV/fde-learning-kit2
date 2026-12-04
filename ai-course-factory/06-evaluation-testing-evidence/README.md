# 06 Evaluation, testing and evidence

This page explains how your work is checked, what you hand in, and how it is graded. The first
thing you hand in is what the pipeline made after your change, as a PDF you can open. The rest is
the evidence that it is real and that it got better.

Read this page **before** you start Page 05. The [finished example](sample-submission/README.md)
shows the shape of each file you hand in.

## 1. The idea: before and after

An AI system gives a different answer each run, so "it looks fine" is not evidence. You prove a
change worked the way an engineer would:

1. **Measure before.** Run the checks on the project as it is. Save the results. Commit.
2. **Make your change.**
3. **Measure after,** with the same checks on the same course.
4. **Compare,** and explain what got better, what did not, and why.
5. **Check by hand.** Automatic checks miss things. Read the output yourself.

## 2. The checks this project already has

| Check | What it tells you | Cost |
| --- | --- | --- |
| `python -m unittest scripts/test_agents.py` | Every agent file has the right shape | Free |
| `python scripts/check_package.py <slug> --through <stage>` | Mechanical rules: files present, quiz and key match, no answer leaks, lab times add up, citations resolve | Free |
| `/qa <slug>` | The QA reviewer agent's judgement: alignment matrix, claim spot check, worked examples, level fit. Writes `qa/qa-report.md` | Uses tokens |
| The [AI self-check](ai-eval-rubrics/README.md), optional | Claude Code reads your PDF and says what works and what to fix in each area the mentor looks at. No score, and not handed in | Uses tokens |

The QA report has a **Numbers** table with "This run" and "Previous" columns:

| Measure | Better when |
| --- | --- |
| Empty alignment cells | Lower. Any empty cell is blocking |
| Uncited claims out of sampled | Lower |
| Longest abstract slide run, per deck | Lower (fewer slides in a row without an example) |
| Narration gap per module, minutes | Closer to zero |

The verdict at the top is `PASS`, `PASS WITH FIXES`, or `FAIL`.

**Runs cost tokens.** Run the free checks as often as you like. Run AI agents only when you have
changed something. AI output also varies between runs, so a small change in one number may be
chance.

## 3. What each task must show

### Guided task (5a): rebuild the quiz agent

| Evidence | Shows |
| --- | --- |
| Agent tests, before and after | Before: `test_exactly_the_expected_agents` fails. After: all pass |
| Checker, after your agent runs | No blocking `QUIZ-*`, `KEY-*`, `WALL-LEAK` or `TA-ANSWER-LEAK` findings |
| Hand check | Three quiz items and their key entries reviewed, with your notes |
| The rendered quiz | `quiz-after.pdf` opens, and matches the quiz markdown at your final commit |

### Challenge task (5b): make the pipeline teach better

| Evidence | Shows |
| --- | --- |
| Before deck and QA report | Made by the first run on your topic, and committed before your first change |
| Prediction | Written in `report.md` and committed before you rerun |
| After deck | Made by the pipeline at your final commit, on the same topic, and visibly better on the slides you aimed at |
| Checker, after | No blocking findings |
| QA report after | Same course. If any number or the verdict got worse, your report says why |
| The rendered decks | `deck-before.pdf` and `deck-after.pdf` open, and each matches `deck-m01.md` at its commit |

**Depth score for one slide (1 to 4).** Optional. Use it if your fix is about depth loss, in
`slide-scores.csv`:

| Score | Meaning |
| --- | --- |
| 1 | Mentioned: the idea is named only |
| 2 | Explained: says what it is and why |
| 3 | Example: a worked example or real case |
| 4 | Limits: says when it fails, or the trade-off |

## 4. What you hand in

**Start with the output.** The mentor opens it first, and you should too: if it opens and looks
right, you know the pipeline ran from end to end.

| Task | File | What it is |
| --- | --- | --- |
| 5b | `deck-after.pdf` | The deck the pipeline made after your change. Copy `courses/<slug>/dist/02-deck/deck-m01.pdf` |
| 5b | `deck-before.pdf` | The deck from your first run, committed before your change |
| 5a | `quiz-after.pdf` | The quiz your agent wrote. Copy `courses/intro-python-lists-hs/dist/03-assessments/student/quiz-m01.pdf` |

The renderer writes these files. `/render <slug>` makes them, and `dist/` is not in Git, so you
copy them into `submission/` yourself. Hand in the file as the renderer wrote it, and do not edit
it. To make a slide better, change the pipeline, rerun it, and render again.

**Then the evidence.** Put these in the same `submission/` folder:

| File | What goes in it |
| --- | --- |
| `README.md` | Which task, what you changed, the commit IDs before and after. For 5b, also your topic, your slug, and how you made the after deck |
| `qa-report-before.md` | 5a: test and checker output before. 5b: the QA report from your first run, with the checker output pasted at the end |
| `qa-report-after.md` | The same, after |
| `report.md` | The problem, what you changed, your prediction (5b), the results, what did not work, and what your evidence does not prove. For 5a, your three hand-checked questions. End with a "How I used AI" section: what the AI did, what you decided, and one suggestion you turned down and why |
| `video-link.md` | A link to a 3 to 5 minute video that anyone with the link can open. 5b: the before deck, what you changed and why, and the after deck. 5a: the checker passing, your quiz, and one decision in your agent |
| `slide-scores.csv` | 5b, optional. Columns: `concept,before_slide,before_score,after_slide,after_score,note` |
| `deck-before-restyled.pdf` | 5b, only if you changed the look of the slides: your before deck rendered with your new theme. The 5b brief, section 3, says how |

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

A mentor grades your submission. No AI grades it. The mentor looks at the output first, then at
how you got there.

**For 5b, the mentor looks at your deck:**

- Teaching depth. Each key idea is explained, shown in a worked example, and has its limits.
- Correctness. Facts, code and outputs are right.
- Readability. A learner can read each slide at a glance.
- Layout and visuals. Diagrams explain something, and the slides look finished.
- Visible improvement. The after deck is better than the before deck on the slides you aimed at.

**For 5a, the mentor looks at your quiz and your agent:**

- Every keyed answer is right, and only one option is right.
- A high school student understands each question on first read.
- The key explains what a student who picks each wrong option is thinking.
- Each question tests something the module teaches.
- Your agent file says what it must do, what it must never do, and why.

**For both tasks, the mentor looks at how you got there:**

- Your evidence is complete, with the before committed first, and the video is there.
- Your report and video say why the output changed.
- You say what your evidence does not prove.
- You say what the AI did and what you decided.

The mentor scores the output from the PDF, the way a learner sees it. Speaker notes do not count.

**5b only:** if the after deck looks the same as the before deck, you do not pass.

**Automatic fail:**

- an answer shows in the student quiz or the TA feedback pack (5a)
- a before deck or before report made after your first change
- output edited by hand. The PDF must be what the renderer makes from your final commit.

## 6. After you submit

**How the mentor reviews.** The mentor opens your after PDF first. For 5b, they put the before
PDF beside it. Then they read your report and watch your video, and check your evidence and
commit order. For some submissions, they render the output from your final commit and compare it
with the PDF you handed in.

**What you get back,** within Week 3
([Page 01, section 9.4](../01-getting-started/README.md)):

- your score for each area and your total, and whether you passed
- two things you did well
- the three fixes that matter most, each pointing to a slide, a question or a file
- one next step

**How to use it.**

1. Start with the first fix. Open the slide or file it names.
2. Find the cause in the pipeline, the same way you did for your change.
3. Change the pipeline, not the output, and rerun.

Still to be decided: where feedback is sent, and whether and how often you can revise.

## 7. Finished example

[`sample-submission/`](sample-submission/README.md) is a complete set of evidence files, built
from the reference project's own first run: QA failed the first package, the agents fixed it, and
QA passed it on the third run. Both QA reports in it are real and unchanged, and its
`deck-after.pdf` is the real rendered deck. Use it for the shape of each file and the tone of the
report. Its README lists how it differs from a real submission.
