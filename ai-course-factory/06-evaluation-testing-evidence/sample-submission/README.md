# Sample submission

A finished example of the evidence files a 5b submission hands in. Use it for the shape of each
file and the tone of the report. Follow the [5b brief](../../05-hands-on-practice/5b-challenge-brief.md)
for the task itself.

It differs from a real 5b submission in these ways:

- The fixes were made by the pipeline's own fix loop, not by a student changing an agent.
- The topic is the sample course, Python lists, not a topic the student picked.
- There is no `deck-before.pdf`, because the first run's deck was not kept.
- There is no video. `video-link.md` gives an outline instead.
- How AI was used is in its own file, `ai-usage.md`. In yours it is a "How I used AI" section at
  the end of `report.md`.
- There is no prediction in `report.md`, because no student wrote one before the rerun.
- The QA reports have no `## Checker output` section at the end. Yours must have one.

**Where it comes from.** This example uses the reference project's own first run, not a student's
work. The pipeline produced a course, the QA reviewer failed it, the agents fixed the findings,
and QA passed it on the third run. The evidence follows the same path your submission follows:
before, change, after, hand check.

| | |
| --- | --- |
| Course | `intro-python-lists-hs` (Intro to Python lists, high school, 1 module) |
| Repo | the reference project, `courses/intro-python-lists-hs/` |
| Before | the package as first produced. QA run 1: **FAIL**, 2 blocking |
| After | the package after the fixes. QA run 3: **PASS WITH FIXES**, 0 blocking |
| Changed | deck slides 2, 7, 10, 11, 12, 20 and notes, quiz items 5 and 6, TA pack hints, lab wording, and one `STYLE.md` rule |

## Files

| File | Contents |
|---|---|
| [deck-after.pdf](deck-after.pdf) | The finished deck, 22 slides, as the renderer wrote it from the reference project's `deck-m01.md`. Open this first |
| [qa-report-before.md](qa-report-before.md) | QA run 1, copied unchanged |
| [qa-report-after.md](qa-report-after.md) | QA run 3, copied unchanged |
| [slide-scores.csv](slide-scores.csv) | Optional in 5b. 10 slides scored for depth, before and after |
| [report.md](report.md) | One-page write-up |
| [video-link.md](video-link.md) | What the video should cover (this example has no video) |
| [ai-usage.md](ai-usage.md) | How AI was used. In your submission, this goes in a "How I used AI" section at the end of `report.md` |

## Read it in this order

1. `deck-after.pdf`: the output. Page through it once before you read anything about it.
2. `report.md`: the story on one page.
3. The **Verdict** and **Numbers** sections of both QA reports.
4. `slide-scores.csv`: look at slides 10 and 20, where depth went up, and slide 11, where the hand
   check and QA disagree. Open those slides in the deck as you read each row.
