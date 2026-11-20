# 5b Challenge brief: find and fix depth loss

**Time:** 6 to 10 hours
**Repo:** [`AI-course-factory-reference`](https://github.com/AzurePartnersOrg/AI-course-factory-reference), the full project (use "Use this template" to make your own private copy). Paths in this brief are relative to your copy.
**Before you start:** read [Page 06](../06-evaluation-testing-evidence/README.md) and the
[finished example](../06-evaluation-testing-evidence/sample-submission/README.md). Page 06 says
exactly what you must prove. The example shows the evidence files, not the task: its first
paragraph lists how it differs from what you will hand in.

## 1. The problem

Each agent passes its work to the next one: the researcher writes the source pack, the curriculum
architect turns it into a syllabus, the deck writer turns the syllabus into slides, and the QA
reviewer checks the result. At every handoff, detail can get lost. A mechanism explained in the
source pack becomes a short topic line in the syllabus, and then a slide that only names it.

This is **depth loss**. It is like a message whispered down a line of people: each person passes on
a little less than they heard.

## 2. Your task

Find one place in the sample course where depth is lost, change the agent responsible so it stops
happening, rerun it, and prove the change helped without breaking anything else.

You work on the sample course that comes with the repo: `courses/intro-python-lists-hs/`, Intro to
Python lists for high school, one module. It is already finished and passed QA, so its current QA
report is your "before". You do not need to run the full pipeline.

## 3. Steps

1. **Save your baseline first.** Copy `courses/intro-python-lists-hs/qa/qa-report.md` to
   `submission/qa-report-before.md`. Render the deck as it is now, in a terminal:

   ```
   ./run.sh intro-python-lists-hs --only 02-deck
   ```

   (`./run.ps1` on Windows.) Copy `courses/intro-python-lists-hs/dist/02-deck/deck-m01.pdf` to
   `submission/deck-before.pdf` and open it: this is the deck you are about to improve. Pick 10
   concepts from the deck and score each one for depth (the 1 to 4 scale on Page 06) in
   `submission/slide-scores.csv`. Then score `deck-before.pdf` with the
   [deck rubric](../06-evaluation-testing-evidence/ai-eval-rubrics/deck-rubric.md), run in a
   chatbot as [the rubric README](../06-evaluation-testing-evidence/ai-eval-rubrics/README.md)
   describes, and save the scorecard in `submission/rubric-scores.md`. **Commit before you change
   anything.** A "before" made after the change is an automatic fail.

2. **Trace one concept down the chain.** Pick one topic marked `explain` in the topic table of
   `01-syllabus/syllabus.md`. Follow it through every stage and fill in this table in your report:

   | Stage | File | What it says about the concept | Depth (1 to 4) |
   | --- | --- | --- | --- |
   | Research | `00-viability/source-pack.md` (the `SP-` claims, and "Misconceptions and traps") | | |
   | Syllabus | `01-syllabus/syllabus.md` (topic row, depth mark, minutes) | | |
   | Deck | `02-deck/deck-m01.md` (its slides and notes) | | |
   | Quiz and lab | `03-assessments/student/quiz-m01.md`, `04-labs/lab-m01.md` | | |
   | QA | `qa/qa-report.md` | | |

   Name the stage where the depth drops. That is where you will work.

3. **Find the cause.** Read the instructions of the agent at that stage in `.claude/agents/` and its
   template in `templates/`. Why did it drop the detail? Common causes: a rule that asks for one
   line per topic, a template with no place for a misconception, a word budget that is too tight,
   or a check that only asks whether a topic is mentioned, not whether it is explained.

4. **Change one thing.** Edit that agent's instructions or its template. Keep the change small and
   aimed at the cause. Before you run anything, write down your prediction: what should be
   different in the output?

   **Cost tip:** a fix in `deck-writer.md` or `templates/deck-m01.md` is the cheapest to test,
   because you rerun only the deck writer and QA. A fix in the researcher or the curriculum
   architect means rerunning every stage after it and approving Gate 1 again, which costs much
   more.

   **Bigger fix, if you have the time.** The cause may be that a stage is missing, not that a
   rule is wrong. You may build a new piece of the pipeline instead of editing a rule: a storyboard
   stage between the syllabus and the deck, slide IDs with must-keep tags, or timestamps in
   `STATUS.md`. The section "If you build this" in each file under
   [`ai-eval-rubrics/`](../06-evaluation-testing-evidence/ai-eval-rubrics/README.md) lists the
   steps. Then score what you built with its rubric, and still finish with the deck rubric: the
   pass rule is the same. This path takes longer than the 6 to 10 hours above and reruns more of
   the pipeline. "Change one thing" still applies: one new piece, not three.

5. **Rerun.** Start a new `claude` session in the repo (agents load when a session starts), then
   ask:

   ```
   Move intro-python-lists-hs back to in-production and rerun deck-writer for module 1
   with its updated instructions. Then render, run the checker, and run QA.
   ```

   You are the human at the gates: read the PDFs and reply in plain words when Gate 2 opens.

6. **Measure after.** Copy the new `qa/qa-report.md` to `submission/qa-report-after.md`, and the
   new `dist/02-deck/deck-m01.pdf` to `submission/deck-after.pdf`. Copy the file as the renderer
   wrote it. Score the same 10 concepts again, reading the two decks side by side. Score
   `deck-after.pdf` with the deck rubric in a new chat, same prompt, same model, and add the
   scorecard to `submission/rubric-scores.md`. Run the free checker:

   ```
   python scripts/check_package.py intro-python-lists-hs --through package --no-pdf
   ```

   One minor `HEADING-CASE` finding on the deck is a known false positive: ignore it.

7. **Compare and explain.** Write `submission/report.md`: your trace table, the cause, the change,
   your prediction, what happened, and where your scores and the QA reviewer disagree.

## 4. Done means

The full pass conditions are in [Page 06, section 3](../06-evaluation-testing-evidence/README.md).
In short:

- `deck-after.pdf` opens and is the deck the pipeline made at your final commit.
- The baseline, with `deck-before.pdf`, was committed before the change.
- The slides for your concept score higher, and no slide drops without an explanation.
- The deck rubric total after is higher than before, the accuracy gate is `PASS`, and no
  dimension dropped without an explanation.
- The QA verdict is no worse, with no new blocking finding, and none of the four numbers is worse.
- Your report explains why, and says what your evidence does not prove.

## 5. Hints

- **Never fix the output by hand.** The fix goes in the agent or its template, and the new slides
  must come from a rerun. Hand-edited output is an automatic fail.
- **Change one thing at a time.** If you change three rules and the scores rise, you cannot say
  which change helped.
- **Judge depth against the depth mark.** An `explain` topic should reach 3: the mechanism and a
  worked example. A `mention` topic, like the trap slide, is meant to stay short. That is a design
  choice, not depth loss.
- **Depth costs words.** The deck has a narration budget, and the QA report measures the gap. If
  your fix adds depth but blows the budget, say how you would trade the two off.
- **AI output varies between runs.** A small change in one number may be chance. If you can afford
  it, run `/qa` once on the unchanged course before your change, to see how much it moves on its
  own.
- **Use what QA already tells you.** The "Notes substance" and "Longest abstract slide run" parts
  of the QA report point at shallow slides.
- **Check the AI's scoring.** The rubric scorecard cites slide numbers as evidence; open them.
  Where you disagree with the AI, say so in the report, the same way you do for the QA reviewer.
- **If a write is blocked,** the stage guard hook is keeping stages in order. Check the state in
  `STATUS.md`, and ask the session to set it correctly rather than working around the hook.

## 6. What to hand in

Everything Page 06 lists, in the `submission/` folder of your repo. First the output:
`deck-after.pdf` and `deck-before.pdf`. Then the evidence: `README.md`, `qa-report-before.md`,
`qa-report-after.md`, `slide-scores.csv`, `rubric-scores.md`, `report.md` and `ai-usage.md`.
`video-link.md` is optional. Then submit your repo link, the final commit ID, and a short reflection through the
[hand-in form](https://forms.gle/YkC7uzLZuwVbCZVFA), as Page 06 describes.
