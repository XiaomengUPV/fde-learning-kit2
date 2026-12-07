# AI self-check

Before you submit, you can ask Claude Code to read your output and tell you what works and what
to fix. It looks at the same areas the mentor looks at, listed in
[Page 06, section 5](../README.md#5-grading).

This is optional. It gives no score, it does not change your grade, and you do not hand it in.
The mentor grades your work, and the mentor can see things the AI misses.

## How to run it

1. Put your PDFs in `submission/` first. For 5b that is `deck-before.pdf` and `deck-after.pdf`.
   For 5a it is `quiz-after.pdf`.
2. In a terminal, go to your repo folder and start a new session with `claude`. Use a new
   session, because one that helped you make the change tends to agree with it.
3. Copy the prompt for your task, below, and paste it into Claude Code.
4. Check what it says before you act on it:
   - Open every slide or question it names. Ignore any point you cannot find.
   - Run the code examples it lists and compare the output with what the slide claims.
   - The AI can be wrong, and it can give a different answer if you run it again.

The prompt tells Claude Code to read the PDF and not the deck markdown, because the PDF is what a
learner sees. Speaker notes are not in the PDF, so they are not checked.

## Prompt for 5b

```text
Read submission/deck-before.pdf and submission/deck-after.pdf. They are the
same lecture deck, before and after my change. Read only these two PDFs, the
way a beginner learner would. Do not open the deck markdown or any other file.
Do not change any file.

Judge only what is visible on the page. Ignore the PDF's hidden text layer.
Source IDs like (SP-1.4) are required by the course pipeline, so do not count
them as a problem.

Slide numbers can differ between the two decks. Match slides by topic, and
give both numbers, like "before 7, after 9".

For each area below, write:
- Works: one thing that works, with its slide number
- Fix: the most useful thing to fix, with its slide number. If nothing needs
  fixing, say so.

Areas, checked on the after deck:
1. Teaching depth: each key idea is explained, shown in a worked example,
   and has its limits (when it fails, or the trade-off).
2. Correctness: facts, code and outputs are right. You cannot run the code,
   so list every code example with its slide number and the output the slide
   says it gives. Mark any you think is wrong, and say why.
3. Readability: a learner can read each slide at a glance. Name any slide
   with more than 6 bullets, a code block longer than about 12 lines, a title
   that does not say what the slide teaches, or text too small to read.
4. Layout and visuals: diagrams explain something, and the slides look
   finished. Name any diagram with no labels or no link to the slide's point,
   and any slide that is mostly empty or crowded.

Area, checked by comparing the two decks:
5. Visible improvement: list the slides that got better and what changed,
   the slides that did not change, and any slide that got worse.

Then list the three fixes that would improve the deck most, in order, each
with its slide number.

Do not give scores, grades or ratings. If you cannot see something in the
PDFs, say so. Do not guess.
```

## Prompt for 5a

```text
Read these four files:
- submission/quiz-after.pdf, the quiz as a student sees it
- courses/intro-python-lists-hs/03-assessments/instructor/quiz-m01-key.md,
  the answer key
- courses/intro-python-lists-hs/03-assessments/instructor/ta-feedback-pack-m01.md,
  the TA feedback pack
- .claude/agents/assessment-designer.md, the agent that wrote them

Do not change any file.

First, check for leaks. Neither the quiz PDF nor the TA feedback pack may
show which option is correct. Quote any line that gives an answer away. A
leak is the most serious problem, so report it before anything else.

Then, for each area below, write:
- Works: one thing that works, with its question number or file
- Fix: the most useful thing to fix, with its question number or file. If
  nothing needs fixing, say so.

Areas:
1. Right answers: work out each question yourself, then compare with the
   key. Every keyed answer is correct, and only one option is right.
2. Clear for a beginner: a high school student understands each question
   on first read.
3. Wrong options explained: the key says what a student who picks each
   wrong option is thinking.
4. Matches the module: each question tests something the module teaches.
5. The agent: its instructions say what it must do, what it must never
   do, and why.

Then list the three fixes that would improve the quiz or the agent most, in
order, each with its question number or file.

Do not give scores, grades or ratings. If you cannot see something, say so.
Do not guess.
```
