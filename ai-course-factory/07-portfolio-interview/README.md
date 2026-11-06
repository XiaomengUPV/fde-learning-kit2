# 07 Portfolio and interview

This page turns what you did on Pages 04 to 06 into material you can show a hiring manager and
defend in an interview. It assumes you have a `submission/` folder, or that you studied the
[finished example](../06-evaluation-testing-evidence/sample-submission/README.md) instead.

## 1. What you can claim

An interviewer will ask what you built. The honest answer depends on which path you took, and the
difference matters more than it looks. The reference project was designed and built by someone
else. Your contribution is what you read, what you ran, and what you changed. Keep those three
apart in everything you write, and you will never be caught out.

**Three lines, three verbs.**

| Verb | What it means here | Evidence that backs it |
| --- | --- | --- |
| **Read** | You studied the architecture, the agents, the checks and the sample course | You can explain the pipeline, the gates, and the limits table on Page 02 without notes |
| **Ran** | You set the project up and ran a stage, the checker, or a QA review yourself | `qa-report-before.md`, terminal output, the video |
| **Changed** | You wrote or edited an agent or template, reran it, and measured the result | A diff, `qa-report-after.md`, `report.md`, the commit IDs in your `README.md` |

**What each path lets you say.**

| You | You can claim | You cannot claim |
| --- | --- | --- |
| Studied the finished example only | You understand how a multi-agent content pipeline is structured, gated and evaluated, and can explain a real before-and-after with its numbers | That you built, ran or changed anything. Say "I studied a reference project" and stop there |
| Did 5a | You rebuilt one agent from a spec, made 11 structural tests and the rule checker pass, ran it, and hand-checked its output for answer leaks | That you designed the pipeline, the checker or the spec. You implemented against them |
| Did 5b | You traced a quality loss through a four-stage handoff, diagnosed its cause in an agent's instructions, made one controlled change, and measured it against a committed baseline and an AI reviewer | That the system is now fixed, or that your one run proves the change is reliable. Your own `report.md` says what the evidence does not prove; the interview answer should too |

**Lines not to cross.**

- Describe the whole system as the project you worked on, in as much depth as you understand
  it. But do not describe the reference architecture as your design. The gates, the stage hook,
  the answer wall and the checker were there before you arrived, and the commit history says so.
  "I worked on a pipeline that..." is yours to say. "I designed the gates" is not.
- Do not quote a result you did not produce. The finished example's numbers belong to the
  reference project's own run. If you only studied it, say so.
- Do not round up a partial result. If your change moved two slides up and one down, say that.
  Page 06 gives 15 points for honest limits, and so does an interviewer.
- Do not hide that AI wrote most of the text in your agent file. The skill is deciding what it
  must say and checking that the model obeys it. Your `ai-usage.md` already records one place
  where you overruled the suggestion. That is the story to tell.

**One sentence per path**, to open with when asked "tell me about this project":

- Example only: "I studied a reference multi-agent pipeline that turns a course request into a
  reviewed package, and I can walk you through how its evidence proves a change worked."
- 5a: "I rebuilt the assessment agent of a reference pipeline from its spec, got it through the
  structural tests and the rule checker, and hand-verified that no answers leak to students."
- 5b: "I found where a reference pipeline loses detail between research and slides, changed one
  agent instruction, and measured the effect against a committed baseline and an AI reviewer."

## 2. Portfolio narrative

Write this the way you would describe a job, not a course. You worked on a system. Say what the
system does, say what you did on it, and give the numbers. Nobody describes their last role as
"an exercise", and this is not one either: the pipeline is real, the checks are real, and the
evidence you produced is yours.

**The voice.** Describe the whole system in the first person as the project you worked on: "I
worked on a pipeline that turns a course request into a reviewed package." Then name your part
with a different verb: "I rebuilt the assessment agent" or "I owned the fix for depth loss in the
deck stage." Understanding the system in full earns you the right to explain all of it, its gates,
its answer wall, its checker, and why each is there. It does not earn the verbs "designed" or
"built" for the parts that were there before you. Keep "worked on" for the system and "built",
"rebuilt", "traced", "changed" for your contribution, and the distinction takes care of itself.

**Five parts, one or two sentences each.**

