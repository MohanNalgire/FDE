# Multimodal and Voice AI

> [← FDE Index](../README.md) | [Phase 8 · AI Engineering](../syllabus/Phase8.md)

> Companion note for [Phase 8.14](Phase8c%20%28Hands%20On%20Practical%29.md#814-stage-14--real-time-multimodal--voice-ai-week-37).

Real-time voice and vision are how AI reaches the phone call, the meeting and the camera - latency is the product.

## Modalities

- **Text, speech (audio), images, video:** each has its own tokenization, model family and failure modes.
- **Multimodal models** accept combinations (e.g. text + image) and produce text, audio or structured output.
- **Multimodal agents** combine perception (vision parsing, STT) with reasoning and action.

## Real-time streaming

- **Transport:** full-duplex WebSockets / WebRTC for low-latency audio and video.
- **Latency budget:** aim for sub-500ms round trip - network + STT + LLM + TTS all count.
- **Streaming Speech-to-Text (STT):** partial transcripts, endpointing and VAD.
- **Text-to-Speech (TTS):** streaming synthesis, voice selection, chunking for low time-to-first-audio.
- **Barge-in interruption:** detect user speech, cancel in-flight TTS/LLM, keep the conversation state.
- **Vision parsing:** frames → captions/objects/OCR, sampled to control cost.

## Engineering stack

- **LiveKit / Pipecat** for real-time audio/video agents; **Deepgram** for STT/TTS; WebSockets for glue.
- Handle jitter, reconnects, echo and turn-taking; log turns for evals.
- Evaluate with latency percentiles, transcription accuracy and task success, not only answer quality.

## FDE framing

- Build the smallest real-time assistant that answers over your knowledge base with interruption handling.
- Demo latency honestly; a fast, narrow assistant beats a slow, broad one.

## Related

- [LLM](LLM.md)
- [Computer Vision](Computer%20Vision.md)
- [NLP](NLP.md)
- [Agentic Workflows](Agentic%20Workflows.md)
- [Phase 8.14](Phase8c%20%28Hands%20On%20Practical%29.md#814-stage-14--real-time-multimodal--voice-ai-week-37)
