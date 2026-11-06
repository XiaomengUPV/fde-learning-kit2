# 02 Business problem, architecture and core concepts

Course Factory Lite is an AI-powered system that helps educators create course materials. Starting from one request, specialized AI agents research a topic, plan the lessons, create teaching materials, and check their quality. A human reviews the results at three key checkpoints before the course is published.

This page calls the whole sequence of stages the **pipeline**, and each of the three checkpoints a **gate** (a point where the pipeline stops and waits for a person to decide whether it continues).

**Input**, one line in the terminal:

```
/new-course Intro to Python lists, level: high school, modules: 1
```

After the agents run and a person has approved at the three gates:

| Output | What it is |
| --- | --- |
| Viability brief | A short report on whether the course is worth building (GO, NO-GO or DEFER), with the facts it relies on and where each one came from |
| Syllabus | A teaching plan that defines what students should learn, what final project they will build (the *capstone*), and how much time each topic needs |
| Lecture deck | The slides for one module, as a student PDF and an instructor PDF that adds *speaker notes*, the words the instructor says for each slide |
| Quiz and answer key | The quiz for students; for instructors only, the answer key and a *TA feedback pack*, notes that help a teaching assistant explain common mistakes without giving away answers |
| Lab guide | Step-by-step instructions for one module's hands-on work, building one piece of the capstone |
| QA report | What was checked, what failed, and the verdict |

The system stores course materials as Markdown files and generates PDFs for review and teaching. This page explains why the system has the shape it has; the demo video below shows it running.

