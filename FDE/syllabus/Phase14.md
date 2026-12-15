# Phase 14: Rollouts

> [← Phase 13](Phase13.md) | [↑ FDE Index](../../README.md) | [Phase 15 →](Phase15.md)

## 14.40 Stage 40 · Shadow Mode & Progressive Rollouts (Week 41)

> **Prerequisite:** Stages 32, 39
> **Core technologies:** LaunchDarkly / Unleash, Argo Rollouts
> **Hands-on deliverable:** Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout.

- **14.40.1** Shadow deployments (running AI silently beside human operators)
- **14.40.2** feature flags
- **14.40.3** canary traffic splitting
- **14.40.4** UAT playbooks

## 14.41 Stage 41 · Multi-Cloud AI Deployment Structures (Week 42)

> **Prerequisite:** Stages 20, 27, 39
> **Core technologies:** Bedrock, Azure OpenAI, Vertex AI, vLLM, LiteLLM
> **Hands-on deliverable:** Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover.

- **14.41.1** Private VPC Endpoints (Bedrock vs. Azure AI Foundry vs. Vertex AI)
- **14.41.2** Self-Hosted GPU Inference (vLLM)
- **14.41.3** AI Gateways
- **14.41.4** Hybrid/Air-Gapped
