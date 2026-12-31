
No single book covers *exactly* the full stack we discussed (gateway → routing → cache → GPU pool → cost governance) in one volume, but a few come very close. Here are the best matches:

| Book | Covers | Format | Links |
|---|---|---|---|
| **The Frontier of LLM Inference** (Ken Huang & Manish Bhatt, 2026) | KV-cache optimization, low-precision kernels, **cluster sizing**, prefill/decode split, roofline model | 481 pp, self-published | [Kindle](https://www.amazon.com/dp/B0HN7DR8W3) · [Paperback](https://www.amazon.com/dp/B0HNCWS747) |
| **vLLM and the Engineering of Fast LLM Inference** (Steve, 2026) | vLLM internals, PagedAttention, continuous batching, **distributed deployment**, scheduling trade-offs, **cost-performance optimization** | Leanpub | [Leanpub](https://leanpub.com/vllmandtheengineeringoffastllminference) |
| **Hands-On LLM Serving and Optimization** (Chi Wang & Peiheng Hu, O'Reilly) | Deploying LLMs **at scale**, serving optimization, production patterns | O'Reilly | [O'Reilly](https://www.oreilly.com/library/view/hands-on-llm-serving/9798341621480/) · [Companion site](https://orca3.github.io/llm-model-inference/) |
| **Inference Engineering** (Philip Kiely, Baseten, 2026) | Hardware → CUDA → vLLM/SGLang/TensorRT-LLM → **NVIDIA Dynamo** for large-scale distributed serving | Baseten (free) | [Baseten (free)](https://www.baseten.co/inference-engineering/) · [Read online](https://www.baseten.co/inference-engineering/book/) |
| **AI Infrastructure Engineering** (Srinivasa Rao Bittla, 2026) | GPU clusters, NVLink/RoCE/InfiniBand, **KV-cache capacity sizing**, continuous batching, TTFT/ITL, **canary routing**, SLOs, multi-tenant security | Amazon (print + Kindle) | [Paperback](https://www.amazon.com/dp/B0HQN3RKW8) · [Kindle](https://www.amazon.com/dp/B0HQN77F9Y) · [Author page](https://bittla.me/) |
| **Distributed AI Systems** (Fuheng Wu, Packt, 2026) | Parallelism strategies, distributed inference, orchestration, observability, production serving stacks | 558 pp, Packt | [Companion site](https://distaisys.com/) · [Amazon](https://www.amazon.com/dp/1807301710) |

### Free / Open-Source Options

| Resource | What it gives you |
|---|---|
| [LLM Inference Handbook](https://handbook.modular.com/) (Modular/BentoML) | Glossary + reference: TTFT, tokens/sec, continuous batching, **prefix caching**, GPU architecture, BYOC/on-prem patterns. CC BY 4.0, actively updated. |
| [How to Scale Your Model](https://jax-ml.github.io/scaling-book/) (JAX team) | Systems view: TPU/GPU rooflines, parallelism during training **and inference**, communication patterns |
| [The LLM Stack: From Silicon to Agents](https://prakashkagitha.github.io/llm-stack-book/) | 152 chapters, ~4,100 pages — ground-up from silicon to agents, fully open |

### Recommended Combo for Your Use Case

For the exact architecture we walked through (10M users, sticky routing, semantic cache, cost governance, multi-region):

1. **The Frontier of LLM Inference** → cluster sizing + KV-cache math
2. **vLLM and the Engineering of Fast LLM Inference** → inference engine internals + parallelism
3. **AI Infrastructure Engineering** (Bittla) → network fabric, GPU fleet ops, SLOs
4. **LLM Inference Handbook** (free) → quick reference for metrics and patterns
