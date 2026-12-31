# MCP Prompts

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.7](../syllabus/Phase8b.md#87-stage-7--tool-calling-mcp--agent-workflows-weeks-2728), Unit 2 (2.3.2 core server primitive: prompts).

**Prompts** are reusable, parameterized prompt templates exposed by an [MCP server](MCP%20Server.md). They give users and host workflows a discoverable way to invoke a vetted way of working — e.g. a slash command such as `/analyze-churn segment=enterprise` — rather than typing an ad-hoc instruction every time.

## Used by

| Participant | Role |
| --- | --- |
| **User** | **Primary consumer.** Explicitly selects a prompt from the host's prompt picker / slash-command menu and fills in its arguments. |
| **Host** | Lists prompts, renders selection UI, supplies argument completion, obtains consent, and injects the returned messages into the conversation. |
| **Host workflow / agent** | May select a prompt programmatically as part of a standardized workflow (still a user-visible template, not a hidden tool). |
| **Model / LLM** | **Consumes the resulting messages as its instruction/context** — it does *not* "call" a prompt as a tool. |
| **[Client](MCP%20Client.md)** | Sends `prompts/list` and `prompts/get` to its server. |
| **[Server](MCP%20Server.md)** | Defines templates, validates arguments, returns messages (including role, content blocks, optional resource links). |

> [!important] Prompt vs. tool vs. resource
> - **Prompt** = *user-selected template* that shapes the conversation ("Investigate a revenue anomaly for region X").
> - **Tool** = *model-selected executable call* that fetches data or causes an action.
> - **Resource** = *host/user-attached data* injected as context.
> A server can combine all three: a prompt template that references a schema resource and guides the model toward safe read-only tools.

## 2.3.2 Wire mechanics: `prompts/list` and `prompts/get`

- **Discovery:** `prompts/list` returns `Prompt` objects: `name`, `description`, `arguments` (name, description, `required`), `title`, `icons`, `_meta`.
- **Rendering:** `prompts/get` with `{ name, arguments }` returns `description` and `messages` — a list of prompt messages with `role` (`user` / `assistant`) and `content` blocks (text, image, embedded resource, resource link).
- **Completion:** server may provide completions for prompt argument values (`completion/complete`), e.g. suggested table names or segment codes.
- **Dynamic updates:** `promptsListChanged` notifications (via `subscriptions/listen` on `2026-07-28`) let hosts refresh their slash-command menus.
- **Caching hints (`2026-07-28`):** `prompts/list` results carry `ttlMs` / `cacheScope`.

## Design guidelines for FDEs

- **Encode domain methodology, not secrets:** a prompt is a great place for the client's approved investigation checklist, output format, and citation requirements. Never hide credentials or access-control rules in prompt text — enforce those in tools/server code.
- **Keep arguments small and typed:** required fields only, with completion suggestions sourced from authoritative metadata.
- **Make prompts discoverable:** clear `name` and `description`; a prompt nobody sees in the host UI has no value.
- **Treat returned messages as untrusted if the server is third-party:** prompt templates can inject instructions; review and pin servers.
- **Version with the domain:** when KPI definitions or regulatory rules change, version the prompt alongside the underlying data contract.

## Data-science examples

| Prompt | Arguments | What it produces |
| --- | --- | --- |
| `analyze_churn` | `segment`, `period` | Structured investigation steps: pull cohort metrics via read-only SQL tool, compare against baseline, cite the metric-definition resource, output recommendations |
| `explain_dbt_model` | `model_name` | Template asking for upstream lineage, freshness check and key column semantics using catalog resources |
| `incident_triage` | `alert_id`, `severity` | Step-by-step RCA checklist with approval gate before any remediation tool call |
| `evaluate_experiment` | `experiment_id` | Guardrails for statistical validity: sample ratio mismatch, power, confidence intervals, novelty effects |

> [!tip] When not to use a prompt primitive
> If the logic is deterministic and must run the same way every time (fixed ETL, scheduled retraining, compliance check), use a **workflow or code**, not an MCP prompt. Prompts are user-invoked conversational templates.

## Related

- [Model Context Protocol (MCP)](MCP.md)
- [MCP Server](MCP%20Server.md)
- [MCP Tools](MCP%20Tools.md)
- [MCP Resources](MCP%20Resources.md)
- [Prompt Engineering and Structured Outputs](Prompt%20Engineering%20and%20Structured%20Outputs.md)
