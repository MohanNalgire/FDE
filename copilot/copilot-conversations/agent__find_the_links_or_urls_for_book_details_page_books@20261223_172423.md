---
epoch: 1798026863821
mode: agent
backendId: opencode
sessionId: "ses_d5d73d04effe1RV3ZLKME31h1Z"
model: '{"baseModelId":"opencode/big-pickle","effort":null}'
tags:
  - copilot-conversation
lastReplyAt: 1798027120241
topic: "Book detail page links"
usage: '{"usedTokens":24878,"contextWindow":200000,"updatedAt":1798027120234}'
---

**user**: find the links or urls for book details page books
<!-- copilot-message {"notes":["book_references.md.md"]} -->
[Timestamp: 2026/12/23 17:24:23]

**ai**: **Book detail pages (from [[book details]])**

| Book | Link |
|---|---|
| *The Frontier of LLM Inference* (Ken Huang & Manish Bhatt, 2026) | [Kindle](https://www.amazon.com/dp/B0HN7DR8W3) · [Paperback](https://www.amazon.com/dp/B0HNCWS747) |
| *vLLM and the Engineering of Fast LLM Inference* (Steve, 2026) | [Leanpub](https://leanpub.com/vllmandtheengineeringoffastllminference) |
| *Hands-On LLM Serving and Optimization* (Chi Wang & Peiheng Hu, O’Reilly) | [O’Reilly](https://www.oreilly.com/library/view/hands-on-llm-serving/9798341621480/) · [Companion site](https://orca3.github.io/llm-model-inference/) |
| *Inference Engineering* (Philip Kiely, Baseten, 2026) | [Baseten (free PDF/EPUB/audiobook)](https://www.baseten.co/inference-engineering/) · [Read online](https://www.baseten.co/inference-engineering/book/) |
| *AI Infrastructure Engineering* (Srinivasa Rao Bittla, 2026) | [Paperback](https://www.amazon.com/dp/B0HQN3RKW8) · [Kindle](https://www.amazon.com/dp/B0HQN77F9Y) · [Author page](https://bittla.me/) |
| *Distributed AI Systems* (Fuheng Wu, Packt, 2026) | [Companion site](https://distaisys.com/) · [Amazon](https://www.amazon.com/dp/1807301710) · [O’Reilly listing](https://www.oreilly.com/library/view/distributed-ai-systems/9781807301712/) |

**Free / open-source (already linked in the note):**
- [LLM Inference Handbook](https://handbook.modular.com/) (Modular/BentoML)
- [How to Scale Your Model](https://jax-ml.github.io/scaling-book/) (JAX team)
- [The LLM Stack: From Silicon to Agents](https://prakashkagitha.github.io/llm-stack-book/)
<!-- copilot-message {"tools":["read (read): book details.md","websearch (other)"]} -->
[Timestamp: 2026/12/23 17:24:23]

**user**: add details to page
<!-- copilot-message {"notes":["book_references.md.md"]} -->
[Timestamp: 2026/12/23 17:26:08]

**ai**: Updated [[book details]] with a **Links** column for each book:

- *The Frontier of LLM Inference* — Kindle + Paperback (Amazon)
- *vLLM and the Engineering of Fast LLM Inference* — Leanpub
- *Hands-On LLM Serving and Optimization* — O’Reilly + companion site
- *Inference Engineering* — Baseten page (free PDF/EPUB/audiobook) + read-online
- *AI Infrastructure Engineering* — Amazon (paperback/Kindle) + author page
- *Distributed AI Systems* — companion site + Amazon

The free/open-source links were already there, so I left them as-is.
<!-- copilot-message {"tools":["edit (edit): book details.md","write (edit): book details.md"]} -->
[Timestamp: 2026/12/23 17:26:08]

**user**: move this to phase8 folder
<!-- copilot-message {"notes":["book_references.md.md"]} -->
[Timestamp: 2026/12/23 17:28:18]

**ai**: Moved `book_references.md.md` to `phase8/book_references.md.md`.
<!-- copilot-message {"tools":["New-Item -ItemType Directory -Force -Path \"phase8\" | Out-Null; Move-Item -LiteralPath \"book_references.md.md\" -Destination \"phase8\\book_references.md.md\" (execute)","glob (search)"]} -->
[Timestamp: 2026/12/23 17:28:18]