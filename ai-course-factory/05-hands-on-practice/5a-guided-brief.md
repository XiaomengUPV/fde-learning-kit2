# 5a Guided brief: rebuild the quiz agent

**Time:** 4 to 6 hours
**Repo:** [`AI-course-factory-starter`](https://github.com/AzurePartnersOrg/AI-course-factory-starter) (use "Use this template" to make your own private copy). Paths in this brief are relative to your copy.
**Before you start:** read [Page 06, sections 3 to 6](../06-evaluation-testing-evidence/README.md) for what you must show, the files to hand in, and what the mentor looks at. The [finished example](../06-evaluation-testing-evidence/sample-submission/README.md) there is a 5b submission. For 5a, use it only for the shape of `report.md`.

## 1. The task

The pipeline has eight agents. In the starter repo one of them is missing: the **assessment designer**, the agent that writes each module's quiz, the instructor answer key, and the TA feedback pack.

Your job is to write that agent again, from the spec, with the help of an AI coding tool. Then you run it on the sample course and prove it works.

An agent in this project is a markdown file in `.claude/agents/`. The top of the file (front matter) sets its name, tools and model. The body is its instructions. You are writing instructions for an AI, so most of the work is deciding what the agent must and must not do, and checking that it does.

## 2. What is in the starter repo

| Path | What it is |
| --- | --- |
| `.claude/agents/` | Seven agents. `assessment-designer.md` is missing |
| `specs/assessment-designer-spec.md` | What the missing agent must do. Your requirements |
| `templates/quiz-m01.md`, `quiz-m01-key.md`, `ta-feedback-pack-m01.md` | The shapes the agent's files must follow |
| `courses/intro-python-lists-hs/` | A sample course with syllabus, deck and lab done, and the quiz files removed |
| `scripts/check_package.py` | The checker. Free to run, no AI tokens |
| `scripts/test_agents.py` | Tests every agent file. Fails until your agent exists and is shaped right |

Read the other agents first, especially `deck-writer.md` and `lab-engineer.md`. They run at the same stage as yours and follow the same pattern.

## 3. Steps

1. **Run the free checks before you change anything** and save the output in
   `submission/qa-report-before.md`. This is your "before". Run them in a terminal, not inside Claude:

   ```
   python -m unittest scripts/test_agents.py -v
   python scripts/check_package.py intro-python-lists-hs --through production --no-pdf
   ```

   `test_exactly_the_expected_agents` fails, because your agent is missing, and the checker
   reports `MANIFEST-MISSING` for the three quiz files. `--no-pdf` skips the PDF check, because a
   fresh copy has no PDFs yet. One minor `HEADING-CASE` finding on the deck is a known false
   positive: ignore it. Commit.

2. **Read the spec and the three templates.** List the rules the quiz must follow. The checker enforces most of them, so read the quiz part of `scripts/check_package.py` (`check_quizzes` and `check_key`) to see exactly what it tests.

3. **Write `.claude/agents/assessment-designer.md`.** Use AI to help, but you decide what goes in. It must have:
   - front matter with `name`, a `description` over 40 characters, `tools`, and `model`
   - a `## What you may write` section, and that it never writes `APPROVALS.md`
   - an instruction to read `STYLE.md` and the templates first
   - the rules for the quiz, the key, and the TA feedback pack
   - the report block at the end: `DONE:`, `PATHS:`, `COUNTS:`, `GAPS:`, `NEEDS A HUMAN:`

4. **Run the agent tests again** until they all pass. Commit.

5. **Run your agent on the sample course.** Start a new `claude` session (agents load at session start), then ask:

   ```
   Run assessment-designer for intro-python-lists-hs, module 1.
   ```

   Wait for the agent's report block, then run the checker:

   ```
   python scripts/check_package.py intro-python-lists-hs --through production --no-pdf
   ```

   To see the quiz as a student would, render it: `/render intro-python-lists-hs 03-assessments`.

6. **Fix until the checker shows no blocking findings.** If a finding comes back, change your agent's instructions and run it again. Do not edit the quiz by hand: the point is that the agent gets it right. Commit after each round and note what you changed.

7. **Read the output yourself.** Open the quiz and the key. Pick three questions and ask: is the right answer really right? Would a high school student understand it? Does the key explain each wrong option? Write down what you find, good and bad.

## 4. Done means

| Check | How |
| --- | --- |
| Agent file is valid | `python -m unittest scripts/test_agents.py` all pass |
| Quiz, key and TA pack exist | Checker shows no `MANIFEST-MISSING` for `03-assessments` |
| Quiz follows the rules | No blocking `QUIZ-*` or `KEY-*` findings |
| No answers leak to students | No `WALL-LEAK` or `TA-ANSWER-LEAK` findings |
| You checked it by hand | Notes on three questions in your report |
| You can show the result | `submission/quiz-after.pdf` opens and is the quiz your agent wrote |

## 5. Hints

- The agent can only write inside `03-assessments/`. If it tries anything else, a hook blocks it. That is the system working, not a bug.
- If the checker says `QUIZ-DIFFICULTY-MIX`, count your basic, standard and stretch items against the spec.
- If it says `KEY-DISTRACTOR`, your key is missing the "a student choosing this thinks..." line for a wrong option.
- A leak is the worst failure. The student quiz and the TA pack must never contain an answer. Tell your agent this plainly, and say why.
- Stuck on wording? Compare with how `lab-engineer.md` states its rules. Copying structure is fine. Copying another agent's rules is not enough, because yours has different ones.
- Each agent run costs tokens. Run the free checks (tests and checker) as often as you like, and run the agent only when you have changed something.

## 6. What to hand in

Put these in the `submission/` folder of your repo. Page 06 explains each one and how it is graded.

- `quiz-after.pdf`: the quiz your agent wrote, as a student sees it. Run
  `/render intro-python-lists-hs 03-assessments` and copy
  `courses/intro-python-lists-hs/dist/03-assessments/student/quiz-m01.pdf`. The mentor opens this
  first. Copy it unchanged
- `README.md`: what you built, and the commit IDs before and after
- `qa-report-before.md` and `qa-report-after.md`: the test and checker output, before and after
- `report.md`: one page on what went wrong, what you changed, and your three hand-checked
  questions. End with a "How I used AI" section: what the AI did, what you decided, and one
  suggestion you turned down and why
- `video-link.md`: a link to a 3 to 5 minute video that anyone with the link can open. Show the
  checker passing, your quiz, and one decision in your agent and why you made it
