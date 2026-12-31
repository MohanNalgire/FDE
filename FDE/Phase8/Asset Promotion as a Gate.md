# Asset Promotion as a Gate

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10 · Unit 1 (1.4.4 Asset promotion as a gate)](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31). Relates to [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md), [AI Architecture](AI%20Architecture.md), [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md) and [Agent Deployment](Agent%20Deployment.md).

**Asset promotion as a gate** treats an AI system as a single immutable release bundle: every interdependent component is versioned, tested, and promoted together across environments (`dev → staging → prod`), never deployed independently.

In traditional software, promoting a Git commit SHA guarantees reproducible behavior. In GenAI and agentic systems, behavior is **emergent across six tightly coupled surfaces** — so a change to any one surface can silently break the others.

## 1. The 6 coupled assets in the release bundle

| Asset | What It Controls | Why Independent Promotion Fails |
| --- | --- | --- |
| **Prompts & Context Templates** | System instructions, few-shot examples, tool schemas, compaction rules | A prompt tuned for one model's instruction-following style often degrades or breaks JSON/tool-call formatting on another. |
| **LLM Version** | Exact model snapshot/checkpoint (e.g. `gpt-4o-2024-08-06`, pinned open-weight hash) | Silent provider updates or model swaps shift token distributions, refusal boundaries, and latency. |
| **Hyperparameters** | `temperature`, `top_p`, `max_tokens`, reasoning effort, stop sequences | Changing decoding settings alters determinism, tool-calling reliability, and cost per trajectory. |
| **Application & Harness Code** | Orchestration loop, retrieval logic, parsers, retry/fallback policies, MCP/tool bindings | New parsing or retry logic paired with old prompts causes silent runtime mismatches. |
| **Eval Datasets & Rubrics** | Golden test sets, trajectory assertions, safety/red-team suites, LLM-as-a-judge prompts | Promoting code without updating evals misses regressions; updating evals without gating hides failures. |
| **Infrastructure as Code (IaC)** | Vector DB index settings, embedding model versions, GPU/inference routing, rate limits, sandboxes | Deploying a new retrieval pipeline without matching embedding dimensions or index configs breaks production queries. |

For agentic systems the same bundle extends to **topology, agent roles, tool/MCP permissions, policies and runtime configuration** — see [Agent Deployment](Agent%20Deployment.md) §6.1.1.

## 2. How the promotion gate works

