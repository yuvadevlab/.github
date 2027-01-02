# Yuva DevLab — AI Engineering & Control Plane Ecosystem

An enterprise-grade, multi-application AI engineering ecosystem built around a centralized **RS256 OIDC Identity Authority (`devlab-portal`)**, a unified **Multi-Provider AI Gateway & Cost Ledger (`devlab-ai-studio`)**, an **Agentic Financial Intelligence Platform (`fin-ai`)**, a **Quantitative Portfolio & Market Research Platform (`quant-ai`)**, and a shared **Design System & Auth SDK Foundation (`devlab-shared`)** — all co-located in **US-East** (`us-east1` Cloud Run, `iad1` Vercel, `aws-us-east-1` Neon, `us-east-1` Upstash & Infisical).

> **Contact & Collaborations:** [yuva.devlab@gmail.com](mailto:yuva.devlab@gmail.com)

---

## Deployed Applications & Shared Packages

| Repository | Role | Local Ports | Live Staging / Prod Web | Docs & Specs |
| :--- | :--- | :--- | :--- | :--- |
| **[`yuvaraj-portfolio`](https://github.com/yuvadevlab/yuvaraj-portfolio)** | Personal Engineering Portfolio & Ecosystem Entrypoint | Web `:3000` | [Staging](https://yuvaraj-pattabi-staging.vercel.app) · [Prod](https://yuvaraj-pattabi.vercel.app) | [README](https://github.com/yuvadevlab/yuvaraj-portfolio/blob/main/README.md) |
| **[`devlab-portal`](https://github.com/yuvadevlab/devlab-portal)** | Central RS256 OIDC/JWKS IdP, Tenant RBAC, App Registry & M2M API Keys | Web `:3001` · API `:4001` | [Staging](https://portal-staging-yuvadevlab.vercel.app) · [Prod](https://portal-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/devlab-portal/blob/main/docs/architecture.md) · [Features](https://github.com/yuvadevlab/devlab-portal/blob/main/docs/features/README.md) |
| **[`devlab-ai-studio`](https://github.com/yuvadevlab/devlab-ai-studio)** | Unified AI Gateway, Multi-Provider Router, Versioned Agent Profiles & Cost Telemetry | Web `:3002` · API `:4002` · GW `:8002` | [Staging](https://ai-studio-staging-yuvadevlab.vercel.app) · [Prod](https://ai-studio-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/devlab-ai-studio/blob/main/docs/architecture.md) · [Features](https://github.com/yuvadevlab/devlab-ai-studio/blob/main/docs/features/README.md) |
| **[`fin-ai`](https://github.com/yuvadevlab/fin-ai)** | AI Financial Intelligence, Ledger, Budgets, Goals, Investments & MCP Advisor | Web `:3003` · API `:4003` | [Staging](https://fin-ai-staging-yuvadevlab.vercel.app) · [Prod](https://fin-ai-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/fin-ai/blob/main/docs/architecture.md) · [Features](https://github.com/yuvadevlab/fin-ai/blob/main/docs/features/README.md) |
| **[`quant-ai`](https://github.com/yuvadevlab/quant-ai)** | Quantitative Portfolio Analytics, Market Data, Backtesting & Compute Engine | Web `:3004` · API `:4004` · Engine `:8004` | [Staging](https://quant-ai-staging-yuvadevlab.vercel.app) · [Prod](https://quant-ai-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/quant-ai/blob/main/docs/architecture.md) · [Features](https://github.com/yuvadevlab/quant-ai/blob/main/docs/features/README.md) |
| **[`devlab-shared`](https://github.com/yuvadevlab/devlab-shared)** | `@yuva-devlab/*` Packages (`auth-client`, `auth-server`, `devlab-auth` Py, `ui`, `agent-ui`, `tokens`, `cli`) | UI Docs `:3050` · Storybook `:6050` | [UI Docs](https://ui-docs-yuvadevlab.vercel.app) · [Storybook](https://ui-storybook-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/devlab-shared/blob/main/docs/architecture.md) · [Deployment](https://github.com/yuvadevlab/devlab-shared/blob/main/docs/deployment.md) |

---

## Documentation, Infrastructure & Governance Repos

| Repository | Purpose | Entrypoint |
| :--- | :--- | :--- |
| **[`devlab-handbook`](https://github.com/yuvadevlab/devlab-handbook)** | Engineering Standards, Ecosystem Topology, ADRs & Incident Runbooks | [Handbook](https://github.com/yuvadevlab/devlab-handbook/blob/main/README.md) · [Topology](https://github.com/yuvadevlab/devlab-handbook/blob/main/architecture/ecosystem-topology.md) |
| **[`devlab-infra`](https://github.com/yuvadevlab/devlab-infra)** | Fleet Service Catalog, Port Allocation Registry & Cloud Run / Infisical Runbooks | [Catalog](https://github.com/yuvadevlab/devlab-infra/blob/main/README.md) · [Architecture](https://github.com/yuvadevlab/devlab-infra/blob/main/docs/ARCHITECTURE.md) |
| **[`.github`](https://github.com/yuvadevlab/.github)** | Organization Profile, Reusable CI/CD Workflows & Governance Templates | [Org README](https://github.com/yuvadevlab/.github/blob/main/README.md) · [Security](https://github.com/yuvadevlab/.github/blob/main/SECURITY.md) |

---

## System Architecture

```mermaid
graph LR
    User["End Users & Operators"] -->|HTTPS| PortfolioWeb["Portfolio (:3000)"]
    User -->|HTTPS| PortalWeb["Portal Web (:3001)"]
    User -->|HTTPS| StudioWeb["AI Studio Web (:3002)"]
    User -->|HTTPS| FinWeb["FinAI Web (:3003)"]
    User -->|HTTPS| QuantWeb["QuantAI Web (:3004)"]

    PortalWeb --> PortalAPI["Portal API (:4001)<br/>RS256 JWKS + RBAC"]
    StudioWeb --> StudioAPI["AI Studio API (:4002)"]
    FinWeb --> FinAPI["FinAI API (:4003)"]
    QuantWeb --> QuantAPI["QuantAI API (:4004)"]

    QuantAPI --> QuantEngine["QuantAI Engine (:8004)"]
    StudioAPI -.->|Verify RS256 JWKS| PortalAPI
    FinAPI -.->|Verify RS256 JWKS| PortalAPI
    QuantAPI -.->|Verify RS256 JWKS| PortalAPI

    FinAPI -->|SSE Inference + Tool Calls| StudioGW["AI Studio Gateway (:8002)"]
    StudioGW -->|Resolve Profile & Keys| StudioAPI
    StudioGW -->|Async Telemetry Ingest| StudioAPI
```

---

## Core Engineering Principles

1. **Asymmetric Zero-Trust Identity:** `devlab-portal` signs RS256 JWTs backed by Infisical (`JWT_PRIVATE_KEY`) and Upstash Redis (`us-east-1`). Downstream services verify tokens offline via `/.well-known/jwks.json` using `@yuva-devlab/auth-client` and `@yuva-devlab/auth-server`.
2. **Isolated Neon Postgres per Service:** Each API owns an independent Neon database (`aws-us-east-1`: `devlab_portal`, `devlab_ai_studio`, `fin_ai`, `quant_ai`) with safe Prisma migration guards and staging/prod branch isolation.
3. **Semantic Platform CSS & Design Tokens:** Zero utility-class soup in JSX; all UI components use W3C Cascade Layers (`@layer dl-*`) and `@yuva-devlab/tokens`.
4. **Trunk-Based CI/CD & Manual Prod Promotion:** All repos target `main` via reusable workflows (`yuvadevlab/.github`) with automatic staging deploys and manual `workflow_dispatch` production promotions.
