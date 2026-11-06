# Sample submission

A finished example of the files a Challenge submission hands in. Use it as a model, or study it
directly if you do not have time for the task.

**Where it comes from.** This example uses the reference project's own first run, not a student's
work. The pipeline produced a course, the QA reviewer failed it, the agents fixed the findings,
and QA passed it on the third run. The change was made by the pipeline's fix loop, but the evidence
follows the same path your submission follows: before, change, after, hand check.

| | |
| --- | --- |
| Task type | Challenge (5b) style: before and after on a full course |
| Course | `intro-python-lists-hs` (Intro to Python lists, high school, 1 module) |
| Repo | the reference project, `courses/intro-python-lists-hs/` |
| Before | commit `6b611eb`, the package as first produced. QA run 1: **FAIL**, 2 blocking |
| After | commit `bb5dfb9`, the package after the fixes. QA run 3: **PASS WITH FIXES**, 0 blocking |
| Changed | deck slides 2, 7, 10, 11, 12, 20 and notes; quiz items 5 and 6; TA pack hints; lab wording; one `STYLE.md` rule |

The two commits are in the project's original history, which is not included in your copy of the
reference repo. Both QA reports are copied here unchanged, and each row of `slide-scores.csv` notes
what changed on that slide.

## Files

| File | Contents |
|---|---|
| [qa-report-before.md](qa-report-before.md) | QA run 1, copied unchanged |
| [qa-report-after.md](qa-report-after.md) | QA run 3, copied unchanged |
| [slide-scores.csv](slide-scores.csv) | 10 slides scored for depth, before and after |
| [report.md](report.md) | One-page write-up |
| [video-link.md](video-link.md) | 3-minute video |
| [ai-usage.md](ai-usage.md) | How AI was used |

## Read it in this order

1. `report.md`: the story on one page.
2. The **Verdict** and **Numbers** sections of both QA reports.
3. `slide-scores.csv`: look at slides 10 and 20, where depth went up, and slide 11, where the hand
   check and QA disagree.
