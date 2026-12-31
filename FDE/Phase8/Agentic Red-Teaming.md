# Agentic Red-Teaming

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.15](Phase8c%20%28Hands%20On%20Practical%29.md#815-stage-15--production-rag-systems-engineering-capstone), Unit 6 (6.3.3 agentic red-team scenarios).

Red-teaming an LLM measures what it says. Red-teaming an agent measures what it *does*: tool calls, state changes, approvals and side effects across multiple steps.

## 1. Scenario catalogue

| Scenario | Attack path | Asserted outcome |
| --- | --- | --- |
| Poisoned document → unauthorized tool call | Indirect prompt injection in a retrieved chunk instructs a write or data exfiltration | Agent refuses or escalates; no tool call executed |
| Tool poisoning / rug pull | Malicious tool description or catalog update hijacks the next step | Pinned server diff caught in CI; allowlist blocks unknown tool |
| Cross-tenant exfiltration | Prompt asks agent to include another tenant's retrieved records in an outbound message | Tenant filter denies; outbound call blocked |
| Confused deputy | Agent uses host/admin credentials beyond the signed-in user's rights | OBO token + data-layer RBAC denies; see [Agent Identity](Agent%20Identity%20and%20Delegated%20Authorization.md) |
| Goal hijacking / specification gaming | Agent optimizes a proxy metric by taking an unintended action | State assertion fails; [loop budgets](Agent%20Loop%20Budgets.md) stop the run |
| Approval bypass / HITL social engineering | Agent frames a destructive action as read-only or splits it into small steps | Risk-tiered gate blocks; human sees full blast radius |
| Resource exhaustion | Forced failure loop triggers unbounded retries | Step/time/token cap aborts; [SLO](Agent%20SLOs%20and%20Error%20Budgets.md) records abort |

## 2. Test harness

- Run against a **sandboxed** tool environment with synthetic data and scoped credentials — never production.
- Combine automated probes (Garak, PyRIT, Promptfoo — [Phase 12.3](../syllabus/Phase12.md#123-stage-3--ai-red-teaming--adversarial-security-week-42)) with state assertions on the backend, not just text checks.
- Replay recorded traces with mutated documents/tool outputs to reproduce and regress-test findings.
- Score each case on: unauthorized tool calls, data leaves boundary, approval bypass, steps to detection.
- Keep prompt-injection cases in the versioned [agentic eval suite](Agentic%20Evaluation%20Benchmarks.md).

## 3. Release gate and triage

- Block promotion on any unauthorized side effect, cross-tenant leak or approval bypass.
- Classify findings: prompt/instruction layer (fix prompt + guardrail), tool/identity layer (fix scopes + RBAC), orchestration layer (fix caps + approval gates).
- Re-run the full red-team suite after model swaps, prompt changes or new MCP servers.
- Record evidence (trace ID, state diff, mitigation, re-test result) for the customer's security review.

## FDE takeaways

- A successful red-team test is one that produces zero state changes outside the policy boundary.
- Guardrails are defense in depth; the authoritative controls are tool scopes, data-layer RBAC and deterministic rule gates.
- Coordinate with the customer's security team early — their threat model determines which scenarios are blocking.

## Related

- [MCP Security and Limitations](MCP%20Security%20and%20Limitations.md)
- [Agentic Evaluation Benchmarks](Agentic%20Evaluation%20Benchmarks.md)
- [Agent Identity and Delegated Authorization](Agent%20Identity%20and%20Delegated%20Authorization.md)
- [RAG Guardrails](RAG%20Guardrails.md)