| Part | What it answers | Where it comes from |
| --- | --- | --- |
| **The system** | What it does, for whom, and how it is structured | Page 02: the pipeline, the gates, the files between stages, the checks |
| **My part** | What you owned, in one sentence | Your `README.md`: the task and the two commit IDs |
| **How I did it** | The method, including the constraints you worked under | The brief: no hand edits, one change at a time, a committed baseline, a usage budget |
| **Evidence** | The numbers before and after, and what you checked by hand | `qa-report-before.md`, `qa-report-after.md`, `slide-scores.csv`, the hand-checked items |
| **Limits** | What the evidence does not prove, and what you would do next | The limits section of `report.md` and your reflection |

**Example, 5a.** Fill the brackets from your own files.

> I worked on Course Factory Lite, a pipeline of eight instruction-driven agents that turns a
> one-line course request into a syllabus, lecture decks, quizzes, labs and a QA report, with a
> human approving at three gates. Agents hand work to each other through files, every factual
> claim cites a source ID, and a rule checker plus an AI reviewer gate each stage.
>
> I owned the assessment agent: the one that writes each module's student quiz, the instructor
> answer key and the TA feedback pack, with a hard wall so nothing from the instructor side can
> reach a student. I wrote it from the spec as instructions to the model, under the rule that the
> agent, not I, had to produce every output file.
>
> I started from a failing baseline: [N] structural tests red and the checker reporting the three
> quiz files missing. It took [N] rounds of changing the instructions and rerunning the agent.
> After the last round, all 11 agent tests pass and the checker shows no blocking finding,
> including no answer leak. I hand-checked questions [a, b, c] and found [what you found].
>
> The checker enforces structure, not whether a question is well written, so [N] of the 7 items
> have not been read by a person. With another day I would [your reflection].

**Example, 5b.**

> I worked on Course Factory Lite, a pipeline of eight instruction-driven agents that turns a
> course request into a reviewed course package with three human approval gates. Each stage hands
> files to the next: research to syllabus to decks to assessments and labs to QA. The design
> keeps the writer and the reviewer apart, logs every human decision through a script, and runs
> free rule checks before the expensive AI review.
>
> I owned a quality problem in that hand-off chain: detail that the research stage captured was
> arriving at the slides as a name without an explanation. I traced the concept [X] through all
> four stages and found the drop at [stage], caused by [the rule or template gap]. I changed one
> thing in [agent or template], wrote down what I expected to change, reran the stage and the QA
> review, and scored ten concepts before and after against a baseline committed before the
> change.
>
> The concept's slides went from [n] to [m] on a four-point depth scale; [k] other concepts
> moved, [explain]. QA's verdict stayed [verdict] and none of its four numbers got worse, with the
> narration budget held at [words] against [budget].
>
> One run on one course does not show the change is reliable, and I scored the slides myself, not
> blind. Where QA and I disagreed, on [slide], I think [who] is right because [why]. Next I would
> [your reflection].

**If you studied the example only**, the same voice still works, with one honest change of verb:
"I studied Course Factory Lite, a pipeline that..." followed by the system described in full and
the reference run's before-and-after explained as a case you can teach. Do not fill in a "my
part" paragraph you do not have.

**What to link.**

- The repository, with a `README.md` on the first screen that says what the system is, what you
  owned, the two commit IDs, and where the evidence is. A reader should reach `submission/` in
  one click.
- The final commit, not the branch. Branches move; a commit ID is what you were graded on.
- The video. Unlisted is fine. Anyone with the link must be able to open it without a login.

**What to leave out.**

- The full agent file or the full course. Show the diff of what you changed and the report that
  measures it. A reader who wants more will open the repository.
- Screenshots of the terminal. Paste the finding lines as text so they can be read and searched.
- Anything from the instructor folder. The answer key stays behind the wall even in a portfolio.

## 3. Resume lines

A resume line is one sentence: what you did, with what, measured how. Each one must be backed by
a file in `submission/`. Four patterns, each with a weak version and a strong one.

**Pattern 1: built something against a specification.**

- Weak: "Built a multi-agent AI system using Claude."
- Strong: "Rebuilt one agent of an eight-agent course pipeline from its spec; passed 11 structural
  tests and a 60-rule checker, including answer-leak checks, and hand-verified the output."

**Pattern 2: diagnosed and fixed with a controlled change.**

- Weak: "Improved agent output quality."
- Strong: "Traced detail loss through a four-stage agent hand-off, changed one instruction in the
  deck-writing agent, and raised the target concept's depth score from 2 to 3 of 4 with no QA
  metric worse, against a baseline committed before the change."

**Pattern 3: evaluation discipline.**

