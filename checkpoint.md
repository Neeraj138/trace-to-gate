# TraceToGate — Checkpoints

Running log of important decisions and context, newest last. Anyone (human or agent) picking up this repo should read this first, then `WORKFLOW_STATUS.md`.

## Orientation

- **What this is:** A learning project. Pipeline A turns agent execution traces into a versioned eval dataset. Pipeline B replays those evals to compare a baseline agent with a candidate and recommend PASS / FAIL / REVIEW for release.
- **Brief:** `trace-to-gate-brief-and-discussion.md`. It holds the motivation, learning goals, and a *draft* Pipeline A architecture. That architecture is not final.
- **Process:** HumanLayer RPI skill (`.agents/skills/rpi/`). Steps: questions → research → design → outline → worktree → implement → PR. The user reviews after each step before the next one starts.
- **Artifacts:** `.agents/artifacts/<task>/`, numbered `NN-*.md`. The RPI authors recommend not committing artifacts, but this repo does commit them so future agents have the full research and design context. Key decisions are also summarized here.
- **Git conventions (user):** Commit and push to GitHub (`origin/main`) regularly, after each workflow step. Do **not** add Claude as co-author or add AI attribution lines.

## Log

### 2026-10-15 — Project kickoff
- Reformatted the brief into clean Markdown (mermaid diagram rebuilt, tables restored). The content is unchanged.
- **Decision:** τ²-Bench Retail is the primary environment (from the brief).
- **Decision (user):** No architecture or coding until research is done. Follow RPI step by step and stop after each step.
- **Decision:** The RPI flow is *design discussion*, matching the user's pipeline (questions → research → design → outline → worktree → implement → PR).
- Initial observations to verify in research:
  - τ²-Bench tasks ship with their initial state and evaluation criteria, so failures are replayable almost by default. Real production traces are not. Consider treating traces as fixture-less and using τ²-Bench ground truth to score the trace-to-eval converter.
  - The agent and the user simulator are both LLMs. Release comparisons therefore need multiple trials and statistics, not single runs.

### 2026-10-15 — Step 1: Research questions
- Task directory: `.agents/artifacts/tracetogate-foundations/`.
- Saved `01-request-…` (original request) and `02-research-questions-…` (11 questions).
- The questions cover τ²-Bench internals, OTel GenAI conventions, Langfuse/Braintrust, industry trace-to-eval practice, replayability, failure detection, drift, release gating, and evaluator reliability.
- User approved the questions and asked to proceed.

### 2026-10-15 — Step 2: Research
- Ran in the same session with 5 parallel research subagents, each with a fresh context and only the neutral questions. τ²-Bench source was read at commit `5ade54e` and key claims were spot-checked by hand.
- Output: `03-research-tracetogate-foundations.md`. Facts most likely to shape design:
  - **τ²-Bench saves full trajectories but no DB snapshots.** The evaluator rebuilds final state by replaying messages on a fresh DB built from `db.json`. All 114 Retail tasks start from the same DB.
  - **Success is effectively final-DB-hash match.** 72 of 114 Retail tasks have no NL assertions, and those score 1.0 automatically. Policy violations that still reach the right end state pass.
  - **τ²-Bench has no OTel, no callback API, and no fault injection.** The only hook is a LiteLLM Langfuse callback behind a code constant. Tool calls execute outside LiteLLM.
  - **Variance is large.** Current models score about 74–84% pass^1 but about 52–61% pass^4 on Retail. The user simulator itself makes critical errors in about 12% of Retail conversations (τ²-bench paper).
  - **Published trajectory data exists:** the repo's `data/tau2/results/final/` (about 590 MB) and a public S3 leaderboard bucket.
  - **OTel GenAI conventions are all "Development" status** and moved to the `semantic-conventions-genai` repo. Nothing normative covers parallel tool calls.
  - **Langfuse** is MIT and self-hostable, with datasets linked to source traces and every item change versioned. **Braintrust** self-hosting is Enterprise-only; its free tier is 1 GB/month with 14-day retention.
  - **Industry trace→eval is a human-in-the-loop workflow** (Hamel/Shankar, Anthropic): error analysis, taxonomy, per-failure evaluator, judge validated with TPR/TNR. No first-party automated pipeline writeup was found.
  - **Failure attribution is weak.** LLM judges reach about 0.80 F1 on whole-trace classification (MAST), but step localization is only 5–18% (TRAIL) and 14% (Who&When).
  - **No drift tooling targets agent-behavior signals** or LLM noise floors. **No numeric release-gate standard exists.** The statistical guidance is paired, clustered SEs plus power analysis (Anthropic "error bars").
