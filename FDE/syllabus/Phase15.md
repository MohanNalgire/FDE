# Phase 15: Rollouts

> [← Phase 14](Phase14.md) | [↑ FDE Index](../../README.md) | [Phase 16 →](Phase16.md)

## 15.1 Stage 1 · Shadow Mode & Progressive Rollouts (Week 45)

> **Prerequisite:** Phase 11 · Stage 1; Phase 14 · Stage 3
> **Core technologies:** LaunchDarkly / Unleash, Argo Rollouts
> **Hands-on deliverable:** Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout.

- **15.1.1** Shadow deployments (running AI silently beside human operators)
- **15.1.2** feature flags
- **15.1.3** canary traffic splitting
- **15.1.4** UAT playbooks

## 15.2 Stage 2 · Multi-Cloud AI Deployment Structures (Week 46)

> **Prerequisite:** Phase 7 · Stage 4; Phase 8 · Stage 7; Phase 14 · Stage 3
> **Core technologies:** Bedrock, Azure OpenAI, Vertex AI, vLLM, LiteLLM
> **Hands-on deliverable:** Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover.

- **15.2.1** Private VPC Endpoints (Bedrock vs. Azure AI Foundry vs. Vertex AI)
- **15.2.2** Self-Hosted GPU Inference (vLLM)
- **15.2.3** AI Gateways
- **15.2.4** Hybrid/Air-Gapped
