# Proofplane Commercial Thesis

**Date:** 2026-08-19  
**Status:** venture thesis and operating hypotheses, not a valuation forecast.

## 1. Executive summary

Proofplane should be sold as **infrastructure that allows enterprises to increase machine autonomy without increasing trust blindly**.

The initial commercial wedge is AI-generated software change:

> **“Let coding agents produce more changes; Proofplane tells you which changes have enough evidence to merge or deploy.”**

The expansion is broader:

> **“Any consequential machine-produced change — code, model, retrieval, tool, data or action — should carry evidence before it earns autonomy.”**

The company should target large enterprise ACV rather than depend on small developer subscriptions. Open source creates distribution; the commercial product monetizes history, policy, evidence execution, hybrid deployment, semantic migration and enterprise assurance.

## 2. Why now

### AI coding is becoming a real enterprise software category

Gartner estimated the enterprise AI coding-agent market at approximately **$9.8B-$11.0B annualized as of April 2026**. Gartner also predicts that by 2027 more than 65% of engineering teams using agentic coding will treat the IDE as optional, shifting more control, governance and validation toward automated platforms.

Source:
- Gartner, “Enterprise AI Coding Agents” — https://www.gartner.com/en/articles/enterprise-ai-coding-agent-market
- Gartner press release, May 20 2026 — https://www.gartner.com/en/newsroom/press-releases/2026-05-20-gartner-says-the-market-for-enterprise-ai-coding-agents-is-entering-a-new-phase-of-expansion-and-competitive-realignment

This matters because Proofplane does not need to create the underlying automation wave. It needs to become infrastructure **caused by that wave**.

### Verification demand is already being priced highly

CodeRabbit announced a **$143M financing at a $1.5B valuation** in August 2026. Reuters reported more than 17,000 customers and more than 2 million code reviews per week. The investment thesis explicitly points toward independent software validation as AI-generated code volume grows.

Source:
- Reuters, August 12 2026 — https://www.reuters.com/technology/ai-code-review-platform-coderabbit-valued-15-billion-latest-funding-round-2026-08-12/

Proofplane should not copy CodeRabbit. The signal is that a large independent validation layer can exist beside code-generation vendors.

### Agent governance is moving from edge case to platform problem

Gartner predicts that by 2028 an average global Fortune 500 enterprise will have **more than 150,000 agents** in use, while only **13% of organizations** believe they currently have the right AI-agent governance in place.

Source:
- Gartner, April 28 2026 — https://www.gartner.com/en/newsroom/press-releases/2026-04-28-gartner-identifies-six-steps-to-manage-artificial-intelligence-agent-sprawl

Gartner has also begun defining **AI Agent Management Platforms** as a distinct category and argues that agent sprawl requires centralized management and governance.

Sources:
- Gartner, March 6 2026 — https://www.gartner.com/en/documents/7559769
- Gartner, May 27 2026 — https://www.gartner.com/en/documents/7920909

### AI observability / reliability is already a funded enterprise layer

LangChain raised **$125M at a $1.25B valuation** in October 2025 around its agent-engineering platform and LangSmith.

Source:
- LangChain — https://www.langchain.com/blog/series-b

Braintrust raised **$80M** in February 2026 to build infrastructure for production-AI observability.

Source:
- Braintrust — https://www.braintrust.dev/blog/announcing-series-b

Dynatrace agreed in August 2026 to acquire Arize for **$915M**, according to ITPro, illustrating strategic demand for AI evaluation/observability capabilities.

Source:
- ITPro — https://www.itpro.com/business/acquisition/dynatrace-acquires-observability-firm-arize-in-usd915m-deal

Again, Proofplane is not an observability clone. These comparables establish that enterprise buyers and strategic acquirers already assign significant value to reliability infrastructure around AI systems.

### AI-agent security/control is becoming competitive

WitnessAI raised **$58M** in January 2026 and expanded into agentic security/governance.

Source:
- WitnessAI — https://witness.ai/resources/witnessai-raises-58-million-for-global-expansion-and-announces-new-ways-to-secure-ai-agents/

