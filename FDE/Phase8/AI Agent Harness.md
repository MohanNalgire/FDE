# AI Agent Harness

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.10 · Unit 2 (2.2 Agent = Model + Harness)](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31). Builds on [AI Agents](AI%20Agents.md); implementation details live in [Agent Infrastructure](Agent%20Infrastructure.md), [Agent Observability](Agent%20Observability.md) and [Agent Deployment](Agent%20Deployment.md).

**Agent = Model + Harness.** The model supplies intelligence; the harness is every piece of code, configuration, and execution logic around it — state, tool execution, feedback loops, and enforceable constraints. A raw model is not an agent.

## Core components

- **System prompts and task instructions** — goal framing, constraints, output contracts.
- **Tools, skills and MCPs** — tool descriptions, progressive disclosure via skills (`SKILL.md`), MCP servers for external data and actions.
- **Bundled infrastructure** — filesystem abstractions, bash/code execution, sandbox, browser, test runners and logs.
- **Orchestration logic** — subagent spawning (isolated or forked contexts), handoffs, model routing, planning and task lists (`write_todos`).
- **Hooks and middleware** — deterministic execution: compaction, continuation, lint/test checks, approval gates, loop limits and rollback.

## Execution loop

1. **Input** — user task, event, API call.
2. **Reason → act → observe (ReAct)** — plan the next step, call a tool, read environmental ground truth (tool result, test output, file state), repeat.
3. **Stop conditions** — final answer, max iterations, step/token budget, timeout, human approval, or unrecoverable error.
4. **Self-verification** — run tests, inspect logs, screenshot diffs; hooks can loop failures back to the model with the error message.

Anthropic's architectural distinction: **workflows** orchestrate LLMs and tools through predefined code paths (prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer), while **agents** let the LLM dynamically direct its own process and tool usage. Start with the simplest pattern that works, prioritize transparency of planning steps, and invest in the agent-computer interface (ACI) — tool documentation and testing — as carefully as in human-computer interface design.

## Filesystem, memory and context engineering

- **Filesystem as the foundational primitive:** durable workspace for data, code and intermediate outputs; state that outlasts a session; shared collaboration surface for humans and multiple agents. Git adds versioning, rollback and branchable experiments.
- **Memory across timescales:** short-term conversation history; long-term persistent instructions/preferences (`AGENTS.md`, `CLAUDE.md`) injected at startup; shared agent knowledge vs. per-user memory with clear ownership and retention/pruning.
- **Post-cutoff knowledge:** web search and MCP tools (e.g. Context7) for current library versions and live data; context injection is the only way to add knowledge without editing weights.
- **Context rot countermeasures:** compaction (summarize/offload a filling window), tool-call offloading (keep head/tail tokens, write full output to filesystem), skills with progressive disclosure, subagent isolation, and prompt caching.
- **Long-horizon execution:** durable state + git + planning + verification across multiple context windows; continuation / Ralph-style hooks that reinject the goal in a clean context window reading state from disk.

## Safety and operational boundaries

- Sandbox isolation, command allow-lists, network isolation, Least-privilege tool permissions and delegated identity.
- Human-in-the-loop approval at high-impact actions; kill switches and step/cost budgets.
- Full trajectory traces (prompts, tool calls, retrieved context, intermediate outputs, side effects) so harness configuration can be regression-tested like code.

## Related

- [AI Agents](AI%20Agents.md) · [Agentic AI](Agentic%20AI.md)
- [Agent Infrastructure](Agent%20Infrastructure.md) · [Agent Observability](Agent%20Observability.md) · [Agent Deployment](Agent%20Deployment.md)
- [Agent Skills and Capability Packaging](Agent%20Skills%20and%20Capability%20Packaging.md) · [Agent Loop Budgets](Agent%20Loop%20Budgets.md)
- [Agentic Design Patterns](Agentic%20Design%20Patterns.md) · [Tool Calling and MCP](Tool%20Calling%20and%20MCP.md)
- [AI SDLC Evolution and Differences](AI%20SDLC%20Evolution%20and%20Differences.md)
- [Phase 8.10 syllabus](Phase8c%20%28Hands%20On%20Practical%29.md#810-stage-10--gen-ai-ai-agent--agentic-ai-architecture-and-sdlc-week-31)

## References

- LangChain, [The Anatomy of an Agent Harness](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) — Agent = Model + Harness, filesystem, bash, sandboxes, memory, context rot, long-horizon execution.
- LangChain, [Deep Agents overview](https://docs.langchain.com/oss/python/deepagents/overview) — execution environment, context management, delegation, steering.
- LangChain, [The Agent Development Lifecycle](https://www.langchain.com/blog/the-agent-development-lifecycle) — framework vs. runtime vs. harness; Build → Test → Deploy → Monitor → Iterate.
- Anthropic, [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — workflows vs. agents, augmented LLM, ACI and tool documentation.
- Anthropic, [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) — `CLAUDE.md`, skills, hooks as approval gates, continuous evals in CI.