- 10 open questions are recorded in the research doc (seed honoring, S3 access, task_issues, LiteLLM OTel output for tools, and others).
- Status: awaiting user review before design.

### 2026-10-15 — Step 3: Design (in progress)
- The user approved the research. The design covers Pipeline A and Pipeline B.
- **Approach (user approved):** A subagent drafts `04-design-discussion-…`. The main session then runs the interview, one design question (DQ) at a time.
- The draft has 10 DQs with recommendations. The interview started at DQ1 (trace capture). The user has not answered DQ1 yet.
- A learning page ("Agent Eval Basics") was published as a private HTML artifact. By user request, it is not in git.

### 2026-10-19 — Research addendum during design
- The user asked three questions before DQ1:
  - Is Pipeline A generic or specific to τ²-Bench?
  - Can LLM review replace human review?
  - What type of reviewer does the failure taxonomy use?
- The user also asked for research on how production systems use human review together with automation.
- Four parallel research agents covered vendor platforms, company practice, research literature, and the failure taxonomy reviewer. A fifth agent merged their reports.
- Output: `03a-research-addendum-production-trace-to-eval.md`. It does not change `03`.
- Facts most likely to shape the design:
  - **No primary source uses an LLM to replace human review of open-ended agent work.** Humans find new failure modes, write the labels that validate judges, and confirm promotion to a blocking suite.
  - **Vendors store all traces, run judges on a sample, filter with rules, and send a capped stream to human queues.** Datadog makes datasets that its rules fill read-only.
  - **No source automatically promotes an LLM-judged failure into a blocking regression suite.** An "auto-add as a non-blocking candidate" tier is an inference.
  - **The taxonomy reviewer has layers:** L1 deterministic rules, L2 an LLM classifier with a fixed taxonomy and an "other" option, L3 a human for "other", low-confidence, conflict, and audit items, and L4 a human owner who approves taxonomy versions.
  - **LLM labels with a fixed taxonomy are usable** (MAST κ 0.77). **Step localization is weak** (14–46%). One judge found 2 of 9 new defect patterns.
  - **Pipeline A is generic in its stages.** τ²-Bench is specific at four adapter points: state evidence, the replay environment, ground truth, and fault injection.
- The main session verified the source "How the Claude Code team does code review" (claude.dev, 2026-10-15).
- Next: the user reviews the addendum, then a revised Pipeline A goes into `04` (mostly DQ6).

### 2026-10-19 — Design: DQ6 revised, promotion rule decided
- **Decision (user, option B):** A case moves from the `candidate` tier to the `blocking` suite automatically only when an L1 rule found the failure and the failure reproduces on v1 in at least 2 of 4 trials. A human confirms all other promotions.
- `04` now has a "DQ6 revision" section: reviewer layers L1–L4 and a router with the lanes AUTO_REJECT, AUTO_CANDIDATE, and HUMAN_QUEUE, plus a random audit sample.
- `04` now has an adapter section. The Pipeline A core is generic. τ²-Bench connects at four adapters: state evidence, replay environment, ground truth, and fault injection.
- The EvalCase sketch in DQ7 has a `tier` field.
- The user asked for all open DQs on one page with an answer box. Answer page (private artifact, not in git): https://claude.ai/artifact/9r9vXRCrLFfquR82zbcktA. Claude reads the saved answers from its `answers` collection.

### 2026-10-19 — Step 3: Design done
- The user answered all design questions on the answer page. The user accepted every recommendation.
- **DQ4 additions (user approved):**
  - Part 2: an export step copies human labels from Langfuse to `datasets/labels/labels.jsonl`. The step only adds lines.
  - Part 3: data is shared in three layers.
    - Git holds the manifests, labels, taxonomy, gate reports, and a small demo sample.
    - A versioned evidence snapshot goes to Hugging Face Datasets or a GitHub Release. A lock file in git holds its SHA-256.
    - Rebuild scripts run the experiments again with the same seeds.
- `04` is now `status: resolved`. All DQs are under "Resolved Design Questions".
- New `04b-final-architecture-tracetogate-foundations.md` describes the full architecture. It has 11 mermaid diagrams, including one process-flow diagram for Pipeline A and one for Pipeline B.
- Explainer `04a-dq4-explainer-where-data-lives.md` explains the storage rules behind DQ4.
- Next: the outline step (`05-structure-outline-…`), after user approval.

### 2026-10-19 — System design document rewritten for human readers
- The user asked for one self-contained system design document that a reader with no context can understand.
- The user asked for these changes:
  - No references to other project documents.
  - No scope sections.
  - No "learning project" text.
  - All services in the stack are described.
