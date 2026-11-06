# 07 Portfolio and interview

This page turns what you did on Pages 04 to 06 into material you can show a hiring manager and
defend in an interview. It assumes you have a `submission/` folder, or that you studied the
[finished example](../06-evaluation-testing-evidence/sample-submission/README.md) instead.
Sections 1 and 4 are written. Sections 2, 3 and 5 follow.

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

- Do not describe the reference architecture as your design. The gates, the stage hook, the
  answer wall and the checker were there before you arrived. One question about why a design
  choice was made will show whether you built it or read it.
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

_To be written._ A five-part structure (problem, constraints, what you did, evidence, limits) with
a fill-in template for 5a and for 5b, what to link, and what to leave out.

## 3. Resume lines

_To be written._ Three or four bullet patterns, each with a weak version and a strong version
drawn from the tasks.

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

_To be written._ What the exercise simplifies compared with building agents in production, and
how to say so before the interviewer does.
