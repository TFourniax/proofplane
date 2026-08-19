# Proofplane Roadmap and Validation Gates

## 1. Principle

Proofplane is a large vision, but it should be built as a sequence of **independently useful products**.

The roadmap is designed to prevent two failure modes:

1. building a giant control plane before proving anyone needs the first gate;
2. interpreting technical possibility as commercial validation.

Every phase therefore has explicit success and kill criteria.

## 2. Phase 0 — Category and protocol definition

### Goal

Create the smallest shared vocabulary that lets independent proof engines participate in one assurance system.

### Deliverables

- `ChangeEnvelope` v0 schema;
- `EvidenceObservation` v0 schema;
- `ProofClaim` v0 schema;
- `ProofCertificate` v0 schema;
- `DecisionRecord` v0 schema;
- risk/policy vocabulary;
- certificate adapter for DiffWitness;
- local content-addressed certificate IDs;
- initial threat model;
- exact definition of `ALLOW`, `CANARY`, `REVIEW`, `BLOCK`, `INSUFFICIENT_EVIDENCE`.

### Success gate

One DiffWitness run can produce a valid Proofplane certificate without changing DiffWitness's core semantics.

### Kill signal

If the shared certificate requires flattening away essential uncertainty/engine-specific meaning, redesign the protocol before building cloud infrastructure.

## 3. Phase 1 — Proofplane Guard for coding agents

### Goal

Prove the first user-visible job:

> “Can I trust this AI-generated code change enough to merge?”

### Product

```bash
proofplane guard -- claude
proofplane guard -- codex
```

or a GitHub Action.

### Required flow

```text
capture baseline
-> coding agent executes
-> capture candidate diff
-> discover/run evidence
-> DiffWitness counterfactual proof
-> normalize certificate
-> apply local policy
-> render human-readable decision
```

### UX requirements

A user must understand in under 30 seconds:

- what changed;
- what evidence ran;
- which changed parts are witnessed;
- what is unknown;
- why the decision was made;
- what action would strengthen the evidence.

### Metrics

Technical:

- deterministic certificate digest;
- no working-tree mutation from proof experiments;
- stable handling of flaky/timeout evidence;
- bounded execution budget;
- support for common Python/JS/TS repositories first;
- no arbitrary secret/source upload required.

Product:

- install-to-first-proof < 10 minutes for conventional repos;
- useful decision on >70% of target pilot PRs;
- <10% obviously incorrect hard-block recommendation in observe-mode pilots;
- evidence report read/used by engineers rather than ignored.

Commercial:

- 5-10 design partners;
- at least 3 use it on real production repositories;
- at least 2 real review/release decisions changed by evidence;
- at least 1 buyer willing to pay for centralized/team capabilities.

### Kill/pivot criteria

Pivot if:

- normal CI catches the same issues with similar clarity;
- DiffWitness proof cost is routinely larger than manual review value;
- teams ignore unwitnessed/insufficient evidence;
- false blocks are too frequent to contemplate enforcement.

## 4. Phase 2 — Team control plane

### Goal

Turn isolated local proof into organizational workflow and begin the data flywheel.

### Product capabilities

- organization/workspace/repository model;
- GitHub/GitLab app;
- hosted certificate metadata;
- customer-controlled runners;
- policy registry;
- proof history;
- Proof Debt queue;
- PR annotations;
- overrides with reason and expiry;
- release/deployment outcome hooks;
- searchable Proof Graph v1.

### Important boundary

Raw source/test artifacts should be optional. Hybrid runners should permit storing only digests, structured claims and selected metadata centrally.

### Metrics

- weekly recurring proof runs;
- percent of PRs covered;
- human override rate;
- review time on covered PRs;
- false-block rate;
- time from insufficient evidence to remediation;
- number of high-risk changes deployed under weak evidence;
- incidents linked to previously weak evidence.

### Commercial gate

Target:

```text
10+ active organizations
3+ paid
first €50k+ annual contract
clear willingness to pay for central policy/history rather than only OSS
```

### Kill/pivot criteria

If customers love local DiffWitness but see no value in centralized proof history/policy, Proofplane may be a strong developer tool but not yet a control-plane business.

## 5. Phase 3 — Semantic Migration Insurance

### Goal

Prove that the same assurance architecture can govern AI-system changes and unlock directly measurable economic value.

### Initial supported migrations

Keep scope tight:

1. model A -> model B;
2. retriever A -> retriever B;
3. prompt/corpus baseline -> candidate.

### Deliverables

