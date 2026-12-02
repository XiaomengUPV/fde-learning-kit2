# 05 Hands-on practice

You pick one of two tasks and do it in your own copy of the project. In **5a** you write the one
agent the starter repo is missing, the assessment designer, from its spec, run it on the sample
course, and show with the free checks that its quiz is sound. In **5b** you choose a focused
workflow improvement and show with before and after evidence what changed. You generate one designated
topic before and after your change; the [brief](5b-challenge-brief.md#the-scored-run) gives the
prompt. Both end with something you can
open and show, as a PDF: the deck the pipeline made (5b), or the quiz your agent wrote (5a). It
goes in a `submission/` folder with its evidence, and Page 06 grades it.

This repo holds the instructions only. The work happens in a repo you create from a template:
`AI-course-factory-starter` for 5a, `AI-course-factory-reference` for 5b. Every path on this page
and in the two briefs, such as `.claude/agents/` or `courses/intro-python-lists-hs/`, is relative
to that repo, not to this one.

**Before you start:** read [Page 06, section 3](../06-evaluation-testing-evidence/README.md) for
the pass conditions of your task. If you chose 5b, also read the
[finished example](../06-evaluation-testing-evidence/sample-submission/README.md): it shows the
evidence files in the shape you will hand in. If you chose 5a, the example is less relevant, and
section 4 of Page 06 is enough. The example helps you understand the evidence; it is not a 5b submission.

## Pick one task

| | [5a Guided: rebuild the quiz agent](5a-guided-brief.md) | [5b Challenge: improve course quality](5b-challenge-brief.md) |
| --- | --- | --- |
| Level | Easier, step by step | Harder, you choose the approach |
| Time | 4 to 6 hours | B/C practice: 6 to 10 hours, plus the [scored run](5b-challenge-brief.md#the-scored-run); A/D timing is not estimated |
| Repo | [`AI-course-factory-starter`](https://github.com/AzurePartnersOrg/AI-course-factory-starter) (one agent removed) | [`AI-course-factory-reference`](https://github.com/AzurePartnersOrg/AI-course-factory-reference) (the full project) |
| You build | The assessment designer agent, from a spec | One focused workflow improvement, such as a fix to the agent where depth is lost |
| You prove it with | Agent tests and the checker: free | The designated PDFs, direction-specific evidence, checks and AI scorecards; a mentor reviews them |
| AI runs needed | A few runs of one agent | Two full designated-topic runs; B and C also use the sample-course practice path |

5a uses the sample course, `intro-python-lists-hs`; 5b directions B and C also use it. 5b adds a
[scored run](5b-challenge-brief.md#the-scored-run) through the full pipeline, and lets you
[choose one direction](5b-challenge-brief.md#choose-one-direction) for your improvement.

## How to start

1. Open the repo for your task on GitHub and click **Use this template** to make your own private
   copy.
2. Clone your copy, install the four tools from Page 04 Part 1, and run the readiness check. You
   do not need to run `/new-course` for 5a or the 5b sample-course practice. The 5b designated
   run uses it; see the brief for the Codex equivalent.
3. Follow the brief and record the unchanged workflow commit before making changes. For 5a and
   the 5b B/C practice path, also save and commit the specified before evidence first. The 5b
   designated baseline may be generated later from a separate checkout of that unchanged commit.
4. Render the result, copy it into the `submission/` folder with your evidence, and submit as
   Page 06 describes.

## Rules for both tasks

- Use AI tools as much as you like, and record how in `ai-usage.md`.
- Never edit an agent's output by hand. Change the agent, then rerun it. The same goes for the
  rendered PDF: never edit it.
- Run the free checks often. Run AI agents only when you have changed something, because each run
  costs tokens, and you pay for them through your own Claude Code subscription (5b may use
  Codex on one branch: see [the brief](5b-challenge-brief.md#5-rules-and-hints)).
  [Page 02, section 3.1](../02-business-problem-architecture/README.md#31-agent-responsibilities)
  says which agents run on the largest model, and
  [section 6](../02-business-problem-architecture/README.md#6-known-limitations) gives the rough
  size of a full run. The QA reviewer is on the largest model, so a `/qa` run is the most
  expensive single step in either task.
- 5b has three more rules, on the scoring rubrics, hand edits and reproducibility:
  [brief, section 5](5b-challenge-brief.md#5-rules-and-hints).
