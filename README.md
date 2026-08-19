# Proofplane

**The evidence control plane for autonomous software systems.**

> Software used to be operated by humans assisted by AI. The next phase is software that is continuously changed and operated by AI, with humans supervising the exceptions. Proofplane is the independent evidence layer that makes that transition visible, governable and auditable.

Proofplane is not another coding agent, LLM observability dashboard or security scanner. It sits **between proposed autonomous change and trust**.

Its core question is:

> **What does the available evidence actually justify us believing about this exact change, in this exact environment, under this exact application contract?**

A Proofplane decision is bounded. It can say `ALLOW`, `CANARY`, `REVIEW`, `BLOCK` or `INSUFFICIENT_EVIDENCE`. It does not turn a green test suite, an LLM score or missing data into fake certainty.

## The product in one picture

```text
Claude / Codex / humans / CI / model routers / agents / pipelines
                              |
                              v
                      CHANGE TRANSACTION
                              |
                              v
+-------------------------------------------------------------------+
|                         PROOFPLANE EDGE                            |
| GitHub · GitLab · CI/CD · OpenTelemetry · MCP · APIs · agent hooks|
+-----------------------------+-------------------------------------+
                              |
                              v
                       +--------------+
                       | Proof Router |
                       +------+-------+
                              |
              +---------------+---------------+
              |               |               |
              v               v               v
       +-------------+ +---------------+ +--------------+
       |  Code Proof | | Semantic Proof| | Action Proof |
       | DiffWitness | | Semantic ABI  | | Agent/runtime|
       +------+------+ +-------+-------+ +------+-------+
              |                |                |
              +----------------+----------------+
                               |
                               v
                     +--------------------+
                     | Evidence Engine    |
                     | provenance         |
                     | coverage           |
                     | contradictions     |
                     | temporal validity  |
                     | uncertainty        |
                     +---------+----------+
                               |
                               v
                        +-------------+
                        | Proof Graph |
                        +------+------+ 
                               |
                   +-----------+-----------+
                   |                       |
                   v                       v
            +-------------+        +--------------+
            |Policy Engine|        | Proof Debt   |
            +------+------+        +--------------+
                   |
                   v
        ALLOW / CANARY / REVIEW / BLOCK
```

## The starting wedge

The first product should solve a narrow, expensive and rapidly growing problem:

> **An AI coding agent changed my repository. What does the executable evidence actually prove about the change before I merge or deploy it?**

That wedge is powered by **DiffWitness**, which performs controlled counterfactual experiments on the real Git patch rather than asking a second LLM for an opinion.

The initial developer path should be close to zero-friction:

```bash
proofplane guard -- codex
# or
proofplane guard -- claude
```

The output is not merely “tests passed”. It should identify which parts of the patch are witnessed by evidence, which are unwitnessed, whether the result is stable, and whether the available evidence is sufficient for the configured policy.

## The expansion

The same trust problem exists outside code.

A production AI system changes when a team changes:

- model provider or model version;
- system prompt;
- corpus;
- embedding model;
- retriever or reranker;
- tool/MCP server;
- agent orchestration;
- data schema;
- runtime policy;
- infrastructure configuration.

**Semantic ABI** becomes the Semantic Proof Engine. It evaluates whether the new implementation preserves application-owned meaning and effects, then emits compatibility evidence that can be consumed by the same Proofplane policy layer.

Later, the platform can answer requests such as:

> “Find a cheaper model/retrieval/tool stack, keep p95 under 700 ms, stay in the EU, and preserve contract `payments-assistant@12`.”

Proofplane must prove admissibility first and optimize second.

## Why the projects belong together

The projects being combined are not random utilities. They are different layers of the same problem.

| Existing project | Role in Proofplane |
|---|---|
| **DiffWitness** | causal/executable evidence for code changes |
| **Semantic ABI** | behavioral compatibility evidence for AI-system changes |
| **Adaptive Agent Harness** | reference governed runtime and Action Proof provider |
| **ProofMW principles** | provenance, claim history, contradictions, time-aware evidence and model-risk gates |
| **Debt Ledger** | persistent record of important changes that remain weakly evidenced |
| **IdleProof** | optional human-understanding layer; not on the enterprise critical path |
| **Vectorisation research** | indexing/search technology for the Proof Graph, not the product itself |

The fusion happens through **shared contracts and evidence protocols**, not by copying every codebase into one monolith.

## The core abstraction: proof-carrying change

Every consequential change is represented as a `ChangeEnvelope`:

```text
baseline state
    +
proposed state
    +
application contract
    +
execution environment
    +
requested assurance policy
```

Proof Engines evaluate the envelope and produce a `ProofCertificate`:

```text
subject digest
baseline digest
contract digest
environment digest
claims exercised
evidence references
coverage / adequacy
verdict
validity / expiry
dependencies
issuer / signature
```

The important idea is that **“green” and “proven” are not synonyms**.

A certificate can explicitly say that the evidence is incomplete. Policies can decide whether that means block, canary or human review.

## What Proofplane is not