- Semantic Contract registry;
- Semantic ABI certificate adapter;
- baseline/candidate execution harness;
- provider adapters for at least two model providers;
- retrieval adapters for at least two materially different retrieval systems;
- untouched holdout support;
- hard/soft invariant policy;
- cost/latency/region metadata;
- migration decision card;
- optional canary integration.

### Critical scientific tests

Proofplane must demonstrate that Semantic ABI catches **important regressions not captured by ordinary aggregate evals**, otherwise the product is redundant.

Required comparisons:

```text
ordinary aggregate eval
vs
Semantic Contract gate
vs
human/domain-expert outcome
```

Track:

- unique useful catches;
- false blocks;
- contract authoring effort;
- contract maintenance effort;
- generalization across providers/retrievers;
- migration savings unlocked.

### Commercial experiment

Sell migration assurance directly, even if partly service-assisted.

Target 5-10 migrations where:

- annual inference/retrieval spend is meaningful;
- customer has a concrete migration deadline;
- cost/vendor/sovereignty motivation exists.

### Success gate

At least 3 migrations where Proofplane either:

- blocks a materially bad candidate that existing evals would have accepted; or
- safely qualifies a cheaper candidate and produces measurable savings.

### Kill/pivot criteria

Narrow Semantic ABI if:

- contracts are too costly to author/maintain;
- ordinary evals catch the same failures more cheaply;
- representation-agnostic contracts fail outside curated demos;
- false blocks prevent routine use.

## 6. Phase 4 — Unified Change Assurance

### Goal

Make code + semantic evidence visible under one Proofplane policy and graph.

### Product capabilities

- multiple certificates per change/release;
- certificate dependency graph;
- evidence-provider marketplace/SDK;
- unified risk classification;
- policy compositions;
- stale/expired proof detection;
- environment drift detection;
- cross-engine Proof Debt;
- change-level audit pack.

Example:

```text
release R42

Code Proof          compatible
Semantic Proof      conditional
Security attestation pass
Supply-chain proof  pass

Policy
-> CANARY 5%
-> require semantic production check after 2h
```

### Success gate

Customers actively consume multiple proof types for the same protected system and prefer the unified decision boundary to separate dashboards.

## 7. Phase 5 — Action Proof and agent autonomy

### Goal

Move from “can this change merge?” to:

> “Has this agent action earned the right to execute without human approval?”

### Native/reference integration

Use selected Adaptive Agent Harness primitives:

- exact action fingerprint;
- capability policy;
- durable action ledger;
- independent verification;
- idempotency/reconciliation;
- preconditions/postconditions;
- bounded context and compute;
- explicit `PARTIAL`, `BLOCKED`, `FAILED`, `COMPLETE` semantics.

### External-runtime path

Do not require the native harness.

Publish an Action Proof SDK so Hermes, LangGraph, custom runtimes and other systems can provide equivalent evidence.

### First target actions

Prefer domains where postconditions are machine-verifiable:

- deployment;
- infrastructure plan/apply;
- issue/PR operations;
- data pipeline execution;
- reversible operational actions.

Avoid starting with vague business actions where ground truth is difficult to observe.

### Success gate

A design partner removes a recurring human approval step because Proofplane evidence + policy reliably decides the action.

That is the most important autonomy metric.

## 8. Phase 6 — Adaptive Assurance

### Goal

Make proof effort proportional to risk and information value.

Today a static CI pipeline often spends the same checks regardless of context.

Proofplane should eventually optimize:

```text
expected cost of false allow
+
expected cost of false block
+
current evidence uncertainty
+
proof execution cost
```

Then select the next verification action.

Examples:

```text
LOW risk + strong evidence
-> stop

HIGH risk + weak contrast
-> run deeper causal proof

semantic migration + citation uncertainty
-> buy targeted probes

production canary contradicts pre-release proof
-> revoke certificate / rollback / escalate
```

### Research requirements

- calibrated value-of-information estimates;
- clear separation between recommendation and authority;
- policy remains the trust kernel;
- learned planner may request more evidence but must not silently weaken requirements;
- matched benchmark against static proof workflows.

### Success gate

Adaptive proof planning reduces proof cost/latency materially **without increasing missed failures** on held-out workloads.

## 9. Phase 7 — Semantic Linker and compatibility registry

### Goal

Turn assurance from a release gate into infrastructure for safe automatic substitution.

### User request

> “Reduce inference cost 35%, stay in EU, p95 < 800 ms, preserve `support@27`.”

### Flow