- Weak: "Tested the system."
- Strong: "Ran a before-and-after evaluation on an AI pipeline: free rule checks after each edit,
  an LLM reviewer only after changes, and a hand check of sampled output; documented what the
  evidence did and did not prove."

**Pattern 4: working inside constraints.**

- Weak: "Used AI tools to speed up development."
- Strong: "Worked under a fixed model-usage budget and a no-hand-edit rule: measured usage on the
  first run, planned agent runs around it, and recorded one AI suggestion rejected and why."

**Rules for the line.**

- Lead with a verb that says what you did: rebuilt, traced, measured, verified. Not "worked on".
- Put one number in it, and make sure it is in your files. "11 tests" is in `qa-report-after.md`.
  "2 to 3 of 4" is in `slide-scores.csv`.
- Name the mechanism, not the brand. "Instruction-driven agents with human approval gates" tells
  a reader more than a model name.
- Do not claim the whole pipeline. "One agent of an eight-agent pipeline" is accurate and still
  impressive.
- If you studied the example only, the line is about understanding, not building: "Analysed a
  gated multi-agent content pipeline and its before-and-after QA evidence." Do not stretch it.

## 4. Interview questions

These are questions this project earns you. Each one comes with what a good answer contains, not
a model answer. Practise out loud. The second-level questions at the end are the ones an
interviewer asks after reading your `report.md`.

### System design

1. **Why does the pipeline separate the agents that write content from the one that reviews it?**
   A good answer: an author that reviews itself has every reason to pass; the QA reviewer writes
   findings with an owner and never edits a file. Bonus: the same separation keeps the answer key
   out of the TA agent's reach.

2. **A human approves each gate by typing "yes". Why is that logged by a script and not by the
   model?**
   A good answer: the script checks that a gate is pending and that the reply is not hedged, and
   writes the log verbatim. The model judges tone but cannot approve on its own, and nothing in a
   file or a subagent report counts as approval. Bonus: what the script cannot prove, which is
   that the session judged the reply correctly.

3. **What does the stage-order hook protect against, and what does it not protect against?**
   A good answer: it blocks an agent writing to a later stage before its gate is approved, and it
   blocks any write to `APPROVALS.md` except through the script. It does not protect against the
   main session, which has a shell and could write around it. It is a guardrail against mistakes,
   not against an adversary.

4. **Why do agents communicate through files instead of messages?**
   A good answer: every hand-off is something you can open, diff and replay from Git. A file is
   the contract between stages, and `STATUS.md` is the memory that stops a stage running twice.

5. **Which checks are rules and which are judgment, and why are they split?**
   A good answer: the checker enforces mechanical rules at no token cost, such as files present,
   quiz and key matching, no answer leaks, time budgets adding up, citations resolving. The QA
   agent handles what a script cannot see, such as whether a worked example is sound. Running the
   checker first means the expensive reviewer only sees packages that already pass the cheap rules.

6. **Why does every factual claim in the deck cite a source-pack ID?**
   A good answer: so a claim can be traced to where it came from and checked, and so the QA
   reviewer can sample claims and flag any that do not match their source. It is grounding, the
   same idea as citations in a retrieval system.

### Evaluation and evidence

7. **Your before-and-after shows an improvement. Why should I believe it?**
   A good answer: the before was committed before any change, the same checks ran on the same
   course, and the change was one thing so the effect can be attributed. Then the honest part:
   one run, one course, and AI output varies between runs, so a small movement in one number may
   be chance.

8. **How did you handle randomness in the model's output?**
   A good answer for 5b: ran QA once on the unchanged course to see how much the numbers move on
   their own, or, if you could not afford that, said so and treated small changes as unproven.
   A weak answer: ignored it.

9. **In 5b you scored the slides yourself, before and after, knowing what you had changed. What is
   wrong with that?**
   A good answer: it is not blind, and it is one reader. That is why the submission asks where
   your scores and the QA reviewer disagree, and who you think is right. A strong answer names a
   slide where you disagreed with QA and explains why.

10. **The checker passed but the QA reviewer failed the package. How can both be right?**
    A good answer: the checker tests rules and QA tests meaning. In the reference project's own
    first run, every rule passed and QA still found a quiz question whose stated requirement did
    not force the answer the key wanted. Rules cannot see that.

11. **An agent's own report said it wrote seven quiz items. How would you check?**
    A good answer: count the file. The project's limits table records a case where the
    self-reported count differed from the file. Self-reports are a starting point, never evidence.

