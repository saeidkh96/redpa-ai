<p align="center">
  <img src="docs/images/logo.png" width="210" alt="RedPA AI">
</p>

<h1 align="center">RedPA AI</h1>

<p align="center">
  <strong>Governed Enterprise Agentic AI Platform</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Edition-2.0-success" alt="Platform edition">
  <img src="https://img.shields.io/badge/Python-3.13-blue" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-16-black" alt="Next.js">
  <img src="https://img.shields.io/badge/LangGraph-Agentic_Runtime-6C63FF" alt="LangGraph">
  <img src="https://img.shields.io/badge/Langfuse-LLM_Tracing-orange" alt="Langfuse">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

---

> **RedPA AI is a production-oriented platform for governed agentic workflows: agents can reason, retrieve, delegate, evaluate, and recommend actions, while policy, Human-in-the-Loop approval, auditability, and recovery controls decide what may execute.**

RedPA AI is an engineering portfolio project that brings together a FastAPI control plane, a provider-agnostic model gateway, RAG, LangGraph-style workflows, MCP tools, A2A specialist agents, durable execution, and observability.

## Platform edition 2.0

**Public portfolio edition: 2.0 | Historical engineering release: v20.0.0**

Edition 2.0 consolidates the platform capabilities developed through the V20 engineering milestone into a single portfolio presentation. Existing Git tags, package versions, deployment identifiers, and historical evidence retain their original numbering. This is a documentation edition, not a new semantic-versioned software release.

The V20 release records a dedicated AWS production deployment validation and a regression baseline of **437 passing tests**. These are historical validation results, not a claim that the cloud environment is currently running.

## What it demonstrates

- **Governed autonomy** — separates agent reasoning from permission to act.
- **Multi-agent execution** — planning, routing, specialist delegation, fallback, and aggregation.
- **Knowledge workflows** — document ingestion, Qdrant retrieval, and agent memory.
- **Interoperability** — focused MCP tool services and A2A specialist-agent services.
- **Reliable operations** — retries, circuit breakers, recovery checkpoints, incident workflows, and health-aware operations.
- **Human approval** — explicit ALLOW / REVIEW / DENY policy decisions and review gates.
- **LLM observability** — Langfuse traces model requests, routed provider attempts, token usage, latency, output, and failures.

## Architecture

```mermaid
flowchart TD
    UI["Control Plane / API Clients"] --> API["FastAPI API & Control Plane"]
    API --> GOV["Policy + HITL Gates"]
    API --> AGENTS["Agent Runtime: Planner, RAG, Specialists"]
    AGENTS --> GATEWAY["Model Gateway"]
    GATEWAY --> LLM["Ollama / OpenAI-compatible / Anthropic / Gemini"]
    AGENTS --> TOOLS["MCP Tools + A2A Agents"]
    AGENTS --> DATA["PostgreSQL + Qdrant + Redis"]
    API --> OBS["Langfuse + OpenTelemetry + Prometheus + Tempo + Grafana"]
```

## Core capabilities

### Agent runtime and knowledge

- LangGraph-style planning and workflow orchestration
- provider routing through a central Model Gateway
- Retrieval-Augmented Generation with Qdrant
- persistent conversations, run history, and agent memory
- durable workflow state, retries, recovery, and checkpoints

### MCP and A2A

- MCP services for filesystem, GitHub, PostgreSQL, and Docker capabilities
- A2A coordinator with research, PostgreSQL, Docker, filesystem, and GitHub specialists
- capability discovery, delegation, controlled tool access, and fallback execution

### Governance and operations

- policy outcomes: **ALLOW**, **REVIEW**, and **DENY**
- Human-in-the-Loop approval and audit evidence
- multi-tenant governance boundaries and RBAC
- incident diagnosis, remediation proposals, recovery verification, and controlled rejoin
- evaluation, reliability, analytics, and enterprise-integration contracts

### Enterprise control plane and continuous improvement

- Next.js / React / TypeScript control plane for agent management, run history, policy, evaluations, events, and model gateway.
- Persistent execution evidence, latency and fallback analytics, quality gates, regression evaluation, and rollout decisions.
- Trusted agent registry, adaptive governance recommendations, security and compliance evidence, and cloud readiness assessment.
- Research workflows, enterprise connector contracts, background workers, scheduling, and event outbox publishing.
- Power Automate-compatible approval callbacks, Copilot Studio REST action contracts, Power BI-friendly JSON and Excel-compatible CSV exports. Live Microsoft tenant integration is not claimed.

## AWS deployment and release evidence

```mermaid
flowchart LR
    Client --> ALB[Application Load Balancer]
    ALB --> ECS[ECS Fargate: 2-4 tasks]
    ECR[Amazon ECR] --> ECS
    Secrets[Secrets Manager] --> ECS
    ECS --> RDS[(Private PostgreSQL RDS)]
    ECS --> CW[CloudWatch]
    Scale[Application Auto Scaling] -.-> ECS
    CW --> SNS[SNS alerts]
```

V20 documents separate Pulumi development and production stacks, ECR image promotion, ECS autoscaling, private encrypted RDS, CloudWatch alarms, SNS alert routing, and startup security hardening.

