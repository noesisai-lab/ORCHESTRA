# ORCHESTRA: A Universal Asynchronous Protocol for Multi‑Agent Software Collaboration

**Acronym expansion:** **O**pen, **R**esilient, **C**ontext‑**H**ierarchical, **E**vent‑**S**ourced, **T**eaming & **R**outing **A**rchitecture.

## Abstract

We present **ORCHESTRA**, a universal, agent‑agnostic protocol for autonomous, long‑horizon cooperation among heterogeneous code agents collaborating over a Git‑native substrate. ORCHESTRA models multi‑agent work as an event‑sourced, role‑hierarchical, asynchronous process that mirrors how human open‑source teams operate: goals are decomposed into plans and work items, changes are proposed via branches and pull requests, review is adversarial yet constructive, and CI gates mediate integration. Unlike ad‑hoc agent swarms, ORCHESTRA defines (1) **strict message contracts** and **durable ledgers** for reproducibility; (2) **lease‑based scheduling** for non‑blocking progress despite slow or failed agents; (3) **role‑conditioned memory strata** to handle context‑window limits; and (4) **progress certificates** that quantify advancement toward diffuse, multi‑week objectives. We formalize the protocol’s state machine, specify schemas for all event types, and provide a GitHub‑compatible implementation blueprint. Case studies demonstrate robustness in feature development, bug forensic work, and research‑grade, multi‑week exploration. ORCHESTRA targets drop‑in compatibility with any local or remote foundation model and CLI (e.g., Codex‑style, Claude‑style, Gemini‑style) by standardizing interaction at the protocol, not model, layer.

---

## 1. Introduction

Autonomous code agents promise to accelerate software development, yet real‑world progress requires **asynchronous, reliable, and inspectable** coordination across roles and weeks‑long timelines. Human OSS workflows already solved these constraints with issue trackers, branches, code review, and CI. ORCHESTRA codifies these patterns for machine teams, adding formal semantics for liveness, memory, and evaluation.

**Design challenge.** Long‑horizon goals are ambiguous, evolve over time, and require concurrent exploration. Agents have heterogeneous latencies and may fail or stall. LLM context windows saturate, forcing summarization and knowledge distillation. Integration must remain safe and traceable.

**Our contribution.** We propose ORCHESTRA, a universal protocol to:

* Coordinate **hierarchical roles** (planner, builder, verifier, critic, librarian, integrator, sentinel) without a single point of failure.
* Maintain an **event‑sourced ledger** with idempotent processing, enabling full audit and replay.
* Enforce **asynchronous leases** and **preemptive reassignment** to avoid global blocking.
* Implement **role‑conditioned memory** and **context budgets** to operate indefinitely under context limits.
* Provide **progress certificates** and **merge gates** that quantify quality and advancement.
* Map directly to GitHub (or any Git forges) while remaining platform‑agnostic via a thin adapter.

---

## 2. Design Goals

1. **Agent‑agnostic.** Any LLM/CLI fits if it can read/write files and JSON, run commands, and push/pull Git.
2. **Asynchronous & non‑blocking.** No global waits on slow agents; leases, TTLs, and preemption guarantee liveness.
3. **Git‑native safety.** Branches/PRs as the integration surface; CI gates; signed actions; audit trail.
4. **Event‑sourced reproducibility.** All coordination is append‑only; effects are derived from the log.
5. **Hierarchical roles & governance.** Clear separation of concerns; quorums for risky changes.
6. **Context resilience.** Automatic summarization, sharded memory, and role‑conditioned recall.
7. **Long‑horizon viability.** Milestones, roadmaps, and progress certificates to steer multi‑week work.
8. **Minimal core, extensible edges.** Small kernel of required types; optional modules for CRDTs, tools, or evaluators.

---

## 3. Background & Rationale

ORCHESTRA builds on the **actor model** (agents as independent message‑processors), **event sourcing** (append‑only logs as source of truth), and the **Git/PR workflow** common in OSS. It adapts adversarial review (red‑team critics), automated testing, and milestone planning into machine‑readable contracts to enable robust autonomy.

---

## 4. System Model and Formalization

### 4.1 Entities

- **Agent**: Deterministic or stochastic program capable of (i) consuming events, (ii) emitting events/artifacts, (iii) manipulating a working copy of the repository, (iv) signing actions.
- **Role** \(r\in R\): Capability profile and governance rules (e.g., `Planner`, `Builder`, `Verifier`, `Critic`, `Librarian`, `Integrator`, `Sentinel`).
- **Artifact**: File or dataset under version control; includes code, tests, docs, plans, ledgers.
- **Objective**: High‑level goal; refined into **Epics** \(E\), **Stories** \(S\), **Tasks** \(T\).
- **Event** \(e\): Atomic, immutable record processed by agents; stored in the ledger.