Proofplane should integrate with existing winners rather than trying to replace all of them.

It is **not**:

- a new Cursor, Codex or Claude Code;
- an LLM-as-a-judge review bot;
- a replacement for SAST/DAST/security scanning;
- a replacement for LangSmith/Braintrust/Arize observability and evals;
- a vector database;
- a generic agent framework that customers must adopt;
- formal mathematical verification of arbitrary software.

Those systems can provide evidence to Proofplane.

## Commercial thesis

The category is **Autonomous Change Assurance**.

The economic shift is straightforward:

```text
cost of producing changes      ↓↓↓
volume of machine changes      ↑↑↑
human review capacity          ~flat

=> verification becomes the bottleneck
```

The product should initially sell to engineering/platform teams on release velocity and avoided incidents, then expand toward AI platform, security, model risk, compliance and audit.

### Initial buyers

- VP Engineering / CTO;
- Head of Platform Engineering;
- Developer Productivity / DevEx;
- AI Platform Lead;
- DevSecOps;
- later: CISO, Model Risk, Compliance and Internal Audit.

### Product ladder

1. **Proofplane OSS** — local CLI, DiffWitness-based code proof, certificate schema, CI action.
2. **Proofplane Team** — hosted proof history, policies, Proof Graph, debt queue, GitHub/GitLab integrations.
3. **Semantic Migration Insurance** — prove model/RAG/tool migrations before release.
4. **Proofplane Enterprise** — SSO/RBAC, hybrid/self-hosted runners, KMS signing, audit packs, policy-as-code, fleet inventory.
5. **Autonomous Change Control** — agents can propose and execute change continuously inside evidence-defined boundaries.
6. **Semantic Linker / Compatibility Registry** — automatically find and relink certified-compatible implementations.

## Defensibility

The long-term moat is not the dashboard.

It is the accumulation of:

1. **Proof Graph data** — `change -> evidence -> decision -> real outcome`;
2. **application contracts** that encode what businesses actually depend on;
3. **causal verification technology** that cannot be reduced to another LLM reviewer;
4. **compatibility certificates and composition evidence** across models/retrievers/tools;
5. **integration gravity** once deployment and procurement systems consume Proofplane artifacts;
6. **verification recipes** learned from which evidence did or did not predict real failures;
7. **an open protocol/ecosystem** that allows other scanners, eval systems and runtimes to become evidence providers.

If Proofplane eventually learns how much evidence is necessary for different classes of change, it becomes more than a gate: it becomes an **adaptive assurance system** that spends verification compute according to risk and uncertainty.

## Market thesis

The project is intentionally positioned across several already-validated budgets:

- enterprise AI coding agents;
- code review / software quality;
- AI evals and observability;
- agent governance and security;
- AI platform engineering;
- model migration / inference optimization;
- compliance and audit evidence.

The market case and current comparable signals are documented in [`docs/COMMERCIAL_THESIS.md`](docs/COMMERCIAL_THESIS.md).

## Architecture and integration

See:

- [`docs/PRODUCT.md`](docs/PRODUCT.md) — user-visible product, jobs-to-be-done and packaging;
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — technical architecture and how the existing projects fit together;
- [`docs/COMMERCIAL_THESIS.md`](docs/COMMERCIAL_THESIS.md) — TAM/SAM/SOM logic, ICP, pricing and GTM;
- [`docs/COMPETITION_AND_MOAT.md`](docs/COMPETITION_AND_MOAT.md) — competitive boundary and defensibility;
- [`docs/ROADMAP_AND_GATES.md`](docs/ROADMAP_AND_GATES.md) — staged build plan and falsification criteria.

## Non-negotiable product principles

1. **Evidence before confidence.** Missing evidence never becomes a high confidence score.
2. **Application-owned truth.** Customers define business invariants; vendors do not silently redefine them.
3. **Fail bounded, not blindly closed.** Policies distinguish low-risk changes from high-risk ones.
4. **Bring your own agent/model/tool.** Proofplane is independent of the system producing the change.
5. **Local/hybrid verification when required.** Sensitive source code and evidence should not require SaaS upload.
6. **Content-addressed evidence.** A certificate must describe exactly what was evaluated.
7. **No universal-proof claim.** Proofplane states what its evidence supports and what remains unknown.
8. **Every engine is replaceable.** The control plane consumes proof protocols, not hard-coded vendor coupling.
9. **Outcomes strengthen the system.** Post-release results feed the Proof Graph and verification strategy.
10. **No monolith requirement.** Each proof engine remains useful independently.

## Status

This repository is currently the **product/control-plane definition**. Existing experimental projects remain independent while the shared contracts and integration boundaries are defined and validated.

The next milestone is not “merge all code”. It is to prove the category with one end-to-end flow:

```text
coding agent
   -> proposed Git change
   -> DiffWitness evidence
   -> ProofCertificate
   -> Proofplane policy
   -> merge/canary/block
   -> production outcome
   -> Proof Graph
```

Only after that workflow proves useful should additional engines be brought onto the same protocol.