| Recorded V20 validation | Result |
|---|---|
| Regression suite | 437 passed |
| ECS desired / running tasks | 2 / 2 |
| Autoscaling range | 2–4 tasks |
| Production liveness | Healthy at validation |
| Pulumi production preview | 39 resources unchanged |
| Secret scan and AWS IaC compile | PASS |

See [V20 deployment evidence](docs/V20_ENTERPRISE_PRODUCTION.md) and [CHANGELOG](CHANGELOG.md). These results describe the recorded release validation; they have not been rerun for this README update.

## Observability

RedPA uses complementary observability tools:

| Tool | Purpose |
|---|---|
| **Langfuse** | LLM/agent tracing: prompts, responses, model, tokens, latency, routing, and failures |
| **OpenTelemetry + Tempo** | distributed traces across API and infrastructure boundaries |
| **Prometheus + Grafana** | service metrics, dashboards, and operational monitoring |
| **Structured logs** | request, governance, and operational diagnostics |

Langfuse is integrated at the central Model Gateway, so every supported provider attempt is traced without duplicating instrumentation across agents. See [docs/LANGFUSE.md](docs/LANGFUSE.md) for setup and privacy controls.

## Technology stack

| Area | Technologies |
|---|---|
| Backend | Python 3.13, FastAPI, Pydantic, SQLAlchemy, Alembic |
| Agentic AI | LangGraph, LangChain Core, RAG, MCP, A2A |
| Model providers | Ollama, OpenAI-compatible APIs, Anthropic, Gemini |
| Data | PostgreSQL, Qdrant, Redis |
| Frontend | Next.js, React, TypeScript |
| Observability | Langfuse, OpenTelemetry, Prometheus, Tempo, Grafana |
| Delivery | Docker Compose, GitHub Actions, Pulumi, Kubernetes/Helm reference assets |
| AWS | ECS/Fargate, ECR, ALB, RDS, Secrets Manager, CloudWatch, SNS, Application Auto Scaling |

## Quick start

### Prerequisites

- Docker Desktop with Docker Compose
- Ollama running locally if you use the default provider

### Run locally

```powershell
git clone https://github.com/saeidkh96/redpa-ai.git
cd redpa-ai
Copy-Item .env.example .env
docker compose up -d --build
```

Verify the API:

```powershell
Invoke-RestMethod http://localhost:8111/api/v1/health
```

The interactive API documentation is available at:

```text
http://localhost:8111/docs
```

### Enable Langfuse

Create a Langfuse project, then add these values to your untracked `.env` file:

```env
LANGFUSE_ENABLED=true
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_HOST=https://cloud.langfuse.com
```

Recreate the backend:

```powershell
docker compose up -d --force-recreate backend
```

Never commit `.env` files or API keys. Full setup and capture controls are in [docs/LANGFUSE.md](docs/LANGFUSE.md).

## Example model request

After authenticating through the API docs, use `POST /api/v1/model-gateway/invoke`:

```json
{
  "messages": [
    {"role": "user", "content": "Summarize the purpose of RedPA AI in one sentence."}
  ],
  "agent_id": "demo",
  "provider": "ollama",
  "model": "qwen2.5:7b",
  "max_tokens": 80
}
```

This creates a Langfuse observation named `model-gateway.invoke` when tracing is enabled.

## Validation

Run the relevant test suite from the repository root:

```powershell
python -m pytest tests backend/tests -q
```

For a local integration smoke test, confirm Docker Compose services are healthy, call `/api/v1/health`, then execute one model-gateway request.

## Documentation

| Document | Description |
|---|---|
| [docs/architecture.md](docs/architecture.md) | detailed architecture and boundaries |
| [docs/LANGFUSE.md](docs/LANGFUSE.md) | LLM tracing setup and privacy controls |
| [docs/API_REFERENCE.md](docs/API_REFERENCE.md) | API overview |
| [docs/TESTING.md](docs/TESTING.md) | test guidance |
| [docs/operations.md](docs/operations.md) | operations concepts |
| [docs/roadmap.md](docs/roadmap.md) | project roadmap |
| [docs/V20_ENTERPRISE_PRODUCTION.md](docs/V20_ENTERPRISE_PRODUCTION.md) | AWS deployment and release evidence |
| [docs/V16_AGENT_EVALUATION_AND_CONTINUOUS_IMPROVEMENT_STAGE1_10.md](docs/V16_AGENT_EVALUATION_AND_CONTINUOUS_IMPROVEMENT_STAGE1_10.md) | continuous evaluation |
| [docs/V18_4_MICROSOFT_ENTERPRISE_INTEGRATION.md](docs/V18_4_MICROSOFT_ENTERPRISE_INTEGRATION.md) | Microsoft integration contracts |
| [CHANGELOG.md](CHANGELOG.md) | historical engineering releases |

## Scope and boundaries

RedPA AI is a portfolio and learning project with documented AWS deployment validation. Current live availability is not asserted. V20 does not claim HTTPS/custom-domain ingress, WAF, Multi-AZ RDS, regional failover, multi-region HA, or SLA/SLO guarantees. RDS backup retention was one day. Kubernetes/Helm and Azure/Pulumi remain reference paths unless independently validated. Deployments, credentials, security reviews, and operational guarantees must be independently validated for real-world use.

## License

This project is licensed under the [MIT License](LICENSE).

---

Built by [Saeid Khalilian](https://github.com/saeidkh96)
