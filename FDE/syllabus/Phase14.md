# Phase 14: Rollouts

> [← Phase 13](Phase13.md) | [↑ FDE Index](../../README.md) | [Phase 15 →](Phase15.md)

## 14.1 Stage 1 · Shadow Mode & Progressive Rollouts (Week 46)

> **Prerequisite:** Phase 10 · Stage 1; Phase 13 · Stage 3
> **Core technologies:** LaunchDarkly / Unleash, Argo Rollouts
> **Hands-on deliverable:** Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout.

- **14.1.1** Shadow deployments (running AI silently beside human operators)
- **14.1.2** feature flags
- **14.1.3** canary traffic splitting
- **14.1.4** UAT playbooks
- **14.1.5** Post-production stabilization & user adoption
	- hypercare window, defect triage, SLA/error-budget tracking, daily stand-up with client
	- adoption metrics, reinforcement training, feedback capture, and handover-to-support checklist
	- stabilization exit criteria and lessons-learned loop feeding Phase 19 productization

## 14.2 Stage 2 · Multi-Cloud AI Deployment Structures (Week 47)

> **Prerequisite:** Phase 7 · Stage 4; Phase 8 · Stage 7; Phase 13 · Stage 3
> **Core technologies:** Bedrock, Azure OpenAI, Vertex AI, vLLM, LiteLLM
> **Hands-on deliverable:** Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover.

- **14.2.1** Private VPC Endpoints (Bedrock vs. Azure AI Foundry vs. Vertex AI)
- **14.2.2** Self-Hosted GPU Inference (vLLM)
- **14.2.3** AI Gateways
- **14.2.4** Hybrid/Air-Gapped
- **14.2.5** Managed AWS AI/ML options for LLM apps: Bedrock for managed model inference, SageMaker for training and deploying custom models; choose based on control, data residency and ops ownership
- **14.2.6** Managed GCP agent deployment: Vertex AI Agent Engine / Gemini Enterprise Agent Runtime with persistent sessions and Memory Bank, Cloud Run/GKE alternatives, and A2A-exposed agents; see [GCP cloud note](../Phase7/GCP.md)
- **14.2.7** Managed Microsoft AI/ML options: Azure ML Studio for training/deploying models, Azure Cognitive Services (Vision/Language/Speech) for prebuilt AI capabilities, and DataRobot/AutoML platforms; choose managed service vs. custom build per client estate
