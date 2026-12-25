<h1 align="center">Asaif Ali</h1>

<p align="center">
  <strong>AI/ML Engineer · Applied AI · Agentic Systems · AI Platform Engineering</strong>
</p>

<p align="center">
  I build reliable AI applications and platforms that connect model capabilities to real workflows through evidence, secure architecture, measurable evaluation, and human oversight.
</p>

<p align="center">
  <a href="https://studio.asaifali-studio.workers.dev">Portfolio</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sk-asaif-ali-134873243/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AsaifAli">GitHub</a>
</p>

---

## Profile

I work across the AI application stack—from retrieval and document intelligence to agentic workflows, backend services, and product interfaces. My focus is the engineering that makes AI systems dependable: evidence quality, deterministic business logic, authorization boundaries, asynchronous execution, observability, and evaluation.

**Current role:** Associate Software Engineer — AI/ML  
**Education:** M.Sc. Data Science, VIT-AP University

## Selected projects

The projects below demonstrate different parts of applied AI engineering. Each repository contains its own implementation details and validation instructions.

### [EvidenceFlow](https://github.com/AsaifAli/LangGraph-RAG) — Research & evidence-grounded RAG

A LangGraph research and document-intelligence system designed to avoid unsupported answers.

- Sparse-first retrieval with OpenSearch and BM25, optional neural-sparse retrieval, reciprocal-rank fusion, and cross-encoder reranking.
- Evidence safety, source provenance, citation and grounding checks, conflict handling, and fail-closed answer behavior.

[Hosted application](https://langgraph-rag-hdkn.onrender.com)

### [QuoteSense](https://github.com/AsaifAli/quotation-analyzer) — Procurement decision intelligence

An AI-assisted quotation analysis system that converts supplier documents into comparable, reviewable procurement decisions.

- PDF, DOCX, TXT, and XLSX ingestion with structured extraction and schema validation.
- Deterministic multi-criteria scoring, supplier and line-item comparison, price reconciliation, risk signals, and evidence-linked recommendations.

[Hosted application](https://quotation-analyzer-9m4i.onrender.com)

### [FlowPilot](https://github.com/AsaifAli/AI-Automation-Command-Center) — Governed AI workflow automation

A workflow control plane for launching, tracking, and reviewing bounded AI-assisted operations.

- FastAPI orchestration with asynchronous execution, persisted run state, stage-level events, and owner-scoped access.
- Human approval and role controls for actions with external impact; short-lived, project-scoped model access through the shared Gateway.

### [LegacyLens](https://github.com/AsaifAli/AI-Code-Modernization-Platform) — Agentic software modernization

A developer workbench for analyzing legacy repositories and guiding controlled migration.

- Program and dependency analysis using syntax-aware tooling, repository context, and migration planning.
- Context-grounded transformation with syntax validation, bounded repair, deterministic QA, and release gates.

### [WebQA Intelligence](https://github.com/AsaifAli/web-crawler-agent) — Browser QA and regression analysis

A Playwright-based workbench for evidence-led web application testing.

- Same-domain discovery, structured DOM and interaction analysis, and risk-based QA planning.
- Explicitly authorized safe test execution, regression-baseline comparison, and reviewable reports.

## Platform engineering

### [AI Engineering Studio](https://github.com/AsaifAli/asaifali-ai-service-agency) — Unified application workspace

The Studio brings the portfolio applications together through an authenticated client workspace while preserving each product's independent backend and data boundary.

- Supabase Auth with server-verified identity, protected workspace routes, and account/IP-aware rate limiting.
- One BYOK entry point with project-scoped Gateway sessions and single-use handoffs.
- Same-origin API proxies and HttpOnly cookies; raw provider keys and reusable bearer tokens are not exposed to browser storage.
- Shared React workspaces for EvidenceFlow, QuoteSense, FlowPilot, and read-only Engineering Assurance.

[Open the Studio](https://studio.asaifali-studio.workers.dev)

### [Portfolio LLM Gateway](https://github.com/AsaifAli/shared-Portfolio-LLM-Gateway)

A shared OpenAI-compatible inference gateway that centralizes provider adapters and project-scoped BYOK sessions. Its session model uses short-lived credentials, one-time handoffs, and bounded JWT signing-key rotation.

### [Shared React Frontend Foundation](https://github.com/AsaifAli/AI-PORTFOLIO-FRONTEND-SHARED-FOUNDATION)

A React, TypeScript, and Vite workspace foundation for shared API clients, session mechanics, typed contracts, design primitives, workflow components, and accessible interactions—without coupling product backends.

### [Engineering Assurance](https://github.com/AsaifAli/ai-engineering-evaluation-harness)

A read-only evaluation and application-activity service with deterministic replay packs for EvidenceFlow and QuoteSense, plus bounded workflow and application telemetry. Synthetic evaluation fixtures are kept distinct from live application activity and model-performance claims.

## Private systems and architecture work

### AI-Native Agency OS

A private, founder-controlled operating platform for the engineering studio—not a public SaaS product.

Its architecture brings together a Next.js Founder Console, FastAPI domain services, PostgreSQL-backed business state, Redis-backed coordination, governed workforce and capability models, persisted execution records, worker leases and recovery, tenant isolation, audit trails, and founder approval for high-impact actions.

Recent engineering work includes trusted API Gateway ingress, task-identity and capability-broker boundaries, immutable-provenance hardening, and AWS Terraform security controls.

**Cloud readiness is not cloud deployment:** AWS infrastructure and Amplify compatibility have been assessed and validated offline at repository level. The frontend produced a 54-route static build during the compatibility review. No AWS account or cloud resources have been provisioned, and live cloud operation is not claimed. The private repository is intentionally not linked here.

## Technical toolkit

| Area | Technologies |
|---|---|
| AI & ML | Python, PyTorch, Hugging Face Transformers, LangGraph, RAG, evaluation |
| Backend & data | FastAPI, PostgreSQL, Redis, OpenSearch, Supabase |
| Frontend | TypeScript, React, Next.js, Vite |
| Infrastructure | Docker, Cloudflare Workers, Terraform, AWS architecture |
| Quality & operations | pytest, Playwright, API and integration testing, observability |

## Engineering principles

- **Evidence over assertion:** generated answers should be traceable to the sources that support them.
- **Deterministic controls around probabilistic models:** authorization, validation, scoring, and consequential business rules belong in explicit application logic.
- **Security at system boundaries:** identity, tenant scope, secrets, and permissions are enforced server-side.
- **Observable execution:** asynchronous work needs persisted state, bounded retries, clear failure modes, and reviewable event histories.
- **Human control for consequential actions:** external-impact and high-risk operations require explicit policy and approval.

## Connect

- **Portfolio:** [AI Engineering Studio](https://studio.asaifali-studio.workers.dev)
- **LinkedIn:** [Asaif Ali](https://www.linkedin.com/in/sk-asaif-ali-134873243/)
- **GitHub:** [@AsaifAli](https://github.com/AsaifAli)

---

<sub>Project descriptions distinguish implemented capabilities from hosted operation. Links to hosted applications are provided as portfolio entry points; they do not imply customer deployments, customer outcomes, production certification, or that every optional external integration is enabled.</sub>