12. **What does your evidence not prove?**
    A good answer lists at least three: a second topic, more than one module, reliability across
    runs, that the lab steps actually work since none was executed, and the business outcome,
    since no cohort has used it.

### Working with AI tools

13. **Tell me about a suggestion from the AI that you did not take.**
    A good answer comes straight from `ai-usage.md`: what it proposed, why you rejected it, what
    you did instead, and how you know your version was better. If the answer is "I took all of
    them", the interviewer will conclude you were not checking.

14. **Your agent run failed, or the checker came back with a blocking finding. What did you do?**
    A good answer: read the finding code, found the rule in the checker, changed the agent's
    instructions and reran. Never edited the output by hand. Bonus: how many rounds it took, and
    what you changed in each.

15. **Every agent run costs tokens. How did you decide when to run one?**
    A good answer: ran the free checks after every edit, ran an agent only after a change that the
    free checks could not evaluate, and measured usage on the first run to plan the rest.

16. **When would you stop and ask a person rather than continue?**
    A good answer, from the project's own rules: when a gate is pending, when a reply is
    ambiguous, when three fix rounds have not cleared a blocking finding, and when a hook blocks a
    write you think is correct. Working around a guardrail is never the answer.

17. **What would you do with one more day?**
    This is the reflection you submitted. Pick one concrete thing, say why it is next, and say
    what it would prove. "Run the same change on a second topic" is a better answer than "improve
    the agents".

### Follow-up questions to expect

An interviewer who has read your `report.md` will go one level deeper. Prepare for these:

- "You changed the deck writer. How do you know the loss did not happen earlier, in the syllabus?"
  Your trace table answers this, or shows that it cannot.
- "You said the change added depth. How many words did it add, and what did you cut?" The
  narration budget is tight, so depth has a cost. Know the trade you made.
- "Your three hand-checked questions were fine. What about the other four?" Say that you sampled,
  and what a full check would need.
- "Would this work for a two-module course?" The honest answer is that nobody has tested it.
- "If you had to make this production-ready, what is first?" See section 5.

## 5. From this exercise to real work

The exercise keeps the habits that matter and drops the parts that take months. Know which is
which, and say so before the interviewer does. "I know this is a reference build, and here is
what production would add" is a stronger position than being asked.

| Area | In this exercise | In production |
| --- | --- | --- |
| **Runtime** | Agents are instruction files run inside Claude Code on a subscription | Code calling a model API, with retries, timeouts, concurrency, streaming and per-token cost |
| **Evaluation** | One course, one before-and-after, your own scores, one LLM reviewer | An evaluation set of tens to hundreds of cases with reference answers, regression runs in CI, and variance measured before a change is called real |
| **Reliability** | Run-to-run variation is a limit to report | Run-to-run variation is a defect to engineer around: output schemas, validation, prompt versioning, fallbacks |
| **Security** | A hook blocks out-of-order writes; the main session could bypass it | Sandboxing, least privilege, audit logs, input and output filtering, and the assumption that prompt injection will be attempted |
| **Scale** | One topic, one module, one successful run | Messy real inputs, many users at once, long-running jobs, budgets and alerts |
| **Users** | You are both the developer and the approver | Real customers whose time costs more than yours, and whose approval flow has to fit tools they already use |
| **Delivery** | A `submission/` folder and a video | Deployment, monitoring, on-call, a feedback loop with the customer, and regression checks on every model upgrade |

**What carries over unchanged.** Measure before you change. Separate rules from judgment and run
the cheap check first. Keep the writer and the reviewer apart. Log human decisions with
deterministic code, never with the model. Write down what the evidence does not prove. The
limits table on Page 02, section 6, is what a real hand-over document looks like, and it is the
part of this project most worth copying into your own work.

**"What would you do first to make this production-ready?"** Pick one and know why it is first:

- An evaluation set: a second topic and a two-module course, so a change can be tested on more
  than the one course it was tuned on.
- Variance: run QA several times on an unchanged course and report the spread, so that a change
  smaller than the spread is not called an improvement.
- The labs: none of the lab steps has ever been executed. Running them is the cheapest way to
  find out whether the course works.
- The hook: it stops mistakes, not attackers. A production version needs the writer to have no
  path around it.

**The reflection you already wrote.** The submission asks what you would do with one more day.
That answer, kept concrete, is the end of your interview story. Make it the same thing you would
say here.
