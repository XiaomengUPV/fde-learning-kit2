# Sample submission

A finished example of the files a Challenge submission hands in. Use it as a model, or study it
directly if you do not have time for the task.

This is an example of the **evidence files**, not of the task. It differs from a real 5b submission
in five ways: the fixes were made by the pipeline's own agents, not by changing an agent's
instructions; there is no depth trace table, which Page 06 requires for 5b; the "before" here
is a FAIL report, while your 5b "before" is the course's current PASS WITH FIXES report; there
is no `deck-before.pdf`, because the first run's deck was not kept; and for the same reason
`rubric-scores.md` holds one scorecard, the after, where yours holds a before and an after. Use
it for the shape of each file and the tone of the report, and follow the 5b brief for the task
itself.

**Where it comes from.** This example uses the reference project's own first run, not a student's
work. The pipeline produced a course, the QA reviewer failed it, the agents fixed the findings,
and QA passed it on the third run. The change was made by the pipeline's fix loop, but the evidence
follows the same path your submission follows: before, change, after, hand check.

| | |
| --- | --- |
| Task type | Challenge (5b) style: before and after on a full course |
| Course | `intro-python-lists-hs` (Intro to Python lists, high school, 1 module) |
| Repo | the reference project, `courses/intro-python-lists-hs/` |
| Before | the package as first produced. QA run 1: **FAIL**, 2 blocking |
| After | the package after the fixes. QA run 3: **PASS WITH FIXES**, 0 blocking |
| Changed | deck slides 2, 7, 10, 11, 12, 20 and notes; quiz items 5 and 6; TA pack hints; lab wording; one `STYLE.md` rule |

## Files

| File | Contents |
|---|---|
| [deck-after.pdf](deck-after.pdf) | The finished deck, 22 slides, as the renderer wrote it from the reference project's `deck-m01.md`. Open this first |
| [qa-report-before.md](qa-report-before.md) | QA run 1, copied unchanged |
| [qa-report-after.md](qa-report-after.md) | QA run 3, copied unchanged |
| [slide-scores.csv](slide-scores.csv) | 10 slides scored for depth, before and after |
| [rubric-scores.md](rubric-scores.md) | The deck rubric filled by an AI on `deck-after.pdf`: one scorecard, the after, with its accuracy gate. A real run, 2026-11-20 |
| [report.md](report.md) | One-page write-up |
| [video-link.md](video-link.md) | What the optional 3-minute video should cover (this example has no video) |
| [ai-usage.md](ai-usage.md) | How AI was used |

## Read it in this order

1. `deck-after.pdf`: the output. Page through it once before you read anything about it.
2. `report.md`: the story on one page.
3. The **Verdict** and **Numbers** sections of both QA reports.
4. `slide-scores.csv`: look at slides 10 and 20, where depth went up, and slide 11, where the hand
   check and QA disagree. Open those slides in the deck as you read each row.
5. `rubric-scores.md`: the eight dimensions scored by an AI, each with the slides it cites. Pick
   two of its citations and check them against the deck, the way a mentor would.
