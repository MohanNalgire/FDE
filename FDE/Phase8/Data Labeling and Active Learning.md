# Data Labeling and Active Learning

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.4](../syllabus/Phase8a.md#84-stage-4--data-labeling-data-annotation--active-learning-week-24).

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
- This dataset feeds fine-tuning ([Phase 8.9](../syllabus/Phase8b.md#89-stage-9--model-customization-week-30)) and evals ([Phase 8.12](Phase8c%20%28Hands%20On%20Practical%29.md#812-stage-12--ai-sdlc-week-33)).

## Related

- [Machine Learning](Machine%20Learning.md)
- [AI SDLC and Evals](AI%20SDLC%20and%20Evals.md)
- [Fine-Tuning and Model Customization](Fine-Tuning%20and%20Model%20Customization.md)
- [Data Ingestion and Cleaning](Data%20Ingestion%20and%20Cleaning.md)
