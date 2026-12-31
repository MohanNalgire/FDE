# Transformers

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.2](../syllabus/Phase8a.md#82-stage-2--deep-learning-and-transformers-week-22).

The transformer is the architecture underneath every LLM API. You don't need to train one from scratch, but you do need to debug, defend and price a model choice you understand underneath the API.

## Core concepts

- **Tokenization & embeddings:** text → tokens → embedding vectors; positional encoding injects order.
- **Self-attention:** each token attends to others; multi-head attention runs several attention views in parallel; feed-forward blocks transform each position.
- **Shapes:** encoder (understanding, e.g. BERT-style), decoder (generation, e.g. GPT-style), encoder–decoder (translation-style).
- **Training engineering:** tensors, layers, activations, losses; forward pass, backpropagation, optimizers, learning rate; data loaders, batching, GPU utilization; dropout, early stopping, augmentation.
- **Architecture landscape:** MLPs, CNNs for vision, RNNs/LSTMs for sequences, and why attention won; object detection (YOLO-family, bounding boxes/IoU); generative families (VAEs, GANs, diffusion, autoregressive transformers).

## Working with pretrained models

- Hugging Face pipelines, model hub and tokenizers; transfer learning and embedding extraction.
- Model families in practice: Gemma (open-weights Google) alongside Gemini, Llama, Mistral and GPT-class models.
- Framework landscape: PyTorch as the default, TensorFlow/Keras as the other major stack (read and port a Keras model, don't maintain both).
- Experiment tracking with Weights & Biases: runs, metrics, artifact versioning.

## Related

- [Deep Learning](Deep%20Learning.md)
- [LLM](LLM.md)
- [Language Model](Language%20Model.md)
- [NLP](NLP.md)
- [Computer Vision](Computer%20Vision.md)
- [AI Engineering Foundations](AI%20Engineering%20Foundations.md)
