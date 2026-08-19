# Proofplane Competition and Moat

**Date:** 2026-08-19

## 1. Competitive thesis

Proofplane should not try to win by claiming it “does everything around AI governance”. That market is already fragmenting into strong categories and well-funded vendors.

The defensible position is narrower:

> **Proofplane is the independent evidence control plane for consequential change.**

It consumes signals from code review, CI, security, evals, observability and agent-runtime systems, then asks:

> **What claim about this exact change is actually justified by the evidence, and what action does customer policy permit as a result?**

This is different from merely detecting issues, scoring outputs or authorizing access.

## 2. Competitive map

| Category | Examples | Their core question | Proofplane relationship |
|---|---|---|---|
| AI coding agents | Codex, Claude Code, Copilot, Cursor, Devin | “Can I produce/execute this engineering task?” | change producers |
| AI code review | CodeRabbit and similar | “Does this code look problematic / how should it improve?” | evidence provider / adjacent competitor |
| CI/testing | GitHub Actions, Buildkite, CircleCI, test frameworks | “Did configured checks pass?” | evidence provider |
| AppSec | CodeQL, Semgrep, Snyk and others | “Did we detect known security/dependency issues?” | evidence provider |
| AI eval/observability | LangSmith, Braintrust, Arize | “How does the AI system behave and score?” | evidence provider / adjacent competitor |
| Agent security/governance | WitnessAI, Noma | “What agents exist, what may they access, what malicious behavior should we block?” | complementary / partial overlap |
| Model gateways/routers | inference gateways and routers | “Which provider/model should serve this request?” | executor/consumer of certificates |
| Supply-chain provenance | in-toto, SLSA, Sigstore | “Where did this artifact come from and who attested to it?” | standards to build on |
| **Proofplane** | — | **“What does the evidence justify us trusting about this change?”** | assurance control plane |

## 3. Why ordinary CI is not enough

CI answers a configured question:

```text
Did these checks pass on this candidate?
```

That is valuable, but it does not automatically establish:

- that the new tests fail on the old implementation;
- that the changed production hunks matter to the observed pass;
- that unrelated changes are witnessed;
- that the evidence is stable;
- that the tests exercise the business property people think they exercise;
- that an AI/model/retrieval change preserves application meaning.

DiffWitness addresses part of this gap through counterfactual experiments on the real patch.

Proofplane then adds policy and evidence adequacy around it.

## 4. Why another LLM reviewer is not enough

A second model can be useful, but it creates a weak trust architecture if it becomes the sole verifier:

```text
AI A produces change
AI B says change looks good
=> trusted
```

Problems:

- correlated model failure;
- persuasion rather than execution evidence;
- nondeterministic judgment;
- difficult-to-audit hidden reasoning;
- model/provider dependence;
- no causal relation between a specific patch hunk and test outcome.

Proofplane can consume model review as one observation, but stronger claims require stronger evidence.

## 5. Why LangSmith / Braintrust / Arize do not make Proofplane redundant

These platforms validate a very real market: production AI teams need traces, evals, datasets, scoring and observability.

Proofplane should integrate with them.

Example:

```text
Braintrust experiment
  -> evidence observations

Semantic ABI
  -> contract-level compatibility claims

Proofplane policy
  -> allow/canary/block
```

The strategic difference is the output object.

An eval platform primarily produces scores, experiment comparisons and traces.

Proofplane should produce a **change-bound, policy-consumable assurance artifact** with explicit adequacy and applicability.

This boundary must remain real in the product, not just marketing language.

## 6. Why WitnessAI / Noma do not make Proofplane redundant

WitnessAI and Noma are strong evidence that agent governance/security is becoming an enterprise category.

Their product surfaces emphasize:

- agent/MCP discovery;
- agent identity;
- access control;
- runtime policy;
- prompt/data security;
- threat detection and blocking.

Sources:
- https://witness.ai/resources/witnessai-introduces-agentic-control-to-secure-and-govern-ai-agents-and-mcp-servers/
- https://noma.security/blog/noma-launches-agentic-access-control-to-govern-ai-agents-and-mcp-servers-across-the-enterprise/

Proofplane should not try to out-security them.

The conceptual difference:

```text
ACCESS CONTROL
“Is agent X allowed to invoke deploy_production?”

PROOFPLANE
“Given the exact candidate and current evidence, have the configured conditions for an autonomous production deployment been satisfied?”
```

Both may be required.

A security product can become an evidence provider to Proofplane, while Proofplane can provide a reason to grant greater autonomy to actions that have earned enough assurance.

## 7. Why supply-chain provenance standards are complementary

in-toto and SLSA solve important provenance problems.

Proofplane should reuse their ideas and compatible envelope formats where possible instead of inventing another signing ecosystem.

But provenance is not semantic or causal adequacy.

An artifact may have perfect provenance and still be behaviorally wrong.

Proofplane's differentiated predicates can include:

```text
code-causality
semantic-compatibility
evidence-adequacy
action-postcondition
```

The certificate container can build on existing standards.

Sources:
- https://in-toto.io/
- https://slsa.dev/

## 8. The moat stack

No single moat is enough. The target is a stack of reinforcing barriers.

### Moat 1 — Causal verification engine

DiffWitness performs controlled experiments on the real candidate patch.

Useful primitives include:

- candidate/base contrast;
- hunk necessity;
- minimal sufficient subsets;
- interaction/mutual backup;
- repeated stability;
- explicit search-budget/exhaustivity reporting.

This is technically deeper than generic review UX.

The challenge is to make it computationally economical and robust across real repositories.

### Moat 2 — Semantic compatibility contracts

Semantic ABI creates application-owned contracts above models, prompts, retrievers and tools.