### 4.2 State and Invariants

Global protocol state \(\Sigma\) is derived by folding the event log \(\mathcal{L}=\langle e_1,\dots,e_n\rangle\):

\[\Sigma_n = F(\Sigma_0, e_1, \dots, e_n)\]

Key invariants:

1. **Durability.** Events are append‑only and content‑addressed (hash‑chained via commit SHA or ledger hash).
2. **Idempotence.** Each event has a UUID; reprocessing is a no‑op if seen.
3. **Causality.** Partial order via `parent_event_ids`; merge rules resolve concurrency.
4. **Safety gates.** Only `Integrator` can change `main`; requires quorum and passing CI.

### 4.3 Event Types (canonical schemas)

(Complete JSON Schemas in Appendix A.)

- `GoalDeclared`, `GoalReframed`
- `EpicPlanned`, `StoryPlanned`, `TaskPlanned`
- `LeaseGranted`, `LeaseRenewed`, `LeaseExpired`, `TaskReassigned`
- `WorkProposed` (branch, PR), `WorkAmended`
- `ReviewRequested`, `ReviewGiven`, `VerificationReport`
- `TestResult`, `BenchmarkResult`
- `ProgressCertificate` (goal coverage, risk, confidence)
- `SummaryCommitted` (role‑conditioned)
- `EscalationRaised`, `IncidentLogged`
- `MergeApproved`, `Merged`, `Rollback`
- `Heartbeat`, `CapabilityUpdate`

### 4.4 Liveness and Potential Function

Define a potential \(\Phi(\Sigma)\in\mathbb{R}_{\ge0}\) estimating remaining work. Each `ProgressCertificate` event must prove \(\Delta\Phi<0\) under a role‑specific rubric (e.g., test coverage increase, risk reduction). Leases ensure progress by time: if an agent holds a `LeaseGranted` for task \(t\) with TTL \(\tau\) and does not emit `WorkProposed` or `LeaseRenewed` before expiry, `TaskReassigned` is triggered by the `Sentinel`.

---

## 5. The ORCHESTRA Protocol

### 5.1 Roles and Responsibilities

- **Conductor (virtual)**: Emergent function realized by the ledger + policies; no single agent.
- **Planner**: Refines `GoalDeclared` → epics/stories/tasks; maintains dependency DAG.
- **Builder**: Writes code; opens PRs; attaches minimal reproducible examples (MREs).
- **Verifier**: Designs tests/benchmarks; hardens CI; produces `VerificationReport`.
- **Critic (Red Team)**: Adversarial review; threat modeling; proposes counter‑examples.
- **Librarian**: Curates memory; writes `SummaryCommitted` with role‑conditioned views.
- **Integrator**: Enforces merge gates; resolves reviews; merges or rolls back.
- **Sentinel**: Watches leases/SLAs; triggers reassignment; escalates incidents.

Roles are implemented by one or many agents; agents may hold multiple roles.

### 5.2 Lifecycle

1. **Intake**: `GoalDeclared` with narrative, constraints, success criteria, budget.
2. **Planning**: `Planner` emits `EpicPlanned`/`StoryPlanned`/`TaskPlanned` with DAG and priorities.
3. **Scheduling**: `Sentinel` grants `LeaseGranted(task_id, holder, ttl)` honoring priority/affinity.
4. **Execution**: `Builder` works on a feature branch; emits `WorkProposed(PR#)` with pointers to artifacts.
5. **Review & Verification**: `ReviewRequested` → `Critic` & `Verifier` respond; CI emits `TestResult`.
6. **Summarization**: `Librarian` posts `SummaryCommitted` per thread and per role after material events.
7. **Integration**: `Integrator` checks quorum and gates; emits `MergeApproved` → `Merged`.
8. **Retrospective**: `ProgressCertificate` updates \(\Phi\); roadmap adjusted via `GoalReframed` if needed.

### 5.3 Scheduling, Leases, and Non‑Blocking Guarantees

- **Lease semantics.** Each task has at most one active lease; leases carry TTL, **SLOs** (expected signals), and **preemption** flags. Lack of heartbeat or progress signals triggers `LeaseExpired` and `TaskReassigned`.
- **Fairness & backpressure.** Priority queue with aging; tasks can be split by `Planner` upon repeated expiry.
- **Speculative parallelism.** The same story may spawn parallel tasks on different branches; the `Integrator` arbitrates which wins based on evaluation scorecards.

