# 5b Challenge brief: make the pipeline teach better

**Goal:** change the pipeline so the deck it makes teaches better, and show the difference on the
slides.
**Time:** 6 to 10 hours, plus one full pipeline run and two or three reruns of the stage you change.
In our tests a full run took 35 to 40 minutes, and a deck rerun 12 to 25.
**Repo:** [`AI-course-factory-reference`](https://github.com/AzurePartnersOrg/AI-course-factory-reference),
the full project. Use "Use this template" to make your own private copy. Paths in this brief are
relative to your copy.
**Tool:** Claude Code.
**Before you start:** read [Page 06](../06-evaluation-testing-evidence/README.md). It says what
you hand in and what the mentor looks at.

## 1. The task

You pick a course topic. The pipeline makes a deck for it. That is your before. Then you find
something in the deck that does not teach well, trace it back to the agent or template that
caused it, and change the pipeline. The pipeline makes the deck again. That is your after.

The mentor puts the two PDFs side by side. If the after deck looks the same as the before deck,
you do not pass.

## 2. Pick your topic

Pick one of these three topics. Everyone works on the same three, so mentors can compare
submissions fairly. Copy the command for your topic exactly as it is written here.

| Topic | Command for step 1 |
| --- | --- |
| A. Can You Trust an AI Answer? Spotting Made-Up Facts and Checking Sources | `/new-course Can You Trust an AI Answer? Spotting Made-Up Facts and Checking Sources, level: high school, modules: 1` |
| B. How Deep Research Agents Work: Planning, Searching and Synthesizing with Citations | `/new-course How Deep Research Agents Work: Planning, Searching and Synthesizing with Citations, level: undergraduate, modules: 1` |
| C. How AI Handles Long Conversations: Context Windows, Summarization, and Memory | `/new-course How AI Handles Long Conversations: Context Windows, Summarization, and Memory, level: undergraduate, modules: 1` |

The pipeline decides how many minutes the module takes. Do not worry if it plans more than an hour.

`submission/README.md` starts as a short guide from the template. Read it first, then replace it
with your own and write your topic there before your first run.

**Cost.** One full run of a one-module course used about 1.1 to 1.3 million subagent tokens in
the project's tests. Three agents are set to Opus in their files, which costs more.
Always ask for one module, as in step 1.

## 3. What you can improve

Any improvement that shows on the slides counts. Some ideas:

- **Depth loss.** A key idea is explained in the source pack, then shrinks to one line in the
  syllabus, then to a slide that only names it. This is the most common problem, and a good
  place to start. Section 6 shows how to trace it.
- **A planning step.** Add a storyboard stage that plans each slide before the deck is written.
- **Review and revise.** Add a step where an agent checks the deck against what the module should
  teach, and the deck writer revises it.
- **Keep what matters.** Mark the worked examples and key steps that must survive into the deck,
  and check that they did.
- **Lesson structure.** Slides in an order a beginner can follow: goals first, each idea before it
  is used, a check now and then, a summary at the end.
- **The look of the slides.** Text that overflows, empty slides, diagrams that explain nothing.

A strong change often has two parts: a rule in the agent's instructions, and a check in
`scripts/check_package.py` that blocks a deck that breaks the rule. The rule changes what the agent
writes. The check catches it when the agent ignores the rule.

You may change any agent, template, command, `STYLE.md`, QA check or the renderer. Keep the change
focused: one idea, done well.

### Improving the look

The words on a slide come from the agents. How the slide looks comes from the renderer:

| File | What it controls |
| --- | --- |
| `build/themes/neutral.css` | The default theme: colours, fonts and accents |
| `build/themes/_base.css` | Shared layout: slide size, title, bullets, the two-column split, code boxes, tables and footer |
| `build/render.py` | How the deck markdown becomes HTML: which part gets which class, and the footer text |

Some ideas: a title bar or label at the top of each slide, a clearer code box, more space between
bullets, clearer tables. CSS can change colours, spacing, borders and boxes. Changing the footer
text, or giving code slides a different layout from diagram slides, means editing `render.py`,
which is harder.

A layout change needs no agent run. Edit the CSS, then render again:

```
uv run --with markdown --with pygments python build/render.py <slug> --only 02-deck
```

This costs no AI tokens and takes seconds. Open the new PDF in a PDF viewer and page through every
slide. A slide hides anything that spills over its edge, so look for text cut off at the bottom
and for lines that touch the footer.

You can also make your own theme file, for example `build/themes/course.css`, and pick it with
`--theme course`. Three things to know:

- The renderer loads your theme before `_base.css`, so a rule in your theme loses to the same rule
  in `_base.css`. Start your layout rules with `.deck`, for example `.deck .slide-bullets`, so
  they win.
- Without `--only`, the theme applies to every document in the course except the labs.
- The pipeline always renders with the default theme, `neutral`. After each rerun, render the
  deck again with `--theme course` before you copy it to `submission/`, and say so in your
  `submission/README.md`. Or make your changes in `neutral.css` itself, and the pipeline picks
  them up.

Before you hand in:

- The look alone is not enough. Pair it with a change that helps a learner understand.
- Check every slide after a change. Nothing may overflow the page or run into the footer.
- If you change the look, also render your before deck with your new theme and hand it in as
  `deck-before-restyled.pdf`. Keep the original `deck-before.pdf` as it is. The mentor then
  compares the teaching in the same look. To do this without touching your course, open a second
  copy of the repo at your before commit, add your theme there, and render:

  ```
  git worktree add ../before-copy <before-commit>
  cp build/themes/course.css ../before-copy/build/themes/
  cd ../before-copy
  uv run --with markdown --with pygments python build/render.py <slug> --only 02-deck --theme course
  ```

  Copy `courses/<slug>/dist/02-deck/deck-m01.pdf` from that copy to
  `submission/deck-before-restyled.pdf` in your repo. Then remove the copy with
  `git worktree remove --force ../before-copy`. `--force` is needed because the copy holds your
  theme file, which it never committed.

[`workflow-improvement-patch`](https://github.com/AzurePartnersOrg/AI-course-factory-reference/tree/workflow-improvement-patch)
is a branch of the repo with one finished set of improvements. Read it to see what a change can
look like. Copying it is not your own change.

## 4. Steps

1. **Make your before deck.** Use the pipeline unchanged for this run. Start a new `claude`
   session in your repo and run:

   ```
   /new-course <your topic>, level: <its level>, modules: 1
   ```

   Use the exact command for your topic from section 2.

   The pipeline stops at three gates (0, 1 and 2). At each one, read the PDFs it made and reply
   in plain words. At Gates 0 and 1 it also asks you to decide a few things, such as the scope,
   the capstone or the tool learners use. Answer each question in one message. Then, when you
   are happy, approve the gate with a plain "yes" in a message of its own. A long reply is not
   taken as an approval, and a plain "yes" alone leaves the questions open, so the agents guess.

   When Gate 2 opens, do not approve it yet. Any "yes" at Gate 2, even "yes, but fix the
   minors", approves it: the course is tagged and published. If you want something fixed first,
   ask for it without the word yes. Copy these into `submission/`:

   - `courses/<slug>/dist/02-deck/deck-m01.pdf` as `deck-before.pdf`
   - `courses/<slug>/qa/qa-report.md` as `qa-report-before.md`

   Then run the free checker and paste its output at the end of `qa-report-before.md`, under a
   heading `## Checker output`:

   ```
   python scripts/check_package.py <slug> --through package --no-pdf
   ```

   `<slug>` is the folder name the pipeline gave your course. **Commit.** This is your before
   commit. A commit cannot hold its own ID, so write the ID into `submission/README.md` in your
   next commit. A before made after your change is an automatic fail.

2. **Read your deck as a learner.** Open `deck-before.pdf`. Find the slides that teach worst. The
   optional [AI self-check](../06-evaluation-testing-evidence/ai-eval-rubrics/README.md) can help
   you look. Pick one problem to fix.

3. **Find the cause.** Read the agent in `.claude/agents/` that made that part of the course, and
   its template in `templates/`. Why did it come out this way? A rule that asks for one line per
   topic, a template with no place for an example, or a word limit that is too tight are common
   causes. If the problem is how the slides look, the cause is in the renderer. See
   "Improving the look" in section 3.

4. **Change the pipeline.** Make your change in the agent, template or other pipeline file. Never
   in the deck itself.

5. **Write your prediction, then commit.** Before you rerun, write in `submission/report.md` what
   you expect to change, and on which slides. Commit. The commit shows the mentor you wrote it
   before you saw the result.

6. **Make your after deck.** It must come from the pipeline at your final commit, on the same
   topic as your before deck. Your final commit is the last one that changes the pipeline. The
   rerun, Gate 2 and your write-up add commits after it, and that is fine. You can choose how:

   - **Rerun from the stage you changed.** Cheaper. Start a new `claude` session and ask, with
     your own slug and agent:

     ```
     Move <slug> back to in-production and rerun deck-writer for module 1
     with its updated instructions. Then render, run the checker, and run QA.
     ```

     If you changed an earlier agent, move the course back to that agent's stage instead. The
     pipeline records this request in the course's `APPROVALS.md` as a `package | REJECTED` line.
     That is expected.
   - **A second full run.** Costs as much as step 1 again.

   Say which you did in `submission/README.md`. When Gate 2 opens again, read the PDFs. Then copy
   the new deck PDF to `submission/deck-after.pdf` and the new QA report to
   `submission/qa-report-after.md`. Run the free checker again and paste its output at the end of
   `qa-report-after.md`, the same way. It must show no blocking findings.

7. **Compare.** Put `deck-before.pdf` and `deck-after.pdf` side by side. Did the slides you aimed
   at get better? Did anything get worse? Was your prediction right? A stricter rule can make the
   agent cut content to fit it, so check that nothing you need went missing. If a small thing got
   worse in a deck that is clearly better, say so in your report. If the slides you aimed at are
   not better yet, change the pipeline again and rerun. Every after deck must come from a rerun.
   A rerun can also fix QA findings that have nothing to do with your change, so in your report,
   keep what your change did apart from those. When you are done, approve Gate 2 with a plain
   "yes". This tags and publishes the course in your repo.

8. **Write it up and record the video.** See section 7.

**Practice first, if you like.** The repo comes with a finished sample course,
`courses/intro-python-lists-hs/`. You can test your change on it first by rerunning only the
stage you changed, which costs far less than a full run on your topic. It is not graded. A new
check you add may also flag slides in the sample course. That is expected.

## 5. Rules

**Not allowed:**

- Editing the deck or its PDF by hand. The deck you hand in must be what the renderer makes from
  your final commit. To improve a slide, change the pipeline and rerun it.
- Making or changing your before after your change. The one exception is
  `deck-before-restyled.pdf`, described in section 3.
- Removing Gate 2. A person approves the course package at the end, whatever you add before it.

**Allowed:**

- Changing any agent, template, command, `STYLE.md`, QA check or the renderer.
- Trying things by hand while you look for the cause. The deck you hand in must still come from
  a rerun.
- Using AI to help you. Say how in the "How I used AI" section of `report.md`.

## 6. Tracing depth loss

Use this if your problem is depth loss. Pick one key idea from your deck and follow it back
through every stage:

| Stage | File | What it says about the idea |
| --- | --- | --- |
| Research | `00-viability/source-pack.md` | |
| Syllabus | `01-syllabus/syllabus.md` (the topic row and its depth mark) | |
| Deck | `02-deck/deck-m01.md` | |
| QA | `qa/qa-report.md` | |

The stage where the detail drops is where the cause is. An idea marked `explain` should reach a
worked example on the slides. An idea marked `mention` is meant to stay short.

To show the change slide by slide, you can score ideas before and after in
`submission/slide-scores.csv`, with the columns
`concept,before_slide,before_score,after_slide,after_score,note` and the 1 to 4 depth scale on
Page 06. Both the trace and the scores are optional. Put the trace in your report if you made one.

## 7. What to hand in

Put these in `submission/`:

| File | What goes in it |
| --- | --- |
| `deck-before.pdf` | The deck from step 1, committed before your change |
| `deck-after.pdf` | The deck from step 6, as the renderer made it |
| `deck-before-restyled.pdf` | Only if you changed the look: your before deck rendered with your new theme |
| `README.md` | Your topic, your slug, what you changed, your before commit (step 1), your final commit (the last one that changes the pipeline), how you made the after deck, and your render command if you used your own theme |
| `qa-report-before.md` | The QA report from step 1, with the checker output at the end |
| `qa-report-after.md` | The QA report from step 6, with the checker output at the end |
| `report.md` | The problem, the cause, your change, your prediction, what happened, and what your evidence does not prove. End with a "How I used AI" section: what the AI did, what you decided, and one suggestion you turned down and why |
| `video-link.md` | A link to a 3 to 5 minute video. Show the before deck, what you changed and why, and the after deck. Anyone with the link must be able to open it |

Then submit as [Page 06](../06-evaluation-testing-evidence/README.md) describes.