Noma launched agent/MCP access-control capabilities in June 2026 centered on discovery, identity, approval and runtime enforcement.

Source:
- Noma Security — https://noma.security/blog/noma-launches-agentic-access-control-to-govern-ai-agents-and-mcp-servers-across-the-enterprise/

This confirms demand but also defines a boundary: Proofplane should not lead with “we are another agent security control plane”. Its differentiation is **evidence-based change assurance**.

## 3. What market are we actually in?

There is no clean analyst category called “Autonomous Change Assurance” yet. That is both an opportunity and a risk.

Proofplane sits at the intersection of existing budgets:

```text
AI coding agents
      |
      +--> code review / software quality
      |
      +--> CI/CD / developer productivity
      |
      +--> AI evals / observability
      |
      +--> AI platform / model migration
      |
      +--> agent governance / security
      |
      +--> change management / audit
```

The product should deliberately **enter through one existing budget** rather than ask procurement to understand a new category immediately.

Recommended initial budget owner:

> Platform Engineering / Developer Productivity / Engineering Quality.

Expansion owners:

> AI Platform -> Security -> Model Risk -> Audit / Compliance.

## 4. TAM: how to think about it without inventing precision

A single “TAM = $42.7B” number would be false precision. Proofplane crosses categories and the category does not yet exist.

Use three views instead.

### View A — adjacent spend floor

Enterprise AI coding agents alone were estimated by Gartner at roughly **$9.8B-$11.0B annualized** in April 2026.

If independent assurance eventually captures even a modest fraction of the economic value created by autonomous coding, the initial wedge can support a very large company.

Illustrative assumption — **not a market fact**:

```text
5% of $10B adjacent spend  = $0.5B
10%                       = $1.0B
15%                       = $1.5B
```

This is not meant to say Proofplane deserves 5-15% of coding-agent budgets. It demonstrates that the adjacent market is already large enough for assurance to become meaningful without needing every enterprise process on day one.

### View B — expansion budgets

The platform can later monetize spend currently allocated to:

- AI eval/observability;
- model migration and inference optimization;
- agent security/governance;
- CI/CD and release engineering;
- software quality;
- compliance evidence;
- change-management automation.

These budgets overlap, so they **must not simply be added together**. The strategic point is expansion opportunity inside the same enterprise account.

### View C — bottom-up ARR requirements

Instead of claiming an unknowable TAM, ask what customer structure is required for a category-defining business.

Illustrative scenarios:

| Enterprise customers | Average ARR | Company ARR |
|---:|---:|---:|
| 500 | €100k | €50M |
| 1,000 | €150k | €150M |
| 2,000 | €200k | €400M |
| 5,000 | €250k | €1.25B |
| 10,000 | €250k | €2.5B |

These are pricing/adoption scenarios, not forecasts.

A multi-billion-euro valuation does **not** require millions of customers if Proofplane becomes critical enterprise infrastructure.

## 5. SAM: where we should actually sell first

The initial Serviceable Addressable Market should be narrower than the vision.

### Ideal customer profile — Wave 1

Companies with:

- 50+ software engineers;
- meaningful use of coding agents;
- GitHub/GitLab-based development;
- mature CI;
- production incidents where weak change review is expensive;
- engineering leadership actively measuring AI coding ROI.

Especially attractive:

- fintech / payments;
- cybersecurity;
- B2B SaaS;
- developer infrastructure;
- e-commerce/marketplaces;
- cloud/infrastructure software;
- healthcare software where release quality matters.

### Ideal customer profile — Wave 2

Organizations with production RAG/agents and active model/provider churn.

Signals:

- multiple LLM providers;
- planned cost optimization;
- sovereign/on-prem requirements;
- RAG/search migration;
- prompt/model release process;
- existing Braintrust/LangSmith/Arize-like eval investment.

### Wave 3

Regulated and high-impact autonomous operations.

- banks;
- insurers;
- critical infrastructure;
- healthcare;
- large industrials;
- government;
- enterprises operating thousands of internal agents.

