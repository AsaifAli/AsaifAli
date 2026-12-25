# Asaif Ali

### AI Engineer | Generative AI | Agentic Systems | RAG | AI Platform Engineering

I design and build AI applications and workflow platforms that go beyond prompt-and-response demos. My work focuses on retrieval, orchestration, secure integrations, structured outputs, deterministic validation, observable execution, and human approval boundaries.

I care about making AI systems useful in real workflows while keeping their behavior inspectable, testable, secure, and honest about their limitations.

## Featured AI applications

### 1. EvidenceFlow — Verified Research & Document Intelligence

A LangGraph-based research and RAG application built around evidence-first retrieval, source provenance, citation verification, and fail-closed answers.

- Sparse-first retrieval with BM25, optional neural-sparse retrieval, reciprocal-rank fusion, and reranking
- Bounded query expansion when retrieved evidence is weak
- Document ingestion, persistent conversations, and source traceability
- Citation and grounding checks, conflict detection, and evidence-sufficiency states

**Live demo:** [Open EvidenceFlow](https://langgraph-rag-hdkn.onrender.com)  
**Repository:** [LangGraph-RAG](https://github.com/AsaifAli/LangGraph-RAG)

### 2. QuoteSense — Procurement Intelligence

An AI-assisted quotation analysis application that turns supplier documents into structured, comparable, explainable procurement decisions.

- PDF, DOCX, TXT, and XLSX ingestion
- LLM-assisted extraction with schema validation
- Deterministic multi-criteria scoring and supplier comparison
- Completeness checks, commercial risk detection, and price-anomaly signals
- Evidence traceability and human-reviewed recommendations

**Live demo:** [Open QuoteSense](https://quotation-analyzer-9m4i.onrender.com)  
**Repository:** [quotation-analyzer](https://github.com/AsaifAli/quotation-analyzer)

### 3. FlowPilot — AI Workflow Automation

An AI automation workspace for launching and managing tracked workflow runs with asynchronous execution, role-scoped access, and approval boundaries.

- Content drafting and channel adaptation
- Competitor intelligence and evidence-oriented briefs
- Opportunity qualification and approval-ready outreach drafts
- KPI normalization, blocker detection, and leadership briefings
- FastAPI workflow API, execution tracking, and Gateway-based BYOK handoff

**Live demo:** [Open FlowPilot](https://ai-automation-ui-ac2c.onrender.com)  
**Repository:** [AI-Automation-Command-Center](https://github.com/AsaifAli/AI-Automation-Command-Center)

### 4. LegacyLens — Software Modernization Workbench

An agentic software-modernization application combining repository analysis, migration planning, context-grounded conversion, syntax-aware validation, bounded repair, and release gates.

- Multi-language program and dependency analysis
- Retrieval over repository structure and migration context
- Planned code transformation with deterministic validation
- Post-migration checks, review states, and downloadable reports

**Repository:** [AI-Code-Modernization-Platform](https://github.com/AsaifAli/AI-Code-Modernization-Platform)

### 5. WebQA Intelligence — Browser QA Workbench

A Playwright-based application for analyzing web applications, generating evidence-backed QA plans, executing explicitly authorized safe tests, and reviewing regressions.

- Same-domain browser crawling and optional authentication
- Structured DOM, form, and interaction discovery
- Evidence-grounded test planning and risk assessment
- Explicit safe test execution, regression baselines, and review reports

**Repository:** [web-crawler-agent](https://github.com/AsaifAli/web-crawler-agent)

## AI Engineering Studio — Unified Client Workspace

The public Studio website and authenticated client workspace bring the applications together without merging their independent backends or data boundaries.

- A unified workspace for EvidenceFlow, QuoteSense, FlowPilot, and read-only Engineering Assurance
- Supabase email authentication with server-verified sessions and account-level rate limits
- One BYOK entry point, with project-scoped Gateway sessions and single-use application handoffs
- HttpOnly session cookies and same-origin API proxies; raw provider keys and reusable bearer tokens are not exposed to browser storage
- Shared React workspaces with product-specific information architecture and a common interaction and accessibility foundation

The Studio is hosted through its existing Cloudflare Worker architecture. The applications retain their own APIs, authorization rules, and data stores.

**Website / Portfolio:** [AI Engineering Studio](https://studio.asaifali-studio.workers.dev)  
**Repository:** [asaifali-ai-service-agency](https://github.com/AsaifAli/asaifali-ai-service-agency)

## Shared engineering foundations

### Portfolio LLM Gateway

A shared OpenAI-compatible inference gateway for provider abstraction and project-scoped BYOK sessions. It keeps provider credentials behind the server-side Studio/Gateway boundary and supports short-lived sessions, one-time handoffs, and bounded JWT key rotation.

**Repository:** [shared-Portfolio-LLM-Gateway](https://github.com/AsaifAli/shared-Portfolio-LLM-Gateway)

### Shared React Frontend Foundation

A React, TypeScript, and Vite workspace foundation for the Studio applications. It owns reusable UI primitives, design tokens, API clients, session mechanics, typed contracts, workflow components, and shared interaction/accessibility behavior—not the product backends.

**Repository:** [AI-PORTFOLIO-FRONTEND-SHARED-FOUNDATION](https://github.com/AsaifAli/AI-PORTFOLIO-FRONTEND-SHARED-FOUNDATION)

### Engineering Assurance

A read-only quality and application-activity view. Retained replay-evaluation packs are explicitly scoped to EvidenceFlow and QuoteSense. Synthetic replay scores are distinguished from actual application activity and are not presented as live model-accuracy or customer-outcome claims.

**Repository:** [ai-engineering-evaluation-harness](https://github.com/AsaifAli/ai-engineering-evaluation-harness)

### AI-Native Agency OS — Private

A separate, founder-controlled internal operating environment for the AI engineering studio. It is not a public SaaS product.

- Native Revenue and Delivery operating foundations with a governed workforce and capability catalogue
- FastAPI domain services, a Next.js Founder Console, PostgreSQL-backed business state, and Redis-backed coordination
- OS-owned execution records, worker claims, leases, heartbeats, recovery, and dependency-aware delegation
- Tenant isolation, role-separated database access, auditability, deterministic evaluation, and policy-controlled integrations
- Founder approval boundaries for commercial, security-sensitive, external, and otherwise high-impact actions

**Recent engineering focus:** trusted API Gateway ingress and task-identity boundaries, capability-broker isolation, provenance hardening, and Terraform security controls for the AWS foundation.

**Cloud status:** AWS infrastructure is repository-level and offline-prepared; Amplify Hosting compatibility was assessed against the Next.js frontend, including a 54-route static build. No AWS account or cloud resources have been provisioned, and live cloud deployment or production activation is not claimed.

**Repository:** private — not publicly linked.

## Engineering approach

I work across:

- Generative AI, LLM integration, and agentic workflow design
- RAG, retrieval quality, source provenance, and citation verification
- Document intelligence, extraction, validation, and deterministic scoring
- Workflow orchestration, asynchronous execution, and human approval
- Multi-tenant application architecture, identity boundaries, and secure BYOK
- FastAPI, Python, Next.js, React, TypeScript, PostgreSQL, and Redis
- Docker, Cloudflare Workers, Supabase, Terraform, and AWS architecture
- Testing, evaluation, observability, and failure-aware system design

My engineering approach separates probabilistic model behavior from deterministic controls, makes failure states visible, and keeps consequential actions reviewable.

## Connect

- **LinkedIn:** [sk-asaif-ali](https://www.linkedin.com/in/sk-asaif-ali-134873243/)
- **Portfolio:** [AI Engineering Studio](https://studio.asaifali-studio.workers.dev)
- **GitHub:** [AsaifAli](https://github.com/AsaifAli)

---

*The repositories represent independent engineering projects and supporting infrastructure. Descriptions do not imply customer deployments, customer outcomes, production certification, or that every optional hosted integration is configured. Local verification, repository-level cloud readiness, and live production operation are distinct states.*