If customers encode critical application meaning into these contracts, Proofplane owns an important layer that model vendors do not naturally own:

> **the stable business dependency boundary across changing AI implementations.**

This is strategically powerful because model/provider churn increases rather than decreases the value of the contract.

### Moat 3 — Proof Graph

The graph connects:

```text
change
  -> evidence
  -> certificate
  -> decision
  -> deployment/action
  -> production outcome
  -> incident/remediation
```

Most tools see only a subset.

Longitudinal outcome data can answer which verification signals were actually predictive.

That is the foundation for adaptive assurance.

### Moat 4 — Verification recipes

Over time, Proofplane can learn that different changes need different evidence.

Example:

```text
auth changes
-> contrast + causal patch proof + security evidence

CSS copy
-> normal CI enough

retriever migration
-> semantic recall/citation contract

payment action
-> authorization + idempotency + postcondition
```

The recipe library compounds with real outcomes.

This can lower proof cost while improving reliability — a valuable data flywheel.

### Moat 5 — Customer-owned contract corpus

An enterprise builds years of:

- semantic contracts;
- risk policies;
- exception history;
- trusted evidence providers;
- component compatibility;
- production outcomes.

This becomes operational infrastructure and creates switching cost.

The contracts should remain exportable; lock-in should come from accumulated value, not hostage data.

### Moat 6 — Certificate graph and reuse

A compatibility certificate can be reused when its exact validity conditions still hold.

A mature graph can know:

```text
model B compatible with contract X in env E
retriever C compatible with contract X in env E
B + C composition certificate valid
```

That makes future migrations cheaper.

The system becomes more useful as valid evidence accumulates.

### Moat 7 — Protocol gravity

If external systems produce or consume Proofplane predicates/certificates:

```text
CI tools
security scanners
model providers
vector databases
agent runtimes
deployment systems
auditors
```

Proofplane can become an ecosystem standard rather than an isolated SaaS.

Open-source schemas and a Technology Compatibility Kit should serve this goal.

### Moat 8 — Enforcement position

Once high-risk merges/deployments/actions depend on Proofplane policy, the product occupies an important control point.

The switching cost is higher than replacing a dashboard because policy and trusted automation depend on the system.

This moat must be earned through low false-block rates; otherwise customers will bypass it.

### Moat 9 — Vendor neutrality

Proofplane can evaluate:

```text
OpenAI-produced change
Anthropic-produced change
human-produced change
internal-agent change
```

using the same assurance boundary.

Similarly, Semantic ABI is more valuable if it works across model and retrieval vendors.

A vendor-independent assurance layer can become structurally necessary precisely because producer vendors compete with one another.

## 9. The strongest possible data moat

The most valuable dataset is not raw source code or raw prompts.

It is structurally:

```text
change type
+ risk context
+ evidence available before decision
+ policy decision
+ human override
+ real production outcome
```

This permits scientifically useful questions:

- Which proof signals correlate with later incidents?
- Which missing signals create false confidence?
- Which proof plans create false blocks?
- How much additional verification is worth paying for?
- When can a prior certificate safely be reused?

The data can remain customer-private while aggregate/federated patterns improve product defaults where contracts allow.

## 10. Moats that are *not* enough

Proofplane should not fool itself about weak barriers.

### Dashboard UX

Copyable.

### LLM prompts

Highly copyable.

### Generic RAG over engineering logs

Useful but commodity.

### More agent orchestration

Crowded market and likely absorbed by model providers/platforms.

### Proprietary score from 0 to 100

Easy to copy and dangerous if not grounded.

### “AI governance” branding

Not a moat.

### Vector database techniques alone

Useful infrastructure, not a durable product category advantage.

## 11. Strategic boundaries to defend

Proofplane should repeatedly say **no** to scope that weakens the category.

Do not become:

- a coding-agent vendor;
- a general observability platform;
- a SIEM;
- an IAM product;
- a generic vector database;
- a project-management tool;
- a universal compliance suite;
- a “one score to trust AI” product.

Integrate with those categories.

Own the assurance decision.

## 12. Competitive risks

### CodeRabbit moves from review into causal evidence

This is plausible.

Response:
- move quickly on DiffWitness distribution;
- publish reproducible benchmarks/case studies;
- make the proof protocol engine-agnostic;
- expand into Semantic ABI where ordinary code review is not enough.

### GitHub/OpenAI/Anthropic add native proof gates

Very likely that producer vendors add stronger verification.

Response:
- be independent across producers;
- integrate native evidence rather than reject it;
- own customer-defined contracts and cross-vendor migration evidence;
- make certificates portable.

### Eval platforms add release policies

Also likely.

Response:
- make Semantic ABI compatibility stricter and representation-agnostic;
- own proof adequacy and dependency compatibility;
- integrate their traces/datasets as evidence.

### Security vendors add evidence-aware autonomy

Likely.

Response:
- do not fight on access-control breadth;
- own change-level assurance, causal code evidence and semantic compatibility;
- make security products first-class evidence providers.

## 13. What would make the moat real rather than theoretical?

Within 12-18 months, we should want evidence of:

1. proprietary causal-analysis techniques that catch important missed regressions;
2. Semantic Contracts reused across multiple migrations;
3. customer proof history influencing later release policy;
4. measurable reduction in manual review without incident increase;
5. outcome feedback improving proof planning;
6. third-party systems consuming Proofplane certificates;
7. customers running more than one proof engine;
8. meaningful expansion ARR after the first deployment;
9. low enough false-block rates that hard gates remain enabled;
10. external adapters/providers adopting the protocol.

If these do not emerge, the moat thesis should be downgraded rather than defended rhetorically.