```text
semantic slots
-> candidate catalog
-> compatible certificate lookup
-> missing proof acquisition
-> composition proof where required
-> admissible set
-> cost/latency optimization
-> proposed link plan
-> canary
-> outcome observation
```

### Commercial value

This can tie Proofplane directly to:

- inference savings;
- vendor negotiation;
- sovereign migration;
- resilience/failover;
- multi-provider strategy.

### Network effect possibility

Providers may eventually publish:

- adapters;
- TCK conformance;
- baseline performance metadata;
- reusable evidence artifacts.

Customer-specific application compatibility still requires application-owned contracts.

## 10. Parallel workstream — standards and ecosystem

Start early but avoid premature standardization.

### v0

Private/open schemas in this repository.

### v1

Stable certificate predicates + SDK.

### v2

Technology Compatibility Kit for proof engines/evidence providers.

### v3

in-toto/SLSA-compatible packaging and signing profiles where appropriate.

### Ecosystem targets

- CI vendors;
- AppSec vendors;
- model providers;
- model gateways;
- vector/search databases;
- eval/observability platforms;
- deployment platforms;
- agent runtimes.

## 11. Parallel workstream — Proof Graph data moat

From the first pilot, collect the smallest useful longitudinal record:

```text
change fingerprint
risk classification
available evidence at decision time
decision
human override
merge/deploy/action status
subsequent rollback/incident/outcome
```

Do not wait for ML to make this useful.

Early deterministic analytics can already identify:

- weakly evidenced high-risk releases;
- recurring unwitnessed areas;
- stale contracts;
- teams with high override rates;
- evidence types rarely influencing decisions.

Later this becomes training/evaluation material for proof planning.

## 12. Parallel workstream — security and trust

Proofplane itself becomes a high-value control point, so security must be designed early.

Minimum requirements before enterprise hard gating:

- threat model;
- strict tenant isolation;
- runner authentication;
- certificate integrity/signing;
- replay protection;
- exact environment/subject binding;
- secret redaction;
- least-privilege GitHub/GitLab scopes;
- audit log integrity;
- policy-change approvals;
- revocation/expiry;
- no proof engine allowed to modify its own trust policy while being evaluated.

## 13. 90-day execution plan

### Days 1-30 — prove the protocol

- finalize v0 schemas;
- DiffWitness adapter;
- local Proofplane CLI wrapper;
- policy file;
- JSON + Markdown certificate;
- one GitHub Action path;
- 10 curated counterexamples;
- install on 2-3 real repositories in observe mode.

### Days 31-60 — prove user value

- PR annotations;
- Proof Debt local/hosted alpha;
- lightweight Proof Graph;
- collect override/review data;
- recruit 5-10 design partners;
- publish benchmark/case studies;
- define first commercial Team plan.

### Days 61-90 — prove expansion

- hosted/hybrid runner alpha;
- first paid pilot;
- Semantic ABI adapter;
- two real model/retrieval migration case studies;
- measure contract-authoring cost and unique regression catches;
- decide whether to accelerate semantic migration or deepen code proof first.

## 14. Metrics dashboard

### Adoption

- repositories protected;
- weekly proof runs;
- active organizations;
- proof runs per protected repo;
- retained OSS installations.

### Evidence quality

- insufficient-evidence rate;
- false-block rate;
- override rate;
- percent of production hunks witnessed where applicable;
- flaky/inconclusive rate;
- certificate expiry/staleness rate.

### Business value

- review minutes saved;
- PR/release cycle time;
- incidents/regressions caught pre-release;
- incidents following `ALLOW`;
- migration cost savings unlocked;
- human approvals removed safely.

### Commercial

- pilot -> paid conversion;
- ACV;
- expansion ARR;
- code -> semantic attachment rate;
- gross margin after proof compute;
- net revenue retention.

## 15. Non-negotiable falsification questions

At each board/product review, answer:

1. What important real failure did Proofplane catch that existing tooling missed?
2. What customer decision changed because of the evidence?
3. How many false blocks did we cause?
4. How much did verification cost relative to human review/value at risk?
5. Are customers maintaining contracts/policies after onboarding?
6. Are they granting more autonomy because Proofplane exists?
7. Are they buying a second proof engine/product after the first?
8. Is the Proof Graph becoming operationally useful?
9. Can a competitor reproduce the value by adding one LLM reviewer or dashboard?
10. What part of the moat is stronger this quarter than last quarter?

If the answers become rhetorical rather than measurable, stop expanding scope and fix the core product.
