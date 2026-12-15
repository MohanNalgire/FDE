# Phase 15: Rollouts

> [← Phase 14](Phase14.md) | [↑ FDE Index](../../README.md) | [Phase 16 →](Phase16.md)

## 15.40 Stage 40 · Shadow Mode & Progressive Rollouts (Week 41)

> **Prerequisite:** Stages 32, 39
> **Core technologies:** LaunchDarkly / Unleash, Argo Rollouts
> **Hands-on deliverable:** Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout.

- **15.40.1** Shadow deployments (running AI silently beside human operators)
- **15.40.2** feature flags
- **15.40.3** canary traffic splitting
- **15.40.4** UAT playbooks

## 15.41 Stage 41 · Multi-Cloud AI Deployment Structures (Week 42)

> **Prerequisite:** Stages 20, 27, 39
> **Core technologies:** Bedrock, Azure OpenAI, Vertex AI, vLLM, LiteLLM
> **Hands-on deliverable:** Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover.

- **15.41.1** Private VPC Endpoints (Bedrock vs. Azure AI Foundry vs. Vertex AI)
- **15.41.2** Self-Hosted GPU Inference (vLLM)
- **15.41.3** AI Gateways
- **15.41.4** Hybrid/Air-Gapped
