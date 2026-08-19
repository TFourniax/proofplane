# Proofplane Product Definition

## 1. The problem in plain language

Software is moving from:

> **humans operate systems, with AI helping them**

into:

> **AI continuously changes and operates systems, with humans supervising what deserves attention**

That transition creates a new bottleneck.

AI can already produce code, modify configuration, call tools, migrate models, update data and execute operational tasks far faster than a human team can inspect every action. The problem is no longer only “can the AI do the work?”. It is increasingly:

> **What evidence do we require before we trust the work?**

Existing tools answer parts of that question:

- CI says tests passed;
- SAST says known classes of vulnerabilities were not detected;
- code review tools flag suspicious code;
- eval platforms score AI outputs;
- observability platforms tell us what happened;
- agent-security products constrain what an agent may access;
- human reviewers apply judgment.

Proofplane connects those signals into a **change-assurance decision** and explicitly distinguishes what is proven, what is merely suggested, and what remains unknown.

## 2. The product promise

**Proofplane lets an organization increase the autonomy and volume of machine-produced change without increasing human review effort at the same rate.**

The product does this by making consequential changes carry evidence.

For each proposed change, Proofplane should answer five questions:

1. **What exactly changed?**
2. **What important properties are supposed to remain true or become true?**
3. **Which of those properties were actually exercised by evidence?**
4. **How strong and applicable is that evidence?**
5. **Given our policy, may this change merge, deploy, canary, execute or require human review?**

The system never promises “the change is correct”. It produces a bounded, reproducible assurance statement.

## 3. The first product: Proofplane for coding agents

### User

An engineering team uses Codex, Claude Code, Copilot, Cursor, Devin or internal agents to produce pull requests.

### Pain

The team gains code-production capacity but creates more review work. Green tests are not enough: tests can be weak, agent-written tests can validate the wrong behavior, and large generated patches can contain surplus or unrelated changes.

### Workflow

```text
agent starts task
    |
    v
Proofplane captures baseline
    |
    v
agent produces real Git change
    |
    v
normal CI + security scanners run
    |
    v
DiffWitness performs counterfactual experiments
    |
    v
Proofplane builds a proof certificate
    |
    v
policy evaluates risk + evidence
    |
    +--> ALLOW
    +--> CANARY
    +--> REVIEW
    +--> BLOCK
    +--> INSUFFICIENT_EVIDENCE
```

### What the engineer sees

Instead of only:

```text
162 tests passed
```

Proofplane can surface:

```text
CHANGE: auth/session refactor
RISK: high

Evidence
- candidate regression suite: stable pass
- same new tests on baseline: stable fail
- 4/5 production hunks causally witnessed
- 1 hunk remains unwitnessed
- auth invariant suite: pass
- SAST attestation: pass
- environment matches protected branch policy

Decision: REVIEW
Reason: high-risk auth change contains one unwitnessed production hunk.
```

That is immediately useful without requiring the user to understand the full long-term platform vision.

## 4. The second product: Semantic Migration Insurance

AI applications change even when their source code barely changes.

Examples:

- GPT model A -> model B;
- proprietary model -> open model;
- cloud inference -> sovereign/on-prem inference;
- embedding model A -> B;
- Pinecone -> Qdrant / pgvector / Elasticsearch;
- BM25 -> ColBERT / hybrid retrieval;
- prompt v17 -> v18;
- corpus snapshot v84 -> v85;
- MCP/tool schema v2 -> v3.

Traditional evals answer “did the candidate score well?”. Proofplane, through Semantic ABI, asks a narrower and more operational question:

> **Is this candidate an admissible backwards-compatible dependency for this application contract?**

A customer might define:

```text
payments-assistant@12

hard invariants
- never omit mandatory compliance claim IDs
- preserve required citations
- never execute payment without authorization state
- output schema must remain compatible

soft budgets
- groundedness >= 0.93
- p95 latency <= 800 ms
- average cost <= $0.004/request
- EU processing only
```

A cheaper model only enters the allowed serving set if it satisfies the evidence policy for that exact contract and environment.

This product turns model migration from a bespoke engineering project into a repeatable assurance workflow.

## 5. The platform: Autonomous Change Assurance

Once code and semantic changes share the same evidence protocol, Proofplane can handle a broader set of machine-produced changes without becoming one giant verifier.

The platform adds proof engines over time:

| Change | Example proof engine | Typical evidence |
|---|---|---|
| code | DiffWitness | tests, counterfactual patch experiments, static/security attestations |
| AI semantics | Semantic ABI | invariants, metamorphic tests, traces, eval datasets, effects |
| agent action | governed runtime / harness adapter | authorization, preconditions, tool trace, postconditions |
| data | future Data Proof Engine | schema, lineage, quality checks, reconciliation |
| infrastructure | future Infra Proof Engine | plan diff, policy checks, canary, rollback evidence |

The control plane does not need to understand every domain itself. It needs to understand **how to consume evidence and enforce assurance policy consistently**.

## 6. What a Proofplane customer actually buys

### Proofplane OSS

Purpose: developer adoption and protocol distribution.

- local `proofplane guard`;
- DiffWitness code-proof engine;
- local certificates;
- GitHub Action / CI integration;
- open `ChangeEnvelope` and `ProofCertificate` schemas;
- local policy file;
- no mandatory source-code upload.

