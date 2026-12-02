# 01 Getting started

**Project:** Course Factory Lite

**Learning Track:** AI / ML Engineer

**Program:** Project-Based Learning (PBL)

**Learning Format:** Self-paced, with guided and challenge-based practice

## 1. Welcome & Project Overview

### 1.1 What Is This Project?

Course Factory Lite (in the `AI-course-factory-reference` repo) is an agent pipeline that turns one request such as “Intro to SQL, level: high school” into a complete, reviewed course package: a viability brief, a syllabus, lecture decks, quizzes with answer keys, hands-on labs and a QA report, each as markdown plus PDF. It addresses the problem that building a traceable course by hand is slow and inconsistent, while fully automated generation produces unsourced claims and unreviewed material, so the system keeps eight specialised agents inside a fixed order with three human approval gates and a source-pack discipline where every factual claim cites an ID. Its primary users are course producers and instructors who want to commission and sign off a course in plain language, and after publishing, students who ask a grounded TA agent questions that it answers only from approved files. Learners working through the FDE Learning Kit explore the system from an engineering perspective. Those who choose hands-on practice use course requests, gate replies, agent briefs, the checker and QA output to work on the existing pipeline. The guided brief (5a) starts from `AI-course-factory-starter`, a copy of the project with one agent removed; the challenge brief (5b) starts from the full `AI-course-factory-reference`. The the finished example in Page 06 shows what a completed set of outputs and supporting evidence can look like. Students may study this example directly or attempt their own task for deeper practice.

### 1.2 What Will You Do?

You will explore an existing AI education project, understand its workflow, and learn from a finished example. You may also complete hands-on exercises involving AI-assisted development, evaluation, testing, and documentation.

The goal is to understand how a real application is structured and how engineering work is evaluated. Completing your own task is optional but recommended for deeper learning and more direct hands-on experience.

### 1.3 What Will You Produce?

If you choose to complete a hands-on task, your outputs may include:

- A finished output you can open and show: the slide deck the pipeline generates after your change, as a PDF (or, for the guided task, the quiz your agent wrote).
- A working implementation or modification.
- Test results and quality evaluation evidence.
- A short technical report explaining your decisions.
- An optional short video demonstration of your work.
- A portfolio-ready project explanation.

You can also go directly to the **finished example in Page 06**, which uses the same file structure as a student submission. See **Page 06** for optional submission requirements and **Page 07** for portfolio preparation.

---

## 2. Who This Learning Kit Is For

**Intended audience:** Students preparing for AI Engineer, Machine Learning Engineer, or related applied AI engineering roles.

### 2.1 Required Prerequisites

Prerequisites:

- Basic Python programming.
- Familiarity with Git and GitHub.
- Ability to use a terminal and code editor.
- Basic understanding of APIs, JSON, and application workflows.
- Willingness to debug, test, and document your own work.

### 2.2 Helpful but Not Required

- Experience using LLM APIs.
- Familiarity with AI agents or content generation.
- Experience working with Markdown and CSV.
- Prior exposure to software testing.

### 2.3 Prerequisite Self-Check

Before starting, you should be comfortable performing basic development tasks independently.

- [ ] I can read and modify a simple Python project.
- [ ] I can clone a GitHub repository and commit changes.
- [ ] I can follow setup instructions and run a test command.
- [ ] I can interpret error messages and document issues.

If one of these is missing, work through a short preparation resource or exercise on it before you start.

---

## 3. Learning Objectives

By the end of the learning experience, you should be able to:

1. **Explain** the educational problem, intended users, and major components of Course Factory Lite.
2. **Trace** the main system workflow from input to output.
3. **Set up and explore** the provided project environment.
4. **Understand** how an assigned component is implemented or evaluated using appropriate tools and engineering practices; optionally carry out the work yourself.
5. **Interpret** tests, sample results, and documented evidence, and validate your own work if you complete a task.
6. **Communicate** technical decisions, limitations, and the difference between reference work and your own contributions, if applicable.

---

## 4. Tools, Hardware, Accounts & Costs

### 4.1 Hardware and System Requirements

The project is markdown files, small Python scripts, and a PDF renderer that prints through
Chrome. All model work happens on Anthropic's servers through Claude Code. Any laptop that runs a
current browser comfortably is enough.

