# LLM

> [← Language Model](Language%20Model.md) | [↑ FDE Index](../README.md) | [RAG →](RAG.md)

> Companion note for [[FDE/syllabus/Phase8#8.5 Stage 5 · LM, LLM, RAG, LLM APIs, Prompting & Structured Outputs (Week 25)|Phase 8.5.2, 8.5.4, 8.5.5]].

A Large Language Model (LLM) is a large neural [[FDE/Phase8/Language Model|language model]] trained on massive text/code corpora to predict the next token. With scale, it can perform many language tasks (summarization, Q&A, extraction, coding, reasoning-like patterns) through prompting.

## What Is an LLM

- **Large:** many parameters, large training corpora, and significant compute.
- **Language model:** learns token probability patterns from context.
- **General-purpose interface:** many tasks can be expressed as text-in/text-out.
- **Not a knowledge database:** it can be useful but may hallucinate or be outdated.

## Working of LLM

### 1) Training (build the model)
1. Collect and clean large text/code data.
2. Tokenize text into tokens/IDs.
3. Train a transformer to predict the next token (self-supervised objective).
4. Optimize weights by minimizing prediction loss.
5. Optionally adapt with instruction tuning, preference alignment (SFT/RLHF/DPO), or domain fine-tuning.

### 2) Inference (use the model)
1. User prompt is tokenized.
2. Tokens pass through transformer layers to produce logits for next-token candidates.
3. Decoding strategy selects next token (greedy, temperature/top-p sampling, etc.).
4. Model appends token and repeats until stop condition.
5. Output tokens are detokenized into text.

## LLM Architecture (High Level)

Most modern LLMs are transformer-based (often decoder-only for chat/generation models).

| Component | Role |
|---|---|
| Tokenizer | Converts text to token IDs and back |
| Embedding layer | Maps token IDs to vectors |
| Positional encoding/position embeddings | Adds token order information |
| Transformer blocks | Repeated layers that transform representations |
| Self-attention | Lets each token attend to relevant prior tokens |
| Feed-forward network (MLP) | Non-linear transformation per token position |
| Layer norm + residuals | Stable training and information flow |
| LM head | Produces logits over vocabulary for next token |

## Important Runtime Concepts

- **Tokens:** billing and context units (see [[FDE/Phase8/Tokenization, Context Windows and Parameters|Tokenization, Context Windows and Parameters]]).
- **Context window:** max input+output context the model can attend to.
- **Prompt/system instructions:** steer behavior, format, and constraints.
- **Latency/cost:** driven by model size, prompt/output tokens, and provider settings.

## Strengths and Limits

**Strengths**
- Strong language understanding/generation.
- Fast prototyping across many tasks.
- Can follow structured instructions and schemas.

**Limits**
- Hallucinations/confident errors.
- Knowledge cutoff/stale knowledge.
- Context-window limits.
- Sensitive to prompt ambiguity.

Mitigations: retrieval ([[FDE/Phase8/RAG|RAG]]), tool use, structured outputs, evals, and guardrails.

## FDE Application

- Pick model by task quality, latency, cost, and data constraints.
- Treat prompts/schemas as versioned interfaces.
- Use RAG for fresh/domain facts; do not rely on model memory alone.

## Related

- [[FDE/Phase8/Language Model|Language Model]]
- [[FDE/Phase8/Tokenization, Context Windows and Parameters|Tokenization, Context Windows and Parameters]]
- [[FDE/Phase8/Prompt Engineering and Structured Outputs|Prompt Engineering and Structured Outputs]]
- [[FDE/Phase8/RAG|RAG]]
- [[FDE/Phase8/AI Chatbots|AI Chatbots]]
- [[FDE/Phase8/LLMOps|LLMOps]]

---
> [← Language Model](Language%20Model.md) | [↑ FDE Index](../README.md) | [RAG →](RAG.md)
