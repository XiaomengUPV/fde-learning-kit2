# 5b Challenge brief: improve course quality

**Objective:** improve the instructional quality of automatically generated courseware through
measurable, reproducible engineering improvements to the existing multi-agent workflow.
**Time:** The Python lists practice path (steps 1 to 7) takes an estimated 6 to 10 hours. The
designated run adds two full pipeline runs; their time and cost have not been measured. Plan
within the published two-week submission window and your available model allowance.
**Repo:** [`AI-course-factory-reference`](https://github.com/AzurePartnersOrg/AI-course-factory-reference), the full project (use "Use this template" to make your own private copy). Paths in this brief are relative to your copy.
**Reference branches, for comparison:**
[`main`](https://github.com/AzurePartnersOrg/AI-course-factory-reference/tree/main) is the
baseline workflow.
[`workflow-improvement-patch`](https://github.com/AzurePartnersOrg/AI-course-factory-reference/tree/workflow-improvement-patch)
holds one set of workflow improvements made by our engineer.
[`add-codex-agent`](https://github.com/AzurePartnersOrg/AI-course-factory-reference/tree/add-codex-agent)
adds a Codex version of the agents. It is the only branch that supports Codex: `main` runs in
Claude Code only, and that branch is not merged, so support for tools other than Claude Code may
change. Read the branches as examples of what a change can look like. Results reported so far on
these branches are preliminary and not every variable was held steady, so do not cite them as
proof that one workflow or model is better.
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

Choose one direction below, make a focused workflow improvement, and provide before and after
evidence of its effect without breaking the course package.

Directions B and C use the sample course `courses/intro-python-lists-hs/` and steps 1 to 7.
For A and D, those steps are optional: save a baseline before changing the workflow and provide
the evidence listed in Page 06 instead. Everyone completes the designated run in step 8.

**Already submitted?** The two students who submitted 5b under the previous rules keep their
existing submissions and are assessed under those rules. They do not need to add step 8. The
[previous 5b brief](https://github.com/AzurePartnersOrg/fde-learning-kit/blob/1796f536735dda2949b01f014a0516a665322c19/ai-course-factory/05-hands-on-practice/5b-challenge-brief.md)
and [evaluation rules](https://github.com/AzurePartnersOrg/fde-learning-kit/blob/1796f536735dda2949b01f014a0516a665322c19/ai-course-factory/06-evaluation-testing-evidence/README.md)
remain available at the original commit.

### The scored run

Your submission is scored on one designated topic, the same for every student. Run this request
once on the unchanged workflow (the baseline) and once on your improved workflow:

```text
Create a beginner-friendly 60-minute course with one module titled "Can You Trust an AI Answer?"
The course is for high school and college students, as well as adults with basic computer literacy.
Teach learners how to identify questionable AI claims, check supporting evidence, and improve unreliable answers.
Use everyday examples and include practical exercises. Avoid specialized industry knowledge.
```

For Claude Code, start with `/new-course Can You Trust an AI Answer?, level: high school, modules: 1`
and include the full request above. For Codex on `add-codex-agent`, use
`$course-new Can You Trust an AI Answer?, level: high school, modules: 1` and include the same
request. The parser's high-school level sets an accessible starting level; the audience remains
the mixed beginner audience stated above. Codex's request parser extracts only the topic, level,
module count and optional capstone. Ask the session to pass the full request above as constraints
to the agents. In either tool, inspect the Gate 0 and Gate 1 artifacts to confirm the audience,
duration and teaching requirements are preserved. If they are missing, correct the run before approving.
Approve Gates 0 and 1 yourself after reviewing their artifacts; do not let an agent approve them.
Keep the tool, model, prompt
and evaluation rubric the same, and record gate replies, sources, retries and other differences.
Research and generation can vary even when the instructions are identical; do not assume that
the workflow is the only difference. Step 8 has the evidence instructions.

Every student uses this same topic. Mentors review the visible student PDF and the supporting
evidence using the grading table on Page 06. The AI deck rubric is supporting evidence, not the
final grade. Do not change the prompt.

### Choose one direction

Depth loss is one symptom. Any of the four directions below serves the objective at the top of
this brief. Pick **one** and keep it focused: you are not expected to do all four, and you are
not expected to rewrite the system. The depth-loss fix in the steps below is the default starting
point for direction C. Direction B builds an evaluation and revision loop.

| Direction | What you improve | Direction-specific evidence | Available today? |
| --- | --- | --- | --- |
| **A. Storyboard-driven quality improvement** | Instructional planning, narrative coherence, concept integration and content depth, before the deck is generated | [Storyboard rubric](../06-evaluation-testing-evidence/ai-eval-rubrics/storyboard-rubric.md) | No. The pipeline has no storyboard stage; you build it |
| **B. Evaluation-driven revision** | Automated rubric-based evaluation, evidence-based diagnosis, and revision driven by that feedback | [Deck rubric](../06-evaluation-testing-evidence/ai-eval-rubrics/deck-rubric.md) | The rubric, yes, in a chatbot. No agent runs it yet; you build that |
| **C. Fidelity-driven quality improvement** | Detecting and repairing lost reasoning steps, worked examples, transitions and teaching activities during generation | [Fidelity metrics](../06-evaluation-testing-evidence/ai-eval-rubrics/fidelity-metrics.md) | Partly, by hand. In full only with slide IDs and must-keep tags, which you build |
| **D. Experimental workflow optimization** | Controlled experiments that find and implement changes to workflow quality and efficiency | [Workflow metrics](../06-evaluation-testing-evidence/ai-eval-rubrics/workflow-metrics.md) | Your own time, rework and cost only |

Whichever you pick, use the **deck rubric** as supporting evidence. The other
three files measure a storyboard, storyboard-to-deck fidelity, and the end-to-end process. They
are proposals for pieces the pipeline does not have yet: use one only if you built what it
measures. A storyboard stage is one option, not a required change to the architecture.

## 3. Steps

Steps 1 to 7 are required for B and C and optional for A and D. For A and D, record a baseline
commit before any workflow change, explain the problem and prediction, and keep the evidence
needed to review your chosen direction. All directions complete step 8.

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
   `STATUS.md`. These are directions A, C and D in section 2. The section "If you build this" in
   each file under
   [`ai-eval-rubrics/`](../06-evaluation-testing-evidence/ai-eval-rubrics/README.md) lists the
   steps. Then score what you built with its rubric, and still finish with the deck rubric: the
   mentor reviews the result under Page 06. This path can take longer and reruns more of
   the pipeline. "Change one thing" still applies: one new piece, not three.

5. **Rerun.** Start a new session in the repo so the changed instructions load. Rerun the agent
   you changed and any affected downstream stages, then render, check and run QA. For example,
   if you changed the deck writer, start `claude` in Claude Code and ask:

   ```
   Move intro-python-lists-hs back to in-production and rerun deck-writer for module 1
   with its updated instructions. Then render, run the checker, and run QA.
   ```

   On the Codex branch, follow its `AGENTS.md` and `$course-continue` instructions for reopening
   production. Its stage guard blocks edits to workflow files from inside Codex; make authorized
   workflow changes outside the guarded session and restart it. Do not bypass the guard.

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

8. **Scored run on the designated topic.** Run the request from section 2 through the whole
   pipeline twice:

   - **Baseline:** run the unchanged workflow from the starting commit. Preserve the generated
     course files on a separate branch and record the resulting artifact commit. Copy the student PDF to
     `submission/designated/deck-before.pdf`. If you run this after making your change, use a
     separate checkout of the starting commit; do not present later output as an earlier commit.
   - **Improved:** run the changed workflow in a new session, with the same tool, prompt and
     model. Preserve the generated files at an artifact commit and copy the student PDF to
     `submission/designated/deck-after.pdf`.

   Score both with the deck rubric, a new chat each time, same prompt, same model, and save the
   two scorecards in `submission/designated/rubric-scores.md`. In `submission/README.md`, record
   the workflow and artifact commit IDs for both runs, tool and model for each agent, exact prompt, commands,
   and paths to both generated course folders. Supply the PDF and deck Markdown with speaker
   notes to the scorer, plus the syllabus, source pack, quiz and lab where needed to assess
   alignment and accuracy. Mark missing evidence U as the rubric requires. Keep those materials
   in the committed course folders and push both artifact branches so the mentor can inspect them.
   The generated `dist/` PDFs are ignored by Git: copy both PDFs into the final submission branch
   as well as retaining the course Markdown on the artifact branches. In `report.md`, list everything
   that differed between runs, such as sources, gate replies, slide count or a retry. Two runs of the same
   workflow also differ by chance, so describe what you measured and do not claim your change
   caused the whole difference.

   **Optional: compare with the reference branches.** If you have the allowance, run the same
   prompt on `workflow-improvement-patch` or `add-codex-agent` and score those decks the same
   way. It shows where your result sits beside the two reference workflows. Each one is another
   full pipeline run. Running `add-codex-agent` needs your own Codex subscription, and it is a
   different tool and model from Claude Code: name that as an uncontrolled variable in your
   report. This comparison is optional, so you do not need a Codex subscription to complete 5b.

   This step costs substantial tokens. Check your change with the cheapest appropriate test first.

## 4. Done means

The full pass conditions are in [Page 06, section 3](../06-evaluation-testing-evidence/README.md).
In short:

- The designated before and after PDFs open, match the generated source at the recorded artifact
  commits, and were generated with the same tool, prompt and model.
- The mentor reviews the visible student PDF. For full output marks, each main teaching topic
  should have an explanation, a worked example and an exercise, and the PDF should show at least
  one substantive teaching improvement over the baseline. Your report points to the relevant
  pages, describes limitations and says what was not held steady.
- Both AI scorecards and supporting artifacts are available. A small AI score increase or an AI
  `PASS` alone does not decide the result; the mentor reviews the PDF and evidence under Page 06.
- B and C also provide the Python lists evidence from steps 1 to 7. A and D provide their own
  direction-specific evidence and baseline as described on Page 06.

## 5. Rules and hints

**Not allowed:**

- **Do not change the evaluation rubrics used for final scoring** to raise your score. Read them
  to decide what to improve; score with them as they are.
- **Do not edit the generated deck by hand** and hand it in as the workflow's output.
- **Do not chase one high score** at the cost of automation and reproducibility. A result you
  cannot produce again from your repo does not count.

**Allowed:**

- Exploring by hand, scoring in a chatbot while you test, and asking an instructor for feedback.
  Record the inputs and steps needed to repeat a run; AI output and scores can vary.
- Changing `STYLE.md`, agent instructions such as `deck-writer.md`, skills, internal prompts,
  orchestration logic and QA checks, subject to the chosen tool's permissions.
- Claude Code, or Codex if you start from the
  [`add-codex-agent`](https://github.com/AzurePartnersOrg/AI-course-factory-reference/tree/add-codex-agent)
  branch of the reference repo. Codex needs your own Codex subscription. Say which tool you used
  in your `submission/README.md`, and use the same tool and model for your baseline and improved
  runs.

**Keep Gate 2.** The final human approval of the course package stays, whatever you add before it.

Hints:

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

Put the files Page 06 requires for your direction in `submission/`. B and C also provide the
Python lists practice evidence. `video-link.md` is optional.

For the scored run and your direction, also:

- `designated/`: `deck-before.pdf`, `deck-after.pdf` and `rubric-scores.md` from step 8.
- In `README.md`: your direction (A to D), the workflow design or prototype you built, and the
  configuration and commands to repeat both runs.
- In `ai-usage.md`: your prompt history, meaning the main prompts you gave the AI and how you
  iterated on them.
- In `report.md`: what you implemented, what you found, the limits and the trade-offs. Where they
  apply to your direction, report fidelity, generation time, token cost and human editing effort.
  Storyboard, fidelity and workflow scorecards are needed only if you built what they measure.

Then submit your repo link, the final commit ID, and a short reflection through the
[hand-in form](https://forms.gle/YkC7uzLZuwVbCZVFA), as Page 06 describes.