| Requirement | Minimum / Details |
| --- | --- |
| Computer | Windows 10 or 11, macOS 12 or newer, or a current Linux desktop. The project ships `run.ps1` for Windows and `run.sh` for Mac and Linux, and the readiness check comes in both forms |
| RAM | 8 GB is comfortable. Chrome and Claude Code are the only programs that run locally |
| Disk space | 2 GB free: the repositories are small, but `uv` caches Python packages and Chrome needs room for its print jobs |
| Internet | Required throughout. Claude Code, the research agent's web search, Git and `uv` all need it |
| GPU | Not needed. No model runs on your machine |
| Development environment | Python 3.9 or newer, Git, `uv`, Google Chrome and Claude Code. Versions and installation steps are on Page 04 |

### 4.2 Software and Accounts

| Tool / Account | Purpose | Requirement |
| --- | --- | --- |
| GitHub | Access repositories and save work | Required |
| Git | Version control | Required |
| VS Code or equivalent | Code editing | Recommended |
| Claude Code (subscription) | The pipeline runs inside Claude Code; it is also your AI coding assistant for exploring and modifying the project | Required for 5a; 5b may instead use Codex on the branch named in the brief |
| Python 3 | Runs the project scripts: rendering, the checker, approvals | Required |
| AI API / service | Not needed. The agents run through your Claude Code subscription; there is no separate API key | Not required |
| Other project dependencies | Running the reference implementation | See Page 04 |

### 4.3 Costs and Access

**What is free.** GitHub, Git, VS Code, Python, `uv` and Chrome cost nothing. Reading every page,
studying the finished example, and running the unit tests and the checker cost nothing either, and
you can run them as often as you like.

**What is paid.** One thing: a Claude Code subscription. Start from the $20 per month plan. There
is no separate API key, no cloud service and no other paid account. The agents run inside Claude
Code and draw on your subscription's usage allowance.

**How usage is counted.** A subscription does not charge per token. It gives you an allowance that
refills on a rolling window of a few hours, with a weekly cap on top. When you reach a limit,
Claude Code stops and tells you when it resets; your session is not lost, and you continue after
the reset. Running an agent is what uses the allowance. Reading, editing and the free checks do
not.