- `04b-final-architecture-tracetogate-foundations.md` is now "TraceToGate System Design" (revision 2). It has 13 sections and appendices A–G. It has 13 mermaid diagrams, including a deployment view.
- No design decision changed.
- `README.md` now describes the project and links to the system design document.

### 2026-10-20 — Decision-model assessment and known-unknowns review (proposals)
- The user asked for two things:
  - Research on decision models such as Jev for Pipeline A ("don't add them for the sake of adding them").
  - A known-unknowns review of the design.
- `04c-decision-models-assessment.md`:
  - Jev (TypeSafe AI) is a hosted yes/no and choice model at $0.042 per 1M input tokens. It has a 32k-token limit per question. It cannot be fine-tuned on customer data. Verified on docs.typesafe.ai/models.
  - Verdict: do not use Jev as the L2 classifier. It is an optional experiment only for short implicit-signal checks.
  - The real gap is judge calibration (calibration error, thresholds per lane), and it applies to any judge.
- `04d-known-unknowns-review.md` lists 30 gaps, a pre-mortem, 5 spikes, and 2 pilots. The top gaps are:
  - Pipeline A can see the answer key (production mode).
  - Reward = 0 counts as hard evidence for automatic promotion.
  - τ²-Bench grading replays through our wrapper (`environment.py` L390) and retries up to 3 times (`config.py` L40). Verified in the source.
  - Three gate rules are unclear or unsafe.
  - The power claim is too optimistic: 13–18 points on 40 tasks.
  - The design has no rule for the task split or the seeds.
- Status: proposals only. The system design document is unchanged until the user chooses which changes to accept.

### 2026-11-08 — Drift wording fix
- The user asked if drift means agent behavior or model behavior.
- Answer: drift is a change in the behavior of one agent version over time. The cause can be the model (silent provider update), the input (task mix, persona), or the environment (tool faults). Model drift is one cause of four.
- `04b` intro sentence and section 6.4 now say this.
- The "Agent Eval Basics" artifact (not in git) has a longer drift section.

### 2026-12-09 — Design gaps adopted, system design revision 3
- The user asked for a summary of the project and then for the open gaps. Claude grouped the 17 "design now" gaps into 6 decisions:
  1. Production mode and no auto-promotion on outcome alone.
  2. Grading mode for the fault wrapper and recoverable fault profiles.
  3. Gate semantics: fix targets and guards, a comparative safety rule, the corrected MDE (13–18 points on 40 tasks), and separate DB and NL parts of the reward.
  4. Train/test split and seed namespaces.
  5. Contract fields: identity block, label fields, attempt ID, schema versions.
  6. Funnel settings, implicit signals as routing-only signals, one-person roles with a blind view and test-retest, and judge calibration (no Jev).
- **Decision (user):** "go with whatever u feel are the best options". All recommendations are adopted.
- `04b` is now revision 3 (1838 lines, 14 diagrams, all render). The new sections are 4.7 (funnel settings) and 6.5 (splits, seeds, holdout). Section 13 lists the build-plan checks: spikes S5 and S1 first, then S2–S4, pilots P1 and P2, and A/A replicates.
- Interpretations made during the edit:
  - The privileged converter fallback stays, but it is outside production mode and counted separately.
  - Before a judge is validated, AUTO_REJECT is empty and all runs go to humans, up to the daily cap.
  - "CI wider than margin" means CI half-width larger than the margin.
- `04c` and `04d` are now `status: adopted`.
- Next: step 4, outline (`05-structure-outline-tracetogate-foundations.md`).

### 2026-12-09 — Run digest and good-example set (revision 3.1)
- The user shared a post by an eval engineer about a trace-to-eval pipeline. The post names three quality needs: traces that people can read, golden sets with good traces, and judge sampling at scale.
- **Decision (user):** add two items now; defer the others until after v1.
- `04b` is now revision 3.1 (1980 lines, 14 diagrams, all render):
  - **Run digest:** the normalizer writes a readable digest of each run, in a blind form and an oracle form. It is derived data with a format version. L2 and L3 read the blind form. New contract C.11.
  - **Good-example set:** runs that a human marked `good` in the blind view, from the train split only, with a cap per source task. They go through the converter and the validator (v1 passes in at least 3 of 4 trials). They become blocking guards from dataset v1, and they are the TNR negatives for judges.
- Deferred until after v1: LLM-drafted evaluators, stratified and active-learning sampling, and dataset upkeep (retire stale guards).
- Next: step 4, outline. Proposed phases 0–8: foundations, capture (S5 and S1 first), pilot P1, detect and review, tests and dataset, gate (P2 and A/A), judge, drift, sharing.
