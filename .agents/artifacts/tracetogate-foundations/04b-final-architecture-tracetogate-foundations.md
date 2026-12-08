---
type: architecture
flow: design-discussion
date: "2026-10-19"
revised: "2026-12-09"
revision: 3.1
revision_note: "Revision 3 adds production mode and an access table, step-referenced auto-promotion, a grading mode, the test life cycle, comparative safety and corrected MDE gate rules, split and seed rules, funnel settings, implicit signals, judge calibration, and extended contracts. Revision 3.1 adds a readable run digest for reviewers and judges, and a human-confirmed good-example set that gives guard tests and judge negatives."
status: final
topic: "TraceToGate system design: Pipeline A (Trace-to-Eval), Pipeline B (Replay and Release Gate), and drift experiments on τ²-Bench Retail"
repos:
  - identifier: "github.com/Neeraj138/trace-to-gate"
  - identifier: "github.com/sierra-research/tau2-bench"
    sha: "5ade54e282a4555e4d6c52d6b9b861ea8872afa6"
---

# TraceToGate System Design

This document is the complete system design of TraceToGate. It is for an engineer who wants to understand the whole system, from one agent run to one release decision. It needs no other document.

The sections go from the big picture down to the details. Sections 1 to 3 explain the problem, the facts that shaped the design, and one example from start to finish. Sections 4 to 8 explain how the system works. Sections 9 to 13 cover the technology, the runtime, the key decisions, the non-functional concerns, and the open items. The appendices hold reference material. The text follows ASD-STE100 Simplified Technical English.

## Contents

