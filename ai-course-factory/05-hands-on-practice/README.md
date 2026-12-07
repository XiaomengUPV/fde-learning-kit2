# 05 Hands-on practice

You pick one of two tasks and do it in your own copy of the project. In **5a** you write the one
agent the starter repo is missing, the assessment designer, from its spec, run it on the sample
course, and show with the free checks that its quiz is sound. In **5b** you pick a course topic,
let the full pipeline make a deck for it, change the pipeline so the deck teaches better, and show
the difference on the slides. Both end with something you can open and show, as a PDF: the deck
the pipeline made (5b), or the quiz your agent wrote (5a). It goes in a `submission/` folder with
its evidence, and a mentor grades it.

This repo holds the instructions only. The work happens in a repo you create from a template:
`AI-course-factory-starter` for 5a, `AI-course-factory-reference` for 5b. Every path on this page
and in the two briefs, such as `.claude/agents/` or `courses/<slug>/`, is relative to that repo,
not to this one.

**Before you start:** read [Page 06](../06-evaluation-testing-evidence/README.md), sections 3 to
6. It says what you hand in, what the mentor looks at, and what happens after you submit.

## Pick one task

| | [5a Guided: rebuild the quiz agent](5a-guided-brief.md) | [5b Challenge: make the pipeline teach better](5b-challenge-brief.md) |
| --- | --- | --- |
| Level | Easier, step by step | Harder, you choose the approach |
| Time | 4 to 6 hours | 6 to 10 hours, plus one full pipeline run and two or three reruns |
| Repo | [`AI-course-factory-starter`](https://github.com/AzurePartnersOrg/AI-course-factory-starter) (one agent removed) | [`AI-course-factory-reference`](https://github.com/AzurePartnersOrg/AI-course-factory-reference) (the full project) |
| Course | The sample course, `intro-python-lists-hs` | One of three set topics |
| You build | The assessment designer agent, from a spec | One focused change to the pipeline, such as a fix to the agent where depth is lost |
| You prove it with | Agent tests, the checker and your own check of three questions | Before and after decks, the checker and a QA run |
| AI runs needed | A few runs of one agent | One full run on your topic, then two or three reruns after your change |

## How to start

1. Open the repo for your task on GitHub and click **Use this template** to make your own private
   copy.
2. Clone your copy, install the four tools from Page 04 Part 1, and run the readiness check.
3. Follow the brief. Commit often, and commit your "before" evidence before you change anything.
4. Render the result, copy it into the `submission/` folder with your evidence, record your video,
   and submit as Page 06 describes.

## Rules for both tasks

- Use AI tools as much as you like, and record how in the "How I used AI" section of your `report.md`.
- Never edit an agent's output by hand. Change the agent, then rerun it. The same goes for the
  rendered PDF: never edit it.
- Run the free checks often. Run AI agents only when you have changed something, because each run
  costs tokens, and you pay for them through your own Claude Code subscription.
  [Page 02, section 3.1](../02-business-problem-architecture/README.md#31-agent-responsibilities)
  says which agents run on the largest model, and
  [section 6](../02-business-problem-architecture/README.md#6-known-limitations) gives the rough
  size of a full run. The QA reviewer is on the largest model, so a `/qa` run is the most
  expensive single step in either task.
- 5b has its own rules too: [brief, section 5](5b-challenge-brief.md#5-rules).
