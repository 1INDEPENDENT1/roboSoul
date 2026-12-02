# 06. AI Infrastructure

What does the core need to access models and tools, exchange events, and verify results? Windows is the preferred development environment. The stack is still open.

## 06.01 Model Management

Model integration, routing, and local and cloud models.

The existing review covers direct connections and model gateways. Cost, latency, and quality on project tasks still need measurement. [Model platform review](../../docs/model-platform-research-2026-11-17.md)

## 06.02 Agent Orchestration

Agent coordination, parallel execution, and task assignment.

The review considers Pydantic AI for model and tool integration and LangGraph for workflows that need to resume from saved state. [Model and orchestration roles](../../docs/model-platform-research-2026-11-17.md)

## 06.03 Tool Management

Tool calling, MCP, tool registration, and permissions.

## 06.04 Communication

APIs, events, message queues, and asynchronous communication.

## 06.05 Observability

Logging, tracing, monitoring, and token usage.

## 06.06 Safety & Governance

Isolation, access control, action validation, and rollback.

## 06.07 Testing & Evaluation

AI testing, reproducibility, and decision quality evaluation.

The first memory demo defines observable criteria, including reproducible results and handling the same event twice. [Demo criteria](../../ROADMAP.md)

[Research catalog](../README.md) · [Technology registry](../TECHNOLOGY_REGISTRY.md)