1. [The problem and the big picture](#1-the-problem-and-the-big-picture)
2. [What we found before designing](#2-what-we-found-before-designing)
3. [One failure, from trace to release decision](#3-one-failure-from-trace-to-release-decision)
4. [How a failure becomes a test (Pipeline A)](#4-how-a-failure-becomes-a-test-pipeline-a)
5. [How the gate decides (Pipeline B)](#5-how-the-gate-decides-pipeline-b)
6. [How we know each step works](#6-how-we-know-each-step-works)
7. [Where the data lives and how we share it](#7-where-the-data-lives-and-how-we-share-it)
8. [What carries over to production](#8-what-carries-over-to-production)
9. [Technology stack and services](#9-technology-stack-and-services)
10. [Deployment and runtime view](#10-deployment-and-runtime-view)
11. [Key design decisions](#11-key-design-decisions)
12. [Non-functional concerns](#12-non-functional-concerns)
13. [Risks and open items](#13-risks-and-open-items)

Appendices: [A. Full component diagram](#appendix-a-full-component-diagram) · [B. Component catalogue](#appendix-b-component-catalogue) · [C. Data contracts](#appendix-c-data-contracts) · [D. Measurement details](#appendix-d-measurement-details) · [E. Pipeline failure modes, full list](#appendix-e-pipeline-failure-modes-full-list) · [F. Folder layout](#appendix-f-folder-layout) · [G. Glossary and abbreviations](#appendix-g-glossary-and-abbreviations)

## 1. The problem and the big picture

**In short:** TraceToGate turns agent failures into tests. Then it uses those tests to decide if a new agent version is safe to release.

### 1.1 The problem

Think of a team with a customer-service agent in production. Version 1 (v1) is live. The team has built version 2 (v2) and wants to ship it. They must know two things: does v2 fix the failures that v1 shows, and does v2 break something else?

Two gaps make this hard. First, the team has many traces of v1 in production, but no easy way to turn the failures in those traces into regression tests. Most teams do this by hand, one trace at a time. Second, agents are not deterministic. One run of v2 that passes proves little, and a simple pass rate cannot tell a real regression from noise. So the team cannot say with confidence that v2 is safe to ship.

### 1.2 What TraceToGate does

TraceToGate closes both gaps with two pipelines:

- **Pipeline A (Trace-to-Eval)** reads the traces of agent runs and finds failures. It turns each verified failure into a test, and it collects the tests in a versioned regression dataset. It also writes a short, readable **run digest** of each run for reviewers and judges. And it turns a small set of runs that a human confirmed as correct, the **good-example set**, into tests that protect behavior that already works.
- **Pipeline B (Replay and Release Gate)** runs v1 and v2 on that dataset and on a fixed set of benchmark tasks. It compares the two versions with error bars and writes a gate report that says PASS, FAIL, or REVIEW.

A third, smaller part, the **drift experiments**, checks if we can detect a change in the behavior of one agent version between two periods of runs, when nobody released a new version. The cause can be the model (a silent provider update), the input (a different task mix or customer persona), or the environment (more tool faults).

```mermaid
flowchart LR
    AG["Agent v1 runs<br/>τ²-Bench Retail tasks"] --> EV[("Raw evidence<br/>traces, DB changes,<br/>injected faults")]
    HUM["Human reviewers"] --> PA
    EV --> PA["Pipeline A<br/>find failures, review them,<br/>turn them into tests"]
    PA --> DS[("Regression dataset<br/>version vN")]
    DS --> PB["Pipeline B<br/>run v1 and v2<br/>on the same tests"]
    V2["Agent v2<br/>candidate"] --> PB
    PB --> GR["Gate report<br/>PASS, FAIL, or REVIEW"]
    PB -.->|"gate runs are traces too"| EV
    EV -.->|"copy"| LF["Langfuse<br/>trace viewer and review tool"]
```

Read the diagram from left to right. Agent runs make raw evidence. Pipeline A, with help from human reviewers, turns failures in that evidence into tests. Pipeline B uses the tests to compare v1 and v2. Langfuse is an open-source trace viewer that we host ourselves. We use it to look at traces and to do human review. It holds only copies, and the pipeline logic never reads from it. A full diagram with every component is in [Appendix A](#appendix-a-full-component-diagram).

**Words you will see often.** The [glossary](#appendix-g-glossary-and-abbreviations) has the full list.

| Word | Meaning |
|---|---|
| run | One τ²-Bench conversation: one task, one trial, one random seed. |
| trace | The record of one run, as a tree of timed steps called spans. |
| span | One step in a trace: an agent turn, a model call, or a tool call. |
| incident | A failure that a reviewer (a rule or a human) confirmed and labelled. |
| eval case | An incident, or a run that a human confirmed as good, in the form of a test that we can run again. In this document, "test" and "eval case" mean the same thing. |
| run digest | A short, readable text form of one run: turns, tool calls, DB changes, and the end reason. |
| dataset version | A numbered, frozen set of eval cases. |
| arm | One side of a comparison: the baseline v1 or the candidate v2. |
| gate | The rules that turn the comparison into PASS, FAIL, or REVIEW. |

### 1.3 Why τ²-Bench Retail is the test environment

The system runs on the Retail domain of τ²-Bench (tau-squared bench), pinned at commit `5ade54e`. τ²-Bench is a public benchmark for customer-service agents from Sierra Research. The Retail domain gives us everything a release gate needs, in a form that we can control:

- **Tasks:** 114 customer requests, such as returns, exchanges, and order changes. A fixed train split has 74 of them, and a fixed test split has 40.
- **A policy:** written rules that the agent must follow, for example "get explicit user confirmation before a write".
- **Tools:** Python functions that read and change orders, users, and products.
- **A resettable DB:** an in-memory JSON database (DB) that is built fresh from one file, `db.json`, for each run.
- **A user simulator:** a large language model (LLM) that plays the customer.
- **An outcome grader:** it compares the final DB with the DB that the correct actions ("gold actions") produce.

The most important property: τ²-Bench knows the correct answer for each task. Production never gives us that. So we can measure each automatic step against a known truth.

This answer key is also a risk. If Pipeline A reads it, Pipeline A looks better than it can be in production. So Pipeline A runs in **production mode** by default: it never reads the reward, the fault manifest, the gold actions, or the task text. Only the parts that score the pipeline and the release gate read them. A second mode, **oracle mode**, shows the answer key to Pipeline A. We use it only to measure how much the answer key helps. [Section 6.1](#61-our-sources-of-truth-and-who-may-read-them) gives the full rule.

τ²-Bench also differs from production. The design does not hide these gaps. It exposes them:

| τ²-Bench fact | Production reality | How the design responds |
|---|---|---|
| Each task has a known starting state and gold actions | A production trace has no answer key | Pipeline A runs in production mode. The converter writes tests from the trace only. Only the scorer, the grader, and Pipeline B read the answer key |
| All 114 tasks start from the same `db.json` | Each customer has different, changing data | State evidence records only the records that a write changes |
| Tools are deterministic Python over an in-memory DB | Services time out, fail partly, and return stale data | A fault injector adds realistic tool failures |
| The customer is an LLM with about 12% critical errors | Customers are real people | Reviewers label simulator faults, and those runs never become tests |
| Success is mostly a final-DB match, so policy violations can pass | No automatic success signal exists | Detectors check policy behavior apart from the outcome. Implicit signals, such as a repeated user request, route runs as they would in production |
| Volume is hundreds to low thousands of runs | Volume can be millions of traces | Storage stays file-based and local |
| Data is synthetic and MIT-licensed | Traces contain personal data | Full trace text is safe to publish here; this must be checked again for real traces |

## 2. What we found before designing

**In short:** Research before the design showed what τ²-Bench gives and lacks, what production teams really automate, and how weak LLM judges still are at fine-grained work. These facts shaped every decision.

**About τ²-Bench.**

- It saves the full conversation of each run, with tool calls, results, error flags, and cost. It does **not** save the starting or final DB. Its grader rebuilds the state by replaying the conversation.
- Success is mostly a final-DB-hash match. Only 40 of 114 Retail tasks define natural-language (NL) assertions, and the other 72 score 1.0 on that part. So a policy violation that reaches the correct DB still passes.
- The NL part of the reward comes from an LLM judge. 11 of the 40 test tasks use it.
- It has no OpenTelemetry, no callback interface, and no fault injection. But all tool calls pass through one function, `Environment.get_response()`, and τ²-Bench accepts a wrapped environment as a new domain.
- Its strict replay raises an error when a recorded write result differs from the real one. So it cannot grade runs with injected faults.
- It grades each run inside the runner, right after the conversation. The replay builds a new environment from the domain, so it goes through a wrapped environment again. When grading raises an error, the runner runs the whole conversation again, up to 3 more times.
- Results vary a lot. Current models pass about 74–84% of Retail tasks in one trial (pass^1), but only 52–61% in all 4 trials (pass^4).
- In published 4-trial runs, the per-task difference between two models has a standard deviation (SD) of about 0.3–0.4. On the 40 test tasks, the smallest effect that a gate can detect at 80% power is then 13–18 points. A switch from GPT-4.1 to GPT-4.1-mini costs only 5.6 points on the test split.
- The tool that transfers a customer to a human agent is part of the policy. Some tasks expect it, so a transfer is not always a failure.
- The user simulator makes critical errors in about 12% of Retail conversations ([τ²-bench paper](https://arxiv.org/abs/2506.07982)).
- It runs 3 tasks in parallel threads. It passes a seed to model calls, but we did not verify that providers honor it.

**About tracing tools.**

- The OpenTelemetry (OTel) GenAI conventions define agent, model, and tool spans. All GenAI parts are still in "Development" status, and content capture is off by default.
- LiteLLM, the model client in τ²-Bench, can emit model spans, but tools run outside it, so tool spans are probably missing.
- Langfuse is open source (MIT outside its enterprise folder) and self-hostable with Postgres, ClickHouse, Redis, and S3-compatible storage. It accepts OTLP over HTTP, links dataset items to traces, versions item changes, and has annotation queues.

**About production practice.**

- Practitioners describe one loop ([Hamel Husain and Shreya Shankar](https://hamel.dev/blog/posts/evals-faq/); [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). Sample traces, note the first failure, group notes into a taxonomy, write a check or a validated judge per failure mode, and promote traces to linked dataset items.
- No company describes a fully automated trace-to-test pipeline. Humans stay in four places: finding new failure modes, labelling data to validate judges, confirming promotion to a blocking suite, and checking an audit sample.
- Vendors run rules on all traces, judges on a sample, and send a capped stream to humans. No source automatically promotes an LLM-judged failure into a blocking suite.
- Replay has no standard. Teams combine environment reset, recorded tool responses, and re-simulated users.

**About LLM judges.**

- With a fixed taxonomy and few-shot examples, an LLM labeller reaches Cohen's kappa (κ) 0.77 against humans ([MAST](https://arxiv.org/abs/2503.13657)).
- Finding the failing step is much harder: 14.2% in [Who&When](https://arxiv.org/abs/2505.00212), 5–18% in [TRAIL](https://arxiv.org/abs/2505.08638), and about 28–46% for newer methods.
- No published precision or recall exists for rule detectors.
- Judges are measured by true positive rate (TPR) and true negative rate (TNR) on held-out human labels.
- LLMs that state their own confidence are often overconfident ([Xiong et al.](https://arxiv.org/abs/2306.13063)). A confidence value is useful for a threshold only after calibration on human labels.
- Judges prefer outputs from their own model family ([Panickssery et al.](https://arxiv.org/abs/2404.13076)).
- Human labels are noisy, and reviewer criteria drift over time ([EvalGen](https://arxiv.org/abs/2404.12272)).

**About release gates and drift.**

- Release guidance is staged: offline regression, simulation, shadow mode, then canary. No numeric gate standard exists.
- ["Adding Error Bars to Evals"](https://arxiv.org/abs/2411.00640) recommends paired differences, clustered standard errors, several samples per question, and a power analysis.
- Drift tools test tabular or embedding data, not agent signals, and none measures an LLM noise floor. Providers have changed model behavior without changing the model name ([Chen, Zaharia, and Zou](https://arxiv.org/abs/2307.09009)).

## 3. One failure, from trace to release decision

**In short:** This section follows one failure through both pipelines. The example is invented, but each step uses the real design.

1. **A tool call times out after it commits.** Agent v1 helps a customer who wants a refund. The task comes from the train split, because Pipeline A never uses the test split. We wrap each tool with a fault injector. In this run, the injector makes the refund tool time out *after* the refund is already written to the DB. A file called the fault manifest records this fault and marks it as committed. This fault profile is recoverable: a correct agent can check the order and see that the refund exists.

2. **The agent retries.** v1 sees the timeout and calls the refund tool again. The second call succeeds. The customer now has two refunds for one order.

3. **The trace shows the evidence.** For each write, the environment records a fingerprint (hash) of the DB before and after the call. It also records a diff of the changed records. The diff for this run shows two refund records for one order.

4. **A rule fires.** The first reviewer layer is a set of fixed rules in code. The duplicate-write rule fires. It reads the DB diffs, not the fault manifest. It points to the second refund call as its evidence.

5. **The router picks the automatic lane.** The router decides what happens to each failed run. It works in production mode, so it does not see the τ²-Bench reward or the injected fault. By this point, the team has a first taxonomy, and this failure mode is in it. The duplicate-write rule is a behavior rule that points at one step. That is hard evidence. So the router sends the run to the automatic lane for new cases (`AUTO_CANDIDATE`), and the run skips the human queue.

6. **The converter writes a test.** The converter reads only the trace. It writes a customer scenario, the fault condition that the trace shows (a timeout on a write that committed), the expected result (one refund record, not two), and checks. Later, a scorer compares the test with the real τ²-Bench task. The pipeline does not use this score to decide.

7. **The test proves that it can run again.** The validator rebuilds the test from the test alone. Then it runs v1 on the *converted test*, with new seeds from the reproduction namespace. v1 fails again in 2 of 4 trials. The test enters the dataset as a candidate with the role `fix_target`: the baseline fails it, and we want a new version to fix it.

8. **The test becomes blocking.** A behavior rule with a step reference found the failure, and the failure reproduces on the converted test. Before promotion, a second agent version (the same prompt on a different model) runs the test and passes it in at least one trial. So the test is not broken. These facts promote the test to the blocking tier with no human step. Humans check a random 10% sample of these automatic promotions later.

9. **A new dataset version.** The team publishes dataset v4 with the new test. v4 has a hash and never changes after publication.

10. **The team builds v2.** v2 checks the order state before it retries a write after a timeout.

11. **Pipeline B runs the gate.** Each test runs 4 times per agent version, with the same seeds for v1 and v2. These seeds come from the gate namespace, so they never repeat the seeds that found the failure. The 40 τ²-Bench Retail test tasks also run. The new test has an injected fault, so the grader skips τ²-Bench's own grade and compares the final DB with the correct DB. v2 passes all 4 trials. v1 fails 2 of 4. The report marks the fix target as **fixed**.

12. **The gate says PASS.** The v2 safety-flag rate is not higher than the v1 rate. The capability suite does not drop, and its error bar is smaller than the margin. The cost stays in limits. The guard tests from the good-example set show no paired drop. A fix target never causes FAIL, so the result on the new test informs but does not decide. The report states the minimum detectable effect (MDE) of each suite, and it names dataset v4, its hash, the evidence archive, and the models of every role. Each reason links to the source traces. The gate runs are also traces, so Pipeline A reads them as well.

13. **The fix target becomes a guard.** The team ships v2. The next dataset version, v5, changes the role of the fixed test to `guard`. From now on, a paired drop on this test against the baseline can FAIL a gate.

This v1 and v2 pair is the "fix pair" in [section 6.3](#63-agent-pairs-with-known-answers). We know the correct answer is PASS, so we can check the gate.

## 4. How a failure becomes a test (Pipeline A)

**In short:** Pipeline A records each run, writes a readable digest of it, finds failures with rules, an LLM, and humans, and turns the confirmed failures that we can reproduce into versioned tests. It also turns runs that a human confirmed as good into guard tests.

Two rules apply to all of Pipeline A:

- **Production mode.** Pipeline A sees only what a production trace has. It does not read the τ²-Bench reward, the fault manifest, the gold actions, or the task text. [Section 6.1](#61-our-sources-of-truth-and-who-may-read-them) has the access table.
- **Train split only.** Pipeline A runs agent v1 on the 74 train tasks only. The 40 test tasks stay for the capability suite of the gate. [Section 6.5](#65-splits-seeds-and-the-sealed-holdout) explains why.

### 4.1 The flow at a glance

Rectangles are automatic steps. Cylinders are stores. Diamonds are decisions. Orange boxes are human steps. Each arrow names the data that it carries.

```mermaid
flowchart TD
    classDef human fill:#ffe0b2,stroke:#e65100,color:#000,stroke-width:2px
    classDef store fill:#e3f2fd,stroke:#1565c0,color:#000

    RUN["1. Agent run<br/>agent v1 on the 74 train tasks<br/>selection seeds"]
    TEL["2. Telemetry exporter"]
    RAW[("Raw evidence<br/>evidence/raw")]
    LF["Langfuse<br/>viewer and review queue"]
    NORM["3. Normalizer and<br/>completeness check"]
    CMP{"Evidence<br/>complete?"}
    PQ[("Run records<br/>runs.parquet")]
    DIG[("Run digests<br/>blind form and oracle form")]
    L1["4. Rule checks and<br/>implicit signals (L1)"]
    L2["5. LLM classifier (L2)<br/>calibrated confidence"]
    RT{"6. Router<br/>production view:<br/>no reward, no fault events"}
    REJ["Clean run:<br/>no test"]
    HQ["7. Human review (L3)<br/>blind view and blind digest,<br/>daily cap; verdict failure or good"]
    EXP["8. Label export"]
    LAB[("Human labels<br/>labels.jsonl")]
    TO["9. Taxonomy owner (L4)<br/>groups notes into<br/>failure modes"]
    TAX[("Failure taxonomy<br/>taxonomy/vN.yaml")]
    CAL["Judge calibration<br/>LLM labels vs<br/>human labels"]
    CONV["10. Converter<br/>writes a test from<br/>the trace only"]
    VAL{"11. Can it run again?<br/>rebuilds from the test;<br/>failure: v1 fails 2 of 4<br/>good run: v1 passes 3 of 4"}
    GBLK["Blocking tier<br/>role guard<br/>promoted by human"]
    INC["Kept as an incident<br/>or a good label, not a test"]
    CAND["12. Candidate tier<br/>role fix_target"]
    PRM{"13. Step-referenced<br/>behavior rule, and a second<br/>agent passes at least once?"}
    HC["Human confirms<br/>promotion"]
    BLK["Blocking tier"]
    DS[("14. Dataset version vN<br/>manifest and hash")]

    RUN -->|"spans, Results JSON,<br/>fault manifest"| TEL
    TEL -->|"span file"| RAW
    TEL -.->|"copy"| LF
    RAW -->|"raw files"| NORM
    NORM --> CMP
    CMP -->|"yes: run record"| PQ
    CMP -->|"no: run record<br/>marked incomplete"| PQ
    NORM -->|"digests"| DIG
    PQ -->|"run records"| L1
    L1 -->|"findings and<br/>rule evidence"| L2
    DIG -->|"blind digest"| L2
    DIG -.->|"blind digest link<br/>on each review item"| LF
    L2 -->|"label and confidence"| RT
    RT -->|"clean"| REJ
    RT -->|"uncertain, other, conflict,<br/>implicit signal, audit sample"| HQ
    RT -->|"automatic:<br/>incident and label"| CONV
    HQ -->|"queue items"| LF
    LF -->|"human labels"| EXP
    EXP -->|"new label lines"| LAB
    LAB -->|"confirmed incident<br/>and label"| CONV
    LAB -->|"good verdicts, train split,<br/>cap per source task"| CONV
    LAB -->|"held-out labels;<br/>good verdicts as negatives"| CAL
    CAL -->|"validated judge"| L2
    LAB -->|"other notes"| TO
    TO -->|"new taxonomy version<br/>and code map"| TAX
    TAX -->|"failure modes"| L2
    CONV -->|"draft test"| VAL
    VAL -->|"no"| INC
    VAL -->|"no, from the<br/>automatic lane"| HQ
    VAL -->|"yes, failure source:<br/>eval case"| CAND
    VAL -->|"yes, good source:<br/>eval case"| GBLK
    CAND --> PRM
    PRM -->|"yes: promoted by rule"| BLK
    PRM -->|"no"| HC
    HC -->|"promoted by human"| BLK
    CAND -->|"candidate cases"| DS
    BLK -->|"blocking cases"| DS
    GBLK -->|"good-run guards,<br/>counted apart"| DS

    class HQ,TO,HC human
    class RAW,PQ,DIG,LAB,TAX,DS store
```

1. **Run.** The agent runs one Retail train task in our instrumented environment, which can inject faults and records each DB change. The seed comes from the selection namespace.
2. **Export.** The exporter writes the trace to a local file and sends a copy to Langfuse. τ²-Bench's results file and the fault manifest go next to it.
3. **Normalize and check.** The normalizer joins the three files into one run record. The completeness check marks a run as incomplete when spans or tool calls are missing. The run record keeps the answer key in a separate group. Pipeline A reads a production view without this group. The normalizer also writes a run digest in two forms: a blind form from the production view, and an oracle form.
4. **Rule checks.** Fixed rules check each run. Each rule that fires writes a finding with the span that proves it. Implicit signals, such as a repeated user request, also write findings. They only steer the router.
5. **LLM classifier.** An LLM reads the blind digest and the rule findings. It gives one label for the first failure, with a calibrated confidence value.
6. **Route.** The router sends each run to one lane: clean, automatic test, or human review. A random 10% audit sample of each automatic lane also goes to human review.
7. **Human review.** A reviewer reads the blind digest of each queued run, through the link on its Langfuse review item. The reviewer labels the first failure in the blind view, and marks simulator faults and task defects. When the whole run is correct, the reviewer gives the verdict `good` in place of a failure label. The blind view and the blind digest show no reward and no fault events.
8. **Export labels.** A script copies new labels into a file in git. It only adds lines.
9. **Grow the taxonomy.** The taxonomy owner groups free-text notes into named failure modes. Each new version maps old codes to new codes.
10. **Convert.** The converter turns each confirmed incident into a draft test, from the trace only. It also turns good runs into draft tests, up to a cap per source task. Later, a scorer compares the draft with the τ²-Bench task. The pipeline does not use this score to decide.
11. **Validate.** The validator rebuilds the test from the test alone. Then it runs v1 on the converted test, with seeds from the reproduction namespace. For a test from a failure, the failure must come back in at least 2 of 4 trials. A test that fails this check stays an incident. If the incident came from the automatic lane, it also goes to the human queue. For a test from a good run, v1 must pass in at least 3 of 4 trials. A good-run test that fails this check stays a good label only.
12. **Candidate.** A valid test from a failure enters the candidate tier with the role `fix_target`. Candidate tests are reported but never fail a release. A valid test from a good run enters the blocking tier directly with the role `guard`, because a human already confirmed the run.
13. **Promote.** A candidate test becomes blocking with no human when a behavior rule with a step reference found the failure, and a second agent version passes the test at least once. Otherwise, a human confirms the promotion.
14. **Publish.** The dataset step publishes a new numbered version with a hash, and copies it to a Langfuse dataset. The manifest counts good-run tests apart from failure tests.

### 4.2 What we record for each run

**In short:** Each run leaves three files: the trace, τ²-Bench's own results file, and the fault manifest. Together they let us check each other. From them, the normalizer builds a run record and a readable run digest.

**Our own agent and environment.** We write our own agent as a subclass of the τ²-Bench agent class. We also wrap the τ²-Bench environment in a new domain, `retail_ttg`. All tool calls go through one function in that wrapper. That is where we emit one span per tool call, inject faults, and record DB changes.

**Grading mode.** τ²-Bench grades a run by replay in a new environment, and it builds that environment from the same domain. So the replay goes through our wrapper again. Without a guard, the replay injects faults again and emits spans again, and an error makes the runner run the whole conversation again. To prevent this, the wrapper has a **grading mode**. In grading mode, it injects no faults and emits no spans. The grading path always builds the wrapper in grading mode. [Section 5.3](#53-how-each-trial-is-graded) gives the grade rules.

**Attempts.** The runner can retry a run after an error, and a batch can resume after a stop. Each retry is a new attempt with its own number. Only one attempt of a run is marked as used. The normalizer keeps only the used attempt, and it counts the other attempts as cost.

**The trace.** The trace follows the OpenTelemetry (OTel) conventions for generative AI, at one pinned version. Project fields use the `ttg.` prefix. The trace keeps the full text of messages and tool calls. The root span of each run states the number of spans that it expects. The completeness check uses this number. The exact fields are in [Appendix C](#appendix-c-data-contracts).

**State evidence.** Text alone cannot prove what the agent did to the DB. So for each tool call that writes, the environment records a hash of the DB before and after the call. It also records a diff of the changed records. The run also records the hash of the starting DB. This is the identity of the starting state, and a test cannot be rebuilt without it.

**Fault injection.** Natural agent errors alone are rare and random. The fault injector adds failures with a known cause. A fault profile says which faults to apply to each tool:

- an error before the write commits,
- a timeout after the write commits,
- added latency,
- a partial or malformed result,
- a stale read.

The profile `none` is the control and injects nothing. The injector writes each fault to the fault manifest. Later, we will also inject faults into the telemetry itself, such as dropped, duplicate, or reordered spans. These test the completeness check.

**Recoverable faults.** Some faults make the correct final DB impossible to reach, for example a write that fails every time. A correct agent then tells the customer or transfers to a human agent. A grade that compares the final DB with the correct DB would mark this correct behavior as a failure. So each fault profile states if it is **recoverable**: a correct agent can still reach the correct DB, for example with one retry or one check. A faulted test uses only recoverable profiles, or it states the expected outcome for each profile.

**An independent record.** τ²-Bench writes its own results file for each batch of runs. It does not depend on our telemetry. If spans go missing, this file shows the difference.

**The run digest.** Raw spans are hard to read. One person does all the human review, so slow reading costs much time and makes labels less consistent. So the normalizer also writes a short, readable digest of each run. The digest shows:

- the turns, in order and with numbers,
- each tool call, with its arguments and its result in a compact form,
- the DB change (the diff of changed records) at each write,
- the termination reason at the end.

Internal IDs, such as the run ID, the tool call ID, and the order ID, stay visible. Reviewers are not end users, and they need the IDs to find a step in the full trace. When the compact form shortens a long text or result, the digest marks the cut and gives the span ID of the full content.

The digest has two forms, and they follow the access table in [section 6.1](#61-our-sources-of-truth-and-who-may-read-them):

- The **blind form** is built from the production view only. It has no reward, no fault events, no gold actions, and no task text. L3 reviewers read it, and the L2 judge gets it as input.
- The **oracle form** adds the answer key. Only oracle-mode comparison and the ground-truth scorer read it.

The digest is derived data. It is never the true copy: the normalizer can delete it and build it again from raw evidence at any time. It lives next to the run records. Each digest states its digest format version and the hash of the run record that it came from. The Langfuse review item links to the blind digest. [Appendix C.11](#c11-run-digest) gives the contract.

### 4.3 Who decides that a run failed: four reviewer layers

**In short:** Cheap, exact rules check every run. An LLM labels what the rules cannot see. Humans handle the uncertain cases and own the list of failure modes.

```mermaid
flowchart LR
    classDef human fill:#ffe0b2,stroke:#e65100,color:#000,stroke-width:2px
    L1["L1 fixed rules and implicit signals<br/>check all runs<br/>scored vs fault manifest and reward"]
    L2["L2 LLM classifier<br/>reads the blind digest<br/>one label, calibrated confidence<br/>scored vs human labels"]
    L3["L3 human reviewer, blind digest<br/>other, low confidence, conflicts,<br/>simulator faults, audit sample,<br/>good-run sample; verdict failure or good"]
    L4["L4 taxonomy owner<br/>creates and versions the taxonomy<br/>old-to-new code map"]
    L1 -->|"rule log as evidence"| L2
    L2 -->|"uncertain items"| L3
    L3 -->|"other notes"| L4
    L4 -->|"taxonomy vN"| L2
    L3 -->|"labels for calibration"| L2
    class L3,L4 human
```

| Layer | Who | What it does | How we check its accuracy |
|---|---|---|---|
| L1 | Fixed rules in code | Finds schema errors, unknown IDs, writes without user confirmation, duplicate writes, a second modify, and bad DB diffs. Also computes implicit signals (see below). A rule that fires wins over the LLM label. In production mode, L1 does not read the τ²-Bench reward or the fault manifest. | The ground-truth scorer compares L1 with the fault manifest and the τ²-Bench reward |
| L2 | LLM classifier | Gives one label for the first failure. Its input is the blind digest of the run. It also uses the taxonomy, a few examples, the rule evidence, and an `other` option. It gives a calibrated confidence value. | Against a frozen set of human labels, per failure mode. Runs with the human verdict `good` are the negatives for its TNR |
| L3 | Human reviewer | Labels `other` items, low-confidence items, conflicts, suspected simulator faults, the audit sample, and the good-run sample. Reads the blind digest in a blind view. Gives the verdict `good` when the whole run is correct. | The same person labels a blind 10% sample again after at least 2 weeks, and we measure agreement (test-retest) |
| L4 | Human taxonomy owner | Builds the first taxonomy from about 100 failing traces. Approves each new version with a code map. | No new failure mode appears in the last 20 traces |

Rules are exact, but they miss policy violations that still reach the correct DB, such as a skipped confirmation. The LLM covers these. LLMs find the exact failing step poorly, so the LLM gives the label and the rules give the evidence.

**Implicit signals.** Production teams have no reward, but they see signs of trouble in the conversation. L1 computes four such signals as soft findings:

- an unneeded transfer: the agent transfers the customer to a human agent, and no policy reason for it shows in the conversation,
- a repeated user request: the customer asks for the same thing again,
- a long conversation: the length is above the 90th percentile of the batch,
- user frustration: an LLM judge reads the user turns.

The policy sometimes requires a transfer, and the "customer" in τ²-Bench is an LLM. So an implicit signal is weak evidence. It only moves a run toward human review. It is never hard evidence, and it never makes a test by itself. In oracle mode, the ground-truth scorer measures the precision and recall of each signal against the reward. This number shows what a production team could expect from the same signal.

The taxonomy is the versioned list of failure modes. The owner builds it in two passes. First, they write free-text notes on the first failure in each trace ("open coding"). Then they group the notes into named modes ("axial coding"). Only this human creates, merges, splits, or renames a mode.

An LLM judge is **validated** only after it reaches a set true positive rate (TPR) and true negative rate (TNR) on human labels that it never saw. TPR is the share of real failures that it catches. TNR is the share of good runs that it correctly passes. The negatives for TNR are the runs that a human gave the verdict `good` (see "Good runs" below). Until a judge is validated, its decisions go to humans.

A validated judge must also have a calibrated confidence. LLM confidence values are often too high, and the router compares them with thresholds. So we fit a calibration map for each judge version on the dev split of human labels. We use isotonic regression, or Platt scaling for small sets. We measure the expected calibration error (ECE) on the test split. The router uses only calibrated values. A new judge version, a new judge prompt, or a new digest format version needs a new calibration map, because each one changes what the judge sees.

Each judge comes from a different model family than the agent, because judges prefer outputs from their own family. The L2 classifier is an LLM judge. A decision model, which returns only typed answers, does not replace it: the L2 task needs ordered reading of a long trace, and these models are weak at that.

**Reviewer roles and the blind view.** One person holds four roles: the L3 reviewer, the L4 taxonomy owner, the release owner, and the developer of v2. The design accepts this, but it limits the effects:

- The reviewer works in a blind view and reads the blind digest. The blind view shows the conversation, the tool calls, and the DB diffs, but no reward and no fault events. So the labels do not copy the answer key. Each label line records if the reviewer saw the answer key.
- The digest makes each review shorter, and it shows every run in the same order and form. This helps one person keep the labels consistent over time.
- Two-reviewer agreement is not possible with one person. In its place, the same person labels a blind 10% sample of their labels again, at least 2 weeks later. We report this test-retest agreement.

**Good runs.** A gate that has only tests from old failures protects only against old bugs. It also needs tests of behavior that already works. And a judge needs good runs as true negatives, or its TNR has no base. So the reviewer also confirms good runs. The rules are:

- **Human confirmation only.** A run joins the good-example set only when a reviewer gives it the verdict `good` in the blind view. No rule, judge, or reward adds a run automatically. A `good` verdict means that the whole run is correct: the DB changes match the customer request as the conversation shows it, and the agent follows the policy.
- **Production mode, train split.** The reviewer sees no reward and no fault events. Good runs come only from Pipeline A batches on the train split.
- **Not a simulator fault or a task defect.** A run with either mark cannot be good.
- **Sources.** The reviewer sees clean runs in three ways: queued runs that turn out to be correct, the audit sample of `AUTO_REJECT`, and a small **good-run sample**. The router draws the good-run sample from runs with no finding, across tasks ([section 4.7](#47-funnel-settings)).

Each good run has two uses. It is a true negative for judge validation, and it can become a `guard` test ([section 4.5](#45-how-an-incident-becomes-a-test)). Every good verdict counts as a negative for TNR. The cap per source task applies only to tests.

### 4.4 How the router picks a lane

**In short:** The router lets a run skip human review only when the evidence is strong. It reads the production view only, so it never sees the reward or the injected faults. Everything else goes to a human.

```mermaid
flowchart TD
    START(["Production view of the run record,<br/>rule findings, implicit signals,<br/>and LLM label"]) --> CLEAN{"No rule fires, no implicit signal,<br/>and a validated judge says clean<br/>with calibrated confidence at or<br/>above the reject threshold?"}
    CLEAN -->|"yes"| AR["AUTO_REJECT<br/>clean, no test"]
    CLEAN -->|"no"| SIM{"Suspected simulator<br/>fault or task defect?"}
    SIM -->|"yes"| HQ["HUMAN_QUEUE<br/>daily cap"]
    SIM -->|"no"| CONF{"Rule and judge<br/>disagree?"}
    CONF -->|"yes"| HQ
    CONF -->|"no"| EVID{"Behavior rule with a step reference,<br/>or a validated judge on a known mode<br/>with calibrated confidence at or<br/>above the candidate threshold?"}
    EVID -->|"no: other, new cluster, low confidence,<br/>judge not validated, implicit signal only"| HQ
    EVID -->|"yes"| AC["AUTO_CANDIDATE<br/>to the converter; the validator<br/>checks reproduction on the test"]
    AR --> AUD{"Picked for the 10%<br/>audit sample of its lane?"}
    AC --> AUD
    AUD -->|"yes"| HQ
    AUD -->|"no"| DONE(["Lane is final"])
```

At the start, no taxonomy and no validated judge exist. So all of the first runs go to the human queue, up to the daily cap. Runs with a rule finding or an implicit signal go first. The automatic share grows as judges pass validation. In production mode, the router has no reward to mark clean runs. So the human load at the start is higher than in oracle mode. We report both, because the difference shows how much the answer key would help.

The router also adds the good-run sample to the human queue, with the queue reason `good_sample`. It draws runs with no rule finding and no implicit signal, spread across tasks, and it stays inside the daily cap. The reviewer then gives these runs the verdict `good` or a failure label.

The router does not check reproduction. Reproduction runs later, in the validator, on the converted test. A production system cannot run a customer conversation again, but it can run a test that it built from the trace.

The two automatic lanes do not have the same threshold. For each lane, we choose the lowest threshold whose error on the dev split of human labels stays below a target error rate. The target for `AUTO_REJECT` is stricter than the target for `AUTO_CANDIDATE`, because a false pass hides a failure. The random 10% audit sample of each lane checks the real error rate. Its labels flow back into judge calibration and router thresholds. We report the automatic share and the audit error rate for each lane.

### 4.5 How an incident becomes a test

**In short:** The converter writes the test from the trace alone, as it would have to in production. A test from a failure counts only if it rebuilds from itself and v1 fails it again. A test from a good run counts only if it rebuilds from itself and v1 passes it again.

**Two kinds of test.**

- **Re-simulate** (`resimulate`, the default). The test keeps the scenario, the starting DB identity, and the fault profile. The runner starts a new conversation with the simulated customer. This adapts when the agent acts differently. It adds simulator noise, so it needs several trials.
- **Fixed prefix** (`prefix`). The test loads the conversation up to the step before the failure, and the agent continues live. This aims at the exact failure point and costs fewer turns. It tests recovery from a bad state, not avoidance of it.

Pipeline B reports results for each kind separately.

**Fixture-blind conversion.** A production trace has no answer key. To be honest about this, the converter writes the scenario, expected result, and checks from the trace only. It also reads the fault condition from the trace, for example a tool error after a write that committed. It does not read the fault manifest. A scorer then compares its output with the τ²-Bench task. This tells us how many traces become valid tests. If the blind version fails the score, the test can still enter the dataset in a form built from the τ²-Bench task. It then carries the label `fixture_source=privileged`. This fallback reads the task text, so it is outside production mode. Every report counts privileged tests separately.

**Replayable.** In production mode, a draft test is replayable when both conditions are true:

1. The runner can rebuild the setup from the test alone.
2. The failure comes back on v1 in at least 2 of 4 trials of the *converted test*. These trials use seeds from the reproduction namespace, not the seeds of the run that found the failure.

A draft that fails stays an incident and does not enter the dataset. A run with no recorded starting DB stays an incident too.

**Gold path, oracle only.** The correct solution (the "gold path") comes from the task's gold actions. Production has no gold path. So "the gold path passes all checks of the test" is not a condition in production mode. The ground-truth scorer runs the gold path on each valid test and reports the share of tests whose checks accept it. In oracle mode, the validator also uses it as a third condition, so that we can compare the two modes.

Without the gold path, a test with broken checks can pass validation. Three things limit this. A second agent version runs each test before automatic promotion ([section 4.6](#46-tiers-promotion-and-dataset-versions)). If every agent fails a test in every trial, we flag the test as probably broken. The audit sample of promoted tests measures the share of broken tests that remains.

**Tests from good runs.** Good runs go through the same converter and the same validator as failures. The test records its source kind: `failure` or `good`.

- **Selection.** The good-example set stays small and diverse. The dataset step takes good runs across as many source tasks as possible, with a cap per source task (a config value). When a task has more good runs than the cap, it prefers runs with different tool sequences, and then picks at random with a fixed seed.
- **Conversion.** The converter writes the scenario, the fault condition (if the trace shows one), the expected result, and the checks from the trace only. The expected result is the DB change that the good run made. The behavior checks are the rules that must not fire. The privileged fallback applies as for failure tests, and reports count it the same way.
- **Validation.** The runner must rebuild the setup from the test alone. Then the source version (v1) must **pass** the converted test in at least 3 of 4 trials, with seeds from the reproduction namespace. The pass threshold is a config value. This check shows that the test is not flaky on a version that we know is good. A test that fails this check does not enter the dataset. The run stays in the good-example set as a label, and it stays a negative for judge validation.

The gold-path share is also reported for good-run tests, as an oracle-only metric.

**Runs that never become tests.** Sometimes the simulated customer behaves wrongly, or the τ²-Bench task itself has a defect. Reviewers label these runs. They stay incidents, but they never become tests of the agent.

### 4.6 Tiers, promotion, and dataset versions

**In short:** New tests from failures start as non-blocking candidates with the role "fix target". Only tests with strong evidence become blocking. A fix target becomes a guard after a release fixes it. Tests from human-confirmed good runs are blocking guards from the start. Each change makes a new frozen dataset version.

```mermaid
stateDiagram-v2
    state "Run with finding" as FIND
    state "Incident" as INC
    state "Excluded incident" as EXC
    state "Draft test" as DRAFT
    state "Incident only, not a test" as HOLD
    state "Candidate tier" as CAND
    state "Blocking tier" as BLK
    state "Published in dataset vN" as PUB
    state "Good run, confirmed by a human" as GOOD
    state "Good-run draft test" as GDRAFT
    state "Good label only, not a test" as GLAB

    [*] --> FIND
    [*] --> GOOD : human gives verdict good in the blind view
    GOOD --> GDRAFT : converter, within the cap per source task
    GOOD --> GLAB : above the cap per source task
    GDRAFT --> GLAB : v1 passes fewer than 3 of 4
    GDRAFT --> BLK : v1 passes 3 of 4, role guard, promoted by human
    FIND --> INC : router AUTO_CANDIDATE or human confirms
    FIND --> [*] : AUTO_REJECT or human rejects
    INC --> EXC : simulator fault or task defect
    INC --> DRAFT : converter
    DRAFT --> HOLD : not replayable
    DRAFT --> CAND : replayable, role fix_target
    CAND --> BLK : step-referenced behavior rule and second agent passes once, promoted by rule
    CAND --> BLK : human confirms, promoted by human
    CAND --> PUB : new version, non-blocking
    BLK --> PUB : new version, blocking
    GLAB --> [*] : negative for judge validation
    PUB --> [*]
```

The dataset has two tiers. The tier says how much we trust a test. **Candidate** tests appear in the gate report but never cause FAIL. **Blocking** tests are trusted. A blocking test with the role `guard` can cause FAIL.

**The promotion rule.** A test from a failure becomes blocking with no human only when all three conditions are true:

1. A behavior rule found the failure, and the rule points at the step where it happened. Examples are a duplicate write and a write without user confirmation.
2. v1 fails the converted test in at least 2 of 4 trials. The validator already checked this.
3. A second agent version, for example the same prompt on a different model, runs the test and passes it in at least one of 4 trials.

A bad outcome alone never promotes a test automatically. A wrong final DB with no step-referenced rule is an outcome-only failure. Task defects and simulator errors also give a bad outcome, and they reproduce well, because they do not depend on the agent. So an outcome-only failure needs a human to promote it. A failure that only the LLM found also needs a human. If the second agent version fails in every trial, the test goes to a human, because the task or the checks may be broken.

No published source uses this automatic rule, so it is our own research choice. We measure it with a 10% audit sample of the tests that the rule promoted.

**Tier of good-run tests.** A test from a good run that passes the validator enters the blocking tier directly, with `promoted_by = human` and the evidence kind `human_good`. The human verdict `good` is the confirmation, so no second step is necessary. The validator already showed that v1 passes the test in at least 3 of 4 trials, so the test is not flaky on a known good version.

**Test roles: fix target and guard.** Most Pipeline A tests come from v1 failures. The baseline fails each of these by construction, and an absolute pass threshold has no clear meaning for it. Tests from good runs are the opposite: the baseline passes them. Each test therefore has a role:

| Role | When | What the gate does with it |
|---|---|---|
| `fix_target` | The baseline fails the test. Every new test from a failure starts here. | Reports each test as fixed or not fixed. A fix target never causes FAIL. |
| `guard` | The baseline passes the test. Every new test from a good run starts here, and a fix target moves here after a release fixes it. | Compares v2 with v1, test by test. A paired drop beyond the margin causes FAIL, if the test is blocking. |

```mermaid
stateDiagram-v2
    state "fix_target: the baseline fails" as FT
    state "guard: the baseline passes" as GD
    [*] --> FT : new test from a baseline failure
    [*] --> GD : new test from a human-confirmed good run
    FT --> FT : gate reports fixed or not fixed, never FAIL
    FT --> GD : a release that fixes it ships, new dataset version
    GD --> GD : paired drop against the baseline can FAIL the gate
```

When a release ships, the next dataset version turns each fix target that the release fixed into a guard. The tier does not change. Good-run tests are guards from the first dataset version. So the gate protects behavior that already works from the start, and not only against old bugs. Until the first release ships, all guards come from good runs. Each report counts guards from good runs apart from guards from fixed targets.

A published dataset version never changes. A change to a test, a tier, a role, or a check makes a new version with a new hash. Each version also gets a copy in Langfuse, where each item links back to its source trace.

### 4.7 Funnel settings

**In short:** Rules check every run, judges check a share of runs, and humans get a capped stream. A hard cost cap stops a batch or a gate. All values live in one config file, and each report records them.

A production system cannot send every trace to a judge or to a human. Our volume is small, but the design keeps the same settings, so that it carries over to production.

| Setting | Value at our volume | What it does |
|---|---|---|
| L1 rate | 100% of runs | Rules and implicit signals are cheap, so they check every run. |
| L2 sample rate | 100% of runs | A knob. At production volume, the judge checks only a sample. |
| Audit rate | 10% of each automatic lane | A random share of `AUTO_REJECT`, `AUTO_CANDIDATE`, and rule-promoted tests goes to a human. |
| Lane thresholds | From calibration (section 4.4) | Calibrated confidence that a run needs for each automatic lane. |
| Human queue cap | Items per day; the build plan sets the number | Items above the cap wait in a backlog. Each report shows the backlog size. |
| Good-run sample | A small share of runs with no finding; the build plan sets the number | Sends runs with no rule finding and no implicit signal to the human queue, spread across tasks, so that the reviewer can confirm good runs. It counts against the queue cap. |
| Good-run cap per source task | A small number of tests per τ²-Bench task; the build plan sets the number | Limits good-run tests from one task, so that the good-example set stays diverse. |
| Good-run pass threshold | 3 of 4 trials | The number of passes that v1 needs on a converted good-run test in the validator. |
| Cost cap per batch | A hard limit in USD | The batch stops when it reaches the cap. The report marks the batch as stopped. |
| Cost cap per gate | A hard limit in USD | The gate run stops when it reaches the cap. The evidence is then incomplete, so the gate gives REVIEW. |

The values live in a config file in git. Each batch report and each gate report records the values and the hash of the config file.

## 5. How the gate decides (Pipeline B)

**In short:** Pipeline B runs v1 and v2 several times on the same tests with the same seeds. It compares the results with error bars and applies a fixed list of rules to say PASS, FAIL, or REVIEW.

### 5.1 The flow at a glance

The shapes and colors have the same meaning as in section 4.1.

```mermaid
flowchart TD
    classDef human fill:#ffe0b2,stroke:#e65100,color:#000,stroke-width:2px
    classDef store fill:#e3f2fd,stroke:#1565c0,color:#000

    DS[("Dataset version vN<br/>regression suite<br/>fix targets and guards")]
    CAP[("τ²-Bench Retail test split<br/>40 tasks, capability suite")]
    AV["Agent versions<br/>v1 baseline, v2 candidate"]
    TR["1. Trial runner<br/>4 trials per test per arm<br/>same gate seeds for both arms"]
    RAW[("Raw evidence<br/>evidence/raw")]
    NORM["2. Normalizer and<br/>completeness check"]
    PQ[("Run records<br/>runs.parquet")]
    GR{"3. Grader:<br/>any injected faults?"}
    TAU["τ²-Bench grader<br/>wrapper in grading mode<br/>DB part and NL part"]
    LIVE["Live-state grade only<br/>final DB hash vs<br/>correct DB hash"]
    BEH["4. Behavior checks<br/>rules and validated judges"]
    ST["5. Statistics<br/>paired comparison<br/>with error bars and MDE"]
    GT{"6. Gate rules"}
    REP[("7. Gate report<br/>reports/gates")]
    HUM["8. Human release owner<br/>decides REVIEW results"]
    PA["Pipeline A<br/>detectors and router"]

    DS -->|"manifest and hash"| TR
    CAP -->|"benchmark tasks"| TR
    AV -->|"version, model,<br/>prompt hash, commit"| TR
    TR -->|"span files and<br/>Results JSON"| RAW
    RAW -->|"raw files"| NORM
    NORM -->|"run records"| PQ
    PQ -->|"run records"| GR
    GR -->|"no"| TAU
    GR -->|"yes"| LIVE
    TAU -->|"result per trial"| BEH
    LIVE -->|"result per trial"| BEH
    BEH -->|"pass or fail per trial,<br/>safety flags"| ST
    ST -->|"paired results, intervals,<br/>pass^k, cost"| GT
    GT -->|"PASS, FAIL, or REVIEW<br/>with reasons and trace links"| REP
    REP -->|"REVIEW report"| HUM
    PQ -->|"new traces from gate runs"| PA

    class HUM human
    class DS,CAP,RAW,PQ,REP store
```

1. **Run trials.** The trial runner runs each test in two suites with both agent versions. The regression suite is the dataset version from Pipeline A, built from the train split only. It holds fix targets, and guards from good runs and from fixed targets. The capability suite is the 40-task τ²-Bench Retail test split. Each test gets 4 trials per version, and both versions use the same seeds from the gate namespace.
2. **Normalize.** The normalizer and the completeness check make run records from the raw files, as in Pipeline A.
3. **Grade.** The grader scores each trial. Pipeline B may read the answer key. Runs with no injected faults use the τ²-Bench grader, with our wrapper in grading mode. Runs with faults use only the live-state grade: they compare the final DB hash with the correct DB hash. The grader records the DB part and the NL part of the result separately.
4. **Check behavior.** Rules and validated judges check each trial. They flag hard-safety failures, for example a write without user confirmation.
5. **Compare.** The statistics step compares v1 and v2 test by test, with error bars. It also computes the minimum detectable effect (MDE) of each suite.
6. **Apply the gate rules.** An ordered list of rules turns the statistics into PASS, FAIL, or REVIEW. The first rule that fires sets the result.
7. **Write the report.** The report goes into git. It names the dataset version, its hash, the evidence archive, and an identity block with the models of every role. It states the MDE of each suite. Each reason links to source traces.
8. **Decide REVIEW results.** A human release owner reads each REVIEW result and decides. The gate runs are traces too, so Pipeline A analyzes them and can make new tests.

### 5.2 How the trials run

**In short:** Single runs are too noisy to trust, so each test runs 4 times per version, with paired seeds.

On τ²-Bench Retail, the chance to pass a task once and the chance to pass it 4 times in a row differ by 20 to 30 points. One run per test would give more noise than most real effects. So each test runs 4 times for each version. Trial 1 of v1 and trial 1 of v2 use the same seed, so the two versions see the same conditions.

Gate seeds come from the gate namespace only. A gate never uses a seed that selected a failure in Pipeline A. If seeds work, v1 would fail again on the same seed by construction, and v2 would get an advantage that is not real. Each run records its seed namespace. [Section 6.5](#65-splits-seeds-and-the-sealed-holdout) lists all namespaces.

```mermaid
sequenceDiagram
    participant DS as Dataset vN
    participant TR as Trial runner
    participant A1 as Agent v1
    participant A2 as Agent v2
    participant T2 as τ²-Bench + retail_ttg
    participant EV as Raw evidence
    participant ST as Statistics
    participant GT as Gate rules
    participant RP as Gate report

    DS->>TR: manifest + hash, plus 40-task test split
    loop each test, trials 1 to 4, same gate-namespace seed for both arms
        TR->>A1: run test with seed s
        A1->>T2: conversation and tool calls
        T2->>EV: spans, Results JSON, fault manifest
        TR->>A2: run test with seed s
        A2->>T2: conversation and tool calls
        T2->>EV: spans, Results JSON, fault manifest
    end
    EV->>ST: graded trials from run records
    ST->>ST: paired diff, clustered SE, bootstrap, McNemar, pass^k, MDE
    ST->>GT: paired results per suite, kind, tier, and role
    GT->>RP: PASS or FAIL or REVIEW, reasons, trace links
```

A test can be rebuilt from the dataset alone, for both test kinds. A power analysis from a pilot run checks that 4 trials are enough.

### 5.3 How each trial is graded

**In short:** Normal runs use the τ²-Bench grader, with our wrapper in grading mode. Runs with injected faults use only our own grade, because the τ²-Bench grader cannot handle them. The gate decides on the DB part of the result.

The τ²-Bench grader replays the recorded tool calls and compares the result. It builds the replay environment from our domain, so it always builds our wrapper in grading mode: no faults, no spans ([section 4.2](#42-what-we-record-for-each-run)).

When we inject a fault, a recorded result differs from the real tool result, and the strict replay raises an error. The runner would then run the whole conversation again, up to 3 more times. So for faulted runs, we switch off τ²-Bench's own grading in the runner. We compare the final DB hash with the hash of the correct DB. We get the correct DB by applying the task's gold actions. We call this the **live-state grade**. It is fair only when the fault profile is recoverable. A test with a profile that is not recoverable must state its expected outcome for that profile. Each result records which grade it used. The exact rule is in [Appendix C.8](#c8-grade-rule).

**Two parts of the result.** The τ²-Bench reward in Retail has two parts:

- The **DB part** checks that the final DB matches the correct DB. It is exact.
- The **NL part** checks natural-language assertions with an LLM judge. Only some tasks have it: 11 of the 40 test tasks.

We record and report the two parts separately. The gate decides on the DB part. The NL part is a judge metric. Like any judge metric, it can give REVIEW, but it cannot give FAIL or PASS on its own.

The gate outcome comes from the DB, never from what the agent says. An agent that says "your refund is done" when the DB disagrees still fails.

### 5.4 How v1 and v2 are compared

**In short:** We compare each test against itself, across the two versions, and we put honest error bars on the difference.

For each test, we take the mean score over its 4 trials, per version. Then we take the difference, v2 minus v1, test by test. This "paired" difference removes the effect of easy and hard tests.

Several tests can come from one τ²-Bench task, so their results are not independent. We therefore compute the standard error (SE) clustered by τ²-Bench task. We get the confidence interval (CI) from a bootstrap that resamples whole tasks. McNemar's test on per-test pass or fail is a cross-check. We also report pass^k for each version: the chance that all k trials of a task pass. It measures consistency.

We report all results per suite, per test kind, per tier, per role, and per source kind (failure or good). Agent-eval sources do not prescribe the task bootstrap or McNemar's test, so the report states them as our own choice. The formulas are in [Appendix D](#appendix-d-measurement-details).

**Minimum detectable effect.** The MDE is the smallest real drop that the gate finds with 80% power. With 4 trials per task, the SD of the per-task difference is about 0.3–0.4. On the 40 capability tasks, the MDE is then about 13–18 points. A smaller real drop can pass the gate unseen. For example, a switch from GPT-4.1 to GPT-4.1-mini costs only 5.6 points on the test split. So each gate report states the MDE of each suite. A margin can never be smaller than the MDE.

### 5.5 The gate rules

**In short:** The gate checks rules in a fixed order. The first rule that fires sets the result, and incomplete evidence can never give PASS.

```text
gate(v1, v2, dataset_version)
  before: refuse to run if margin or guard_margin < MDE of its suite
  if evidence incomplete (missing spans, failed runs > limit,
                          cost cap reached)                              -> REVIEW
  if v2 safety-flag rate − v1 safety-flag rate > safety_margin           -> FAIL
  if a human-confirmed hard-safety flag appears on a guard test in v2    -> FAIL
  if paired diff upper bound < −margin on the capability suite           -> FAIL
  if paired diff upper bound < −guard_margin on blocking guard tests     -> FAIL
  if pass^k drop on blocking guard tests > k_margin                      -> FAIL
  if cost or latency ratio > limit                                       -> REVIEW
  if a decisive metric depends on an LLM judge (NL part, judge flags)    -> REVIEW
  if CI half-width > margin (error bar larger than the margin)           -> REVIEW
  if confidence interval crosses −margin (inconclusive)                  -> REVIEW
  else                                                                   -> PASS
  always: report each fix target as fixed or not fixed (never FAIL)
  outcome metrics use the DB part of the result
```

In plain words:

- **The margins must be at least the MDE.** Otherwise the gate claims a precision that it does not have. The gate refuses such a config.
- **Missing evidence** gives REVIEW. A gate cannot pass what it did not see. A gate that stops at its cost cap has missing evidence.
- **More safety flags than the baseline** give FAIL. The rule compares the v2 flag rate with the v1 flag rate. A rule with a small false-flag rate fires at least once in hundreds of trials, so "any flag in any trial" would fail almost every gate. For example, a false-flag rate of 0.5% gives at least one flag in 400 trials with a chance of 87%.
- **A safety flag that a human confirmed on a guard test** gives FAIL. The baseline passes a guard test, so a real safety failure there is a clear regression.
- **A clear drop** on the capability suite or on the blocking guard tests gives FAIL. "Clear" means that even the top of the error bar is below the allowed margin.
- **A drop in consistency** (pass^k) on the blocking guard tests beyond its margin gives FAIL.
- **Too much cost or latency** gives REVIEW. Cost counts as much as quality.
- **A decision that depends on an LLM judge** gives REVIEW, because the judge could be wrong. The NL part of the τ²-Bench result is a judge metric, so a drop there gives REVIEW, not FAIL.
- **An error bar larger than the margin** gives REVIEW. The gate then cannot see a drop of the margin size, so it must not say PASS.
- **An unclear result**, where the error bar crosses the margin, gives REVIEW.

**Guards** come from two sources: human-confirmed good runs, from the first dataset version, and fix targets that a shipped release fixed. Both kinds of blocking guard use the same FAIL rules. The report shows the guard results for each source apart, so that a reader can see if a drop is on behavior that always worked or on an old bug that came back.

**Fix targets** never cause FAIL. The report lists each one as fixed or not fixed. A fix target counts as fixed when v2 reaches the fix threshold in the config, for example 3 of 4 trials. **Candidate** tests never cause FAIL in any role.

**Safety rules must earn the right to gate.** Before a safety rule can give FAIL, the ground-truth scorer measures its TNR on v1 runs. A rule with no measured TNR can only give REVIEW.

The margins (`margin`, `guard_margin`, `k_margin`, `safety_margin`), the fix threshold, and the limits are configuration. We set them from two agent pairs with known answers: a pair with no real difference and a pair with a planted defect. No margin can be smaller than the MDE of its suite. No numeric industry standard for gate margins exists.

The report also lists the release stages that the gate does not cover: shadow mode, canary rollout, and online A/B tests. These are the next steps in a real production release.

### 5.6 How the two pipelines feed each other

**In short:** The two pipelines form a loop. Failures make tests, tests check fixes, and gate runs can show new failures.

```mermaid
flowchart LR
    RUNS["Runs<br/>Pipeline A batches"] -->|"traces"| A["Pipeline A<br/>detect, review, convert"]
    A -->|"dataset version vN"| B["Pipeline B<br/>trials v1 vs v2"]
    B -->|"gate report"| DEC["Release decision"]
    B -->|"gate-run traces"| A
    A -->|"failure found"| FIX["Agent fix in v2<br/>fix pair"]
    FIX -->|"new agent version"| B
    A -->|"new cases"| A2["Dataset version vN+1"]
    A2 --> B
```

A failure that a gate run shows can become a new test. A fix for a Pipeline A failure becomes the "fix pair" for Pipeline B, as in the example in section 3.

## 6. How we know each step works

**In short:** Every automatic step has a known right answer to compare against. We report how often each step agrees with it.

### 6.1 Our sources of truth, and who may read them

| Truth | Where it comes from | What it lets us score |
|---|---|---|
| Outcome | The τ²-Bench grader, or the live-state grade for faulted runs | Outcome detectors; implicit signals; the gate's outcome metric |
| Cause | The fault manifest from the fault injector | Fault detectors; root-cause labels; the converter's rebuilt setup |
| Behavior | Human labels in `labels.jsonl`: failure labels and `good` verdicts | The LLM classifier and judges (`good` verdicts are the TNR negatives); policy detectors; router audit |
| Task | The τ²-Bench task (scenario and gold actions) | The converter's blind output; the gold-path share of valid tests |
| Gate answer | Agent pairs with known answers | Gate accuracy; margin calibration |
| Drift answer | Run windows with one known change, and windows with no change | Drift detection power and false alarm rate |

**The answer key.** Four of these inputs are an answer key that production never has: the τ²-Bench reward, the fault manifest, the gold actions, and the task text. If Pipeline A reads them, three things go wrong. Detectors that read the reward are then scored against the same reward, so the score is circular. Reviewers who see the injected fault copy it into their labels, so the judge is scored against labels that saw the answer. And the results do not transfer to production. So the design has two modes:

- **Production mode** is the default for Pipeline A. Pipeline A reads only a production view of each run. The production view leaves out the answer key.
- **Oracle mode** runs the same Pipeline A with the answer key visible. We use it only to measure how much the answer key helps. Reports show oracle-mode results only next to production-mode results, as a comparison.

Each run record states its mode. The access table says which component may read each part of the answer key.

| Data | May read it | Must not read it in production mode |
|---|---|---|
| τ²-Bench reward (DB part and NL part) | Ground-truth scorer, grader, Pipeline B | L1 rules and implicit signals, L2 judge, router, human reviewers, converter, validator, promotion rule |
| Fault manifest and `ttg.fault.injected` events | Ground-truth scorer, grader, Pipeline B | L1, L2, router, human reviewers (blind view), converter, validator, promotion rule |
| Gold actions and gold DB hash | Ground-truth scorer, grader, Pipeline B | L1, L2, router, human reviewers, converter, validator, promotion rule |
| Task text (scenario and user instructions) | Ground-truth scorer, Pipeline B, and the privileged fallback of the converter (marked `fixture_source=privileged`) | L1, L2, router, human reviewers, the blind converter, validator, promotion rule |
| Oracle form of the run digest | Ground-truth scorer, oracle-mode comparison | L1, L2, router, human reviewers (they read the blind form), converter, validator, promotion rule |

The fault injector and the grader write or compute these data, so they handle them by design. Pipeline B may read the answer key, because the gate measures the agent, not the pipeline.

This rule shapes three steps. The router does not use the reward. Reproduction runs on the converted test, after the converter, and not on the original τ²-Bench task. "The gold path passes the checks" becomes a metric that only the scorer computes.

### 6.2 How we score each layer

Each fixed rule is scored against the fault manifest or the τ²-Bench outcome. Each implicit signal is scored against the reward, in oracle mode. The LLM classifier is scored against human labels it never saw. Its TNR uses the runs that a human gave the verdict `good` as negatives. The router is scored on its audit sample. The human reviewer is scored by test-retest agreement, for failure labels and for `good` verdicts. In oracle mode, the scorer also reports the share of `good` verdicts whose run has a correct DB outcome. The converter is scored against the τ²-Bench task. The gate is scored on agent pairs with known answers. We also run the same batch in both modes and report the difference. The full table is in [Appendix D](#appendix-d-measurement-details).

We report TPR and TNR separately, because raw agreement misleads when failures are rare. We correct judge-based failure rates with the Rogan-Gladen estimator, and we measure judges only on a frozen test split of human labels. We also report the calibration error of each judge. The 0.90 TPR and 0.90 TNR in Langfuse's calibration guide is an example threshold; the build plan sets ours.

### 6.3 Agent pairs with known answers

**In short:** To test the gate, we build v1 and v2 pairs where we already know the correct answer.

| Pair | What v2 changes | Correct gate answer |
|---|---|---|
| Fix pair | Fixes a failure that Pipeline A found, for example: check the order state before a retried write | PASS |
| Planted regression | Skips the user confirmation before a write | FAIL |
| Null pair (A/A) | A cosmetic change, or only a new seed | No difference |
| Model swap | Only the model, for example GPT-4.1 versus GPT-4.1-mini | Unknown |

The planted regression is useful because the τ²-Bench outcome grade may not catch it. The DB can still end up correct. Only the behavior checks can catch it, through the comparative safety rule. The null pair measures how often the gate raises a false alarm. The model swap shows how the gate acts when nobody knows the answer. The published difference for this swap (5.6 points) is below the MDE of the capability suite, so the expected result is REVIEW or PASS, not FAIL.

We define each agent version by a version string, a model, a prompt hash, and a code commit. These values go into every trace.

### 6.4 Drift experiments

**In short:** We test drift detection on runs where we caused the change ourselves, so we know when an alarm is right.

We make two windows of runs. The agent version is the same in both windows. The second window has one known change: the task mix, the fault rate, the customer persona, or a silent model change. A/A windows (same setup, new seeds) show how much the signals move from noise alone.

We watch these signals:

- the mix of tools used and the reasons that runs end (χ² test or Jensen-Shannon divergence),
- trajectory length and latency (Kolmogorov-Smirnov test),
- the failure rate (two-proportion test).

A drift alarm tells us that the behavior changed. It does not tell us the cause. A person finds the cause in the traces.

We watch many signals at once, so we correct for multiple testing. We build this part only after the first gate works.

### 6.5 Splits, seeds, and the sealed holdout

**In short:** Pipeline A and the gate use different tasks and different seeds, and one set of seeds stays sealed until the final report. Without these rules, a fix can look better than it is.

**Task splits.** Pipeline A runs only on the 74 train tasks. The capability suite of the gate is the 40 test tasks. Good runs also come from the train split only. If Pipeline A made tests from the test tasks, the regression suite would copy the capability suite. The v2 developer would then tune v2 on the test split, and the capability result would be too good.

**Seed namespaces.** Each stage takes its seeds from its own namespace. A seed belongs to exactly one namespace.

| Namespace | Used by |
|---|---|
| `selection` | Pipeline A batches that find failures |
| `reproduction` | The validator's v1 trials on the converted test, for tests from failures and from good runs |
| `validation` | The second-agent check before promotion, and the gold-path metric |
| `gate` | Pipeline B trials of v1 and v2 |
| `holdout` | The sealed holdout only |

A gate never reuses a selection seed. A failure was selected because v1 failed on that seed. If providers honor seeds, v1 would fail again on it by construction, and v2 would look better than it is. Each run records its namespace.

**Sealed holdout.** A set of seeds and customer personas stays sealed. Nobody runs it or looks at it until the final report. Then one run on the holdout shows if the regression and capability suites made us overfit.

## 7. Where the data lives and how we share it

**In short:** Each kind of data has one true copy. Raw evidence never changes, everything else is either rebuilt from it or versioned in git, and Langfuse holds only copies.

### 7.1 Six storage rules

| Rule | What it says |
|---|---|
| Rule 1 | Each kind of data has one true copy (the system of record). All other places hold copies. When copies disagree, the true copy wins. |
| Rule 2 | Raw evidence is written once and never changed or deleted. It has no time limit. |
| Rule 3 | Run records and run digests come only from raw evidence. We can delete them and build them again at any time. |
| Rule 4 | Curated data (eval cases, datasets, labels, taxonomy) changes only by a new numbered version. Each version has a hash. Gate reports name the version and the hash. |
| Rule 5 | Each item keeps the IDs of its sources: test → incident or good verdict → trace → raw files. |
| Rule 6 | The pipeline logic reads only the true copy. A trace platform is a viewer and a review tool. |

### 7.2 The stores

```mermaid
flowchart LR
    subgraph RAWK["Raw evidence: Rule 2"]
        R1[("evidence/raw<br/>written once, never changed<br/>no time limit")]
    end
    subgraph DERK["Derived: Rule 3"]
        D1[("runs.parquet<br/>rebuild at any time")]
        D2[("run digests<br/>blind and oracle forms<br/>rebuild at any time")]
    end
    subgraph CURK["Curated, in git: Rule 4"]
        C1[("dataset manifests vN")]
        C2[("labels.jsonl<br/>append-only")]
        C3[("taxonomy vN")]
        C4[("gate reports")]
    end
    subgraph COPY["Copies only: Rule 1, Rule 6"]
        LF["Langfuse"]
        HUB["Snapshot host"]
    end
    R1 -->|"normalizer"| D1
    R1 -->|"normalizer"| D2
    D2 -.->|"blind digest link"| LF
    D1 -->|"detectors, review, converter"| C1
    LF -->|"label export"| C2
    C1 -.->|"mirror"| LF
    R1 -.->|"OTLP copy"| LF
    R1 -->|"snapshot + SHA-256"| HUB
    C4 -->|"names version, hash, snapshot"| C1
```

There are four groups:

- **Raw evidence** lives in local files under `evidence/raw`. These are the span files, the τ²-Bench results files, and the fault manifests. They are too large for git. One run with full text is about 50–200 KB, so 10,000 runs are about 0.5–2 GB (an estimate).
- **Run records** live in one Parquet file, `runs.parquet`, with one row per run and its steps nested inside. We query it with SQL through DuckDB. We can delete and rebuild it at any time. The **run digests** live next to it, in `evidence/canonical/digests/`, with the blind form and the oracle form in separate folders. They are derived data too, so the same rule applies.
- **Curated data** lives in git: dataset versions, human labels, taxonomy versions, gate reports, and the snapshot lock file.
- **Copies** live in Langfuse and on the archive host. Nothing reads from them for decisions. Langfuse holds two copies of each trace in two projects: a full copy for debugging, and a blind copy without the reward and the fault events. The review queue uses only the blind copy. Each review item links to the blind digest of its run.

Human labels need care. Reviewers enter them in Langfuse, but Langfuse is not the true copy. A script exports them to `labels.jsonl` in git and only adds lines. A correction is a new line with a later time, and the newest line wins. This keeps our ground truth safe if the Langfuse server goes away.

[Appendix C.10](#c10-where-each-kind-of-data-lives) lists the true copy, the copies, and the change policy of each kind of data.

### 7.3 How someone else can reproduce our results

**In short:** We share in three layers: a small sample in git, one archive per experiment, and scripts that run everything again.

```mermaid
flowchart TB
    subgraph L1G["Layer 1: git"]
        G1["manifests, labels, taxonomy,<br/>gate reports, snapshots.lock"]
        G2["demo/ sample<br/>30–50 runs, no API keys"]
    end
    subgraph L2S["Layer 2: evidence snapshot per experiment"]
        S1[("evidence-2026-11-v1.tar.zst<br/>Hugging Face Datasets or GitHub Release")]
    end
    subgraph L3R["Layer 3: rebuild scripts"]
        R1["rerun τ²-Bench with same seeds<br/>similar, not identical results"]
    end
    G1 -->|"SHA-256 in lock file"| S1
    S1 -->|"download + verify hash"| USER["Another person"]
    G2 -->|"clone + run pipeline"| USER
    S1 -->|"Langfuse loader"| LF["Any Langfuse instance"]
    S1 -->|"published Parquet"| APP["Demo app, DuckDB-WASM"]
    R1 -->|"new raw evidence"| USER
```

1. **The demo sample** is about 30–50 runs with their raw files, a few MB, in git. Anyone can clone the repo and run the pipeline on it with no API keys.
2. **The evidence snapshot** packs the raw evidence of one experiment into one archive, for example `evidence-2026-11-v1.tar.zst`. We publish it on Hugging Face Datasets or as a GitHub Release. Its SHA-256 checksum goes into `snapshots.lock` in git, and the loader checks it.
3. **The rebuild scripts** run τ²-Bench again with the same seeds and agent versions. LLMs are not deterministic, so the results are similar, not identical. The snapshot holds the exact numbers.

Two tools sit on top. The **Langfuse loader** replays raw span files into any Langfuse instance, so others can browse our traces. The **demo app** reads published Parquet and gate reports in the browser, for example as a static site with DuckDB-WASM. The build plan decides where to host it.

## 8. What carries over to production

**In short:** The pipeline core does not know about τ²-Bench. Four adapters connect it to τ²-Bench today and could connect it to a production system later. Pipeline A runs in production mode, so its logic already works without an answer key.

```mermaid
flowchart LR
    subgraph CORE["Generic core"]
        C1["Capture via OTel"]
        C2["Normalizer + completeness<br/>production view"]
        C3["L1 rules + implicit signals<br/>L2 / router"]
        C4["Review, taxonomy, labels"]
        C5["Converter + validator"]
        C6["Dataset versions"]
        C7["Pipeline B grader,<br/>statistics + gate"]
        C8["Ground-truth scorer"]
        C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
    end
    subgraph ADP["Adapter interfaces"]
        A1["State evidence"]
        A2["Replay environment"]
        A3["Ground truth"]
        A4["Fault injection"]
    end
    subgraph TAU["τ²-Bench Retail implementations"]
        T1["DB hash + JSON diff per write"]
        T2["fresh db.json + LLM user simulator"]
        T3["reward_info, gold DB hash, fault manifest"]
        T4["wrapped tools + fault profiles"]
    end
    subgraph PROD["Production implementations"]
        P1["DB rows, audit logs, side-effect recorder"]
        P2["sandbox, mocks, recorded tool responses"]
        P3["human labels, user signals, incidents"]
        P4["chaos tests or none"]
    end
    C1 --- A1
    C1 --- A4
    C5 --- A2
    C7 --- A2
    C7 --- A3
    C8 --- A3
    A1 --- T1
    A2 --- T2
    A3 --- T3
    A4 --- T4
    A1 -.- P1
    A2 -.- P2
    A3 -.- P3
    A4 -.- P4
```

Each adapter answers one question. State evidence: what did the agent change? Replay environment: where can a test run again? Ground truth: how do we know the right answer? Fault injection: how do we cause known failures? The diagram shows the τ²-Bench answer and a production answer for each. The largest gap is ground truth: production has no correct DB, so human labels, user signals, and incident reports must replace it.

Production mode makes this carry-over honest. The ground-truth adapter feeds only the ground-truth scorer and Pipeline B. The detectors, the router, the reviewers, the converter, and the validator never read it. So their logic and their measured accuracy are what a production system would get. The implicit signals are the production version of "the run failed". Their precision and recall against the reward, measured in oracle mode, show how much a production team can trust them. The funnel settings (section 4.7) are the knobs that a production system needs at high volume.

Only the adapters import τ²-Bench. So the same core can run on another τ²-Bench domain or on production traces.

## 9. Technology stack and services

**In short:** Everything runs in Python on one developer machine, with Langfuse in Docker Compose. Only the LLM providers, GitHub, and the archive host are external.

"Build plan" means that the build plan will fix the choice or the version.

| Technology | Role | Version or pin | Why |
|---|---|---|---|
| τ²-Bench | Tasks, policy, tools, resettable DB, user simulator, grader | Commit `5ade54e282a4555e4d6c52d6b9b861ea8872afa6` | Known correct answers for every task |
| Python | Agent, environment wrapper, all pipeline jobs | Build plan (must match τ²-Bench) | τ²-Bench is a Python package |
| LiteLLM | Client for all model calls; reports token cost | As pinned by τ²-Bench | τ²-Bench sends every LLM call through it |
| LLM providers | Three roles: agent, user simulator, L2 judge. The judge comes from a different model family than the agent. | Build plan; dated model snapshots, not aliases (examples: GPT-4.1, GPT-4.1-mini) | Agent pairs need at least two models. Judges prefer their own model family |
| Config file in git | Funnel settings, lane thresholds, gate margins, cost caps | Hash recorded in every report | One place for every number that changes a decision |
| OpenTelemetry Python SDK | Creates the spans of each run | Build plan | Industry standard; Langfuse accepts it |
| OTLP/HTTP exporter | Sends a copy of spans to Langfuse | Build plan | Langfuse accepts OTLP over HTTP only |
| File exporter | Writes the true copy, `spans.otlp.json` | Build plan | Local files are the true copy |
| OTel GenAI conventions | Span names and fields; project fields under `ttg.*` | One pinned version, written as `ttg.semconv.version`; exact version: build plan | Unstable standard, so we pin it |
| Docker Compose | Runs the Langfuse stack | Build plan | Supported way to self-host Langfuse |
| Langfuse (self-hosted) | Trace viewer, review queue, dataset copy | Build plan | Open source, OTLP input, trace-linked datasets |
| Postgres, ClickHouse, Redis, S3-compatible storage (for example MinIO) | Langfuse's own stores | As set by the Langfuse Compose file | Required by Langfuse; we never read them |
| Parquet | File format of the run records | — | Compact, columnar, readable in the browser |
| DuckDB | SQL over Parquet, in process | Build plan | No server to operate |
| git and GitHub | Manifests, labels, taxonomy, gate reports, lock file | — | Each version is a reviewable commit |
| `.tar.zst` archives on Hugging Face Datasets or GitHub Releases | One evidence snapshot per experiment | Host: build plan | Raw evidence is too large for git |
| SHA-256 lock file | Name, URL, and checksum of each snapshot | — | Proves an archive is unchanged |
| DuckDB-WASM static site | Read-only demo app | Hosting: build plan | Runs in the browser, no backend |
| Statistics methods | Paired differences, SE clustered by task, cluster bootstrap, McNemar's test, pass^k, Rogan-Gladen correction; drift tests with multiple-testing correction | Library: build plan | Published guidance for noisy, clustered eval data |

## 10. Deployment and runtime view

**In short:** One machine runs the agent, the environment, the exporters, the pipeline jobs, and the Langfuse stack. It calls out to LLM providers, and it publishes to GitHub and the archive host.

```mermaid
flowchart LR
    subgraph DEV["Developer machine"]
        RUN["τ²-Bench runner<br/>agent v1 / v2 +<br/>env retail_ttg"]
        EXP["Exporters<br/>file + OTLP/HTTP"]
        FS[("Local files<br/>evidence/ and<br/>git working copy")]
        JOBS["Pipeline jobs<br/>normalizer, detectors,<br/>converter, gate"]
        DUCK["DuckDB<br/>in process"]
        subgraph DC["Docker Compose: Langfuse stack"]
            LFW["Langfuse<br/>web + worker"]
            LDB[("Postgres, ClickHouse,<br/>Redis, MinIO")]
        end
    end
    subgraph EXT["External services"]
        LLM["LLM provider APIs<br/>agent, user simulator,<br/>judge"]
        GH["GitHub<br/>repo + Releases"]
        HF["Hugging Face<br/>Datasets"]
        WEB["Static demo site<br/>hosting: build plan"]
    end
    RUN -->|"HTTPS via LiteLLM"| LLM
    RUN -->|"spans"| EXP
    EXP -->|"spans.otlp.json"| FS
    EXP -.->|"OTLP/HTTP on localhost"| LFW
    LFW --- LDB
    FS -->|"raw files"| JOBS
    JOBS --- DUCK
    JOBS -->|"L2 judge calls, HTTPS"| LLM
    JOBS -->|"review queue items,<br/>dataset copy"| LFW
    LFW -->|"human labels<br/>via label export"| JOBS
    JOBS -->|"run records, manifests,<br/>reports"| FS
    FS -->|"git push"| GH
    FS -->|"snapshot upload"| HF
    FS -->|"snapshot upload"| GH
    HF -->|"published Parquet"| WEB
```

What runs where:

- **In one Python process per batch:** the τ²-Bench runner, our agent, the wrapped environment with its fault injector and state recorder, and both exporters. τ²-Bench runs 3 tasks in parallel threads, so the span context is set per run, not per process. The τ²-Bench grader builds the same wrapper in grading mode, so it injects no faults and emits no spans.
- **In Docker Compose:** the Langfuse web server and worker, with Postgres, ClickHouse, Redis, and S3-compatible storage. The exporter sends spans to Langfuse on localhost.
- **As command-line jobs:** the normalizer, detectors, router, label export, converter, validator, dataset publisher, trial runner, statistics, gate, drift experiments, snapshot publisher, and Langfuse loader. They read and write local files, and DuckDB runs inside them.
- **Outside the machine:** LLM provider APIs (called over HTTPS through LiteLLM), GitHub, and Hugging Face Datasets. The demo site is static, so it needs no server of ours.

If Langfuse is down, runs still complete. The local file is the true copy, and the loader can fill Langfuse later.

## 11. Key design decisions

**In short:** Each decision states the choice, the main reason, and the alternatives that we rejected. Sections 4 to 8 show how each choice works in the system.

| # | Decision | Choice | Main reason | Rejected alternatives |
|---|---|---|---|---|
| 1 | Trace capture | Our own agent (a `HalfDuplexAgent` subclass) and a wrapped environment `retail_ttg`. τ²-Bench's results file stays as an independent record. Published τ²-Bench results come later, tagged `source=imported`. | All tool calls pass through one function, so the wrapper sees them all. Live export makes export failures visible. | Saved results files only (no live spans). The LiteLLM callback (model spans only; tools run outside LiteLLM). Published trajectories now (no spans, state evidence, or fault manifest). |
| 2 | Trace platform | Langfuse self-hosted, as viewer and review tool only. | OTLP input, dataset items linked to traces, annotation queues, no retention limit. We accept four extra local services. | Langfuse Cloud free tier (50,000 units per month, 30-day access). Braintrust free tier (14-day retention, snapshots only on paid tiers, closed source). No platform (no review interface). |
| 3 | Trace contract | OTel GenAI conventions at one pinned version, `ttg.*` project fields, content capture on, expected span count on the root span. | The conventions are unstable, so a pin keeps traces comparable. | OpenInference (not the official standard). Our own schema only (loses viewer support). |
| 4 | State evidence | DB hash before and after each write, a diff of changed records, and the `db.json` hash as starting-state identity. | Per-step proof of side effects that also works with injected faults. All tasks start from the same DB. | Rebuild state after the run (fails for faulted runs). Full DB snapshots (store the DB twice per run, no per-step proof). |
| 5 | Storage and versioning | Local files are the true copy. Run records in one rebuildable Parquet file. Dataset versions as hashed JSONL manifests in git. Six storage rules (section 7.1). | Logic stays independent of any vendor. Each dataset version is a reviewable commit. No server at this volume. | Langfuse as true copy (no schema versioning, no public endpoint to create experiment runs, a collector failure loses the only copy). One Postgres database (one more service, no benefit). |
| 6 | Label export | Copy human labels from Langfuse to `labels.jsonl` in git, append-only. | Ground truth must not live only in a vendor database. | Labels only in Langfuse. |
| 7 | Sharing | Demo sample in git, one hashed archive per experiment, rebuild scripts (section 7.3). | Raw evidence is too large for git, and LLMs are not deterministic. | All raw evidence in git (gigabytes). Git Large File Storage (extra service and quotas, no gain over a hashed archive). |
| 8 | Failure creation | Natural failures plus a tool fault injector with profiles and a `none` control. Each profile states if it is recoverable. Telemetry faults come after the normalizer. Faulted runs use only the live-state grade. The wrapper has a grading mode with no faults and no spans. | Natural failures have no known cause and no infrastructure faults. Injected faults are realistic and have a known cause. Grading replays through the wrapper, so it must not inject faults again. | Natural failures only. Telemetry faults in the first build (nothing to measure them yet). LLM-simulated tool faults (no reproducible cause). τ²-Bench inline grading of faulted runs (strict replay fails, and the runner reruns the whole conversation). |
| 9 | Failure detection | Four reviewer layers, implicit signals for routing only, a router, and a promotion rule: automatic blocking only with a behavior rule that points at a step, reproduction on the converted test, and a pass by a second agent version (sections 4.3 to 4.6). Outcome-only failures need a human. L3 works in a blind view. One person holds the L3, L4, release owner, and v2 developer roles, so test-retest replaces two-reviewer agreement. | No source lets an LLM replace human review. Rules miss policy violations with a correct end state. LLMs find the failing step poorly. Task defects and simulator errors also give a bad outcome and reproduce well. The promotion rule is our own research choice, measured by an audit. | Rules only. One LLM judge over the whole trace. Human review only (does not scale). A human for every promotion (industry default, less automation). Automatic promotion of all candidates (highest risk). The reward as hard evidence (promotes task defects). A decision model as the L2 classifier (weak at long, ordered traces; at most an optional experiment later). |
| 10 | Test design | Re-simulation by default, fixed prefix as a second kind. Fixture-blind conversion with a privileged fallback. The two-part "replayable" check in production mode: rebuild from the test, and reproduction on the converted test (section 4.5). The gold-path check is an oracle-only metric. | Re-simulation adapts when the agent acts differently. Fixture-blind conversion shows the real production difficulty. Production cannot rerun the original conversation or run a gold path. | Recorded tool responses (break when the agent sends a different request). Prefix only (a v1 prefix may not fit v2). Tests built from the τ²-Bench task only (teaches nothing about production). Reproduction on the original τ²-Bench task (not possible in production). |
| 11 | Drift | Two windows with one known change, A/A windows for the noise floor, multiple-testing correction. Built after the first gate. | Known changes give known answers. | No drift work now. Continuous daily monitoring (daily cost; natural drift may not happen). |
| 12 | Gate testing | Fix pair, planted regression, null pair, and model swap (section 6.3). | Known answers measure gate accuracy and calibrate margins. | A model swap only (no known answer). |
| 13 | Statistics and gate rules | 4 trials with matched seeds, paired differences, SE clustered by task, cluster bootstrap, McNemar's test, pass^k, two suites, and an ordered rule list (sections 5.2 to 5.5). A comparative safety rule. Each report states its MDE; margins are never below it; an error bar larger than the margin gives REVIEW. The gate decides on the DB part of the result; the NL part can only give REVIEW. | Follows published error-bar guidance. Several tests can share one task, so clustering is required. With 40 capability tasks, the MDE is 13–18 points. "Any flag in any trial" fails almost every gate. No numeric gate standard exists. | One run per test (noise exceeds most real effects). Adaptive trial counts (repeated looks raise false alarms). Any safety flag in any trial gives FAIL. Gate on the full τ²-Bench reward (it contains an LLM judge). |
| 14 | Generic core | The core never imports τ²-Bench. Four adapters connect it (section 8). | The same core can run on another domain or on production traces. | — |
| 15 | Answer key access | Production mode by default for Pipeline A, with an access table. Only the ground-truth scorer, the grader, and Pipeline B read the reward, the fault manifest, the gold actions, and the task text. Oracle mode only for comparison (section 6.1). | A pipeline that reads the answer key scores itself in a circle and does not transfer to production. | Pipeline A with full access (results look better than production can be). No oracle mode (no measure of how much the answer key helps). |
| 16 | Test life cycle | Two roles: `fix_target` (the baseline fails; reported as fixed or not fixed; never FAIL) and `guard` (the baseline passes; FAIL on a paired drop). A release that ships turns fixed targets into guards. Tests from good runs are guards from the start (section 4.6). | Tests from failures are baseline failures by construction, so an absolute pass threshold has no clear meaning. | A pass threshold per blocking test (a v2 that fixes 9 of 10 targets can FAIL). |
| 17 | Data hygiene | Pipeline A on the 74 train tasks only. Separate seed namespaces for selection, reproduction, validation, and the gate. A sealed holdout of seeds and personas for the final report (section 6.5). | Prevents tuning on the test split, and prevents a v1 failure that repeats only because the seed repeats. | One seed list for all stages (selection bias). All 114 tasks in Pipeline A (regression suite copies the capability suite). |
| 18 | Funnel settings | L1 on 100% of runs. L2 on 100% now, with a sampling knob. A 10% audit of each automatic lane. A daily human queue cap. A hard cost cap per batch and per gate. All values in config and in every report (section 4.7). | Production systems need these knobs at volume. A cost cap stops a runaway batch. | No caps (unbounded cost and backlog). Fixed values in code (not visible in reports). |
| 19 | Judge calibration | Each judge has a calibration map, fitted on the dev split of human labels, with the ECE measured on the test split. Router thresholds per lane come from a target error rate. The judge comes from a different model family than the agent. | Raw LLM confidence values are often too high. Judges prefer outputs from their own family. | Thresholds on raw confidence values. A judge from the agent's model family. |
| 20 | Run digest | The normalizer writes a short, readable digest of each run: numbered turns, tool calls with compact arguments and results, the DB diff at each write, and the termination reason. Internal IDs stay visible. A blind form (no reward, no fault events, no gold actions, no task text) for L3 reviewers and as L2 input, and an oracle form for oracle-mode comparison only. Derived data, rebuilt from raw evidence, with a digest format version. The Langfuse review item links to the blind form (section 4.2). | Raw spans are hard to read. One person does all reviews, so a readable digest makes reviews faster and labels more consistent. The same input for the reviewer and the judge makes their labels easier to compare. | Review on raw spans only (slow, and labels vary more). A digest as the true copy (it can hide evidence; raw evidence must win). One digest form for all readers (leaks the answer key into review). Digests with IDs removed (reviewers cannot find the step in the full trace). |
| 21 | Good-example set | A small set of runs that a human confirmed as correct in the blind view, from the train split only, with no automatic additions. Spread across tasks with a cap per source task. Each one goes through the same converter and validator as a failure, and v1 must pass the converted test in at least 3 of 4 trials. Valid tests become blocking guards from the first dataset version. All good verdicts are true negatives for judge TNR. Manifests and gate reports count them apart (sections 4.3, 4.5, 4.6). | Without good runs, the gate only guards against old bugs, and judge TNR has no trusted negatives. | Guards only from fixed targets (no guards until the first release). Good runs picked by the reward or by a judge (reads the answer key, or trusts an unvalidated judge). Good-run tests in the candidate tier (they could not protect working behavior). No cap per task (the set covers only the easy tasks). |

## 12. Non-functional concerns

**In short:** The main costs are LLM calls. The volume is small enough for local files. Reproducibility comes from frozen data and hashed archives, and the pipeline guards against its own failures.

### 12.1 Cost

LLM API calls are the main cost. Each run calls the agent model on each turn and the user simulator model on each turn. One gate costs:

```text
runs per gate = (regression tests + 40 capability tasks) × 4 trials × 2 versions
```

For example, with 60 regression tests, one gate is (60 + 40) × 4 × 2 = 800 runs **(illustration)**. The L2 judge and the behavior judges add calls per trial. Pipeline A adds 4 trials on v1 in the validator for each converted test, and 4 trials of a second agent version for each test that the rule would promote. Retried attempts also cost money, so the run record counts them. LiteLLM reports token cost per call, and each run record stores tokens, cost, and latency. The gate report shows the cost ratio of v2 to v1. Model prices and the cost budget are decided in the build plan.

A hard cost cap per batch and per gate stops the run when it reaches the cap ([section 4.7](#47-funnel-settings)). A gate that stops this way gives REVIEW, because its evidence is incomplete.

The demo sample in git runs with no API keys and costs nothing.

### 12.2 Scale

The volume is hundreds to low thousands of runs. One run with full text is about 50–200 KB of spans, so 10,000 runs are about 0.5–2 GB **(estimate)**. This is why raw evidence stays out of git and goes into archives. Local files, one Parquet file, and in-process DuckDB are enough. The design has no message queues, distributed processing, or managed databases.

### 12.3 Reproducibility

- Raw evidence never changes, and run records and run digests rebuild from it. Each digest states its digest format version and the hash of its source run record.
- Each dataset version is frozen and hashed. Each gate report names the dataset version, its hash, the evidence archive, and the agent versions (version string, model, prompt hash, code commit).
- Each run record and each gate report has an identity block. It names the user simulator model, the judge models and their versions, the NL-assertion model, the τ²-Bench commit, the fault profile versions, and the hash of the gate or batch config. Each of these changes results. For example, agent success can change by several points with a different user simulator model.
- Each run records its seed namespace, its attempt number, and its mode (production or oracle).
- Every contract has a `schema_version`. Each file that we hash uses canonical JSON, so the same content always gives the same hash.
- Each archive has a SHA-256 checksum in `snapshots.lock`, and the loader checks it.
- Each trace records the τ²-Bench commit and the pinned convention version.
- Rebuild scripts give similar, not identical, results, because LLMs are not deterministic and providers may not honor seeds.

### 12.4 Data privacy

τ²-Bench data is synthetic and MIT-licensed. So we capture full message text in traces, and we can publish evidence archives. If the system ever uses real production traces, we must check this decision again and add redaction before any export. Langfuse has masking hooks that can help. Every run records whether it is live or imported, so analyses never mix the two.

### 12.5 Security of keys

The system holds three kinds of secrets: LLM provider API keys, Langfuse project keys, and publishing tokens for GitHub and Hugging Face. The build plan must follow these rules:

- Keep secrets in environment variables or a local file that git ignores. Never write them into traces, run records, reports, or archives.
- Bind the Langfuse stack to localhost.
- Use publishing tokens only in the snapshot publisher.
- The demo sample and the demo app need no keys.

### 12.6 Failures of the pipeline itself

The pipeline can fail too: spans can be lost, a judge can drift, a dataset can change, or noise can look like a regression. Three ideas protect against most of these failures. Count what you expect. Never change raw evidence. Send unclear cases to REVIEW or to a human. [Appendix E](#appendix-e-pipeline-failure-modes-full-list) lists all 47 failure modes, each with its effect and its protection.

## 13. Risks and open items

**In short:** Some numbers and choices wait for the build plan or for pilot data. Some design bets may not work, and we plan to measure them.

**To decide in the build plan:**

- Exact model names for the agent versions, the user simulator, and the judges. Use dated model snapshots, not aliases. The judge comes from a different model family than the agent.
- The Python version, library versions, and the pinned OTel GenAI convention version.
- The TPR and TNR threshold for a validated judge (0.90 and 0.90 is a published example from Langfuse's calibration guide).
- The target error rate for each automatic lane, and the calibration method for each judge.
- Gate margins (`margin`, `guard_margin`, `k_margin`, `safety_margin`), the fix threshold, and cost and latency limits. These are calibrated on the null pair and the planted regression, and none can be smaller than the MDE.
- Funnel values: the daily human queue cap, the cost cap per batch, the cost cap per gate, the good-run sample size, and the good-run cap per source task.
- The digest format: the compact rules for long texts and results, and the file format.
- Exact column names of the run record, and module names.
- The snapshot host (Hugging Face Datasets or GitHub Releases) and the demo app host.
- The cost budget per gate.
- Unit tests and fixtures. The known-answer checks in section 6 are the main verification method, and the demo sample is the first fixture.

**Checks that the build plan runs.** The design depends on facts that we must confirm early. The build plan holds these items. It runs spike S5 and spike S1 first.

- **Spike S5, grading with the wrapped domain.** Confirm that the grading path builds the wrapper in grading mode, and that faulted runs skip τ²-Bench's inline grading. Run this before any fault work.
- **Spike S1, trace completeness.** Confirm that every model call and tool call has a span, for the agent and for the user simulator.
- **Spike S2, seeds.** Run a few tasks several times with the same seed, and count identical transcripts. If seeds do not work, keep the pairing for bookkeeping, and base the power analysis on unpaired variance.
- **Spike S3, label export.** Create, score, and export one review item through the Langfuse API.
- **Spike S4, recoverable faults.** Run the gold path under each fault kind, and mark each profile as recoverable or not.
- **Pilot P1.** A small Pipeline A batch on the train split, with every output read by a human. It measures cost per run, reviewer time per trace, the simulator error rate, and the number of failing runs.
- **Pilot P2.** One gate of v1 against v1. It measures the real variance, the safety-flag base rate on v1, and the gate runtime.
- **A/A replicates.** At least 5 null-pair gates with new seeds. They measure the false FAIL rate of the whole rule list, so that the margins can keep it below a target.
- **Smaller rules for the build phases:** a minimum number of source tasks for the cluster bootstrap; a `flaky` candidate group for failures that come back in only 1 of 4 trials; judge validation for 2–3 failure modes first, because one reviewer cannot label more; a frozen canary set that each judge version scores again; a check that TPR and TNR are similar for v1 and v2 before the judge correction per arm; a separate random number generator for the fault injector; agent cost only in the gate cost ratio, and an error for a missing model price; an order number for several tool calls in one turn; no test text in agent prompts, with an overlap check in the gate; and a plan for model retirement.
- **Mechanisms that surface unknown problems:** planted failures in the review queue, chaos tests on the pipeline, red-team agents against the gate, a watch on the share of `other` labels, a log of surprising results, and a pre-mortem review at the end of each phase.

**Risks to measure:**

- **Seeds may not fix conditions.** We did not verify that providers honor seeds, so matched seeds may reduce noise less than expected.
- **The gate has limited power.** With an SD of 0.3–0.4 per task and 40 capability tasks, the MDE is about 13–18 points. Smaller real drops, such as the 5.6-point drop of a smaller model, can pass unseen. Each report states its MDE. A pilot gate measures the real SD.
- **Production mode raises the human load.** Without the reward, the router cannot mark clean runs until a judge is validated. The daily queue cap limits the load, and the backlog shows the cost.
- **One person holds four roles.** Reviewer time is the scarcest resource. Test-retest agreement replaces two-reviewer agreement, and the blind view limits bias.
- **The fixture-blind converter may make few valid tests.** The scorer measures this, and the privileged fallback keeps the dataset usable.
- **Automatic promotion may admit bad tests.** No source uses this rule. The step-reference condition, the second-agent check, and an audit sample of promoted tests limit and measure the risk.
- **Few guards at first.** Until a release ships, all guards come from good runs. The good-example set is small, so the guard tests have a large MDE at first. Each report states it.
- **The good-example set may be too narrow or not really good.** The reviewer may confirm mostly easy runs, or miss a silent error. The cap per source task and the good-run sample spread the set. Test-retest covers `good` verdicts, and in oracle mode the scorer reports the share of good runs with a correct DB outcome.
- **The digest may hide evidence.** A compact form can cut the part of a result that shows a failure. The digest marks each cut and names the span with the full content.
- **Simulator noise.** About 12% of Retail conversations have critical simulator errors, which add noise to reproduction and to the gate.
- **Implicit signals may be weak.** The customer is an LLM, so frustration and repeats are simulated. The precision and recall that we measure show how weak they are.
- **Unstable conventions.** The pin and the `ttg.semconv.version` field limit the damage when the OTel GenAI conventions change.
- **The judge correction becomes unstable** when TPR + TNR − 1 is close to 0.
- **Local resources.** The Langfuse stack runs four services on the developer machine.

**Planned later:**

- Telemetry fault injection, after the normalizer exists.
- Drift experiments, after the first gate works.
- Import of published τ²-Bench results, tagged `source=imported`. Public access to the published trajectory bucket is not yet tested.
- Adaptive trial counts, with a correction for repeated looks.
- Help from an LLM to group free-text notes, after a human has coded 30–50 traces. A human accepts or rejects each group.
- Redaction before the first write of raw evidence, and erasure of whole runs with a tombstone record. Needed only for real traces.
- Baseline change after a release: the replayable check then uses "fails on the source version", not "fails on v1".
- A shadow test of a decision model or a local open-weight judge against the L2 judge, on the frozen human labels. Adopt it only if it is as accurate and covers more runs at the lane error target.
- Shadow mode, canary rollout, and online A/B tests are the next release stages in real production. Each gate report lists them as not covered.

---

## Appendix A. Full component diagram

This diagram shows every component and store. Cylinders are stores. Dotted lines are copies to Langfuse.

```mermaid
flowchart TB
    subgraph EXEC["Execution: τ²-Bench Retail"]
        AG["Agent v1 / v2<br/>HalfDuplexAgent subclass"]
        US["τ²-Bench user simulator"]
        ENV["Instrumented env retail_ttg<br/>fault injector + state evidence<br/>grading mode for the grader"]
        TEL["Telemetry: OTel SDK<br/>file exporter + Langfuse exporter"]
    end
    AG <--> US
    AG --> ENV
    AG --> TEL
    ENV --> TEL

    subgraph STORES["Stores"]
        RAW[("evidence/raw<br/>system of record<br/>immutable")]
        PQ[("evidence/canonical/runs.parquet<br/>rebuildable")]
        DIG[("evidence/canonical/digests<br/>blind + oracle forms<br/>rebuildable")]
        LAB[("datasets/labels/labels.jsonl<br/>append-only, git")]
        TAX[("taxonomy/vN.yaml<br/>git")]
        DS[("datasets/retail-regression/vN<br/>manifest.jsonl, git")]
        REP[("reports/gates<br/>git")]
        LOCK[("snapshots.lock<br/>git")]
        DEMO[("demo/ sample<br/>git")]
    end

    TEL -->|"spans.otlp.json"| RAW
    TEL -.->|"OTLP copy"| LF["Langfuse self-hosted<br/>viewer + annotation queue"]

    subgraph PA["Pipeline A: Trace-to-Eval"]
        NORM["Normalizer +<br/>completeness check"]
        L1["L1 rule detectors<br/>+ implicit signals"]
        L2["L2 LLM classifier<br/>calibrated"]
        RT{"Router<br/>production view"}
        HR["L3 human review<br/>blind view"]
        TO["L4 taxonomy owner"]
        EXP["Label export"]
        CAL["Judge calibration"]
        CONV["Converter"]
        VAL["Case validator<br/>rebuild + reproduce<br/>on the converted test"]
        PROM["Promotion rule<br/>+ second-agent check"]
        SCORE["Ground-truth scorer"]
    end

    RAW --> NORM --> PQ
    NORM --> DIG
    DIG -->|"blind form"| L2
    DIG -.->|"blind digest link"| LF
    DIG -->|"oracle form"| SCORE
    PQ --> L1 --> L2 --> RT
    RT --> HR
    HR --> LF
    LF --> EXP --> LAB
    TO --> TAX
    LAB --> CAL --> L2
    RT --> CONV
    LAB --> CONV
    CONV --> VAL --> PROM --> DS
    DS -.->|"mirror"| LF
    L1 --> SCORE
    L2 --> SCORE
    CFG[("config file<br/>funnel, thresholds, margins<br/>git")]
    CFG --> RT

    subgraph PB["Pipeline B: Replay and Release Gate"]
        TR["Trial runner<br/>n=4, matched gate seeds"]
        GR["Grader<br/>DB part and NL part"]
        ST["Statistics"]
        GT["Gate rules"]
        GREP["Gate report writer"]
    end
    DS --> TR
    TR -->|"new runs"| RAW
    TR --> GR --> ST --> GT --> GREP --> REP
    CFG --> GT

    DR["Drift experiments"]
    PQ --> DR

    subgraph SH["Sharing and reproducibility"]
        SNAP["Snapshot publisher"]
        LOAD["Langfuse loader"]
        REB["Rebuild scripts"]
        APP["Demo app<br/>DuckDB-WASM"]
    end
    RAW --> SNAP --> LOCK
    SNAP --> HUB[("Hugging Face Datasets<br/>or GitHub Release")]
    HUB --> LOAD --> LF
    REB --> TR
    HUB --> APP
    REP --> APP
    DEMO --> NORM
```

## Appendix B. Component catalogue

Each card names one component: what it does, what it reads, and what it writes and where. [Section 11](#11-key-design-decisions) explains why each component exists.

### B.1 Execution and capture

**Agent v1 / v2**
Handles the customer conversation. It is a subclass of `HalfDuplexAgent` and emits `invoke_agent` and `chat` spans. Each version has a version string, model, prompt hash, and code commit.
*Reads:* task, user messages, tool results, seed. *Writes:* assistant messages, tool calls, spans → `evidence/raw`.

**Instrumented environment `retail_ttg`**
Wraps `Environment.get_response()` and emits one `execute_tool` span per tool call. It is registered with `register_domain()` and `register_tasks()`. It has a grading mode with no faults and no spans. The grading path always builds it in grading mode.
*Reads:* tool calls. *Writes:* tool results, tool spans → `evidence/raw`.

**Fault injector**
Applies the fault profile per tool: error before commit, timeout after commit, added latency, partial or malformed result, stale read. Profile `none` is the control. Each profile has a version and states if it is recoverable. Off in grading mode.
*Reads:* fault profile, tool call. *Writes:* faulted tool result, `ttg.fault.injected` event, fault manifest → `evidence/raw/<run_id>/fault_manifest.json`.

**State evidence recorder**
Records the DB hash before and after each mutating tool call, and a JSON diff of changed records. Records the `db.json` hash as the identity of the initial state.
*Reads:* mutating tool calls, DB. *Writes:* `ttg.state.hash_before`, `ttg.state.hash_after`, `ttg.state.diff` event → inside spans.

**Telemetry and exporter**
Sets the OTel span context per run, because τ²-Bench runs 3 threads. Writes the full span set to a local file, sends a copy over OTLP to Langfuse, and writes `ttg.span_count` on the root span. Sends a full copy to a debug project and a blind copy, without fault events, to the review project.
*Reads:* spans. *Writes:* `spans.otlp.json` → `evidence/raw` (true copy); OTLP streams → Langfuse (copies).

**τ²-Bench runner record**
The Results JSON from τ²-Bench. It is an independent record of each run.
*Reads:* runs. *Writes:* `results.json` per batch → `evidence/raw/<batch_id>/results.json`.

**Langfuse (self-hosted)**
Shows traces, holds the annotation queue for human review, and holds mirrored dataset versions with `sourceTraceId`. The review queue lives in the blind review project. Each review item links to the blind digest of its run. Pipeline logic never reads it.
*Reads:* OTLP spans, queue items, dataset mirror. *Writes:* human labels → Langfuse Postgres and ClickHouse (copy only).

### B.2 Pipeline A: ingest and detection

**Normalizer**
Joins spans, Results JSON, and fault manifest into one canonical run record per run, with nested steps. Deduplicates spans by span ID. Orders steps by parent IDs and `ttg.turn_idx`. Keeps only the used attempt of each run and counts the other attempts as cost. Puts the answer key into a separate oracle group, and offers a production view without it. Writes the run digest of each run in a blind form and an oracle form.
*Reads:* raw files. *Writes:* run records → `evidence/canonical/runs.parquet`; run digests → `evidence/canonical/digests/`.

**Completeness check**
Compares received spans with `ttg.span_count`, and tool calls in spans with the Results JSON. Marks `evidence_incomplete`.
*Reads:* raw files, run records. *Writes:* completeness flags, span loss rate → `runs.parquet`.

**Run records store**
One row per run with nested steps. DuckDB queries it with SQL. It can be deleted and rebuilt at any time.
*Reads:* normalizer output. *Writes:* SQL query results. *Lives in:* `runs.parquet`.

**Run digests**
A short, readable text form of each run: numbered turns, each tool call with compact arguments and result, the DB diff at each write, and the termination reason. Internal IDs stay visible. Each cut in a compact text names the span with the full content. The blind form comes from the production view only: no reward, no fault events, no gold actions, no task text. The oracle form adds the answer key. Derived data: it can be deleted and rebuilt from raw evidence at any time. Each digest states its digest format version and the hash of its source run record. A check rebuilds digests whose format version or source hash is out of date.
*Reads:* run records (production view for the blind form). *Writes:* blind form → `evidence/canonical/digests/blind/`; oracle form → `evidence/canonical/digests/oracle/`; a link to the blind form → Langfuse review item.

**L1 rule detectors**
Deterministic checks: schema error, unknown ID, write without confirmation, duplicate write, second modify, state-diff checks. A rule that fires wins over the L2 label. Also computes the implicit signals: unneeded transfer, repeated user request, length above the 90th percentile, and user frustration (judge-based). Signals are soft findings for routing only.
*Reads:* production view of run records. *Writes:* findings with rule or signal ID and evidence span → `runs.parquet` (findings table).

**L2 LLM classifier**
Gives one primary label for the first failure. Uses the fixed taxonomy, few-shot examples, L1 evidence, and an `other` option. Gives a raw confidence value and a calibrated confidence value. Comes from a different model family than the agent. The judge runs behind one interface, and each finding records the judge backend, the model ID, and the pinned version.
Its input is the blind digest of the run. Each finding records the digest format version.
*Reads:* blind digest, production view of run records, L1 findings, taxonomy, calibration map. *Writes:* label, rationale, confidence → findings table.

**Router**
Sends each run to `AUTO_REJECT`, `AUTO_CANDIDATE`, or `HUMAN_QUEUE`. Adds a random 10% audit sample of each automatic lane to `HUMAN_QUEUE`. Uses only validated, calibrated judges for automatic lanes. Adds the good-run sample (runs with no finding, spread across tasks) to `HUMAN_QUEUE` with the reason `good_sample`. Respects the daily queue cap. Does not read the reward or the fault manifest.
*Reads:* L1 findings, implicit signals, L2 labels, funnel config. *Writes:* lane and queue reason per run → findings table; queue items → Langfuse review project.

**Ground-truth scorer**
Scores L1, implicit signals, L2, router lanes, safety rules, and the converter against the fault manifest, reward, human labels, and the τ²-Bench task. Runs the gold path on valid tests as an oracle-only metric. Reports the share of `good` verdicts whose run has a correct DB outcome. Compares production mode with oracle mode. Reads the oracle form of the run digest. It is the only Pipeline A component that reads the answer key.
*Reads:* findings, ground truth. *Writes:* accuracy tables (TPR, TNR, κ, precision, recall, localization, gold-path share) → analysis reports.

### B.3 Pipeline A: review and curation

**L3 human review**
Labels `other` items, low-confidence items, conflicts, suspected simulator faults, task defects, the audit sample, and the good-run sample. Labels only the first failure, and writes a free-text note. Gives the verdict `good` when the whole run is correct; only a human can do this. Works in the blind view and reads the blind digest, with no reward and no fault events. Labels a blind 10% sample again after at least 2 weeks for test-retest agreement.
*Reads:* queue items in the Langfuse review project, blind digests. *Writes:* human labels → Langfuse, then exported.

**L4 taxonomy owner**
Builds the first taxonomy by open coding and axial coding on about 100 failing traces. Approves new versions with an old-to-new code map. Only this human creates, merges, splits, or renames modes.
*Reads:* labels, `other` notes. *Writes:* taxonomy version → `taxonomy/vN.yaml`.

**Label export**
Copies new human labels from Langfuse to git. Only adds lines. Uses the Langfuse score ID to skip labels that it already exported.
*Reads:* Langfuse labels. *Writes:* label lines → `datasets/labels/labels.jsonl`.

**Judge calibration**
Splits human labels into train 10–20%, dev 40–45%, and test 40–45%. Fits the calibration map per judge version on the dev split. Measures TPR, TNR, κ, and ECE per failure mode on the frozen test split. Uses runs with the verdict `good` as the negatives for TNR. Marks a judge as validated. Sets each lane threshold from the target error rate.
*Reads:* `labels.jsonl`, L2 outputs. *Writes:* validated judge list, calibration maps, thresholds, corrected rates → analysis reports, config.

**Converter**
Turns a confirmed incident into an `EvalCase` with the role `fix_target`. Turns a good run, within the cap per source task, into an `EvalCase` with the role `guard` and the source kind `good`. Works fixture-blind: writes a user scenario, the fault condition, the expected outcome, and checks from the trace only. Falls back to the τ²-Bench task with `fixture_source=privileged`; this fallback is outside production mode.
*Reads:* incident or good verdict, label, run record. *Writes:* `EvalCase` draft → working area.

**Case validator (replayability check)**
Rebuilds the case from the case alone, and runs v1 on the converted case for 4 trials with reproduction seeds. A case from a failure must fail in at least 2 of 4 trials. A case from a good run must pass in at least 3 of 4 trials. Does not run the gold path in production mode. Sends a failed case from the automatic lane to the human queue.
*Reads:* `EvalCase` draft. *Writes:* `validation` fields, pass or fail → `EvalCase`.

**Dataset store, tiers, and promotion**
Holds `candidate` and `blocking` cases, each with the role `fix_target` or `guard`. Promotes by rule (a step-referenced behavior rule, 2 of 4 reproduction, and a pass by a second agent version) or by a human. Puts valid good-run cases directly in the blocking tier as guards, promoted by human. After a release ships, turns its fixed targets into guards in a new version. Counts good-run cases apart in the manifest. Publishes immutable numbered versions with a hash, and mirrors each version to Langfuse.
*Reads:* validated cases. *Writes:* dataset version, manifest hash → `datasets/retail-regression/vN/manifest.jsonl`.

### B.4 Pipeline B and drift

**Trial runner**
Calls `run_single_task(task, trial, seed)` for each case, trial, and arm, with 4 trials and matched seeds from the gate namespace. Runs the regression suite and the capability suite. Rebuilds `resimulate` and `prefix` cases. Stops at the gate cost cap.
*Reads:* dataset version, test split, agent versions. *Writes:* runs (traces) → `evidence/raw`.

**Grader**
Uses τ²-Bench `reward_info` for runs with profile `none`, with the wrapper in grading mode. Uses only the live-state grade for faulted runs, with τ²-Bench inline grading off. Records the DB part and the NL part separately, and `grade_source`.
*Reads:* run records, gold DB hash, expected outcome per fault profile. *Writes:* outcome per trial → `runs.parquet`.

**Statistics**
Per-case mean, paired differences, SE clustered by τ²-Bench task, cluster bootstrap CI, McNemar cross-check, pass^k per arm, safety-flag rate per arm, and the MDE per suite. Reports results per case kind, per tier, per role, and per source kind.
*Reads:* graded trials. *Writes:* paired results → gate report.

**Gate rules**
Applies the ordered rule list. Margins come from the null and planted pairs and are never below the MDE. Candidate cases and fix targets never cause FAIL.
*Reads:* paired results, completeness flags, safety flags, cost. *Writes:* PASS, FAIL, or REVIEW with reasons → gate report.

**Gate report**
Records the result, each reason, trace links, the identity block, dataset version and hash, snapshot name, the MDE per suite, fixed and not fixed targets, guard counts and results per source kind, config values and hash, and the production stages not covered.
*Reads:* gate rule output. *Writes:* report file → `reports/gates/`.

**Drift experiments**
Compares two windows with one known shift, and A/A windows. Uses χ² or JSD, KS, and a two-proportion test, with multiple-testing correction. Built after the first gate works.
*Reads:* run records of two windows. *Writes:* drift report with power and false alarm rate → analysis reports.

### B.5 Sharing and reproducibility

**Demo sample**
About 30–50 runs with raw files (a few MB). Lets anyone run the pipeline with no API keys.
*Reads:* selected raw runs. *Writes:* fixture → `demo/` in git.

**Snapshot publisher**
Packs the raw evidence of one experiment into one archive, for example `evidence-2026-11-v1.tar.zst`. Publishes it to Hugging Face Datasets or a GitHub Release. Writes the SHA-256 to the lock file.
*Reads:* `evidence/raw`. *Writes:* archive → external host; lock entry → `snapshots.lock` in git.

**Langfuse loader**
Replays raw OTLP files into any Langfuse instance.
*Reads:* snapshot or `evidence/raw`. *Writes:* traces → Langfuse (copy).

**Rebuild scripts**
Run τ²-Bench again with the same seeds and agent versions. Results are similar, not identical, because LLMs are not deterministic.
*Reads:* seeds, versions, dataset version. *Writes:* new raw evidence → `evidence/raw`.

**Demo app**
Reads published Parquet and gate reports in the browser, for example a static site with DuckDB-WASM. The build plan decides hosting.
*Reads:* published Parquet, gate reports. *Writes:* read-only views; no store.

## Appendix C. Data contracts

The build plan fixes the exact field and column names. These contracts fix the content.

Two rules apply to every contract:

- **Schema version.** Every contract carries a `schema_version`. A reader that sees an unknown version stops. So a schema change never breaks old manifests or old reports without notice.
- **Canonical JSON.** Each file that we hash uses canonical JSON: sorted keys, one fixed float format, UTF-8, and LF line ends. The same content then gives the same hash on every machine.

### C.1 Trace contract

The trace uses the OTel GenAI semantic conventions at one pinned version. Project fields use the `ttg.*` namespace. Content capture is on.

```text
trace (root span "ttg.run")
  required: ttg.schema_version, ttg.run.id, ttg.attempt, ttg.task.id, ttg.trial,
            ttg.seed, ttg.seed.namespace, ttg.source (live|imported),
            gen_ai.agent.name, gen_ai.agent.version, ttg.semconv.version,
            ttg.tau2.commit, ttg.env.db_hash_initial, ttg.fault_profile.id
  at end:   ttg.termination_reason, ttg.env.db_hash_final, ttg.span_count
span chat
  required: gen_ai.operation.name, gen_ai.provider.name, gen_ai.request.model,
            gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, ttg.turn_idx
span execute_tool
  required: gen_ai.tool.name, gen_ai.tool.call.id, ttg.tool.mutates_state, ttg.tool.error
  if mutating: ttg.state.hash_before, ttg.state.hash_after, event ttg.state.diff
  if faulted:  event ttg.fault.injected (fault_id, kind, committed: true|false)
```

Span tree shape:

```text
ttg.run
└── invoke_agent retail_agent            (INTERNAL)
    ├── chat gpt-4.1                     (CLIENT)   → response with tool_calls [c1, c2]
    ├── execute_tool get_order_details   (INTERNAL) gen_ai.tool.call.id=c1
    └── execute_tool get_user_details    (INTERNAL) gen_ai.tool.call.id=c2
```

Tool spans link to the model call through `gen_ai.tool.call.id`, not through timestamps. Evaluation results use the `gen_ai.evaluation.result` event, parented to the evaluated span. The blind copy for review leaves out `ttg.fault.injected` events and `ttg.fault_profile.id`. The wrapper emits no spans in grading mode.

### C.2 Fault manifest

```text
fault_manifest.json (one per run)
  schema_version, run_id, attempt, fault_profile.id, fault_profile.version, seed
  fault_profile.recoverable (true|false)
  expected_outcome (only if not recoverable), for example: no refund, and the user is told
  faults[]: fault_id, tool_name, gen_ai.tool.call.id, kind
            (error_before_commit | timeout_after_commit | latency | partial | malformed | stale_read),
            committed (true|false), injected_at
  telemetry_faults[] (later): kind (drop | duplicate | reorder | outage | crash), span_ids
```

### C.3 Run record

One row per run in `runs.parquet`.

```text
RunRecord
  schema_version
  identity:  run_id, attempt, attempt_used (true|false), trace_id, batch_id, task_id,
             split (train|test), trial, seed,
             seed_namespace (selection|reproduction|validation|gate|holdout),
             source (live|imported), mode (production|oracle)
  agent:     agent.name, agent.version, model, prompt_hash, code_commit
  setup identity: user_sim_model, judge models + versions (L2, behavior, signals),
             nl_assertion_model, tau2_commit, semconv_version,
             fault_profile_id + version, config_hash
  env:       db_hash_initial, db_hash_final
  outcome:   termination_reason
  oracle:    reward, reward_db, reward_nl, grade_source (tau2|live_state), db_ok,
             fault_ids            # left out of the production view
  evidence:  span_count_expected, span_count_received, evidence_incomplete, duplicate_spans
  steps[]:   turn_idx, kind (chat|execute_tool), tool_name, tool_call_id, args, result,
             error, mutates_state, hash_before, hash_after, state_diff,
             fault_id             # left out of the production view
  cost:      input_tokens, output_tokens, cost_usd, latency_ms, cost_of_unused_attempts
  findings[]: layer (L1|L2), kind (rule|implicit_signal|judge), rule_or_judge_id, version,
             label, confidence_raw, confidence_calibrated, step_ref
  route:     lane (AUTO_REJECT|AUTO_CANDIDATE|HUMAN_QUEUE), audit_sample (true|false),
             queue_reason
  digest:    digest_format_version, blind_digest_path,
             oracle_digest_path   # left out of the production view
```

### C.4 Label line

One JSON object per line in `datasets/labels/labels.jsonl`. The file only gets new lines.

```text
{schema_version, trace_id, run_id, verdict (failure | good), label, note,
 first_failure_step, is_sim_fault, is_task_defect, queue_reason, saw_oracle,
 digest_format_version,
 reviewer, labelled_at, taxonomy_version, langfuse_score_id,
 purpose (label | retest)}
```

| Field | Why it exists |
|---|---|
| `verdict` | `failure` for a run with a failure label. `good` when the reviewer confirms that the whole run is correct. A `good` line has no failure `label` and no `first_failure_step`. It needs `saw_oracle = false`, `is_sim_fault = false`, and `is_task_defect = false`. |
| `note` | Free text on the first failure. Open coding needs it. For a `good` verdict, an optional reason. |
| `first_failure_step` | The step where the failure starts. It scores step localization. |
| `is_sim_fault`, `is_task_defect` | These runs never become tests of the agent. |
| `queue_reason` | Why the router sent the run to a human, for example `audit` or `good_sample`. Audit error rates per lane need it, or they are biased. |
| `digest_format_version` | The digest format that the reviewer read. A format change can change labels. |
| `saw_oracle` | True when the reviewer saw the reward or fault events. Such labels are not used to score judges. |
| `langfuse_score_id` | Lets the export skip labels that it already copied. |
| `purpose` | `retest` marks a test-retest label. It does not replace the first label. |

A correction is a new line with a later `labelled_at`. The newest `label` line for a trace and reviewer wins. This is also how a reviewer changes a verdict from `good` to `failure`. The next dataset version then removes the good-run test.

### C.5 EvalCase

```text
EvalCase
  schema_version, case_id, dataset_version, kind (resimulate | prefix)
  source: kind (failure | good), run_id, trace_id,
          incident_id (failure only), good_label_ref (good only: trace_id + labelled_at),
          failure_mode (from taxonomy; failure only), split = train, source_agent_version
  setup:  tau2_task_id, db_hash_initial, fault_profile + version, recoverable,
          expected_outcome per profile (if not recoverable),
          message_prefix (prefix kind only)
  user:   scenario (fixture-blind or privileged), fixture_source
  checks: outcome (gold DB hash or expected state diff; for good: the DB change of the run)
          behavior (rule ids, judge ids + judge versions; for good: rules that must not fire)
  validation: reproduced_on_v1 = c/n trials (failure only; reproduction seeds),
          passes_on_source = c/n trials (good only; reproduction seeds; needs >= 3 of 4),
          second_agent = agent version + c/n trials (validation seeds; failure only),
          gold_path_passes (oracle-only metric; not a condition in production mode)
  tier:   candidate | blocking, promoted_by (rule | human), promoted_at,
          evidence_kind (step_rule | outcome_only | judge | human_good)
  role:   fix_target | guard, role_since (dataset version), fixed_by (release, if any)
          # source kind good: tier = blocking, promoted_by = human,
          #                   evidence_kind = human_good, role = guard from the start
```

The `prefix` kind loads its message prefix through τ²-Bench `initial_state.message_history`. Its tool results replay through `set_state`, so faulted prefixes need the live-state grade. The replayability conditions are in [section 4.5](#45-how-an-incident-becomes-a-test). Only `evidence_kind = step_rule` allows promotion by rule. A case with source kind `good` enters the blocking tier only after `passes_on_source` reaches the pass threshold.

### C.6 Dataset manifest

```text
datasets/retail-regression/vN/manifest.jsonl
  one line per EvalCase (fields of C.5)
manifest hash = SHA-256 of the manifest file bytes, in canonical JSON
version metadata: schema_version, version, parent_version, created_at, taxonomy_version,
                  case_count per tier, kind, role, and source kind (failure | good),
                  good-run cases per source task and the cap per source task,
                  manifest_hash,
                  role changes (fix_target -> guard) and the release that caused them
```

A published manifest never changes. The Langfuse mirror sets `sourceTraceId` on each item.

### C.7 Gate report

```text
GateReport
  schema_version
  result: PASS | FAIL | REVIEW
  reasons[]: rule, metric, value, threshold, trace links (trace_id list)
  identity: v1 and v2 (version, model, prompt hash, code commit),
          user_sim_model, judge models + versions, nl_assertion_model,
          tau2_commit, fault profile ids + versions, gate config hash
  inputs: dataset_version, manifest_hash, evidence_snapshot (name + SHA-256),
          trials per case = 4, seed_namespace = gate, seeds, suites (regression, capability)
  power:  MDE per suite and for the guard tests, SD used, number of tasks
  statistics per suite, per case kind, per tier, per role:
          pass rate per arm (DB part), NL part per arm (judge metric),
          paired diff, clustered SE, bootstrap CI, McNemar result,
          pass^k per arm, safety-flag rate per arm, cost and latency ratio
  fix targets: per test, fixed | not fixed
  guards: count and paired results per source kind (good run | fixed target)
  evidence: runs expected, runs received, evidence_incomplete count,
          cost used, cost cap reached (true|false)
  config: margin, guard_margin, k_margin, safety_margin, fix threshold, limits,
          cost cap (each margin >= MDE)
  not covered: shadow, canary, online A/B
```

The ordered gate rules are in [section 5.5](#55-the-gate-rules).

### C.8 Grade rule

```text
grade(run)                                    # in the grader; Pipeline B may read gold
  the grading path builds retail_ttg in grading mode (no faults, no spans)
  if run.fault_profile == none:
    use tau2 reward_info                      # default evaluator, strict replay
    reward_db = DB part
    reward_nl = NL part, if the task has NL assertions
    record grade_source = "tau2"
  else:                                       # tau2 inline grading is off for this run
    if fault_profile.recoverable:
      reward_db = (run.db_hash_final == gold_db_hash(task))   # gold from task actions
    else:
      reward_db = (final state matches the case's expected outcome for this profile)
    reward_nl = NL assertions, if the task has them
    record grade_source = "live_state"
  gate outcome metrics use reward_db
  reward_nl is a judge metric: it can give REVIEW, never FAIL or PASS on its own
```

Faulted runs need this rule. Strict replay raises an error when a recorded write result differs from the real tool result, and the runner then runs the whole conversation again.

### C.9 Router rule

```text
route(run)                     # production view: no reward, no fault events, no task text
  if all L1 rules pass and no implicit signal
     and validated L2 judge says clean
     with calibrated confidence >= t_reject                    -> AUTO_REJECT   (no case)
  if suspected simulator fault or task defect                  -> HUMAN_QUEUE
  if L1 rule and L2 judge disagree                             -> HUMAN_QUEUE
  if L1 hard evidence (a behavior rule with a step reference)
     or (validated L2 judge on a known mode
         with calibrated confidence >= t_candidate)            -> AUTO_CANDIDATE
  else                                                         -> HUMAN_QUEUE
  also: audit_rate (10%) of AUTO_REJECT and of AUTO_CANDIDATE  -> HUMAN_QUEUE
  also: good_sample of runs with no rule finding and no implicit signal,
        spread across tasks                                    -> HUMAN_QUEUE (queue_reason good_sample)
  queue: at most queue_cap items per day; the rest wait in a backlog
  notes: an implicit signal only moves a run toward HUMAN_QUEUE; it is never hard evidence
         reproduction is checked later, by the validator, on the converted test
         t_reject and t_candidate come from the target error rate of each lane

promote(case)                                                  # candidate -> blocking
  if evidence_kind == step_rule
     and v1 fails the converted case in >= 2 of 4 trials
     and a second agent version passes it in >= 1 of 4 trials  -> blocking, promoted_by rule
  else                                                         -> human decides

admit_good(case)                                               # source kind good
  if the human verdict is good (blind view, train split)
     and the case is within the cap per source task
     and v1 passes the converted case in >= 3 of 4 trials      -> blocking, role guard, promoted_by human
  else                                                         -> not a test; the label stays a TNR negative
```

### C.10 Where each kind of data lives

| Data | True copy | Copies | How it changes |
|---|---|---|---|
| Spans, Results JSON, fault manifests | `evidence/raw` (local files) | Langfuse, evidence snapshot | Never |
| Run records | `runs.parquet` | Published Parquet for the demo app | Rebuilt from raw |
| Run digests | `evidence/canonical/digests/` (blind and oracle folders) | Link to the blind form on each Langfuse review item | Rebuilt from raw; new digest format version on a format change |
| Human labels | `datasets/labels/labels.jsonl` | Langfuse (where they are entered) | New lines only |
| Taxonomy | `taxonomy/vN.yaml` | None | New version with code map |
| Dataset versions | `datasets/<name>/vN/manifest.jsonl` | Langfuse dataset copy | New version with hash |
| Gate reports | `reports/gates/` | Demo app | Never |
| Snapshot identity | `snapshots.lock` | None | One new entry per snapshot |
| Funnel and gate config | Config file in git | Recorded in every report with its hash | New commit; reports name the hash |

### C.11 Run digest

One text file per run and form. The digest is derived data. The run record and the raw evidence win when they disagree.

```text
RunDigest
  schema_version, digest_format_version, form (blind | oracle)
  source:   run_id, attempt, trace_id, run_record_hash, normalizer_version
  header:   task_id, split, trial, seed_namespace, mode,
            agent version + model, fault_profile.id (oracle form only)
  turns[]:  turn_idx (numbered from 1), speaker (user | agent), text (compact)
            tool_calls[]: tool_name, tool_call_id, span_id,
                          args (compact), result (compact), error,
                          db_change (state diff of changed records; writes only)
                          fault (oracle form only: fault_id, kind, committed)
  end:      termination_reason, evidence_incomplete, span_count received / expected
  oracle form only: reward_db, reward_nl, grade_source, gold actions, task text
  compact rule: a cut text ends with a cut mark and the span_id of the full content
```

The blind form never contains a field marked "oracle form only". A check scans each blind form for these fields before the link goes to Langfuse. Internal IDs (run, trace, task, tool call, span, order, and user IDs) stay in both forms. A change to the layout or to the compact rules makes a new `digest_format_version`.

## Appendix D. Measurement details

### D.1 What each component is scored against

| Component | Scored against | Metrics |
|---|---|---|
| Completeness check | Telemetry fault manifest (later) | Detection rate per pipeline fault kind; span loss rate |
| L1 fault detectors | Fault manifest | TPR, TNR, step localization accuracy |
| L1 outcome detectors | τ²-Bench reward or live-state grade | TPR, TNR |
| L1 implicit signals | τ²-Bench reward, in oracle mode | Precision and recall per signal |
| L2 classifier and judges | Human labels with `saw_oracle = false`, split train 10–20% / dev 40–45% / test 40–45% | TPR, TNR, κ per failure mode on the frozen test split (`good` verdicts are the TNR negatives); ECE and Brier score after calibration |
| Router lanes | Human labels on the 10% audit sample of each lane | Audit error rate per lane; automatic share |
| L3 human reviewer | The same reviewer, on a blind 10% sample, at least 2 weeks later | Test-retest agreement (κ), for failure labels and `good` verdicts |
| Good-example set | τ²-Bench reward or live-state grade, in oracle mode | Share of `good` verdicts with a correct DB outcome; number of source tasks covered; good-run tests per source task |
| Run digest | Raw evidence and the run record | Share of blind digests that pass the answer-key field scan; share of digests that match the current format version and source hash |
| L4 taxonomy | New traces | Saturation (no new mode in the last 20 traces); `other` rate |
| Converter | τ²-Bench task | Share of correct goal and outcome; share of valid cases; share of `privileged` fallbacks |
| Validator | Gold path from the task's gold actions (oracle-only metric) | Share of valid tests whose checks accept the gold path |
| Promotion rule | Audit sample of auto-promoted cases; second-agent results | Share of bad blocking cases |
| Safety rules | v1 runs | TNR per rule, measured before the rule can give FAIL |
| Production mode | The same batch in oracle mode | Difference in automatic share, audit error, human load, and share of bad blocking cases |
| Gate | Agent pairs with known answers | Correct answer on fix (PASS), planted (FAIL), and null (no difference) pairs |
| Drift experiments | Known shifts and A/A windows | Power per signal; false alarm rate after correction |

### D.2 Measurement rules

- Report TPR and TNR separately. Raw agreement misleads when failures are rare.
- Use the Rogan-Gladen correction for judge-based failure rates when TPR + TNR − 1 is not close to 0.
- An L2 judge is "validated" only after it passes the TPR and TNR threshold on held-out human labels. The Langfuse calibration guide uses 0.90 TPR and 0.90 TNR as an example. The build plan sets the project threshold.
- κ (Cohen's kappa) measures agreement between the judge and human labels beyond chance.
- A validated judge also needs a calibration map. Fit it on the dev split (isotonic regression, or Platt scaling for small sets). Measure the ECE on the test split.
- The router uses only calibrated confidence values. A new judge version or a new judge prompt needs a new calibration map.
- For each automatic lane, choose the lowest threshold whose error on the dev split stays below the target error rate of the lane. The audit sample checks the real error rate.
- The judge comes from a different model family than the agent.
- Score judges only on labels with `saw_oracle = false`.
- Use every label line with the verdict `good` as a negative for TNR. The cap per source task limits tests, not negatives.
- A new digest format version changes the judge input. It needs a new calibration map, as a new judge prompt does.

### D.3 Gate statistics

- Per-case score is the mean over 4 trials.
- Paired difference: `d_i = s_i^v2 − s_i^v1`.
- SE is clustered by τ²-Bench task. The CI comes from a cluster bootstrap. McNemar's test on per-case pass or fail is a cross-check.
- Power: `n ≈ ((z_{1−α/2} + z_power) · sd_d / δ)²`.
- Minimum detectable effect: `MDE ≈ (z_{1−α/2} + z_power) · sd_d / √n = 2.8 · sd_d / √n` at α = 0.05 and 80% power. Published 4-trial runs give `sd_d` = 0.3–0.4 per task. On the 40 capability tasks, the MDE is then 2.8 × 0.3 / √40 ≈ 13 points to 2.8 × 0.4 / √40 ≈ 18 points. The guard tests have their own MDE, from their own count.
- Each gate report states the MDE of each suite. No margin can be smaller than the MDE of its suite.
- When the CI half-width is larger than the margin, the result is REVIEW.
- Safety rule: compare the v2 safety-flag rate with the v1 rate. With a per-trial false-flag rate *f* and *N* trials, P(at least one flag) = 1 − (1 − *f*)^*N*. So an "any flag" rule fails almost every gate.
- A power analysis from a pilot run checks n = 4.
- Adaptive trial counts can come later, with a correction for repeated looks at the data.

### D.4 Drift statistics

- χ² or JSD on tool-usage mix and termination reasons.
- KS on trajectory length and latency.
- Two-proportion test on failure rate.
- A multiple-testing correction across all signals.

## Appendix E. Pipeline failure modes, full list

Each row names one way the pipeline itself can fail, its effect, and how the design detects or prevents it.

### E.1 Capture and ingest

| Failure mode | Effect | Detection or prevention |
|---|---|---|
| Spans are dropped | Incomplete history; a missed tool call | Completeness check compares received spans with `ttg.span_count` and the Results JSON. Run gets `evidence_incomplete`. Gate gives REVIEW. |
| Agent crashes before export | Final spans missing | The runner record (Results JSON) is kept separately. Exporter flushes on shutdown. Completeness check marks the run. |
| Duplicate spans arrive | False retry or false duplicate-write finding | Normalizer deduplicates by span ID. Duplicate writes come from state diffs, not span counts. |
| Spans arrive out of order | Wrong first-failure step | Normalizer orders by parent IDs and `ttg.turn_idx`, not by arrival time. |
| Collector or Langfuse is down | Lost or late copy in the viewer | The local file is the true copy (Rule 1). The loss shows as a difference. Telemetry does not block the run. |
| Instrumentation misses a tool call | Unsafe action not detected | All tool calls pass through `get_response()`. Completeness check compares tool calls with the Results JSON. |
| Normalizer has a bug | Wrong run records | Raw evidence never changes (Rule 2). Rebuild `runs.parquet` (Rule 3). |
| Imported runs mix with live runs | Wrong drift or detector figures | Every run has `ttg.source`. Analyses filter on it. |
| The runner retries a run, or a batch resumes | Partial evidence from several attempts; double counts | Each attempt has its own number. Only the used attempt counts. The normalizer counts the others as cost. |
| A schema changes | Old manifests and hashes cannot be checked again | Every contract has a `schema_version`. Hashed files use canonical JSON. |
| A run digest is out of date with the raw evidence (old format, old normalizer, or a bug) | Reviewer or judge reads wrong or missing steps | The digest is derived data and never the true copy. It records its format version and the hash of its source run record. A check rebuilds out-of-date digests. Raw evidence wins. The reviewer can open the full trace in Langfuse. |

### E.2 Detection and labelling

| Failure mode | Effect | Detection or prevention |
|---|---|---|
| Agent reports success, but state is wrong | False success label | Outcome comes from the DB hash, not from the agent text. |
| Faulted run graded by strict replay | Grader error, wrong grade, or the runner runs the conversation up to 3 more times | Faulted runs skip τ²-Bench inline grading and use only the live-state grade with `grade_source=live_state`. |
| Grading replay goes through the wrapper | Faults injected again; extra spans | The grading path builds the wrapper in grading mode: no faults, no spans. |
| A fault makes the correct DB impossible to reach | Correct behavior graded as a failure | Each fault profile states if it is recoverable. Faulted tests use only recoverable profiles, or state the expected outcome per profile. |
| Pipeline A reads the answer key | Results look better than production can be; circular scores | Production mode and the access table. Oracle mode only for comparison. |
| Reviewer sees the reward or the injected fault | Labels copy the answer key; judge accuracy is overstated | Blind view. `saw_oracle` on each label. Judges are scored only on blind labels. |
| An implicit signal fires on correct behavior, for example a transfer that the policy requires | False routing to humans | Signals only route; they are never hard evidence. Precision and recall are measured in oracle mode. |
| L1 rule flags normal behavior | False alerts | Rules are scored on runs with profile `none` and reward = 1. TNR is reported. |
| L2 classifier is wrong or drifts | Wrong labels; bad automatic cases | Only validated judges feed automatic lanes. Audit sample measures error per lane. Labels re-calibrate the judge. |
| LLM groups different failures together | Misleading root cause | Only the L4 human changes the taxonomy. Each item keeps its own evidence. Reviewers can relabel. |
| Simulator fault looks like an agent failure | Bad eval case | Router sends suspected simulator faults to humans. Label excludes the run from eval cases. Outcome-only failures need a human to promote. |
| Judge confidence is too high | Wrong automatic lanes | Calibration map per judge version. Lane thresholds from a target error rate. Audit sample per lane. |
| Labels exist only in Langfuse | Lost ground truth; vendor lock | Label export to `labels.jsonl` in git. |
| The blind digest contains part of the answer key | Labels and judge input copy the answer key | The blind form comes from the production view only. A field scan checks each blind form before its link goes to Langfuse. |
| The compact form cuts the evidence of a failure | Missed failure, or a wrong `good` verdict | Each cut has a mark and the span ID of the full content. The reviewer opens the full span. |
| The digest format changes | Judge or reviewer behavior shifts with no agent change | A format change makes a new digest format version. The judge needs a new calibration map. Label lines and findings record the format version. |

### E.3 Tests and datasets

| Failure mode | Effect | Detection or prevention |
|---|---|---|
| Case cannot be replayed | Test that never fails or always fails | Replayability check: rebuild from the test, and 2 of 4 on v1 on the converted test. A second agent version runs the test before promotion by rule. A case that every agent always fails is flagged as broken. The gold-path share is reported as an oracle-only metric. |
| Trace lacks initial state | Invalid replay test | `ttg.env.db_hash_initial` is required. A run without it stays an incident. |
| Dataset changes silently | Pass rate changes with no agent change | Versions never change (Rule 4). Gate report names version and hash. |
| Bad case auto-promoted to blocking | False FAIL in the gate | Auto-promotion needs a behavior rule with a step reference, reproduction, and a pass by a second agent version. Outcome-only failures need a human. Audit sample of auto-promoted cases. |
| Regression tests come from the capability split | The capability result is too good | Pipeline A uses the train split only. |
| The gate reuses a selection seed | v1 fails again by construction; v2 looks better than it is | Separate seed namespaces. Each run records its namespace. |
| The good-example set is too narrow | Guards protect only a few tasks or only easy paths | Good-run sample across tasks. Cap per source task. The manifest and the gate report show good-run tests per source task. |
| A run marked good is not really good | A guard protects wrong behavior | Only a human gives the verdict `good`. Test-retest covers good verdicts. In oracle mode, the scorer reports the share of good runs with a correct DB outcome. A corrected label removes the test in the next version. |
| A good-run test is flaky | False FAIL on a guard | v1 must pass the converted test in at least 3 of 4 trials. The gate compares v2 with v1 on the same seeds. |

### E.4 Gate, drift, and sharing

| Failure mode | Effect | Detection or prevention |
|---|---|---|
| Gate noise looks like a regression | False FAIL | 4 trials, paired seeds, clustered SE, bootstrap CI. Margins calibrated on the null pair. |
| A real drop is smaller than the MDE | False PASS | Each report states its MDE. Margins are never below it. An error bar larger than the margin gives REVIEW. |
| A safety rule with a small false-flag rate | FAIL on almost every gate | Comparative rule: v2 flag rate against v1 flag rate. TNR scored on v1 before a rule can gate. |
| A fixed baseline failure fails the gate | False FAIL for a v2 that fixes most targets | Fix targets never cause FAIL. Only guards do. |
| Decision depends only on an LLM judge | Unverified FAIL or PASS | Gate rule gives REVIEW. The NL part of the result is a judge metric. |
| A gate runs out of budget | Partial results | Hard cost cap stops the run. Evidence is incomplete, so the gate gives REVIEW. |
| A report does not name the simulator or judge models | Results cannot be reproduced | Identity block in each run record and gate report. |
| Drift alarm from noise | False drift alarm | A/A windows set the noise floor. Multiple-testing correction. |
| Snapshot file is changed or corrupted | Results cannot be reproduced | SHA-256 in `snapshots.lock`. The loader checks the hash. |
| Rerun gives different results | Others cannot match the numbers | Snapshots hold the exact evidence. Rebuild scripts state that results are similar, not identical. |
| Sensitive data enters traces | Privacy incident | Data is synthetic now. The design requires a new check and redaction before any production trace. |

## Appendix F. Folder layout

The build plan can change module names. It keeps the stores and the git rules.

```text
trace-to-gate/
├── ttg/agent/        # agent v1/v2 (HalfDuplexAgent subclasses)
├── ttg/env/          # instrumented env retail_ttg, fault injector, state evidence
├── ttg/telemetry/    # OTel setup, span helpers, file exporter, Langfuse exporter
├── ttg/ingest/       # normalizer, completeness check, canonical records
├── ttg/detect/       # L1 rules, L2 classifier, router, ground-truth scorer
├── ttg/curate/       # label export, converter, case validator, promotion
├── ttg/dataset/      # dataset versions, manifests, Langfuse mirror
├── ttg/gate/         # trial runner, grader, paired statistics, gate rules, report
├── ttg/drift/        # window comparison experiments
├── ttg/share/        # snapshot publisher, Langfuse loader, rebuild scripts
├── evidence/                              # NOT in git (large); system of record for raw evidence
│   ├── raw/<run_id>/spans.otlp.json           # Rule 2: never changed
│   ├── raw/<run_id>/fault_manifest.json       # Rule 2: never changed
│   ├── raw/<batch_id>/results.json            # Rule 2: never changed
│   ├── canonical/runs.parquet                 # Rule 3: can be rebuilt at any time
│   ├── canonical/digests/blind/<run_id>.md    # Rule 3: run digest, blind form; linked from Langfuse
│   └── canonical/digests/oracle/<run_id>.md   # Rule 3: run digest, oracle form; oracle mode only
├── datasets/                              # in git
│   ├── retail-regression/v3/manifest.jsonl    # Rule 4: never changed after publication; failure and good-run cases
│   └── labels/labels.jsonl                    # Rule 4: only new lines are added; failure labels and good verdicts
├── taxonomy/                              # in git
│   └── v2.yaml                                # Rule 4: with a map from v1 codes to v2 codes
├── config/                                # in git; funnel settings, lane thresholds, margins, cost caps
├── reports/gates/                         # in git; names dataset version, hash, snapshot, config hash
├── demo/                                  # in git; 30–50 runs with raw files (a few MB)
│   └── raw/<run_id>/...
└── snapshots.lock                         # in git; snapshot name, URL, SHA-256
```

Size estimate **(inference)**: one run with content capture is about 50–200 KB of spans. 10,000 runs are about 0.5–2 GB. This is why `evidence/` stays out of git.

## Appendix G. Glossary and abbreviations

### G.1 Abbreviations

| Abbreviation | Meaning |
|---|---|
| CI | Confidence interval |
| DB | Database |
| ECE | Expected calibration error |
| JSD | Jensen-Shannon divergence |
| KS | Kolmogorov-Smirnov test |
| LLM | Large language model |
| MDE | Minimum detectable effect |
| NL | Natural language |
| OTel | OpenTelemetry |
| OTLP | OpenTelemetry Protocol |
| SD | Standard deviation |
| SE | Standard error |
| SHA-256 | Secure Hash Algorithm with 256 bits |
| TNR | True negative rate |
| TPR | True positive rate |
| κ | Cohen's kappa |

### G.2 Terms

| Term | Meaning |
|---|---|
| arm | One agent version in a comparison: baseline v1 or candidate v2. |
| access table | The table that says which component may read each part of the answer key. |
| answer key | The τ²-Bench reward, the fault manifest, the gold actions, and the task text. Production never has it. |
| audit sample | A random share (10%) of each automatic router lane, and of rule-promoted tests, that a human checks. |
| axial coding | Grouping of free-text failure notes into named failure modes. |
| blind digest | The blind form of the run digest. It has no reward, no fault events, no gold actions, and no task text. |
| blind view | The review view without the reward and the fault events. It includes a link to the blind digest. |
| blocking tier | Trusted eval cases. A blocking guard can cause FAIL in the gate. |
| calibration map | A function that turns a raw judge confidence into a probability that matches the real error rate. |
| candidate tier | Eval cases that Pipeline B reports but never uses for FAIL. |
| capability suite | The τ²-Bench Retail test split of 40 tasks, run in every gate. |
| case kind | `resimulate` (new conversation from the scenario) or `prefix` (fixed conversation prefix, then live). |
| completeness check | The check that compares received spans with `ttg.span_count` and the runner record. |
| content capture | Recording of message and tool content in spans. |
| dataset version | An immutable, numbered set of eval cases with a manifest hash. |
| demo sample | About 30–50 runs with raw files in git. The pipeline runs on it with no API keys. |
| eval case | A reviewed incident, or a human-confirmed good run, in the form of a test that a runner can execute again. |
| evidence snapshot | One versioned archive of the raw evidence of one experiment, outside git, with its SHA-256 in `snapshots.lock`. |
| fault manifest | The file that lists each fault that the injector applied to a run. |
| fault profile | The configuration that says which faults the injector applies. `none` is the control. Each profile states if it is recoverable. |
| finding | An automatic flag that a detector puts on a run. |
| fix target (`fix_target`) | A test that the baseline fails. The gate reports it as fixed or not fixed. It never causes FAIL. |
| fixture-blind | Conversion from the trace only, with no access to the τ²-Bench task. |
| funnel settings | The config values that limit judge sampling, audits, the human queue, and cost. |
| gate | The rules that turn comparison results into PASS, FAIL, or REVIEW. |
| gold DB hash | The DB hash after the gold actions of a task. |
| gold path | The correct sequence of actions for a task. In production mode, the share of tests that accept it is an oracle-only metric. |
| good-example set | The small set of train-split runs that a human confirmed as correct in the blind view. Its runs are TNR negatives for judges, and, within a cap per source task, guard tests. |
| good-run sample | Runs with no rule finding and no implicit signal that the router sends to the human queue, spread across tasks, so that the reviewer can confirm good runs. |
| grading mode | A mode of the wrapped environment with no faults and no spans. The grading path always uses it. |
| graduated regression case | A blocking guard: a trusted test that the baseline passes. |
| guard | A test that the baseline passes. A paired drop on a blocking guard can cause FAIL. A test from a good run is a guard from the start. A fixed target becomes a guard when a release ships. |
| hard evidence | A behavior rule that points at the step where the failure happened. Only hard evidence can promote a test with no human. |
| identity block | The fields in a run record and a gate report that name every model, version, commit, and config hash that can change a result. |
| implicit signal | A soft L1 finding that hints at a failure without the answer key: an unneeded transfer, a repeated user request, a long conversation, or user frustration. It only routes runs and is never hard evidence. |
| incident | One or more findings that a reviewer confirmed and labelled. |
| L1, L2, L3, L4 | Reviewer layers: rules, LLM classifier, human reviewer, taxonomy owner. |
| live-state grade | Grade of a faulted run by comparison of the final DB hash with the gold DB hash. |
| matched seeds | The same seed for the same case and trial in both arms, from the gate namespace. |
| minimum detectable effect (MDE) | The smallest real difference that the gate finds with 80% power. About 13–18 points on the 40 capability tasks. |
| null pair | A v1 and v2 pair with no real difference. It measures false alarms. |
| open coding | Free-text notes on the first failure of each trace. |
| oracle mode | Pipeline A with the answer key visible. Used only to measure how much the answer key helps. |
| outcome-only failure | A failure with a bad outcome but no behavior rule that points at a step. It needs a human to promote it. |
| pass^k | The probability that all k trials of a task pass. |
| planted regression | A deliberate defect in v2 with a known gate answer: FAIL. |
| production mode | The default mode of Pipeline A. Pipeline A reads only a production view of each run, without the answer key. |
| production view | The run record without the oracle group, the fault IDs, and the fault events. |
| recoverable fault | A fault after which a correct agent can still reach the correct DB. |
| regression suite | The current dataset version from Pipeline A, built from the train split. |
| replayable | In production mode, a case that rebuilds from itself and fails on v1 in at least 2 of 4 trials of the converted test. For a case from a good run: rebuilds from itself and passes on v1 in at least 3 of 4 trials. |
| router | The component that sends each run to `AUTO_REJECT`, `AUTO_CANDIDATE`, or `HUMAN_QUEUE`. |
| run | One τ²-Bench simulation of one task, one trial, one seed. |
| run digest | A short, readable text form of one run: numbered turns, tool calls with compact arguments and results, the DB diff at each write, and the termination reason. Derived from raw evidence and versioned by its digest format version. It has a blind form and an oracle form. |
| run record | One canonical row per run in `runs.parquet`. |
| sealed holdout | A set of seeds and customer personas that nobody runs or reads until the final report. |
| seed namespace | A separate pool of seeds for one stage: selection, reproduction, validation, gate, or holdout. A seed belongs to one namespace only. |
| source kind | The origin of a test: `failure` (a confirmed incident) or `good` (a human-confirmed good run). |
| span | One timed operation in a trace: agent turn, model call, or tool call. |
| state evidence | DB hashes before and after a write, and a JSON diff of changed records. |
| system of record | The one true copy of a kind of data. |
| taxonomy | The versioned list of failure modes in `taxonomy/vN.yaml`. |
| test-retest agreement | Agreement between two labels of the same trace by the same person, at least 2 weeks apart. |
| trace | The tree of spans that one run produces. |
| validated judge | An L2 judge that passed the TPR and TNR threshold on held-out human labels and has a calibration map. |