## 6. SOM: a credible first commercial objective

The first commercial milestone should not be “capture 1% of TAM”.

A much more useful target is:

### Stage 1 — proof of willingness to pay

```text
5-10 design partners
3+ use the gate on real production repos
2+ decisions changed by Proofplane evidence
1+ paid contract
```

### Stage 2 — repeatable initial market

```text
25 customers
€50k average ARR
= €1.25M ARR
```

### Stage 3 — enterprise product-market fit

```text
100 customers
€100k average ARR
= €10M ARR
net retention > 120%
meaningful expansion from code -> semantic/AI proof
```

### Stage 4 — category signal

```text
500 customers
€150k average ARR
= €75M ARR
```

At that point the company has demonstrated that the platform is not only an OSS devtool.

## 7. Packaging and pricing hypothesis

Pricing must be tested, but the architecture supports enterprise value pricing better than seat-only pricing.

### OSS

**€0**

- local guard;
- local proof certificate;
- core code-proof engine;
- basic CI integration;
- open schemas.

Goal: adoption and protocol distribution.

### Team

Hypothesis: **€1k-€5k/month**, based on usage/repositories/change volume rather than only seats.

- hosted history;
- policy;
- proof debt;
- PR UX;
- integrations;
- team analytics.

### Enterprise

Hypothesis: **€75k-€300k/year**.

- SSO/RBAC;
- private/hybrid runners;
- KMS signing;
- audit;
- retention controls;
- policy-as-code;
- multiple business units;
- SLA/support.

### Enterprise regulated / large fleet

Hypothesis: **€250k-€1M+/year**.

Possible pricing dimensions:

- protected repositories/systems;
- verified change volume;
- proof-compute usage;
- number of governed agents;
- semantic contracts;
- enterprise environments;
- retention / evidence volume;
- private deployment.

### Migration Insurance

Can initially be sold as a project/productized service to discover willingness to pay:

```text
model/RAG migration certification
€20k-€100k+ per migration
```

Then convert repeat buyers to the platform.

These numbers are hypotheses. They should be killed quickly if buyer interviews and design partners do not support them.

## 8. Value equation

Proofplane needs an ROI story stronger than “better governance”.

### Engineering throughput

Without Proofplane:

```text
agent change volume ↑
review queue ↑
human bottleneck ↑
```

With Proofplane:

```text
low-risk + strongly evidenced -> auto-approve / lightweight review
high-risk + weak evidence     -> expert attention
```

The value is **review compression**.

### Incident avoidance

For high-risk changes, one avoided production/security incident can justify significant ACV.

But this must be measured, not merely claimed.

### Model/inference savings

Semantic ABI creates an unusually attractive ROI mechanism:

```text
current inference spend: €5M/year
candidate stack savings: 30%
potential savings: €1.5M/year
```

If Proofplane safely unlocks a migration that saves €1.5M annually, a €100k-€300k platform price can be economically easy to justify.

This could become the strongest enterprise expansion motion.

### Reduced lock-in

Compatibility evidence makes providers more replaceable.

The customer buys bargaining power as well as reliability.

### Audit evidence

For regulated companies, a signed, reproducible change-evidence trail can reduce manual evidence assembly and improve traceability.

This is valuable but should be a second-order sales argument initially.

## 9. GTM strategy

### Phase A — open-source credibility

Lead with DiffWitness/Proof Guard.

Developer message:

> “Don't ask another AI whether your agent's code is good. Test what the patch actually proves.”

Distribution:

- GitHub Action;
- Codex/Claude integration;
- OSS repos;
- engineering blog posts with real counterexamples;
- benchmark showing green CI that Proofplane correctly marks insufficient.

### Phase B — design partners

Target teams already feeling AI-review overload.

Offer:

- installation in one production repository;
- observe-only mode first;
- report on proof gaps;
- no hard blocking until false-block behavior is understood.

Success signal:

> The team changes a real release/review decision because of Proofplane.

### Phase C — enterprise land

Sell Team/Enterprise for:

- centralized policies;
- history;
- proof debt;
- private runners;
- auditability;
- high-risk repository policies.

