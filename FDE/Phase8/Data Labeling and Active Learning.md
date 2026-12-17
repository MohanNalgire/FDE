# Data Labeling and Active Learning

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.4 Stage 4 · Data Labeling, Annotation & Active Learning (Week 24)|Phase 8.4]].

Golden datasets and SME corrections are the only reliable way to measure AI quality. This stage builds the human feedback loop into versioned data.

## Core concepts

- **Annotation guidelines:** clear label schemas, examples and decision boundaries.
- **Inter-annotator agreement:** Cohen's Kappa; disagreement triage and adjudication.
- **Programmatic labeling:** labeling functions and weak supervision (Snorkel-style).
- **Active learning:** uncertainty sampling to spend expert time where it changes the model.
- **Golden dataset curation:** representative samples, edge cases and adversarial examples; versioned datasets (Hugging Face datasets, DVC).
- **Quality audits:** spot-check re-annotation; evolving the label schema without breaking history.

## Tooling

- Label Studio for general annotation, Argilla for NLP/LLM feedback, Snorkel for programmatic labels.

## FDE framing

- The customer's domain experts are the labelers; respect their time.
- Edge-case corrections become a versioned data flywheel, not one-off fixes.
- This dataset feeds fine-tuning ([[FDE/syllabus/Phase8#8.9 Stage 9 · Model Customization (Week 30)|Phase 8.9]]) and evals ([[FDE/syllabus/Phase8#8.12 Stage 12 · AI SDLC (Week 33)|Phase 8.12]]).

## Related

- [[FDE/Phase8/Machine Learning|Machine Learning]]
- [[FDE/Phase8/AI SDLC and Evals|AI SDLC and Evals]]
- [[FDE/Phase8/Fine-Tuning and Model Customization|Fine-Tuning and Model Customization]]
- [[FDE/Phase8/Data Ingestion and Cleaning|Data Ingestion and Cleaning]]
