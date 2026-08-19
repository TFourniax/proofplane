# Proofplane Architecture

## 1. Architectural goal

Proofplane must unify several verification and governance projects **without turning them into one frozen monolith**.

The architecture therefore separates:

1. **change producers** — agents, humans, CI jobs, model routers;
2. **evidence providers** — tests, scanners, evals, telemetry, runtime observations;
3. **proof engines** — systems that transform evidence into bounded claims;
4. **the control plane** — policy, proof graph, debt, identity, audit and decisions;
5. **execution adapters** — merge, deploy, canary, tool execution and rollback.

The shared boundary is a protocol, not an implementation language.

## 2. System view

```text
+---------------------------------------------------------------------+
| CHANGE PRODUCERS                                                    |
| Codex | Claude | Copilot | human | CI | model router | custom agent |
+------------------------------+--------------------------------------+
                               |
                               v
                     +-------------------+
                     | Change Envelope   |
                     +---------+---------+
                               |
                               v
+---------------------------------------------------------------------+
| PROOFPLANE EDGE                                                     |
|                                                                     |
| GitHub/GitLab adapters      agent lifecycle hooks                   |
| CI/CD adapters             OpenTelemetry/OpenInference              |
| MCP/tool adapters          local/hybrid runners                     |
| evidence-provider adapters security/eval/build systems              |
+------------------------------+--------------------------------------+
                               |
                               v
                     +-------------------+
                     | Risk Classifier   |
                     | + Proof Router    |
                     +---------+---------+
                               |
             +-----------------+------------------+
             |                 |                  |
             v                 v                  v
     +---------------+ +----------------+ +----------------+
     | Code Proof    | | Semantic Proof | | Action Proof   |
     | DiffWitness   | | Semantic ABI   | | Runtime/Harness|
     +-------+-------+ +--------+-------+ +--------+-------+
             |                  |                  |
             +------------------+------------------+
                                |
                                v
                     +---------------------+
                     | Evidence Normalizer |
                     +----------+----------+
                                |
                                v
+---------------------------------------------------------------------+
| EVIDENCE / PROOF PLANE                                              |
|                                                                     |
| append-only evidence ledger                                         |
| content-addressed artifacts                                         |
| claim history / contradictions                                      |
| evidence-time / physical-time / observed-outcome separation         |
| adequacy + coverage                                                  |
| certificate dependency graph                                        |
| validity / expiry / revocation                                      |
+------------------------------+--------------------------------------+
                               |
                               v
                     +---------------------+
                     | Proof Graph         |
                     +----------+----------+
                                |
                 +--------------+--------------+
                 |                             |
                 v                             v
        +------------------+          +------------------+
        | Policy Engine    |          | Proof Debt       |
        | risk-aware gates |          | missing/stale    |
        +--------+---------+          | evidence         |
                 |                    +------------------+
                 v
       ALLOW / CANARY / REVIEW / BLOCK / UNKNOWN
                 |
                 v
+---------------------------------------------------------------------+
| EXECUTION ADAPTERS                                                  |
| merge | deploy | route | execute tool | canary | rollback | escalate|
+---------------------------------------------------------------------+
```

## 3. Shared protocol instead of codebase fusion

Existing projects should initially remain independent.

Each proof engine implements a conceptual interface:

```python
class ProofEngine(Protocol):
    def can_evaluate(self, envelope: ChangeEnvelope) -> bool: ...

    def plan(self, envelope: ChangeEnvelope, policy: AssurancePolicy) -> ProofPlan: ...

    def evaluate(
        self,
        envelope: ChangeEnvelope,
        plan: ProofPlan,
        evidence: EvidenceContext,
    ) -> ProofCertificate: ...
```

This allows:

- DiffWitness to remain a standalone developer tool;
- Semantic ABI to remain useful for migration testing without Proofplane;
- third-party scanners/eval systems to become evidence providers;
- customers to run proof engines locally while the control plane remains hosted;
- engines to be replaced or upgraded independently.

The `proofplane` repository should own the **protocols, orchestration and platform behavior**, not necessarily all engine implementations on day one.

## 4. Core data contracts

### 4.1 ChangeEnvelope

Represents the exact thing being considered for trust.

Required conceptual fields:

```text
change_id
kind
producer identity
baseline digest
candidate/action digest
contract digest
execution environment digest
risk classification
requested assurance level
created_at
```

Optional domain-specific fields are namespaced.

Examples:

```text
code.git.base_sha
code.git.candidate_sha
semantic.baseline_model
semantic.candidate_model
action.tool_name
action.arguments_digest
```

### 4.2 EvidenceObservation

An observation is deliberately weaker than a proof.

Examples:

```text
pytest run passed
CodeQL found zero alerts
retrieval probe returned object X
agent called tool Y
postcondition database balance = Z
production incident observed
```

Fields should include:

```text
observation_id
source
observed_at
subject digest
environment digest
payload/artifact digest
provenance
freshness
confidence/precision when applicable
```

### 4.3 ProofClaim

A proof engine turns observations and experiments into a bounded claim.

