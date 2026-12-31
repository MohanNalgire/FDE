# Agent Skills and Capability Packaging

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32), Unit 3 (3.1.5 skills and capability packaging), and [Phase 8.13](Phase8c%20%28Hands%20On%20Practical%29.md#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34), Unit 1 (1.4.7 Agent Skills / tool bundles).

Field-built agent capabilities should ship as versioned, least-privilege packages rather than prompt snippets or one-off scripts. This is how an FDE turns engagement-specific work into a reusable core asset.

## 1. Vocabulary

| Term | Meaning |
| --- | --- |
| Tool / action | One typed callable operation (JSON schema in, typed result out) |
| Skill | A versioned bundle of instructions, tools, examples and guardrails for a coherent capability |
| Connector | Adapter that binds a skill or tool to an enterprise system (REST, GraphQL, MCP, webhooks) |
| MCP server | Protocol host that exposes tools, resources and prompts across clients |

## 2. Package contract

- **Manifest:** name, version, owner, description, required scopes, supported hosts/models.
- **Invocation contract:** typed inputs/outputs, error shapes, idempotency key, timeout and retry policy.
- **Permissions:** least-privilege scopes; read and write operations declared separately.
- **Guidance:** short trigger conditions and examples so the host knows when to load the skill.
- **Evals:** golden tool-call cases and negative/safety cases shipped with the package.
- **Lifecycle:** semantic versioning, changelog, deprecation window, pinned dependency versions, rollback plan.
- **Observability:** structured logs, traces, usage/cost counters and health checks.

## 3. Progressive disclosure

- Do not dump every tool schema into the system prompt: it inflates cost, increases tool-selection errors and widens the attack surface.
- Load skill instructions on trigger, then expose only the tool subset needed for the current task.
- Keep descriptions precise and immutable; [tool poisoning](MCP%20Security%20and%20Limitations.md) exploits vague or changing descriptions.

## 4. Reuse and productization

- Build behind a stable domain interface so the underlying REST/MCP adapter can change without breaking the skill; see [Phase 8.13](Phase8c%20%28Hands%20On%20Practical%29.md#813-stage-13--ai-connectors-plugins--copilot-extensions-week-34).
- Vet, pin and version third-party skills exactly like third-party MCP servers.
- Package docs, sample prompts, troubleshooting and enablement notes for the customer's team; see [Phase 19](../syllabus/Phase19.md).

## FDE takeaways

- The unit of reuse is a versioned capability package with evals — not a copied prompt.
- Every skill declares its required scopes and side effects up front; surprise write access is a security defect.
- Prove the skill on the customer's golden task suite before promoting it to a shared registry.

## Related

- [AI Connectors and Copilot Extensions](AI%20Connectors%20and%20Copilot%20Extensions.md)
- [MCP Server Design and Release](MCP%20Server%20Design%20and%20Release.md)
- [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