### Phase D — expand into AI migration

Find customers with high inference spend or vendor-migration plans.

Sell Semantic ABI as:

> “Migration Insurance — prove the cheaper/new stack preserves your application contract.”

This directly ties Proofplane to cost savings.

### Phase E — control plane

Once multiple proof types are in use, sell the unified autonomous-change policy layer to platform engineering/security.

## 10. Sales narrative by persona

### VP Engineering

> “Your coding agents can produce more PRs than your staff can review. Proofplane automates trust triage so humans focus on the parts the evidence does not support.”

### CTO

> “Increase engineering autonomy without making reliability depend on which AI vendor produced the change.”

### AI Platform Lead

> “Swap models, retrieval and tools faster while preserving application-owned behavior.”

### CISO

> “Permission tells an agent what it may do. Proofplane adds evidence about whether a consequential change/action has satisfied the conditions required to trust it.”

### CFO / FinOps

> “Safely qualify cheaper AI implementations instead of remaining locked into an expensive baseline because migration risk is opaque.”

### Audit / Risk

> “Every consequential autonomous change can carry a content-addressed, policy-bound evidence record.”

## 11. Commercial moat

The monetizable moat should compound with usage.

### Customer-specific switching cost

Proofplane accumulates:

```text
contracts
policies
certificate history
proof debt
outcomes
exception history
trusted integrations
```

Replacing it becomes more difficult than replacing a code-review UI.

### Cross-customer learning without exposing customer data

The platform can learn aggregate verification patterns such as:

```text
which evidence combinations catch certain failure classes
which proof plans produce false blocks
which migrations commonly break certain contract surfaces
```

Any such aggregation must preserve privacy and contractual boundaries.

### Standard / ecosystem moat

If vendors emit Proofplane-compatible attestations, the platform becomes a protocol hub rather than only an application.

## 12. Business risks

### Risk 1 — “normal CI + better coding models are enough”

If real teams do not experience expensive false confidence, Proofplane may remain a niche tool.

Test by measuring release decisions changed and real incidents caught.

### Risk 2 — evidence costs more than review

Counterfactual execution can be computationally expensive.

Mitigation:
- risk-adaptive proof depth;
- targeted tests;
- caching/reuse;
- proof only high-risk changes deeply.

### Risk 3 — false blocks destroy adoption

This is existential.

Mitigation:
- start observe-only;
- explicit `INSUFFICIENT_EVIDENCE` rather than generic failure;
- customer-owned policy;
- canary path;
- measure override rate.

### Risk 4 — hyperscalers absorb the category

GitHub/OpenAI/Anthropic/AWS can add more validation features.

Defense:
- model/vendor independence;
- open protocol;
- cross-agent/cross-model/cross-retriever evidence;
- causal proof IP;
- customer-owned contracts;
- integrate with producers rather than compete on generation.

### Risk 5 — security vendors expand into assurance

WitnessAI/Noma and others are moving fast.

Defense:
- stay focused on the evidence question;
- consume security attestations rather than duplicate access-control/security products;
- own change-level proof and semantic compatibility.

## 13. What must become true for a multi-billion outcome

A multi-billion outcome is plausible only if several things are empirically demonstrated:

1. autonomous change volume materially increases verification bottlenecks;
2. Proofplane catches important issues that normal CI/review/evals miss;
3. false blocks remain low enough that teams keep the gate enabled;
4. proof compute costs are lower than the economic value of reduced human review/risk;
5. the same evidence protocol generalizes from code to semantic/agent changes;
6. customers expand from one proof engine into the control plane;
7. proof history and contracts create measurable switching costs;
8. signed evidence artifacts become useful to other systems and organizational functions;
9. semantic migration unlocks measurable inference/vendor savings;
10. Proofplane becomes independent infrastructure rather than a feature of one coding agent.

If only #1-3 work, this may still be a strong DevTool.

If #1-6 work, it can become an enterprise platform.

If #1-10 work, **Autonomous Change Assurance** can plausibly become a new infrastructure category.
