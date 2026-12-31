# Agentic Design Patterns

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32), Unit 2 (2.2 the handbook's design-pattern catalogue).

A working catalogue of agentic patterns for FDE design reviews. Each pattern has a concrete implementation anchor, a cost/latency profile and a known failure mode. Start at the top of the list and move down only when the workflow justifies it.

## 1. Pattern catalogue

| # | Pattern | When to use | Main failure mode | Implementation anchor |
| ---: | --- | --- | --- | --- |
| 1 | Prompt chaining | Fixed sequence of LLM steps with known order | Error propagation; no recovery between steps | Sequential nodes, typed Pydantic handoffs |
| 2 | Routing | Unclear which path/knowledge source applies | Misclassification; silent wrong-handler answers | Cheap classifier/embedding router + confidence threshold + fallback |
| 3 | Parallelization | Independent sub-tasks or multiple candidate answers | Fan-out cost; inconsistent aggregation | Sectioning (split) or voting (consensus) nodes |
| 4 | Tool-using ReAct loop | Dynamic tool choice over multiple steps | Loops, tool misuse, injection via tool output | ReAct loop + [MCP](Tool%20Calling%20and%20MCP.md) tools + [budgets](Agent%20Loop%20Budgets.md) |
| 5 | Planner–executor | Complex task needs an explicit plan before acting | Stale plan after tool results change reality | Plan node → executor nodes → replan on mismatch |
| 6 | Reflection / generator–critic | Quality needs self-check against explicit criteria | Self-affirmation bias; unbounded retries | Critic node with rubric + bounded revision count |
| 7 | Supervisor–worker | Distinct specialist roles with one coordinator | Supervisor bottleneck; context copying overhead | [LangGraph](Agentic%20Workflows.md) supervisor + specialist subgraphs |
| 8 | Handoffs / swarm | Peer agents pass control based on expertise | Ping-pong handoffs; duplicated work | Handoff tool with explicit owner + step cap |
| 9 | Agentic RAG | Retrieval quality depends on query shape or source | Unbounded retrieval calls; weak abstention | Router / corrective RAG (CRAG) / Self-RAG; see 8.15 §4.4 |
| 10 | Human-in-the-loop | Irreversible or high-stakes action | Approval fatigue and rubber-stamping | Durable interrupt, approval UI, undo/rollback; see [Agentic UX](Agentic%20UX%20and%20Human%20Control.md) |
| 11 | Memory & context compaction | Long-running or multi-session tasks | Lost state; context bloat and cost spikes | Working/episodic memory + summary/compaction step |

## 2. Selection rules for FDEs

- **Prefer deterministic control around nondeterministic steps** — use a fixed pipeline whenever the path is known ahead of time.
- **Earn every extra loop** — each additional pattern adds latency, token cost, failure modes and eval surface.
- **Order by cost and reliability:** prompt chaining → routing/parallelization → tool-using loop → supervisor → swarm.
- **Bound every pattern:** max steps, wall-clock timeout, token/cost ceiling, explicit stop condition; see [Agent Loop Budgets](Agent%20Loop%20Budgets.md).
- **Instrument before composing:** a two-agent system must be traceable before a third agent is added; see [Multi-Agent Failure Modes](Multi-Agent%20Failure%20Modes.md).

## 3. Pattern-to-eval mapping

| Pattern class | What to evaluate |
| --- | --- |
| Chaining / routing / parallelization | Route accuracy, final-answer quality, calibration, fallback rate |
| Tool-using / planner–executor | Tool-call accuracy, argument validity, steps per resolution, [agentic benchmarks](Agentic%20Evaluation%20Benchmarks.md) |
| Supervisor / swarm / handoffs | Handoff correctness, duplicated work, cost per resolution, [multi-agent failure signals](Multi-Agent%20Failure%20Modes.md) |
| Agentic RAG | Context precision/recall, faithfulness, abstention accuracy, retrieval call count |
| HITL / memory / compaction | Approval/override rate, state retention across sessions, context size and cost trend |

## FDE takeaways

- Use this catalogue to populate the ADR: chosen pattern, rejected alternatives, trade-offs and eval gate.
- A pattern is only "implemented" once it has a trajectory eval and a stop condition — not just a LangGraph node.
- Revisit the "Can ignore" gate in [Phase 8.11](Phase8c%20%28Hands%20On%20Practical%29.md#811-stage-11--agentic-workflows-week-32): master the simple patterns before proposing multi-agent designs.

## Related

- [Agentic Workflows](Agentic%20Workflows.md)
- [Agent Orchestration](Agent%20Orchestration.md)
- [Agentic Orchestration](Agentic%20Orchestration.md)
- [Computer Use and Coding Agents](Computer%20Use%20and%20Coding%20Agents.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
