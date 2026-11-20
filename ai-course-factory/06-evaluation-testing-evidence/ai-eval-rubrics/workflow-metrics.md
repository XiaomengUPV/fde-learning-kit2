# Workflow metrics (for AI evaluation)

**Optional. Never required for 5b.** Fill in your own time and rework if you like, or skip this
file. Only the time and rework rows need nothing new; the rest need a second scorer or a cohort.

Measures the process and its outcomes: how long a teach-ready package takes, how much rework it
needs, how well reviewers agree, and, when there is a cohort, what learners can do afterwards.
Layer D in the [rubrics README](README.md).

**What a 5b student can fill in.** Your own time (TTR and editing time), the rework between your
"before" and "after" decks (SRR, FDA), and a teaching quality score from the
[deck rubric](deck-rubric.md) (TQS). Inter-rater agreement (IRA) needs a second independent
scorer: a classmate, or the QA reviewer's findings read as a second opinion. Learner transfer
(LTP), retention (LR), and the human-time part of total cost (TWC) need a cohort that used the
course, so they are not applicable in the kit. Say so rather than leaving them blank.

## The metrics

| Metric | Definition and method | Limitation |
| --- | --- | --- |
| Time to teach-ready (TTR) | Elapsed time from the first generation request to instructor acceptance, with generation, review, editing, approval, and rehearsal recorded separately | Model latency alone is not TTR |
| Instructor editing time | Active time spent verifying, reordering, rewriting, creating examples, and rehearsing | Separate structural and conceptual edits from layout polish |
| Structural rework rate (SRR) | Units deleted, merged, moved, or substantially rewritten, as a count or a share, under a counting rule fixed in advance | Do not count one unit in two categories |
| First-draft acceptance (FDA) | First-draft units needing no structural or conceptual revision, divided by all reviewed first-draft units | Needs explicit acceptance criteria |
| Teaching quality score (TQS) | Independent reviewer ratings on the eight dimensions: raw scores, weighted total, evidence, diagnosis, fix | Expert judgment of expected quality is not measured learning |
| Inter-rater agreement (IRA) | Share of same or adjacent ratings, or a weighted kappa or intraclass correlation, across independent reviews | Calibrate reviewers. Do not rely on a model scoring its own output |
| Learner transfer performance (LTP) | Score or success rate on **unseen** application tasks, ideally comparable pre, post, or parallel forms | Needs clear scoring, comparable learners and tasks, and careful attribution |
| Learning retention (LR) | Performance on comparable tasks after a set delay | Not the same as satisfaction or immediate recall |
| Total workflow cost (TWC) | Generation and compute cost, plus instructor time at a rate, plus approval overhead, plus rework | Report the components and the assumptions, not one saving percentage |

The deck rubric estimates instructional-design quality; the fidelity metrics show what survived
production; the workflow metrics estimate effort and cost; the learner measures show actual
performance. Do not collapse them into one "learning effectiveness" number.

## What the pipeline records today

Both repos record the same things here.

| Metric | What exists |
| --- | --- |
| TTR, editing time | `STATUS.md` records each run and each fix round (at most three per stage), with dates but not times. [Page 03, section 10](../../03-system-demo/README.md#10-where-the-time-and-the-tokens-went) gives the hand-collected time and tokens for one run |
| SRR, FDA | The QA report's Numbers table carries "This run" and "Previous", so the direction of each count is visible. Nothing counts changed slides between runs |
| TQS | None. The 5b depth score is the nearest: ten slides, one reader |
| IRA | None. [Page 02, section 6](../../02-business-problem-architecture/README.md#6-known-limitations) notes that no variance between QA runs has been measured |
| TWC | Token totals, copied by hand from the session: about 1.3 million agent tokens for one module on the first run (Page 03) |
| LTP, LR | None. No cohort has used a generated course |

## If you build this (a 5b option)

Independent of the storyboard stage, and a smaller 5b fix than the others.

- **TTR.** Timestamp every state change in `STATUS.md`, and have `scripts/course_status.py`
  report elapsed time per stage. Tokens stay hand-copied from the session, as Page 03 did.
- **SRR and FDA.** A new `scripts/deck_diff.py` that aligns two versions of `deck-mNN.md` (two
  git revisions) by role and title, and counts slides added, removed, moved, and rewritten.
- **IRA.** Two independent scorecards (student and QA, or two QA runs) and a small script for a
  weighted kappa over the eight dimensions.
- **LTP, LR, and the human-time part of TWC.** Need a cohort. Out of scope.