Example:

```text
claim:
  regression_test_contrast = stable

basis:
  baseline+candidate-tests -> stable fail
  candidate+candidate-tests -> stable pass
```

or:

```text
claim:
  required_claim_ids_preserved = true

coverage:
  100% of mandatory probes
```

### 4.4 ProofCertificate

A certificate is an immutable summary of claims and their evidence context.

It must bind to:

- the exact subject;
- the baseline;
- the exact contract revision;
- the execution environment where relevant;
- the evidence set;
- engine version;
- validity period;
- issuer identity.

Certificates should be content-addressed and eventually cryptographically signed.

### 4.5 DecisionRecord

A Proofplane decision is separate from a certificate.

Why?

Because two customers can consume the same evidence under different policies.

```text
certificate: semantic compatibility = conditional

policy A -> CANARY
policy B -> BLOCK
```

The DecisionRecord stores:

```text
decision
policy digest
input certificate IDs
reason codes
human override if any
action fingerprint
created_at
```

## 5. Evidence architecture inspired by ProofMW

ProofMW contributes an important discipline: **the evidence system must preserve what was knowable when, rather than rewriting history to the latest state**.

Proofplane should distinguish at least:

### Evidence time

When was this evidence available to the decision system?

This prevents a later production result from silently making an earlier release decision look better than it actually was.

### Event/outcome time

When did the real-world consequence occur?

Example:

```text
release approved: 2026-08-19 10:00
incident occurred: 2026-08-20 03:00
incident diagnosed: 2026-08-20 08:00
```

### Precision

Was the observation exact, interval-bounded, inferred or merely asserted?

### Contradictions

If two evidence providers disagree, both observations remain in the ledger.

There is no silent overwrite.

### Coverage

Proofplane must record what was exercised and what was not.

A test passing is not evidence about requirements that no test touched.

### Model-risk / promotion gates

A proof engine may be technically capable of calculating a score without being sufficiently validated for production gating.

The control plane must be able to mark engines/certificate types as:

```text
research-only
observe-only
canary-eligible
production-gate-eligible
```

That is a direct defense against “we can compute it, therefore we can trust it”.

## 6. Code Proof Engine: DiffWitness

DiffWitness becomes the first production-grade engine because it has a clear input and bounded semantics.

### Input

```text
base Git state
candidate Git state
candidate tests
repository evidence command
stability policy
search budget
```

### Experiments

- base/candidate contrast;
- hunk necessity;
- minimal sufficient subsets;
- interaction/mutual backup;
- repeated stability;
- optional patch minimization.

### Output

Claims such as:

```text
contrast.stable = true
hunk[1].witnessed = true
hunk[2].witnessed = false
minimal_sufficient_core = {1}
search.exhaustive = false
```

The non-exhaustive search fact is itself important evidence metadata.

### Integration boundary

DiffWitness should emit a native report plus a Proofplane certificate adapter.

No requirement to rewrite its internal engine.

## 7. Semantic Proof Engine: Semantic ABI

Semantic ABI handles behavior where ordinary code-level tests are insufficient.

### Input

- baseline implementation;
- candidate implementation;
- Semantic Contract;
- probes and metamorphic relationships;
- application meaning/effect normalizer;
- deployment environment;
- evidence adequacy requirements.

### Core surfaces

- required claims;
- retrieved logical objects;
- citations;
- tool capabilities;
- externally observable effects;
- schema compatibility;
- numeric/domain-specific budgets;
- cost/latency/region constraints.

### Output

```text
compatible
conditional
breaking
insufficient_evidence
```

plus the exact rule-level evidence.

### Future linker

The Semantic Linker consumes valid certificates to resolve admissible component combinations.

This must remain separate from routing optimization:

```text
prove admissibility
       ↓
construct certified candidate set
       ↓
optimize cost / latency / region
```

## 8. Action Proof Engine: Harness integration

The Adaptive Agent Harness should not become mandatory infrastructure.

It serves two roles.

### Reference runtime

A native Proofplane runtime can demonstrate the deepest integration:

- capability policy;
- exact approvals;
- action fingerprinting;
- durable mission state;
- exactly-once/reconciliation ledger;
- independent verification;
- postcondition checks;
- bounded self-improvement.

### Action evidence provider

External runtimes can emit equivalent observations through the protocol.

A high-impact agent action might require:

```text
identity bound
permission allowed
arguments digest matches approval
preconditions satisfied
execution idempotency established
external effect observed
postcondition satisfied
```

Only then does the action receive a completion certificate.

## 9. Proof Debt

Proof Debt is the operational inventory of important assumptions or changes whose evidence is weak, missing, stale or no longer applicable.

Example record:

```text
repository: payments-api
change: chg_928
risk: high
reason: one auth hunk unwitnessed
age: 12 days
production exposure: 36%
owner: payments-platform
```

Debt categories can include:

- missing evidence;
- partial coverage;
- expired certificate;
- environment drift;
- contract changed after certification;
- unresolved contradiction;
- human override without follow-up;
- production anomaly after approval.

