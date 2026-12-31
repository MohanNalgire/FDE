# LLM Architecture

> [← LLM](LLM.md) | [↑ Phase 8](../syllabus/Phase8.md)

> Companion note for [Phase 8.5 — Unit 2 (2.3)](../syllabus/Phase8b.md#85-stage-5--language-model-llm-prompting--knowledge-augmentation-week-25).

Large Language Models (LLMs) are neural language models built to understand, process, and generate human-like text. Most modern LLMs are based on the **transformer** architecture, which learns token relationships and context efficiently at scale.

## High-Level Flow

`Text → Tokenization → Embeddings (+ Position) → Transformer Blocks (Attention + FFN) → Output Probabilities → Decode`

## 1. Input Layer: Tokenization

- Input text is broken into **tokens** (words, subwords, or characters depending on tokenizer).
- Tokens are mapped to integer IDs that the model can process numerically.
- Tokenization affects cost, context usage, and how rare words/code are represented (see [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)).

## 2. Embedding Layer

- **Token embeddings** map token IDs to dense vectors that represent meaning in a learned semantic space.
- **Positional embeddings/encodings** add token-order information, because self-attention operates over sets of tokens and needs position signals.
- The combined embedding is the input to the transformer stack.

## 3. Transformer Core

### Self-Attention

- For each token, the model computes **Query (Q)**, **Key (K)**, and **Value (V)** vectors.
- Attention scores measure how strongly each token should attend to other tokens in the context.
- This lets the model resolve meaning using context (e.g., pronoun/coreference, long-range dependencies).

### Multi-Head Attention

- Multiple attention heads run in parallel.
- Different heads can capture different relationship patterns (syntax, local context, semantic links, etc.).
- Head outputs are combined and projected back to the model dimension.

### Feed-Forward Network (FFN)

- After attention, each token representation passes through a position-wise feed-forward network.
- This adds non-linear transformation and feature mixing per token.

### Residual Connections & Normalization

- **Residual connections** help gradients flow and make deep stacks trainable.
- **Layer normalization** stabilizes activations and training.

## 4. Stacking Layers

- Transformers are built by stacking many blocks (attention + FFN + residual + norm).
- Deeper stacks capture progressively richer patterns: local token relations → syntax/semantics → higher-level abstractions.
- Model scale (layers, hidden size, heads, parameters) strongly affects capability and compute cost.

## 5. Output Layer: Decoding

- The final hidden states are projected to vocabulary logits.
- A **softmax** converts logits into token probabilities.
- **Autoregressive models** (GPT-style decoders) predict the next token step by step.
- **Masked models** (BERT-style encoders) predict masked/missing tokens from surrounding context.
- Decoding/sampling settings (temperature, top-p, top-k) control output behavior (see [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)).

## Training & Fine-Tuning

### Pre-training

- Trained on large text corpora with self-supervised objectives (e.g., next-token prediction or masked-token prediction).
- Learns general language patterns, world knowledge, and representations.
- Requires large-scale compute (GPUs/TPUs) and distributed training.

### Fine-tuning

- Adapts a pretrained model to a domain/task (classification, QA, chat, instruction following).
- Can use supervised fine-tuning and preference/alignment methods (SFT/RLHF/DPO depending on system).
- Hyperparameters (learning rate, batch size, epochs) and evaluation sets determine quality.

### Optimization & Scaling

- Training minimizes a loss (commonly cross-entropy) via backpropagation and gradient-based optimization.
- Scaling/training efficiency techniques include data/model parallelism, mixed precision, and distributed systems.
- Inference efficiency techniques include quantization, pruning, distillation, and KV-cache aware serving.

## Architecture Variants (Practical View)

| Variant | Structure | Typical use |
|---|---|---|
| Encoder-only | Bidirectional attention | Embeddings, classification, retrieval/reranking components |
| Decoder-only | Causal (next-token) attention | Most chat/generation LLMs |
| Encoder-decoder | Encode input, decode output | Translation, seq2seq transformation tasks |

## FDE Notes

- Read model cards for **context window, tokenizer, latency, cost, and license/deployment** constraints.
- Architecture choices affect serving: KV cache memory, throughput, quantization support, and long-context behavior.
- For most product work, start with a proven pretrained model/API; customize only when evaluation shows a gap.

## Related

- [LLM](LLM.md)
- [Language Model](Language%20Model.md)
- [Tokenization, Context Windows and Parameters](Tokenization%2C%20Context%20Windows%20and%20Parameters.md)
- [Deep Learning](Deep%20Learning.md)
- [Fine-Tuning and Model Customization](Fine-Tuning%20and%20Model%20Customization.md)
- [Foundation Model Selection and Multi-LLM Routing](Foundation%20Model%20Selection%20and%20Multi-LLM%20Routing.md)

## Sources

- [GeeksforGeeks — Exploring the Technical Architecture Behind Large Language Models](https://www.geeksforgeeks.org/artificial-intelligence/exploring-the-technical-architecture-behind-large-language-models/)
- [Phase 8 syllabus](../syllabus/Phase8.md)
