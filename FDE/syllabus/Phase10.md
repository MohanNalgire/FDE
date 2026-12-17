# Phase 10: Verification

> [← Phase 9](Phase9.md) | [↑ FDE Index](../../README.md) | [Phase 11 →](Phase11.md)

## 10.1 Stage 1 · Automated Testing and Evals (Week 38)

> **Prerequisite:** Phase 3 · Stage 1; Phase 8 · Stages 2, 4, 6
> **Core technologies:** Pytest, Testcontainers, RAGAS, LangSmith
> **Hands-on deliverable:** Create a 50-question golden test suite that fails CI if retrieval recall or faithfulness drops.

- **10.1.1** Unit/integration tests (Testcontainers)
- **10.1.2** golden Q&A datasets
- **10.1.3** RAG faithfulness/recall metrics
- **10.1.4** LLM-as-a-Judge
- **10.1.5** Classification eval metrics: accuracy, precision, recall, F1 and calibration on labeled datasets; regression testing on every rule/model/prompt change
	- treat safety-critical recall (e.g. red-flag detection) as a blocking gate, not an averaged metric (see [[FDE/syllabus/Phase20|Phase 20]])
	- track decision-level regressions: fallback rate, override rate and confidence calibration drift alongside answer quality