This makes the platform useful even when policy does not hard-block changes.

## 10. Proof Graph

The Proof Graph is the most strategically important long-term data structure.

Nodes:

```text
systems
components
versions
contracts
changes
evidence observations
proof claims
certificates
decisions
incidents
outcomes
remediations
```

Edges:

```text
change MODIFIES component
certificate CERTIFIES change
claim SUPPORTED_BY observation
certificate DEPENDS_ON certificate
release PRODUCED outcome
incident ATTRIBUTED_TO change
contract REQUIRES invariant
component IMPLEMENTS semantic slot
```

The graph enables questions ordinary dashboards cannot answer easily:

- Which high-risk changes were deployed with partial evidence?
- Which evidence types historically predicted real regressions?
- Which contracts repeatedly fail during model migrations?
- Which components have valid substitutes for this environment?
- Which proof recipes generate frequent false blocks?
- Which teams rely most heavily on human overrides?

## 11. Policy engine

Policy must evaluate **risk + evidence**, not only actor identity.

A policy expression could eventually look like:

```yaml
rules:
  - when:
      change.kind: code
      risk.domain: auth
    require:
      - diffwitness.stable_contrast
      - diffwitness.production_hunks_witnessed >= 1.0
      - security.sast.status == pass
    decision: allow
    otherwise: review

  - when:
      change.kind: semantic
      environment: production
    require:
      - semantic_abi.verdict == compatible
      - semantic_abi.adequacy == sufficient
      - certificate.environment_digest == current.environment_digest
    decision: canary
```

The policy engine must explain every decision in machine-readable reason codes.

## 12. Risk classifier

Risk classification should initially be deterministic and customer-configurable.

Signals might include:

- path/domain: auth, billing, migrations, infra;
- blast radius;
- privilege;
- production exposure;
- data sensitivity;
- irreversible external effect;
- monetary value;
- contract criticality;
- component novelty;
- historical incident rate.

Later, a learned risk model may recommend proof intensity, but it must never silently grant permissions beyond explicit policy.

## 13. Adaptive proof planning

Long-term, Proofplane should choose verification effort economically.

```text
expected risk
+ evidence uncertainty
+ cost of false allow
+ cost of false block
+ proof compute cost
        ↓
select proof plan
```

Examples:

```text
copy edit -> no DiffWitness subset search
small bug fix -> contrast + necessity
payment/auth -> deeper counterfactual search + security evidence
model migration -> semantic contract + untouched holdout + canary
```

This is where Adaptive Agent Harness research on bounded compute and evidence-grounded strategy selection becomes useful.

The system should buy another verification step because its **expected information value** justifies the cost, not because a fixed workflow says “always run five agents”.

## 14. Local, hybrid and hosted execution

Proofplane should support three deployment patterns.

### Local

Best for OSS adoption.

- source remains local;
- certificate generated locally;
- optional upload of metadata/certificate only.

### Hybrid

Likely enterprise default.

- Proofplane SaaS stores policies, graph metadata and decisions;
- customer-controlled runner executes sensitive tests/evals;
- artifacts are content-addressed;
- configurable raw-data retention.

### Self-hosted

For regulated/high-security environments.

- control plane in customer environment;
- KMS integration;
- private artifact store;
- no external data dependency.

## 15. Standards strategy

Proofplane should avoid inventing primitives that already exist.

Potential compatibility layers:

- in-toto statement/attestation concepts;
- SLSA provenance;
- Sigstore-style signing/transparency where appropriate;
- OpenTelemetry/OpenInference for observation transport;
- SPDX/CycloneDX-style ecosystem thinking for machine-readable artifacts;
- MCP/A2A as interaction protocols, not assurance protocols.

Proofplane's novelty should live in **change assurance predicates, evidence adequacy, semantic compatibility and causal proof**, not another signature container.

## 16. Recommended repository boundaries

At the beginning:

```text
TFourniax/proofplane
  schemas/
  policy/
  adapters/
  control-plane/
  sdk/
  docs/

TFourniax/tooltest
  DiffWitness engine

TFourniax/vectorisation
  Semantic ABI engine

TFourniax/harness-test
  native/reference runtime

TFourniax/mwproof
  independent vertical product; selected evidence primitives reused conceptually

TFourniax/tooltest-2
  IdleProof; optional human layer
```

Only after interfaces stabilize should code move into a shared workspace, and even then each engine should remain separately packageable.

## 17. First end-to-end technical milestone

The first meaningful Proofplane release should implement exactly one complete trust loop:

```text
1. capture Git baseline
2. run coding agent
3. capture candidate
4. invoke DiffWitness
5. convert report to ProofCertificate
6. apply repository policy
7. emit ALLOW/REVIEW/BLOCK
8. attach decision to pull request
9. record eventual merge/deploy outcome
10. append result to Proof Graph
```

If this loop is not useful, adding semantic migration, agent governance or dashboards will not save the product.

If it is useful, every subsequent engine becomes an expansion of the same architecture rather than a new product bolted on the side.