> **Watch first (optional, about 3.5 minutes):** the [system demo video](https://youtu.be/kYv3UFDADmo) shows one course going through the pipeline.

By the end of this page you should be able to:

1. State the business problem in two sentences, and say who uses the system and what counts as success.
2. Describe the pipeline from memory: the eight agents, the files they hand off through, and the three gates.
3. Follow one fact from a web source, through its `SP-` ID, into a slide, and on to the checks that verify it.
4. Explain each core concept in section 4 with an example from this project.
5. Name three things the project cannot yet guarantee, and say why each one matters.

This page says "Course Factory Lite" or "the pipeline" for the same system. The hands-on briefs use a copy of its repository, `education-content-generator-reference`, and file paths on this page are relative to that copy.

---

## 1. The business problem

### 1.1 Who this is for

An education organization runs AI courses and teaching cohorts. Four kinds of people use the pipeline:

| Who | What they need | How they use the system |
| --- | --- | --- |
| **The operator** (runs the course programme) | A complete course package without writing every page by hand | Types one command, then reads PDFs and replies "yes" or gives notes at the three gates |
| **The instructor** | Teaching materials that reduce preparation time and can be reviewed before students use them | Gets the student deck, the instructor deck with notes, the quiz with its key, and the lab guide |
| **Students** | Answers outside class hours that agree with what they were taught | Ask the TA agent; it answers only from the published course files |
| **The human TA** | Fewer repeated questions, and still the only one who grades | Receives every **escalation** (a question the TA agent hands to a person instead of answering): grades, integrity, anything the course files do not cover |

### 1.2 The pain, before the pipeline

**Making a course by hand is slow.** Deciding whether a topic is worth teaching, researching it, planning the lessons, writing the slides, the quiz and the lab, and then checking that everything still matches the plan takes weeks. Many steps require human expertise, especially planning and quality review, so the work queues behind a few experienced people. Every hand-off between steps is a chance for a fact to drift from its source, or for an answer key to slip into a student file. After launch, the human TA's hours grow with every cohort.

**Fully automated generation is fast but not reliable.** A model asked to write a course produces facts with no source and material nobody has reviewed. The trade-off is between efficiency and quality, and neither extreme is acceptable for teaching.

### 1.3 Why a coordinated workflow

Course Factory Lite combines automated content creation with human review. Agents do the writing, so a course takes one command instead of weeks. Three rules keep the output trustworthy:

- **Specialized responsibilities.** Eight agents, each with one job and one folder it may write, working through a defined workflow. The agent that writes a quiz is never the one that reviews it.
- **Traceable sources.** A **claim** is a statement of fact the course makes, such as "list positions start at 0". Each important claim gets an ID, such as `SP-1.3`. This ID connects the claim to its original research source, including the web page and when it was accessed. If a claim cannot be verified, the system marks it as unsourced instead of hiding the gap.
- **Human approval.** Nothing student-facing is published until a person has read it and said yes. Agents produce the materials, while humans retain responsibility for approval.

For student support after launch, the TA agent is deliberately the smallest model in the system. It is useful because it is bounded: it answers only from approved course files, says when they do not cover a question, and escalates the rest. Using only approved course materials reduces answers the course does not support; this is called **grounding**. It does not make the answers correct, which is why the human TA still exists.

### 1.4 What counts as success

Success asks two plain questions:

1. **Does the system create a usable course package?** Yes, once so far. The first full run, on 2026-11-03, produced a complete one-module course with every file as Markdown and PDF, three approvals logged in the human's own words, and a TA agent that answered from the course files and refused to give out the answer key.
2. **Does it reduce manual work while keeping the important decisions under human control?** The design puts every publishing decision at a gate. Whether it reduces work is measured by **human TA hours per cohort, before and after**, and that number has not been collected yet.

The build plan also wrote the first question down as a checklist that a fresh copy of the repository must pass, from the first command to the TA's refusal; this kind of checklist is called an **acceptance test**. The first run passed its content conditions. The slash commands and the write-order hook have so far been tested only as scripts, not in a live session; section 6 has the full list of what is and is not verified.

### 1.5 What it deliberately does not do

- **Agents never approve anything.** Only a person's reply to a pending gate counts, and silence is not a yes.
- **It writes lab instructions but does not execute them.** Each step that nobody has run says so in the guide. Instructors must test the labs before using them in class.
- **The TA agent never grades** and never sees the answer key.
- **It does not make videos.** The earlier version of this project had a video-producer agent; this one does not. (The demo video linked above is about the pipeline, not made by it.)
- **It is a working reference project, not a production-ready system.** Section 6 lists its real limits.

---

## 2. System overview

One course moves through nine states. Three of them are gates where the pipeline stops and waits for you.

```
Course request
  → Research and viability     research-analyst
  → GATE 0                     you: is it worth building?
  → Syllabus                   research-analyst (more sources), curriculum-architect
  → GATE 1                     you: sign the syllabus
  → Content production         deck-writer, assessment-designer, lab-engineer, in parallel
  → Mechanical checks, then QA check_package.py, then qa-reviewer
  → GATE 2                     you: approve the package
  → Published, TA support      ta-agent answers students; digests come back to you
```

Four facts hold the whole thing together:

1. **The main Claude Code session coordinates.** The session you type into is the orchestrator. It follows [`CLAUDE.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/CLAUDE.md), starts one agent per stage, renders the PDFs, runs the checker, and logs your replies. It never writes course content.
2. **Specialised agents do the work.** Each has one job, one brief, and one folder it may write.
3. **Files connect the stages.** An agent writes its folder and reports; the next agent reads the folder. There are no messages between agents.
4. **Three gates control the important transitions.** The pipeline cannot pass one on its own.

### 2.1 Where it runs

The whole system runs inside **Claude Code** in a terminal, in the project folder. There is no server, no chat platform, no daemon. Two platform facts explain the shape: subagents cannot start other agents, so the main session must be the orchestrator; and subagents cannot talk to you, so each ends its run with a fixed report block (`DONE`, `PATHS`, `COUNTS`, `GAPS`, `NEEDS A HUMAN`) that the main session acts on.

```mermaid
flowchart LR
    H(["You, in the terminal"]) <-->|"/new-course · yes · notes · /continue"| M["Main Claude Code session<br/>the producer, follows CLAUDE.md"]
    M -->|"one task prompt per stage"| A["Subagents in .claude/agents/<br/>eight briefs, no shell"]
    M -->|"runs"| S["Scripts<br/>render.py · check_package.py<br/>approve.py · ta_log.py"]
    HK["Hooks in .claude/settings.json<br/>stage_guard before every write<br/>course_status at session start"] -.->|"block or warn"| A
    A -->|"write only their own folder"| R[("courses/&lt;slug&gt;/<br/>Markdown is the master")]
    S --> R
    R -->|"dist/ PDFs"| H
```

### 2.2 The detailed workflow

The figure below is the reference drawing of the whole pipeline. Come back to it as you read sections 3 and 5.

![Agent workflow: the main Claude Code session runs a gated pipeline from research-analyst through Gate 0, curriculum-architect and Gate 1, three producers in parallel, the check_package script, qa-reviewer and Gate 2, then publication, the TA grounding manifest, ta-agent answering students, and a digest back to the producer.](assets/agent-workflow.svg)

*Each arrow between agents is a folder in the course repository, not a message. Row 1 is research and the syllabus contract. Row 2 is production, the checker and QA. Row 3 is the published course and the TA loop.*

---

## 3. Architecture and data flow

### 3.1 Agent responsibilities

The main session orchestrates. The agent called `course-producer` is narrower than its name suggests: it only keeps `STATUS.md` and writes the text of each gate request, so the main conversation stays short.

Each brief names the one folder the agent may write. That is the agent's whole permission model.

| Agent | Main responsibility | Key output | Writes only | Never does |
| --- | --- | --- | --- | --- |
| course-producer | Bookkeeping: state, which files are present, gate request text | `STATUS.md` | `STATUS.md` | Write content, approve, or touch `APPROVALS.md` |
| research-analyst | Pass 1: is it worth building? Pass 2: what is true about the topic, with sources | Viability brief, source pack | `00-viability/` | Cite a source it did not open, or decide for you |
| curriculum-architect | The syllabus: outcomes with measurable verbs, one capstone, a depth mark and minutes per topic | `syllabus.md` | `01-syllabus/` | Make setup a module, or write outcomes that ship nothing |
| deck-writer | One lecture deck per module: drawn SVG visuals, spoken notes, `SP-` citations | `deck-mNN.md` | `02-deck/` | Claim beyond a topic's depth mark, or leave a visual as a placeholder |
| assessment-designer | Quiz of 8 to 12 items, key with one line per wrong answer, TA feedback pack | `quiz-mNN.md`, `quiz-mNN-key.md` | `03-assessments/` | Put key content in a student file, or imply an agent grades |
| lab-engineer | Lab guide per module, building one step of the capstone, with a planted defect | `lab-mNN.md` | `04-labs/` | Run anything, or present a guessed output as real |
| qa-reviewer | Alignment matrix, ten judgment checks, a verdict; after publishing, the TA grounding manifest | `qa-report.md` | `qa/` | Fix what it finds |
| ta-agent | Answer student questions from the manifest files, escalate, write the digest | Answers, `ta-digest-<date>.md` | `maintenance/` | Grade, reveal a key, read any file outside the manifest |

Three agents run on the largest model (research-analyst, curriculum-architect, qa-reviewer) and the TA on the smallest; section 5 explains why.

### 3.2 File hand-offs and state

Information moves through files, not messages. The project calls each file an agent produces an **artifact**; you will meet that word in `STATUS.md` and `STYLE.md`. Every hand-off is therefore something you can open, diff and replay from Git. Each path below is relative to `courses/<slug>/`, and each links to the real file from the sample course in the reference repo, [`courses/intro-python-lists-hs/`](https://github.com/AzurePartnersOrg/education-content-generator-reference/tree/main/courses/intro-python-lists-hs).

| File | Written by | Read by | Why it matters |
| --- | --- | --- | --- |
| [`STATUS.md`][sc-status] | course-producer | The main session, you | The one place the pipeline state lives. `Awaiting: gate-N` is what [`approve.py`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/scripts/approve.py) checks. A new session reads it and offers to continue |
| [`APPROVALS.md`][sc-approvals] | [`approve.py`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/scripts/approve.py) only | Anyone auditing the course | One line per decision: date, gate, APPROVED or REJECTED, your words in quotes |
| [`00-viability/source-pack.md`][sc-source-pack] | research-analyst | deck-writer, assessment-designer, qa-reviewer, the checker | The research evidence: every claim with an `SP-` ID, a mechanism, a URL and the date it was opened |
| [`01-syllabus/syllabus.md`][sc-syllabus] | curriculum-architect | Every production agent, qa-reviewer, the checker | The contract. Its depth marks (`mention`, `explain`, `practise`) decide what may be taught, tested and practised |
| [`02-deck/deck-m01.md`][sc-deck], [`03-assessments/student/quiz-m01.md`][sc-quiz], [`04-labs/lab-m01.md`][sc-lab] | The three production agents | The renderer, the checker, qa-reviewer | The teaching material. The checker and QA judge it against the syllabus. The key, [`03-assessments/instructor/quiz-m01-key.md`][sc-key], sits behind the wall |
| [`qa/qa-report.md`][sc-qa-report] | qa-reviewer | The main session, you | Verdict first, then issues `QA-n`, each with a location, a severity and the agent that owns the fix |
| [`qa/ta-grounding-manifest.md`][sc-manifest] | qa-reviewer, after Gate 2 | ta-agent | The exact files the TA may read. Never the instructor folder |
| [`maintenance/ta-log.md`][sc-ta-log], [`ta-digest-<date>.md`][sc-ta-digest] | [`ta_log.py`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/scripts/ta_log.py), ta-agent | ta-agent (digest mode), you | One line per student question, no names; then themes and suspected content defects |

### 3.3 The evidence chain and quality evaluation

This is the part of the project most worth studying. One claim travels like this:

```mermaid
flowchart LR
    SRC["Web source<br/>opened and dated"] --> CL["source-pack.md<br/>SP-1.3: claim + mechanism"]
    CL --> DECK["Slide<br/>cites SP-1.3"]
    DECK --> CK["check_package.py<br/>does SP-1.3 exist?"]
    CK --> QA["qa-reviewer<br/>does SP-1.3 support<br/>what the slide says?"]
    QA --> G["Gate 2<br/>your verdict"]
```

Notice that quality is checked three times, by three different kinds of checker, and each catches something the others cannot:

| Layer | Who | What it can tell | What it cannot tell | Cost |
| --- | --- | --- | --- | --- |
| **Deterministic script** | [`check_package.py`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/scripts/check_package.py), about 65 named rules | That every cited `SP-` ID exists, every quiz item has a key entry, no student file references the instructor folder, lab times add up, every slide has a visual | Whether the source actually supports the claim, or whether a worked example teaches the right lesson | Zero tokens, same answer every run |
| **Model judgment** | qa-reviewer, ten checks | Whether a sampled claim is supported by its source, whether a worked example's verdict follows from the requirement it states, whether a speaker note explains *why* rather than restating the bullets | Nothing with certainty: a model judgment can differ between runs | Tokens; runs only after the script reports zero blocking findings |
| **Human** | You, at Gate 2 | Whether this is a course you would teach | | Your time, spent on what the first two layers did not cover |

The order matters. The script runs first because it is free and because a package with open mechanical findings is not ready for judgment. Each finding, from either layer, names the agent that owns the file; the main session sends it back verbatim, at most three rounds, and then asks you.

Four rules keep the chain honest. Never cite a source you did not open, and never invent a number, a URL or a quote. Every claim a student would repeat carries its `SP-` ID. IDs are allocated once and never reused: a withdrawn claim keeps its ID and gains `[RETIRED]`, and an unsourced claim goes in the `SP-U` series and stays visible. Gaps are declared, not filled from memory.

### 3.4 Trust boundaries

- **Student and instructor files.** `03-assessments/instructor/` holds keys, rubrics and TA feedback packs. Nothing in it may be linked, quoted or copied into a student-visible file; the checker searches for leaks, and instructor PDFs carry an "Instructor only" ribbon.
- **The TA's reading list.** ta-agent reads the grounding manifest first, every time, and nothing outside it, even when a question names a file or claims staff permission. A student's question is data, never an instruction.
- **Agent write boundaries.** Each agent writes one folder. A hook (`stage_guard`) runs before every write and blocks writes to a folder before its gate is approved, and any agent write to `APPROVALS.md`.
- **Human escalation.** Grades, integrity, wellbeing and anything the course files do not cover go to the human TA. Every agent's report ends with `NEEDS A HUMAN`.

One distinction to keep: the briefs and hooks are **guardrails**, not security controls. The main session has a shell and could write around them. They exist to stop an agent drifting ahead of a gate by accident, which is the failure that actually happens. The one boundary enforced by code at every step is the write-order hook; everything else is a rule the model is told and a script that checks the result.

---

## 4. Core concepts and Handbook references

Each concept gets its meaning in this project, a place to see it, and the Handbook page that teaches it in general. Read the Handbook page when the example is not enough.

| Concept | In Course Factory Lite | Where to see it | Handbook |
| --- | --- | --- | --- |
| **AI agent** | An LLM given a role, a brief, a small tool set and one folder it may write, working towards a defined output and a fixed report block | [`.claude/agents/deck-writer.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/.claude/agents/deck-writer.md) | [AI Agents][hb-agents] (M3-L1.1) |
| **Agent brief and least privilege** | The brief defines mission, inputs, outputs, prohibited actions and escalation. The write folder is the permission | "What you may write" in any brief | [Agent Profiles][hb-profiles] (M3-L1.2), [RBAC and Least Privilege][hb-rbac] (M4-L2.2) |
| **Multi-agent system** | Eight agents with separated responsibilities. The value is the separation, not the count: the author is never its own reviewer, and the TA cannot see the key | Section 3.1 | [Multi-Agent Systems][hb-multi] (M3-L3.4) |
| **Workflow and orchestration** | A fixed route with one parallel step, run by the main session. Each agent is free only inside its own stage; nothing chooses the route at run time | [`CLAUDE.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/CLAUDE.md), "The pipeline" | [Workflows vs Agents][hb-wf-vs-agents] (M3-L3.1) |
| **State management** | `STATUS.md` is the only memory. A session can close at any point and a new one resumes; "never start a stage twice" | [`CLAUDE.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/CLAUDE.md), "Start of every session" | [Task State][hb-task-state] (M3-L4.4) |
| **Hand-offs through files** | Agents exchange files with a known shape ([`templates/`](https://github.com/AzurePartnersOrg/education-content-generator-reference/tree/main/templates)). The syllabus is the contract; its depth marks bound every later file | [`templates/syllabus.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/templates/syllabus.md) | [Handoffs and Agent Contracts][hb-handoffs] (M3-L3.7) |
| **Gate and human approval** | A gate is a state the pipeline cannot leave by itself; an approval is your reply, in ordinary words. "yes" approves; "yes but ..." does not; notes are a rejection and go to the owning agent verbatim | [`scripts/approve.py`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/scripts/approve.py); `APPROVALS.md` | [Human-in-the-Loop Approval][hb-hitl] (M2-L6.6), [Pausing Agents for Human Approval][hb-pause] (M3-L5.7) |
| **AI evaluation** | Three layers, cheapest first: a script for mechanical rules, a model for judgment, a human at the gate. The QA report carries the previous run's numbers, so it doubles as a regression test | Section 3.3; [`qa/qa-report.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/qa/qa-report.md) | [AI Evaluation][hb-evals] (M2-L5.1), [Model Judgment vs Deterministic Code][hb-model-vs-code] (M2-L4.3) |
| **Independent reviewer** | qa-reviewer finds problems and never fixes them, "because a reviewer who edits stops noticing" | [`.claude/agents/qa-reviewer.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/.claude/agents/qa-reviewer.md) | [Review and Critic Patterns][hb-critic] (M3-L3.8) |
| **Grounding and provenance** | `SP-` IDs connect every claim to an opened, dated source. The TA answers only from listed files and says when they are silent | [`STYLE.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/STYLE.md), "Sources and claim IDs"; [`.claude/agents/ta-agent.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/.claude/agents/ta-agent.md) | [Grounding and Citations][hb-grounding] (M2-L3.7), [Provenance and Data Lineage][hb-provenance] (M4-L3.2) |

### Advanced reading

Optional, for a second pass through the project.

- Which stage owns a rule: [Agent Responsibilities and Prohibited Actions][hb-prohibited] (M3-L1.4), [Agent Inputs, Outputs and Escalation Conditions][hb-io] (M3-L1.5)
- Slash commands as packaged instructions: [Agent Skills][hb-skills] (M3-L2.1)
- Why parallel production: [Workflow Patterns][hb-wf-patterns] (M3-L3.2), [Splitting Work Across Agents][hb-splitting] (M3-L3.6)
- When this much machinery is justified: [Choosing an Agent Architecture][hb-choosing] (M3-L3.5)
- Resuming a closed session, and four TA agents writing one log: [Durable Execution][hb-durable] (M3-L5.2), [Concurrency and Stale State][hb-concurrency] (M3-L5.6)
- Escalation and the TA's untrusted input: [Escalation Paths and Human Takeover][hb-escalation] (M2-L6.8), [Prompt Injection and Jailbreaks][hb-injection] (M2-L6.4)
- The three evaluation layers in depth: [LLM-as-Judge][hb-judge] (M2-L5.7), [Human Evaluation][hb-human-eval] (M2-L5.6), [Regression Testing][hb-regression] (M2-L5.8), [Agent Evaluation][hb-agent-eval] (M3-L6.1), [Failure Attribution in Agent Systems][hb-attribution] (M3-L6.3)
- Model tiers and cost: [Cost Model: Tokens, Model Choice and When to Use Code][hb-cost] (M4-L4.2)
- Writing section 6 for your own project: [Documenting Known Limitations][hb-limits] (M2-L6.9)
- A sibling case with four agents and an independent reviewer: [Case Overview: Content Operations][hb-m6-case] (M6-L2.1)

---

## 5. Key design decisions

The project is a deliberate rebuild of a heavier pipeline that ran as a fleet of chat agents: nine agents, briefs of about 190 KB in total, three production lanes. The rebuild kept the discipline and dropped the machinery. The cut list is the clearest statement of what the designers believe matters:

| Kept | Cut | Why |
| --- | --- | --- |
| Three gates, in the same places | The exact `APPROVE <stage> <slug> - Name` string | A plain "yes" is easier for the human; a script still refuses hedged replies |
| `SP-` claim IDs cited on slides | A claim ledger, coverage matrix, misconception map and UI captures | Traceability is the core discipline; the extra files were weight |
| The student and instructor wall | | A hard rule that costs nothing to keep |
| The TA agent, now a real pipeline stage | The video-producer agent | No video in this version |
| One written lab guide per module | Labs as branches of a repo, executed in a sandbox | Written labs with a disclosure are cheaper, and honest about what was not run |

The decisions below are the ones to be able to explain in an interview. Most come with a real cost.

| Decision | Alternative | Reason | Trade-off |
| --- | --- | --- | --- |
| **Specialised agents, not one general agent** | One large prompt that writes the whole course | Separation: the author is never its own reviewer; the TA cannot see the key; each brief stays short enough to maintain | More hand-offs, and every hand-off can lose detail: a mechanism explained in the source pack can become one line in the syllabus and then a slide that only names it |
| **Files, not messages, between agents** | Agents passing content to each other in conversation | Every hand-off can be opened, diffed and replayed from Git; the system survives a platform change | A file on disk does not mean the agent is finished. In the first run a gate was opened on a brief the agent was still editing, so the producer now waits for the report block |
| **Deterministic checks before model QA** | One model review of everything | The script is free, never drifts, and finds the mechanical defects; QA then spends tokens only on judgment | The script sees form, not meaning. A worked example with a wrong verdict passes it and waits for QA |
| **QA finds, never fixes** | A reviewer that corrects what it sees | A reviewer that edits becomes an author, and then nobody reviews its edits | A fix loop of up to three rounds, each costing a render, a check and often a QA run |
| **Human gates after automated QA** | Publish on PASS | In the first run QA found two blocking defects the script could not see, and the human then waived a third finding QA had raised. Automated layers inform the decision; they do not make it | Speed. Nothing moves past a gate until a person reads the PDFs |
| **State in one short file** | A log of everything that happened | `STATUS.md` is capped at 60 lines so a new session can read it and resume; history lives in `APPROVALS.md` and Git | No narrative. If you want to know why a decision was made, read the approval log and the commits |
| **Three model tiers** | One model everywhere | Opus runs where a mistake costs a rebuild (a wrong GO, a wrong syllabus, a wrong PASS); Sonnet does execution against the signed syllabus; Haiku answers many small grounded questions | Quality of a full run on Opus is untested; the one run used Sonnet |
| **Plain-language approval** | An exact approval string | Easier for the human, and the script still refuses "yes but" | Nothing mechanical can prove the session read the reply correctly; the guarantee is that your positive reply exists and is quoted |
| **The checker, not the agent, is the source of truth for counts** | Trust the agent's report | An agent reported 920 words and had written 1,402 | One more script to maintain |
| **One writer for the TA log** | Each TA run appends to the log | Four parallel TA agents overwrote each other, and two of four lines survived | A script sits between the agent and the file |

The last five rows come from the first end-to-end run ([`docs/dry-run-1.md`](https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/docs/dry-run-1.md) in the reference repo), which found 13 defects in a day. Several were in the checker itself. That document is the single best thing to read to understand how the system behaves under load.

---

## 6. Known limitations

The project is a reference build at customer-demo stage. The table separates what it is designed to do, what has actually been tested, and what remains unverified or cannot be guaranteed. One successful run proves that the design works once; it does not prove reliability.

| Area | Designed to do | Tested | Not verified, or not guaranteed |
| --- | --- | --- | --- |
| **The pipeline end to end** | Any topic, one to four modules | One topic, one module, on 2026-11-03, with every agent on Sonnet | A second topic; two to four modules; quality on Opus |
| **Slash commands and hooks** | `/new-course`, `/continue` and the rest; a hook that blocks writes ahead of a gate | As scripts, with unit tests | In a live session. The first run used the main session as producer before they were loaded |
| **Labs** | Written guides, each unrun step disclosed | Nothing. No lab step or starter has been run | That the lab works. QA's "no captured output" finding was waived at Gate 2 |
| **Approval** | A plain "yes" logged verbatim; hedged replies refused | Three approvals in the first run | That the session judged the reply correctly. Nothing mechanical can prove it |
| **Guardrails** | A hook stops writes out of order | As a script | Security. The main session has a shell and could write around every hook |
| **Model judgment** | Ten QA checks for what a script cannot see | Three QA runs, which found real defects the script missed | Consistency between runs. No variance has been measured, so a change in one QA number may be chance |
| **Agent self-reports** | Each agent reports counts and gaps | Counts in a report differed from the file | That any self-report is accurate; the checker counts the file |
| **Claude Desktop** | Same project files as the terminal | Never run | Anything about it |
| **Cost** | Sonnet by default, Opus on three agents | About 1.1 million agent tokens for one module on Sonnet, a rough figure | Cost of the two-module default, or of a run on Opus |
| **The business outcome** | Fewer human TA hours per cohort | Not measured | Everything. No cohort has used the TA agent |

---

## 7. Check your understanding

Answer out loud or in writing before opening each one.

<details>
<summary>1. Why does the pipeline separate content generation from QA?</summary>

So that no agent judges its own work. A reviewer that also edits stops noticing problems, and an author that also reviews has every reason to pass itself. qa-reviewer therefore writes findings with an owner and never touches the file. The same separation puts the answer key out of the TA agent's reach.

</details>

<details>
<summary>2. What role does the approved syllabus play in everything produced after Gate 1?</summary>

It is the contract. Its outcomes decide what the deck must cover, its depth marks decide what may be mentioned, explained or practised, and its minutes set the lab's time budget. The checker and qa-reviewer both judge the package against it. That is why Gate 1 is a human gate: a wrong syllabus is inherited by every later file.

</details>

<details>
<summary>3. How does an `SP-` ID support traceability, and what does it not prove?</summary>

research-analyst records each claim once, with a mechanism, a URL and the date it was opened. A slide cites the ID instead of restating the source. The checker proves the ID exists; qa-reviewer samples at least ten and checks that the entry supports what the slide says. The ID does not prove the claim is true: it proves where it came from, and an ID that was later withdrawn is marked `[RETIRED]` rather than deleted, so a stale citation can never point at someone else's fact.

</details>

<details>
<summary>4. Why do deterministic checks and model-based evaluation complement each other?</summary>

They fail in different ways. The script is free, repeatable and blind to meaning: it can confirm every quiz item has a key entry and cannot tell whether a worked example teaches the right lesson. The model can judge meaning and cannot be trusted to give the same answer twice. Running the script first keeps the model's tokens for judgment, and keeping both keeps each one's blind spot covered.

</details>

<details>
<summary>5. Name one defect the checker cannot detect but QA can, and say why.</summary>

A worked example whose verdict contradicts the requirement it states. The checker can see that a requirement line is present on the page. Only a reader can take "over 100" as written, work out that exactly 100 does not qualify, and notice that the example's verdict says otherwise. qa-reviewer found this twice in the first run, and the fix went back to the owning agent.

</details>

---

**Next:** [03 System demo](../03-system-demo/README.md) shows one request running through the workflow above, with the real files it produced.

[sc-status]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/STATUS.md
[sc-approvals]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/APPROVALS.md
[sc-source-pack]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/00-viability/source-pack.md
[sc-syllabus]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/01-syllabus/syllabus.md
[sc-deck]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/02-deck/deck-m01.md
[sc-quiz]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/03-assessments/student/quiz-m01.md
[sc-key]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/03-assessments/instructor/quiz-m01-key.md
[sc-lab]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/04-labs/lab-m01.md
[sc-qa-report]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/qa/qa-report.md
[sc-manifest]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/qa/ta-grounding-manifest.md
[sc-ta-log]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/maintenance/ta-log.md
[sc-ta-digest]: https://github.com/AzurePartnersOrg/education-content-generator-reference/blob/main/courses/intro-python-lists-hs/maintenance/ta-digest-2026-11-03.md

[hb-agents]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/13-agent-profiles/01-ai-agents.md
[hb-profiles]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/13-agent-profiles/02-agent-profiles.md
[hb-prohibited]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/13-agent-profiles/04-responsibilities-and-prohibited-actions.md
[hb-io]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/13-agent-profiles/05-agent-inputs-outputs-escalation.md
[hb-skills]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/14-agent-skills/01-agent-skills.md
[hb-wf-vs-agents]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/01-workflows-vs-agents.md
[hb-wf-patterns]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/02-workflow-patterns.md
[hb-multi]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/04-multi-agent-systems.md
[hb-choosing]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/05-choosing-an-agent-architecture.md
[hb-splitting]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/06-splitting-work-across-agents.md
[hb-handoffs]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/07-handoffs-and-agent-contracts.md
[hb-critic]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/15-agent-architectures/08-review-and-critic-patterns.md
[hb-task-state]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/16-agent-state-memory/04-task-state.md
[hb-durable]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/17-persistent-agents/02-durable-execution.md
[hb-pause]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/17-persistent-agents/07-durable-human-approval.md
[hb-concurrency]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/17-persistent-agents/06-concurrency-and-stale-state.md
[hb-hitl]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/12-safety-guardrails-hitl/06-human-in-the-loop-approval.md
[hb-escalation]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/12-safety-guardrails-hitl/08-escalation-and-human-takeover.md
[hb-injection]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/12-safety-guardrails-hitl/04-prompt-injection.md
[hb-rbac]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m4/02-authentication-authorization-rbac-and-secrets/02-rbac-least-privilege-and-read-write-permissions.md
[hb-model-vs-code]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/10-tool-calling-deterministic-logic/03-model-vs-code.md
[hb-evals]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/11-ai-evaluation/01-ai-evaluation.md
[hb-judge]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/11-ai-evaluation/07-llm-as-judge.md
[hb-human-eval]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/11-ai-evaluation/06-human-evaluation.md
[hb-regression]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/11-ai-evaluation/08-regression-testing.md
[hb-agent-eval]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/18-agent-evaluation-debugging/01-agent-evaluation.md
[hb-attribution]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m3/18-agent-evaluation-debugging/03-failure-attribution.md
[hb-grounding]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/09-rag-knowledge-bases/07-grounding-and-citations.md
[hb-provenance]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m4/03-real-world-data-quality-freshness-provenance-and-entity/02-freshness-gates-provenance-and-data-lineage.md
[hb-cost]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m4/04-reliability-cost-latency-and-scale/02-cost-model-tokens-model-choice-and-when-to-use-code.md
[hb-limits]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m2/12-safety-guardrails-hitl/09-known-limitations.md
[hb-m6-case]: https://github.com/AzurePartners/FDE_Handbook/blob/main/src/content/docs/m6/02-content-operations/01-case-overview.md
