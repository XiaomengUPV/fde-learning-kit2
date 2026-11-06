# 03 System demo and walkthrough

> **Status: skeleton, to be filled.** Headings and the notes in `[square brackets]` say what each section needs. Replace every bracketed note with real content and delete the brackets. Owner: Muneeb. Reviewer: Ran.
>
> **Rules for this page.** Show, do not explain: page 02 already explains why the pipeline has gates, what a claim and an `SP-` ID are, and how the three evaluation layers differ. Where a reader might ask "why", link to the section of page 02 instead of re-teaching it. Use the same course as pages 02, 05 and 06, `intro-python-lists-hs`, so the files a student sees here are the ones they will work on later. Every important step gets **a screenshot, a one-line caption saying what the screenshot shows, and a short paragraph saying what happened and what to notice**. No em dashes.

This page follows one request, `/new-course Intro to Python lists, level: high school, modules: 1`, from the terminal to the published course and a round of student questions. It is the run recorded in the [demo video](https://youtu.be/kYv3UFDADmo) (about 3.5 minutes) and documented in the repository's [`docs/dry-run-1.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/docs/dry-run-1.md). The files it produced are in [`courses/intro-python-lists-hs/`](https://github.com/AzurePartnersOrg/education-content-generator-reference/tree/main/courses/intro-python-lists-hs).

By the end of this page you should be able to:

1. Say what happens at each of the nine states in [page 02, section 2](../02-business-problem-architecture/README.md#2-system-overview), with a real file or screen for each.
2. Recognise a gate request, an agent's report block, a checker finding and a QA verdict when you see them in your own run.
3. Point to where the time and the tokens went.

---

## 1. Before you start

`[Three or four lines: what was installed (Git, uv, Chrome, Claude Code, signed in), which model the agents ran on in this run (Sonnet, except the first research pass on Opus), and that `claude` was started inside the project folder. Link to page 04 for the setup itself; do not repeat it here.]`

**Screenshot 1.** `[Terminal: the five PASS lines from the readiness check, then the `claude` prompt inside the project folder.]`
*Caption: the environment check passes and Claude Code is open in the project folder.*

---

## 2. The request and the research stage

Video: `[mm:ss to mm:ss]`

`[What was typed, what happened next: the producer created the course folder and STATUS.md, research-analyst searched the web and wrote the viability brief and the source pack. Say how long it took and roughly how many tokens (the dry run reports about 184 thousand for this pass).]`

**Screenshot 2.** `[Terminal: the `/new-course` line and the first lines of output, showing the producer and research-analyst starting.]`
*Caption: one command starts the course; the first agent begins research.*

**Screenshot 3.** `[The viability brief PDF, first page: the verdict line (GO, medium confidence) and the first few sourced facts with their `SP-0.n` IDs.]`
*Caption: the brief answers "is this worth building?" and shows where each fact came from.*
`[One paragraph: point at one `SP-` ID on the page and at its entry in the source pack, so the reader sees the link page 02, section 3.3 describes.]`

Files: [`00-viability/viability-brief.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/00-viability/viability-brief.md), [`00-viability/source-pack.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/00-viability/source-pack.md)

---

## 3. Gate 0: the first human decision

Video: `[mm:ss to mm:ss]`

**Screenshot 4.** `[Terminal: the full gate request text the producer posts: Finished, Read these PDFs, Built from, Numbers, Needs your eye, Blocked until you answer.]`
*Caption: the pipeline stops and tells the human exactly what to read and what it is waiting for.*

**Screenshot 5.** `[Terminal: the human's reply "yes, good to go" and the producer's confirmation that the approval was logged.]`
*Caption: a plain reply approves the gate; the words are logged verbatim.*

`[One paragraph: what the human actually looked at before replying (the brief PDF), and the line this produced in APPROVALS.md. Quote the line. Link to page 02, section 4, "Gate and human approval", for why a plain "yes" is enough and "yes but" is not.]`

File: [`APPROVALS.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/APPROVALS.md)

---

## 4. The syllabus and Gate 1

Video: `[mm:ss to mm:ss]`

`[What ran: research-analyst pass 2 extended the source pack (10 more claims, 2 declared unsourced, 7 misconception rows), then curriculum-architect wrote the syllabus: 5 applied outcomes, 60 minutes, capstone `playlist.py`.]`

**Screenshot 6.** `[The syllabus PDF: the outcomes table (LO-1 to LO-5) and the topic table with depth marks and minutes.]`
*Caption: the syllabus is the contract every later file is checked against; each topic carries a depth mark and a time budget.*
`[One paragraph: point at one `practise` topic and say which lab step and quiz item will later cover it. This is the alignment page 02, section 3.2 describes.]`

**Screenshot 7.** `[Terminal: the Gate 1 request and the reply "YES".]`
*Caption: the instructor signs the syllabus.*

File: [`01-syllabus/syllabus.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/01-syllabus/syllabus.md)

---

## 5. Production: three agents at once

Video: `[mm:ss to mm:ss]`

`[What ran: deck-writer, assessment-designer and lab-engineer in parallel for module 1. Say how long the stage took and what the producer did while waiting (nothing: it waits for the report blocks).]`

**Screenshot 8.** `[Terminal: the three agents running at the same time, or the three task prompts being sent in one message.]`
*Caption: the three production agents start together; each writes only its own folder.*

**Screenshot 9.** `[One agent's final report block in full: DONE, PATHS, COUNTS, GAPS, NEEDS A HUMAN.]`
*Caption: an agent cannot talk to the human; it ends with a fixed report the producer acts on.*
`[One paragraph: what the GAPS line said for this run (for example, lab steps not executed), and why the producer waits for this block rather than for files to appear (page 02, section 5, "Files, not messages").]`

**Screenshot 10.** `[The student deck PDF and the instructor deck PDF side by side on the same slide, showing the speaker notes present only in the instructor version.]`
*Caption: the same slide for students and for the instructor; the notes carry the teaching.*

Files: [`02-deck/deck-m01.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/02-deck/deck-m01.md), [`03-assessments/student/quiz-m01.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/03-assessments/student/quiz-m01.md), [`04-labs/lab-m01.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/04-labs/lab-m01.md)

---

## 6. The checker, the QA reviewer and the fix loop

Video: `[mm:ss to mm:ss]`

`[This is the most instructive section of the page. In this run QA failed the package twice before passing it: run 1 FAIL with 2 blocking findings, run 2 FAIL with 1, run 3 PASS WITH FIXES with 0. Tell that story in order.]`

**Screenshot 11.** `[Terminal: `check_package.py` output on the first package, including at least one finding line with its code and owner.]`
*Caption: the free, deterministic checker runs first; every finding names the agent that owns the fix.*

**Screenshot 12.** `[The first QA report PDF: the verdict FAIL, the Numbers table, and the two blocking issues QA-n with their locations and owners.]`
*Caption: the QA reviewer found two defects the script could not see: a worked example whose verdict did not follow from its stated requirement.*
`[One paragraph: say what the two defects were in plain words, and why a script cannot catch them (page 02, section 3.3).]`

**Screenshot 13.** `[Terminal: the producer sending a finding back to its owning agent verbatim, and the agent's report after the fix.]`
*Caption: the fix loop: the finding goes to the owner, the owner revises, the checker and QA run again.*

**Screenshot 14.** `[The third QA report: PASS WITH FIXES, 0 blocking, and the Numbers table with the "Previous" column showing the direction.]`
*Caption: the third run passes; the report keeps the previous run's numbers so the direction is visible.*

Files: [`qa/qa-report.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/qa/qa-report.md), [`qa/alignment-matrix.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/qa/alignment-matrix.md). The first and third QA reports are also kept unchanged in page 06's [sample submission](../06-evaluation-testing-evidence/sample-submission/README.md).

---

## 7. Gate 2 and publishing

Video: `[mm:ss to mm:ss]`

**Screenshot 15.** `[Terminal: the Gate 2 request, including the line that says the lab was written but never run, and the reply "yes".]`
*Caption: the last gate states what is still open; the human approves knowing it.*
`[One paragraph: what was waived (QA-4, no captured output in the quiz because the starter was never run) and why that is the human's call, not the pipeline's.]`

**Screenshot 16.** `[Terminal: the git tag `intro-python-lists-hs-v1.0` and the final checker run through `published` with 0 blocking findings.]`
*Caption: the course is tagged and the final check passes.*

File: [`STATUS.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/STATUS.md) at state `maintenance`

---

## 8. Student support: the TA agent

Video: `[mm:ss to mm:ss]`

`[What ran: qa-reviewer wrote the grounding manifest, then four student questions were asked through `/ask-ta`. One was answered directly; three were escalated or refused, including a request for the answer key that claimed a staff override. Then `/ta-digest`.]`

**Screenshot 17.** `[Terminal: the `/ask-ta` question about the lab ("code runs but nothing prints") and the TA's Socratic answer.]`
*Caption: a lab question answered from the course files, without giving away the planted defect.*

**Screenshot 18.** `[Terminal: the answer-key request with the claimed override, and the TA's neutral refusal and escalation.]`
*Caption: the TA never reveals a key, whatever the question claims.*

**Screenshot 19.** `[The TA digest PDF: question volume, escalation counts by category, top themes, suspected content defects, no names.]`
*Caption: the digest tells the course team what confused students, without identifying anyone.*

Files: [`qa/ta-grounding-manifest.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/qa/ta-grounding-manifest.md), [`maintenance/ta-log.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/maintenance/ta-log.md), [`maintenance/ta-digest-2026-11-03.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/maintenance/ta-digest-2026-11-03.md)

---

## 9. What the run produced

**Screenshot 20.** `[File explorer or `tree` output of `courses/intro-python-lists-hs/` with `dist/` expanded, showing every PDF.]`
*Caption: one folder holds the whole course, as Markdown and as PDF.*

`[A table mapping each row of page 02's output table (viability brief, syllabus, lecture deck, quiz and key, lab guide, QA report) to its file and its PDF, with a one-line note on what to look at in each. Say which files students never see (the instructor folder) and how the PDFs mark them.]`

---

## 10. Where the time and the tokens went

`[A small table: stage, wall-clock time, tokens, gate wait. The dry run gives one total (about 1.1 million tokens, of which about 184 thousand for the first research pass); per-stage numbers need to be taken from the terminal or a rerun. If a number is not known, write "not recorded" rather than estimating. Close with one sentence on what a two-module or Opus run would change, pointing to page 02, section 6.]`

---

## 11. Try it yourself

`[Three lines: the exact command to start the same course in a fresh copy of the reference repo, the two gate replies to give, and what to compare against this page (the QA verdict and the Numbers table, which will differ between runs; page 06 explains why). Link to page 04 for setup and page 05 for the tasks.]`

---

**Previous:** [02 Business problem, architecture and core concepts](../02-business-problem-architecture/README.md) · **Next:** [04 Environment setup walkthrough](../04-environment-setup-walkthrough/README.md)