**What the exercises use.** The reference project's own first run, a one-module course through
every stage, used about 1.3 million agent tokens, with every agent on Sonnet except the first
research pass, which ran on Opus. Page 03, section 10, breaks that down by stage. Page 05
uses the sample course for 5a and for the 5b B/C practice path. The kit starts a new course in two
places: the optional tour in Page 04, Part 2, and the 5b [scored run](../05-hands-on-practice/5b-challenge-brief.md#the-scored-run),
which runs a full course twice. Page 02, section 3.1, says which agents run on the largest model.

| Activity | Model work | Allowance used |
| --- | --- | --- |
| Pages 01 to 03, and the finished example | None | None |
| Page 04, Part 1: setup and the readiness check | None | None |
| Task 5a: run the quiz agent on one module, a few rounds | Sonnet | Small per run |
| Task 5b B/C practice: rerun the deck writer once, then QA | Sonnet, then Opus for QA | QA is the large step |
| Task 5b, scored run: a full one-module course, twice | Depends on the chosen tool and model | Not measured. As a rough reference, allow about twice the Page 04 tour below; actual usage varies |
| Page 04, Part 2: the optional tour, a full one-module course | Sonnet, with the largest model on research, syllabus and QA | The largest single use in the kit, about 1.3 million tokens in the reference run. Start it at the beginning of a fresh window, or skip Part 2 if your allowance is tight |

**Before you use any allowance.** Run the free checks first and read the finding codes. On your
first agent run, note `/usage` in Claude Code before and after; the difference tells you what one
run costs you and how many fit in a window. Plan the expensive step, the QA review, for the start
of a fresh window. If Opus is not offered on your plan, change the `model:` line of the three
agents that name it; the reference README says how.

**Organisation credentials or credits.** None are provided with this kit. Unless your programme
tells you otherwise, you pay for your own subscription. If your organisation does supply an
account, use it the same way: it is still an allowance, not a meter.

---

## 5. How to Use the Learning Kit

Follow the seven pages in the recommended sequence.

| Page | Topic | What You Will Do |
| --- | --- | --- |
| **01** | **Getting Started: Overview, Requirements & Learning Path** | Objectives, prerequisites, hardware, accounts and cost; checklist + project links. |
| **02** | Business Problem, Architecture & Core Concepts | Business context, data flow, diagrams, key concepts + Handbook references. |
| **03** | System Demo & Walkthrough | Complete workflow, example inputs/outputs; short demo + screenshots. |
| **04** | Environment Setup & Reference Project Walkthrough | Install, run and explore complete reference; code walkthrough + setup docs. |
| **05** | Hands-On Practice: Guided Task & Challenge Task | Optional guided practice using starter code or challenge practice using the reference project; links to the finished example in Page 06. |
| **06** | Evaluation, Testing & Evidence | Evaluation guidance, optional submission requirements, a finished example in `sample-submission/`, and rubrics for AI evaluation in `ai-eval-rubrics/`. |
| **07** | Portfolio & Interview Preparation | Portfolio narrative, resume guidance and interview prompts. |

### Recommended Learning Path

The program is designed as a **four-week, self-paced learning experience**. The weekly milestones below provide a suggested progression, not a mandatory weekly schedule.

**Week 1 · Understand**

Explore the existing AI reference project, understand its architecture, and run the provided demo or relevant sample workflow.

**Week 2 · Practice (Optional)**

Study the finished example in Page 06. If you want deeper hands-on experience, choose a role-relevant task from Page 05, apply AI development and testing skills, and document your results.

**Week 3 · Review (If You Submit Work)**

If you completed an optional task and submitted it within the published deadline, receive mentor review and incorporate feedback. Otherwise, use the finished example to study the engineering decisions, results, and supporting evidence.

**Week 4 · Present**

Prepare a project explanation, portfolio or resume materials appropriate to what you actually studied or completed, and practice explaining the work in interviews. If you completed a task, finalize your own project evidence.

---

## 6. Choose Your Hands-on Learning Path

Page 05 contains two optional hands-on practice options. At the top of Page 05, you will find a link to the **finished example in Page 06 (`sample-submission/`)**. The example uses the same files students put in their own submission folders, so you can study it as a completed example or use its structure as a template. You may go straight to the example if you do not have time to complete an independent task.

Independent hands-on practice is **not required**. We recommend attempting a task if your schedule allows because doing the work yourself can deepen your understanding. Students who complete a task may submit their work for mentor review within the published submission deadline.

### 5a — Guided Practice

**Purpose:** Learn the project structure and implementation workflow with additional scaffolding.

- Begin with the provided starter repository.
- Follow a focused task brief.
- Implement the missing or incomplete functionality.
- Test your solution and document the results.

**Starting point:** `AI-course-factory-starter`

### 5b — Challenge Project

**Purpose:** Apply your skills to a broader, more independent engineering challenge.

- Begin with the assigned reference project version.
- Understand the task requirements and expected behavior.
- Plan and execute the required work.
- Test your results and explain your engineering decisions.

**Starting point:** `AI-course-factory-reference`

**Task selection:** You may study the finished example without completing 5a or 5b. If you want deeper hands-on practice, choose an available task and follow its brief. The specific scope and instructions for each task are provided in Page 05.

---

## 7. Project Links & Resources

| Resource | Link |
| --- | --- |
| Learning Kit — Pages 01–07 | [AzurePartnersOrg/fde-learning-kit](https://github.com/AzurePartnersOrg/fde-learning-kit) |
| Course Factory Lite — Project Overview | [Page 02 — Business problem, architecture and core concepts](https://github.com/AzurePartnersOrg/fde-learning-kit/blob/main/ai-course-factory/02-business-problem-architecture/README.md) |
| Starter Repository — Guided Practice | [AI-course-factory-starter](https://github.com/AzurePartnersOrg/AI-course-factory-starter) |
| Reference Repository — Challenge | [AI-course-factory-reference](https://github.com/AzurePartnersOrg/AI-course-factory-reference) |
| System Demo | [https://youtu.be/kYv3UFDADmo](https://youtu.be/kYv3UFDADmo) |
| Submission Instructions | [Page 06 — Evaluation, Testing & Evidence](https://github.com/AzurePartnersOrg/fde-learning-kit/blob/main/ai-course-factory/06-evaluation-testing-evidence/README.md) |
| Support / Mentor Contact | See [section 9, Getting Help & Support](#9-getting-help--support) |

Full source files, instructor answer keys, and restricted materials are maintained separately and are not part of the student-facing learning kit.

---

## 8. Getting Started Checklist

Before moving to Page 02, confirm that you have:

- [ ] Read the project overview and learning objectives.
- [ ] Reviewed the prerequisites and required tools.
- [ ] Confirmed your computer meets the system requirements.
- [ ] Created or verified your GitHub account.
- [ ] Obtained access to the assigned project repositories.
- [ ] Reviewed the seven-page learning path.
- [ ] Located the finished example in Page 06 and decided whether to attempt an optional practice task.
- [ ] Located the optional submission instructions and support channel, and noted that a submission starts with the generated deck, not only code.

**Next Step:** Continue to **02 — Business Problem & Architecture**.

---

## 9. Getting Help & Support

### 9.1 Support Channels

Students have access to the following channels during the four-week learning period.

| Channel | Purpose |
| --- | --- |
| **WeChat Group** | General Q&A, cohort announcements, and peer discussions |
| **Support Email** | Primary contact for individual support requests, technical questions requiring follow-up, and administrative matters |
| **GitHub** | Project repositories, code, applicable Issues / Pull Requests, submissions, and technical evidence |
| **Calendly** | Scheduling approved mentor sessions, review discussions, and interview preparation |

**Support Links**

- Support Email: support@azurepartners.ai
- GitHub: current repo
- Calendly: upon request

### 9.2 Mentor Contact & Support Routing

**Primary Support Contact:** Program Coordinator

**Support Email:** support@azurepartners.ai

Students should send individual support requests to the designated Support Email. The Program Coordinator will review each request and route it to the appropriate team member based on the topic and required expertise.

You do not need to identify or contact a specific engineer yourself.

For technical issues, please include:

- The relevant Learning Kit page or task.
- A description of the problem.
- Error messages, screenshots, or relevant GitHub links.
- Troubleshooting steps you have already attempted.

The team may request additional information or arrange a mentor discussion when necessary.

### 9.3 Response Expectations

Mentor support is available on an as-needed basis during the four-week program.

- **Initial response:** Within 1–2 business days, excluding weekends and public holidays, through the designated support process.
- **Self-paced learning:** Students are expected to use the Learning Kit, troubleshooting resources, and AI-assisted tools before requesting help.
- **Technical support:** The team will help clarify issues and provide guidance within the agreed support scope. The initial response target does not guarantee issue resolution within that timeframe.
- **Review and feedback:** Students who choose to submit their hands-on work within the applicable deadline may receive one consolidated human review. The reviewer starts from the generated deck or quiz you hand in, then reads the evidence behind it. Follow-up verification is provided according to the agreed program arrangements.
- **Support boundaries:** Continuous progress monitoring, unlimited debugging, routine line-by-line code review, and unlimited individual coaching are not included.
- **Program deadlines:** Students are responsible for meeting the published submission and booking deadlines. Eligible support requests and submissions made within the applicable deadlines will be honored.

### 9.4 Project Timeline & Optional Submission Deadline

**Program Duration:** 4 weeks (28 calendar days)

**Optional Project Submission Deadline (for Mentor Review):** End of Week 2 (Day 14)

**Mentor Review & Revision (for submitted work):** Week 3

**Portfolio & Interview Preparation:** Week 4

The program follows a recommended weekly learning path, but students may organize their learning activities independently within the published deadlines.

Independent hands-on work is optional. If you choose to submit your own task for mentor review, submit it by the end of Week 2 (Day 14) to participate in the scheduled review and revision process.

Students who choose hands-on practice are encouraged to submit earlier when ready. Students who prefer the worked example can continue learning from the finished sample without submitting an independent project.

The remaining two weeks are intended for mentor feedback and revisions where applicable, and for project explanation, evidence preparation, and career preparation.

**Important Dates**

| Milestone | Deadline |
| --- | --- |
| Cohort Start | Day 1 |
| Optional Project Submission (for Mentor Review) | Day 1 — Day 14 |
| Mentor Review & Revision (if submitted) | Day 15 — Day 21 (Week 3) |
| Portfolio & Interview Preparation | Day 22 — Day 28 (Week 4) |
| Cohort End | Day 28 |

Exact dates, time zones, and submission instructions will be communicated in the Welcome Pack.

The four-week service period does not automatically extend because of late participation or missed deadlines. Exceptions require separate approval.

### 9.5 Before Requesting Support

1. Review the relevant Learning Kit instructions.
2. Attempt to diagnose the issue using available documentation and AI-assisted tools.
3. Record the steps you tried and the results.
4. Send a concise support request to the designated Support Email, including the relevant evidence.
5. Follow the instructions provided by the Program Coordinator or assigned mentor.

**Next Step:** Continue to **02 — Business Problem & Architecture**.

---

## 10. Ready to Continue?

You are ready for Page 02 when you can explain:

- What the project is and why it exists.
- What you will learn, where to find the finished example, and what you may optionally produce.
- Which resources and tools you need.
- How to navigate the kit and where to get help.

**Next: 02 — Business Problem & Architecture**