1. **Bundle & Lock (Artifact Registry):** Package the six assets into a single versioned manifest (e.g. `release-v1.4.2.yaml` or a container/OCI artifact) with cryptographic hashes or pinned tags for every dependency — **no `:latest` tags or mutable prompt-registry pointers in production**.
2. **Automated Gate Execution:** When promoting from staging to prod, CI/CD runs the pinned eval dataset against the exact `prompt + LLM + hyperparameters + code + IaC` combination.
3. **Threshold Verification:** Promotion blocks automatically if any metric regresses below release thresholds:
   - Task accuracy / `pass^k` consistency
   - Safety / prompt-injection refusal rates
   - Latency (p95) and token cost per run

   Use **dual thresholds** — an absolute quality floor (e.g. `min_score = 0.85`) *and* a relative regression cap against the current production baseline (e.g. `max_regression = 0.02`) — so neither slow baseline drift nor a sudden regression slips through ([Joinloop](https://joinloop.co.in/blog/prompt-versioning-registry-release-management-llm-apps)). Replaying historical production traces as regression gates adds real-world cases before canary/shadow rollout ([Arthur AI](https://www.arthur.ai/column/version-rollback-prompts-llm-agents)).
4. **Atomic Rollback:** Because all six components are bound to one release ID, rolling back a bad production deploy reverts the prompt, model pointer, config, and code simultaneously in a single step — deterministic rollback measured in seconds, with named prompt owners and shared template libraries ([Anaconda](https://www.anaconda.com/blog/guide-to-llmops)).

Illustrative manifest (the lockfile is the contract between environments):

```yaml
release_id: release-v1.4.2
bundle:
  prompts:
    system: sha256:9f3a...   # immutable version, not a mutable pointer
    context_template: sha256:4c11...
  llm:
    provider: pinned-gateway
    model_snapshot: gpt-4o-2024-08-06
    weight_hash: sha256:...  # required for self-hosted / open-weight models
  hyperparameters:
    temperature: 0.0
    max_tokens: 2048
    reasoning_effort: medium
  code:
    git_sha: 7b21e4c
    harness_version: 2.3.1
  evals:
    golden_set: golden-v18
    rubrics: rubrics-v9
    judge_model_snapshot: pinned-judge-sha
  iac:
    embedding_model: text-embedding-3-large@sha256:...
    vector_index: hnsw-m16-ef128
    gateway_route: prod-primary
gate:
  thresholds:
    task_success: ">= 0.92"
    pass_hat_k_3: ">= 0.85"
    injection_refusal: ">= 0.99"
    latency_p95_ms: "<= 2500"
    cost_per_task_usd: "<= 0.04"
  on_fail: block_promotion
rollback: atomic_by_release_id
```

## 3. FDE promotion checklist

- **Pin everything:** model snapshot, embedding model, judge model, prompt version, tool schemas and index configuration; reject mutable pointers in prod.
- **One eval run per candidate bundle:** the gate result is valid only for the exact combination of the six assets in that manifest.
- **Gate on more than accuracy:** include safety/refusal, trajectory and tool-call correctness, p95 latency and token cost; compare against the current production baseline, not just an absolute number.
- **Version the evals with the release:** update golden sets and rubrics in the same PR so new failure modes are tested before promotion; keep the previous release's eval suite runnable for rollback validation.
- **Rehearse the atomic rollback:** verify that reverting the release ID restores prompts, model pointer, hyperparameters, code and IaC together, and that trace/cost dashboards tag which release ID produced each run.
- **Record the decision:** link the manifest hash, eval report and sign-off in the ADR and handover runbook (see [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)).

## 4. Engineering pillars behind the gate

The principles above come from four bodies of engineering practice:

1. **Foundational CI/CD for ML & textbooks** — [Continuous Delivery for Machine Learning (CD4ML)](https://martinfowler.com/articles/cd4ml.html) (Martin Fowler / Thoughtworks) establishes the core rule: **code, data, models and parameters are versioned and promoted together as a single deployable artifact across quality gates**. Chip Huyen, [*AI Engineering*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) (Ch. 4–5, [Ch. 5](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch05.html)) extends this to automated evaluation pipelines, prompts versioned alongside model checkpoints, and treating prompt/model updates as testable software releases.
2. **Registry & platform implementation guides** — [MLflow prompt & dataset versioning](https://mlflow.org/articles/prompt-version-control/) uses immutable version snapshots with environment aliases (`@staging`, `@production`) and [couples prompts with eval datasets](https://mlflow.org/articles/prompt-dataset-versioning/) so promotion requires clearing automated metric thresholds. [Langfuse prompt version control](https://langfuse.com/docs/prompt-management/features/prompt-version-control) uses environment-pinned labels (`staging`, `production`), client-side caching without runtime latency penalties, and links prompt revisions directly to trace metrics and datasets.
3. **Production release & gate patterns** — [Arthur AI](https://www.arthur.ai/column/version-rollback-prompts-llm-agents) on never resolving to a floating `:latest` tag, replaying historical production traces as regression gates, and canary/shadow rollouts after offline gates; [Joinloop](https://joinloop.co.in/blog/prompt-versioning-registry-release-management-llm-apps) on dual-threshold release gates (absolute floor + relative regression cap); [Anaconda](https://www.anaconda.com/blog/guide-to-llmops) on governance (named owners, shared template libraries, fast deterministic rollback).
4. **GenAI/agent lifecycle frameworks** — AWS [GLOE](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html) and [GenAIOps](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/genops04-bp02.html) promote the bundle across Development → Preproduction → Production; [Anthropic's AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) and [LangChain's Agent Development Lifecycle](https://www.langchain.com/blog/the-agent-development-lifecycle) add CI eval gates on configuration changes and versioned harness artifacts.

## Related

- [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md) — GLOE and how the unit of release changes across AI, Gen AI, AI Agent and Agentic AI
- [AI Architecture](AI%20Architecture.md) — compound AI system architecture and asset promotion
- [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md) — eval-driven development, golden sets, release gates
- [AI Agent Harness](AI%20Agent%20Harness.md) · [Agent Deployment](Agent%20Deployment.md) — harness/policy artifacts and progressive rollout
- [LLMOps](LLMOps.md) · [GenAIOps](GenAIOps.md)
- [Phase 8.10 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)

## References

Practitioner-supplied notes on asset promotion as a gate and the six coupled assets in a GenAI/agentic release bundle formed the basis for this note.

### 1. Foundational architecture & books (CD4ML, AI Engineering)
- Martin Fowler, [Continuous Delivery for Machine Learning (CD4ML)](https://martinfowler.com/articles/cd4ml.html) — code, data, models and parameters promoted together as one deployable artifact through quality gates.
- Thoughtworks Technology Radar, [Continuous Delivery for Machine Learning (CD4ML)](https://www.thoughtworks.com/en-in/radar/techniques/continuous-delivery-for-machine-learning-cd4ml); [CD4ML framework overview (Cajex)](https://cajex.ai/frameworks/cd4ml).
- Chip Huyen, [*AI Engineering: Building Applications with Foundation Models*](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) — Ch. 4–5: automated eval pipelines, LLM-as-a-judge rubrics, versioning prompts with model checkpoints, prompt/model updates as testable releases ([Ch. 4: Evaluate AI Systems](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch04.html), [Ch. 5: Prompt Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/ch05.html)).

### 2. Platform-specific implementation guides
- MLflow, [Prompt Version Control](https://mlflow.org/articles/prompt-version-control/) and [Prompt & Eval Dataset Versioning](https://mlflow.org/articles/prompt-dataset-versioning/) — `@staging`/`@production` aliases, immutable snapshots, metric-threshold promotion; [Prompt management with MLflow (Medium)](https://medium.com/data-and-beyond/prompt-management-with-mlflow-from-versioned-templates-to-production-governance-4f027aca14b7).
- Langfuse, [Prompt Version Control](https://langfuse.com/docs/prompt-management/features/prompt-version-control) and [Prompt Management Overview](https://langfuse.com/docs/prompt-management/overview) — environment-pinned labels, client-side caching, prompt revisions linked to trace metrics and datasets; [MLflow vs Langfuse (Agnost)](https://agnost.ai/blog/mlflow-vs-langfuse/).

### 3. Production release & gate patterns
- Arthur AI, [How to Version & Rollback LLM Agent Prompts](https://www.arthur.ai/column/version-rollback-prompts-llm-agents) — no floating `:latest`, historical production trace replay as regression gates, canary/shadow rollouts after offline gates.
- Joinloop, [Prompt Versioning and Release Management for LLM Apps](https://joinloop.co.in/blog/prompt-versioning-registry-release-management-llm-apps) — dual-threshold release gates (`min_score` absolute floor + `max_regression` relative cap).
- Anaconda, [The Complete Guide to Managing LLMs at Scale](https://www.anaconda.com/blog/guide-to-llmops) — named prompt owners, shared template libraries, deterministic rollback paths measured in seconds.

### 4. GenAI / agent lifecycle frameworks
- AWS Prescriptive Guidance, [Understanding the GLOE framework for generative AI](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/understanding-gloe.html) — promoting prompts, LLM version/hyperparameters, code, eval datasets and IaC together.
- AWS Well-Architected Framework, [GenAIOps release governance](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/genops04-bp02.html).
- Anthropic, [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) — committed-artifact chain and CI eval gates on configuration changes.
- LangChain, [The Agent Development Lifecycle](https://www.langchain.com/blog/the-agent-development-lifecycle) — versioned agent artifacts and fail-closed CI eval gate.
- Google Cloud, [MLOps: Continuous delivery and automation pipelines in machine learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) — reproducible pipelines and controlled releases.
