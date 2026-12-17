# Transformers

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [[FDE/syllabus/Phase8#8.2 Stage 2 · Deep Learning and Transformers (Week 22)|Phase 8.2]].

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

- [[FDE/Phase8/Deep Learning|Deep Learning]]
- [[FDE/Phase8/LLM|LLM]]
- [[FDE/Phase8/Language Model|Language Model]]
- [[FDE/Phase8/NLP|NLP]]
- [[FDE/Phase8/Computer Vision|Computer Vision]]
- [[FDE/Phase8/AI Engineering Foundations|AI Engineering Foundations]]