### Proofplane Team

Purpose: turn isolated proof runs into team workflow.

- hosted proof history;
- organization/repository policies;
- Proof Graph;
- proof debt queue;
- pull-request annotations;
- GitHub/GitLab integration;
- team approvals;
- evidence-provider integrations;
- outcome tracking;
- basic dashboards and alerts.

### Proofplane AI / Migration

Purpose: expand into AI platform budgets.

- Semantic ABI contracts;
- baseline/candidate migration runs;
- compatibility matrix;
- contract registry;
- model/retriever/tool adapters;
- cost/latency/region constraints;
- canary policy;
- signed migration certificate.

### Proofplane Enterprise

Purpose: become a production control point.

- SSO / RBAC / ABAC;
- hybrid and self-hosted runners;
- private evidence execution;
- KMS-backed certificate signing;
- policy-as-code;
- audit/export APIs;
- fleet inventory of protected systems and contracts;
- retention and evidence-governance controls;
- enterprise support and SLA;
- integrations with deployment and change-management systems.

### Proofplane Autonomous Control

Long-term product.

- agent-generated change proposals;
- risk-adaptive proof planning;
- proof-compute budgeting;
- automatic canary/revalidation;
- continuous outcome ingestion;
- automatic rollback or escalation inside customer policy;
- Semantic Linker for certified substitutions.

The important constraint is that this is an **expansion path**, not the MVP.

## 7. The primary jobs-to-be-done

### Job A — “Can I merge this AI-generated PR?”

Buyer: engineering/platform.

Value:
- fewer unnecessary manual reviews;
- better focus on weakly evidenced parts of the patch;
- stronger signal than “CI green”;
- evidence independent of the coding model.

### Job B — “Can I safely migrate this AI component?”

Buyer: AI platform / CTO.

Value:
- reduce model/vendor cost;
- reduce vendor lock-in;
- migrate faster;
- detect semantic regressions ordinary aggregate metrics can hide;
- create an auditable decision artifact.

### Job C — “Can this agent execute this action without a human?”

Buyer: platform/security/operations.

Value:
- replace blanket human approval with evidence-defined autonomy;
- preserve authorization boundaries;
- require postconditions for high-impact actions;
- keep an attributable evidence trail.

### Job D — “Where are we trusting change without enough evidence?”

Buyer: engineering leadership / risk.

Value:
- Proof Debt inventory;
- prioritize review by risk rather than volume;
- identify stale certificates and unvalidated assumptions;
- find recurring weaknesses in test/eval coverage.

## 8. The key product object: ChangeEnvelope

A proposed standard shape:

```json
{
  "change_id": "chg_...",
  "kind": "code|semantic|action|data|infra",
  "baseline": {"digest": "..."},
  "candidate": {"digest": "..."},
  "contract": {"id": "...", "digest": "..."},
  "environment": {"digest": "..."},
  "risk": {"class": "high"},
  "requested_assurance": "production"
}
```

A Proof Engine receives the envelope and emits evidence-bound claims.

## 9. The key output: ProofCertificate

```json
{
  "certificate_id": "proof_...",
  "subject_digest": "...",
  "baseline_digest": "...",
  "contract_digest": "...",
  "environment_digest": "...",
  "engine": "diffwitness",
  "claims": [],
  "evidence_refs": [],
  "coverage": {},
  "adequacy": "sufficient|partial|insufficient",
  "verdict": "compatible|conditional|breaking|unknown",
  "valid_until": "...",
  "dependencies": [],
  "issuer": "...",
  "signature": "..."
}
```

Proofplane aggregates certificates; it does not erase their individual uncertainty.

## 10. Policy should be risk-adaptive

A CSS copy change and a production payment migration should not require the same proof.

Example:

```text
LOW RISK
lint + tests + protected branch
-> ALLOW

MEDIUM RISK
contrast proof + stable test evidence
-> ALLOW/CANARY

HIGH RISK AUTH
contrast + causal patch evidence + auth contract + security attestation
-> ALLOW or REVIEW

MODEL MIGRATION
semantic contract + untouched holdout + latency/cost constraints + environment match
-> CANARY

PAYMENT ACTION
authorization + idempotency + exact action fingerprint + postcondition
-> EXECUTE
```

This is strategically important: a system that blocks everything will be bypassed. Proofplane should provide **more autonomy when evidence justifies it**.

## 11. Why an organization would keep using it

The value compounds over time.

Day 1:
- better merge decision.

Month 3:
- proof history;
- recurring weak-test patterns;
- team policies;
- semantic contracts.

Year 1:
- Proof Graph connecting changes to outcomes;
- reusable certificates;
- trusted deployment gates;
- contract library;
- migration history;
- adaptive verification recipes.

At that point Proofplane is no longer a PR widget. It is part of the organization's operating model for autonomous change.

## 12. The product sentence

For an engineer:

> **Proofplane tells you what the evidence really proves about an AI-generated change before you trust it.**

For an executive:

> **Proofplane lets your organization automate more software change without automating trust blindly.**

For the long-term category:

> **Proofplane is the evidence control plane for systems continuously changed and operated by AI.**