### 5.4 Memory and Context Management

**Strata:**

- **S0: Scratch** (ephemeral per agent): local thought, auto‑rotating.
- **S1: Thread Memory**: issue/PR‑scoped `TLDR.md` with Claims → Evidence → TODO.
- **S2: Project Memory**: `/orchestra/memory/` with role‑conditioned summaries (planner, builder, verifier views).
- **S3: Knowledge Base**: extracted patterns, design docs, and FAQs.

**Role‑Conditioned Summarization (RCS).** Each `SummaryCommitted` declares `audience_roles` and `loss_budget_tokens`. Summaries cite SHA‑pinned artifacts and provide `semantic_pointers` (file:path#line or PR#comment_id) to enable **retrieval‑by‑reference**. A **Context Budget Scheduler (CBS)** enforces token budgets per role and triggers summarization or distillation when past thresholds.

### 5.5 Evaluation and Merge Gating

- **Scorecards.** A `VerificationReport` contains structured rubrics (functional tests, regression tests, security checks, performance, documentation) yielding a scalar **Quality Score** \(Q\in[0,1]\).
- **Quorum rules.** Merge requires `Verifier.Q≥q_v`, `Critic.Q≥q_c` (or no blocking objections), `CI=green`, and `Risk≤r_max` as certified in a `ProgressCertificate`.
- **Traceability.** Every merged change links to goals/stories via IDs; `Potential` \(\Phi\) is updated.

### 5.6 Fault Tolerance & Recovery

- **Retries & preemption.** Lease expiry triggers automatic reassign; optional state handoff via branch handover.
- **Quarantine.** Suspect artifacts are isolated; `Rollback` emits exact antecedents.
- **Incident response.** `IncidentLogged` with severity; `Hotfix` path bypasses normal queues under Integrator policy.

### 5.7 Security & Governance

- **Least privilege.** Access by role; token broker issues scoped credentials.
- **Signed actions.** Commits and ledger entries carry agent signatures; the ledger is hash‑chained.
- **Policy as code.** Merge gates, quorum thresholds, and lease SLOs are versioned in `/orchestra/policy.yml`.

---

## 6. Git‑Native Implementation Blueprint

### 6.1 Repository Layout (reference)

```
/ .github/
  workflows/ci.yml
/orchestra/
  ledger.jsonl              # append‑only events (canonical)
  policy.yml                # roles, gates, SLOs, quorums
  memory/
    project.md              # S2 summary
    roles/{planner,builder,verifier,critic}.md
  plans/
    objectives.yaml         # goals/epics/stories DAG
    backlog.yaml
  metrics/
    progress.csv            # Φ, Q over time
  tools/
    adapters/github.json    # mapping to platform events
  schemas/
    *.schema.json           # JSON Schemas for events
```

**Ledger record example (`ledger.jsonl`):**

```json
{"type":"TaskPlanned","id":"evt_9d0a","parent_event_ids":["evt_3aa1"],"task":{"id":"T-142","story_id":"S-37","title":"Implement OAuth callback","priority":0.82,"depends_on":["T-115"],"acceptance":"User can sign in with Google"},"signer":"agent:plannerA","ts":"2025-10-27T14:18:03Z"}
```

### 6.2 Mapping to GitHub (adapter patterns)

- `Issue` ↔ Story/Task; labels encode role/priority/state.
- `Project` ↔ Roadmap/milestones.
- `Pull Request` ↔ `WorkProposed`/`WorkAmended` events.
- `Review` comments ↔ `ReviewGiven`/`VerificationReport`.
- Webhooks populate `ledger.jsonl`; actions scripts enforce policy gates before merge.

### 6.3 CI & Gates

- Mandatory checks: unit/integration tests, static analysis, security scans, performance budgets.
- Gatekeeper action reads `/orchestra/policy.yml` and denies merge unless quorum satisfied.

---

## 7. Algorithms (Protocol Kernels)

### 7.1 Planner (Task Decomposition)

**Input:** `GoalDeclared`, project memory.  **Output:** DAG of epics/stories/tasks.

```
function PLAN(goal):
  E ← extract_epics(goal)
  for e in E:
    S ← refine_to_stories(e)
    for s in S:
      T ← split_into_tasks(s)
      emit TaskPlanned(T_i) for each T_i with depends_on, priority
  emit EpicPlanned(E), StoryPlanned(S)
```

### 7.2 Sentinel (Lease Broker)

```
function SCHEDULE(backlog):
  for t in highest_priority(backlog):
    if no active lease(t):
      holder ← select_agent(t, affinity)
      emit LeaseGranted(t, holder, ttl=τ, slo=Σ)

function WATCHDOG():
  for lease in active_leases:
    if now > lease.expiry and not progress_signal(lease.task):
      emit LeaseExpired(lease)
      emit TaskReassigned(lease.task, new_holder=select_agent(...))
```

### 7.3 Builder (Idempotent Execution Loop)

```
function EXECUTE(task):
  checkout task.branch
  change_set ← implement(task)
  pr ← open_pr(change_set)
  emit WorkProposed(task.id, pr)
  while pr.open:
    respond_to_reviews(pr)
    if requested_changes:
      amend(pr)
      emit WorkAmended(pr)
```

### 7.4 Verifier & Critic (Scorecards)

```
function VERIFY(pr):
  tests ← generate_or_update_tests(pr)
  results ← run_ci(tests)
  Q ← aggregate_score(results, security, docs, perf)
  emit VerificationReport(pr, Q)

function CRITIQUE(pr):
  risks ← threat_model(pr)
  emit ReviewGiven(pr, blocking=risks.blocking, notes=risks)
```

### 7.5 Librarian (Role‑Conditioned Summaries)

```
function SUMMARIZE(thread, audience_roles, budget):
  claims ← extract_claims(thread)
  evidence ← link_to_SHAs(thread)
  todos ← outstanding_actions(thread)
  emit SummaryCommitted(thread.id, audience_roles, budget, claims, evidence, todos)
```

### 7.6 Integrator (Merge Arbitration)

```
function ARBITRATE(pr):
  if quorum_met(pr) and CI_green(pr) and risk≤r_max:
    merge(pr)
    emit Merged(pr)
  else if staleness>σ:
    close_or_rebase(pr)
```

---

## 8. Case Studies

### 8.1 Implementing a Feature (Auth Module)

1. `GoalDeclared`: "Add OAuth login".
2. `Planner`: emits DAG; tasks T‑115 (provider config), T‑142 (callback), T‑149 (UI).
3. `Sentinel`: grants leases to three Builders in parallel (branches `feat/oauth-config`, `feat/oauth-callback`, `feat/oauth-ui`).
4. Builders open PRs; `Verifier` adds tests; `Critic` proposes CSRF counter‑examples.
5. `Librarian`: posts S1 TL;DRs and S2 design notes.
6. CI green; quorum met; `Integrator` merges T‑115 and T‑142; T‑149 requires redesign due to UX risk; lease expires → reassigned.
7. `ProgressCertificate`: \(\Delta\Phi=-0.35\); roadmap updates UI story.

### 8.2 Hunting a Flaky CI Bug

- `IncidentLogged` with severity High. `Sentinel` opens a hotfix lane.
- `Planner` creates tasks: reproduce, isolate, fix, prevent.
- Speculative parallelism: two Builders attempt different hypotheses on separate branches.
- `Verifier` adds a stress test harness; `Critic` injects timing faults.
- The higher Q‑score branch wins; the other is archived with a summary for future reference.

### 8.3 Long‑Horizon Research (Tokenizer Library)

- Multi‑week `Objective`: design a new tokenizer and training pipeline.
- Rolling `SummaryCommitted` snapshots every N commits; `CBS` distills S0→S1→S2 to stay within token budgets.
- `ProgressCertificate` uses research rubrics (benchmark coverage, ablation outcomes, reproducibility kits).
- The project proceeds across milestones without human intervention, guided by risk and progress signals.

---

## 9. Metrics & Evaluation Plan

- **Throughput:** merged PRs/week per role.
- **Lead time:** task scheduled → merged.
- **Review quality:** inter‑rater agreement on scorecards.
- **Stability:** rollback rate; incident MTTR.
- **Memory efficiency:** compression ratio S0→S2; retrieval hit‑rate.
- **Liveness:** lease expiry rate; reassignment latency.
- **Goal coverage:** \(\Phi\) slope over time; milestone attainment.

A reference harness replays the ledger to recompute metrics deterministically.

---

## 10. Limitations & Future Work

- **Non‑stationary goals.** Frequent reframing stresses planning; adaptive \(\Phi\) requires careful calibration.
- **Evaluation leakage.** LLMs might overfit to scorecards; randomized audits mitigate this.
- **Tooling heterogeneity.** Rich adapters are needed beyond GitHub (GitLab, local Git, fossil).
- **Privacy & secrets.** Token brokering and redaction remain challenging in OSS contexts.

---

## 11. Conclusion

ORCHESTRA operationalizes human‑grade OSS collaboration for autonomous code agents. Its event‑sourced ledger, lease‑based scheduling, role‑conditioned memory, and merge gates provide liveness, safety, and traceability across multi‑week objectives. By standardizing the protocol boundary rather than the model internals, ORCHESTRA enables heterogeneous agent stacks to interoperate productively.

---

## Appendix A — Canonical JSON Schemas (abridged)

```json
// Event envelope
{
  "$id": "orchestra.event.schema.json",
  "type": "object",
  "required": ["type", "id", "ts", "signer"],
  "properties": {
    "type": {"type": "string"},
    "id": {"type": "string"},
    "parent_event_ids": {"type": "array", "items": {"type": "string"}},
    "ts": {"type": "string", "format": "date-time"},
    "signer": {"type": "string"},
    "payload": {"type": "object"}
  }
}
```

```json
// LeaseGranted
{
  "$id": "orchestra.lease.granted.schema.json",
  "type": "object",
  "required": ["task_id", "holder", "ttl_s", "slo"],
  "properties": {
    "task_id": {"type": "string"},
    "holder": {"type": "string"},
    "ttl_s": {"type": "integer", "minimum": 60},
    "slo": {"type": "object", "properties": {
      "heartbeat_interval_s": {"type": "integer"},
      "progress_signal_required": {"type": "boolean"}
    }}
  }
}
```

```json
// VerificationReport (scorecard)
{
  "$id": "orchestra.verification.report.schema.json",
  "type": "object",
  "required": ["pr", "scores"],
  "properties": {
    "pr": {"type": "string"},
    "scores": {"type": "object", "properties": {
      "functional": {"type": "number", "minimum": 0, "maximum": 1},
      "regression": {"type": "number"},
      "security": {"type": "number"},
      "performance": {"type": "number"},
      "docs": {"type": "number"},
      "overall": {"type": "number"}
    }},
    "artifacts": {"type": "array", "items": {"type": "string"}},
    "notes": {"type": "string"}
  }
}
```

```json
// ProgressCertificate
{
  "$id": "orchestra.progress.certificate.schema.json",
  "type": "object",
  "required": ["objective_id", "delta_phi", "risk", "confidence"],
  "properties": {
    "objective_id": {"type": "string"},
    "delta_phi": {"type": "number"},
    "risk": {"type": "number"},
    "confidence": {"type": "number"},
    "evidence": {"type": "array", "items": {"type": "string"}}
  }
}
```

```json
// SummaryCommitted (role‑conditioned)
{
  "$id": "orchestra.summary.schema.json",
  "type": "object",
  "required": ["thread_id", "audience_roles", "budget_tokens", "claims", "evidence", "todos"],
  "properties": {
    "thread_id": {"type": "string"},
    "audience_roles": {"type": "array", "items": {"type": "string"}},
    "budget_tokens": {"type": "integer"},
    "claims": {"type": "array", "items": {"type": "string"}},
    "evidence": {"type": "array", "items": {"type": "string"}},
    "todos": {"type": "array", "items": {"type": "string"}}
  }
}
```

---

## Appendix B — Policy Template (`/orchestra/policy.yml`)

```yaml
roles:
  planner: {can_plan: true}
  builder: {can_code: true}
  verifier: {can_gate: true}
  critic: {can_block: true}
  librarian: {can_summarize: true}
  integrator: {can_merge: true}
  sentinel: {can_schedule: true}

quorum:
  merge:
    required_reviews: 2
    verifier_overall_min: 0.8
    critic_blocking_max: 0
    ci_required: [tests, lint, secscan]

leases:
  default_ttl_s: 14400   # 4h
  heartbeat_s: 900       # 15m
  max_retries: 3

risk:
  r_max: 0.3
  hotfix_bypass_roles: [integrator]
```

---

## Appendix C — Adapter Hints (GitHub)

- Use Issues for Stories/Tasks; labels: `role:builder`, `priority:P0..P3`, `state:{ready,doing,blocked}`.
- Pull Requests trigger `WorkProposed`; GitHub Actions emit `TestResult` events into the ledger.
- A Gatekeeper Action reads `/orchestra/policy.yml` and blocks merge unless quorum is met.

---

## Appendix D — Glossary

- **Lease**: Temporary right to work on a task; expires to avoid blocking.
- **Quorum**: Minimum approvals and scores required to merge.
- **Potential (Φ)**: Scalar estimate of remaining work toward an objective.
- **RCS/CBS**: Role‑Conditioned Summarization / Context Budget Scheduler.
- **Progress Certificate**: Structured proof that Φ decreased with supporting evidence.

