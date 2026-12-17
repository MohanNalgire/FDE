# Fine-Tuning and Model Customization

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.9 Stage 9 · Model Customization (Week 30)|Phase 8.9]].

When RAG plateaus you need a credible next rung; the capability ladder prevents premature fine-tuning.

## Strategy

- **Full fine-tuning vs. PEFT:** full updates all weights (expensive, drifts easily); parameter-efficient tuning adapts a small set of weights.
- **LoRA / QLoRA:** low-rank adapters (rank, alpha, target modules) and quantized base weights; adapters are versioned artifacts.
- **Alignment:** RLHF (reward model + PPO) vs. DPO (preference pairs, no separate reward model).

## Data and evaluation

- **Synthetic dataset curation:** deduplication, contamination checks, train/validation/test hygiene.
- **Distillation:** open-weight teacher only; closed-model distillation violates provider terms.
- **Evaluation:** benchmark against the base model on the golden eval set before shipping; watch for catastrophic forgetting.
- **Quantization and serving:** 4-bit/8-bit serving, vLLM inference, GPU sizing; know when self-hosting pays off.

## FDE framing

- Fine-tuning is rarely the first move; justify it against cost, data volume and maintenance burden.
- Adapters ship behind the same eval gate as prompts.
- Keep the prompt/RAG baseline in the comparison so the gain is real.

## Related

- [[FDE/Phase8/AI Architecture|AI Architecture]]
- [[FDE/Phase8/LLM|LLM]]
- [[FDE/Phase8/MLOps|MLOps]]
- [[FDE/Phase8/Data Labeling and Active Learning|Data Labeling and Active Learning]]
- [[FDE/syllabus/Phase8#8.9 Stage 9 · Model Customization (Week 30)|Phase 8.9]]
