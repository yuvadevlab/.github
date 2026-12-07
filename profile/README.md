# Yuva DevLab — AI Engineering & Control Plane Ecosystem

An enterprise-grade, multi-application AI engineering ecosystem built around a centralized **RS256 OIDC Identity Authority (`devlab-portal`)**, a unified **Multi-Provider AI Gateway & Cost Ledger (`devlab-ai-studio`)**, an **Agentic Financial Intelligence Platform (`fin-ai`)**, and a shared **Design System & Auth SDK Foundation (`devlab-shared`)**.

> **Contact & Collaborations:** [yuva.devlab@gmail.com](mailto:yuva.devlab@gmail.com)

---

## Deployed Ecosystem Fleet

| Repository | Role | Local Ports | Live Dev / Prod Web | Docs & Dual-Lens Specs |
| :--- | :--- | :--- | :--- | :--- |
| **[`devlab-portal`](https://github.com/yuvadevlab/devlab-portal)** | Central RS256 OIDC/JWKS IdP, Tenant RBAC, App Registry & M2M API Keys | Web `:3000` · API `:4000` | [Dev](https://portal-dev-yuvadevlab.vercel.app) · [Prod](https://portal-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/devlab-portal/blob/dev/docs/architecture.md) · [Features](https://github.com/yuvadevlab/devlab-portal/blob/dev/docs/features/README.md) |
| **[`devlab-ai-studio`](https://github.com/yuvadevlab/devlab-ai-studio)** | Unified AI Gateway, Multi-Provider Router, Versioned Agent Profiles & Cost Telemetry | Web `:3002` · API `:4002` · GW `:8002` | [Dev](https://ai-studio-dev-yuvadevlab.vercel.app) · [Prod](https://ai-studio-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/devlab-ai-studio/blob/dev/docs/architecture.md) · [Features](https://github.com/yuvadevlab/devlab-ai-studio/blob/dev/docs/features/README.md) |
| **[`fin-ai`](https://github.com/yuvadevlab/fin-ai)** | AI Financial Intelligence, Ledger, Budgets, Goals, Investments & MCP Advisor | Web `:3001` · API `:4001` | [Dev](https://fin-ai-dev-yuvadevlab.vercel.app) · [Prod](https://fin-ai-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/fin-ai/blob/dev/docs/architecture.md) · [Features](https://github.com/yuvadevlab/fin-ai/blob/dev/docs/features/README.md) |
| **[`devlab-shared`](https://github.com/yuvadevlab/devlab-shared)** | `@yuva-devlab/*` Packages (`auth-client`, `auth-server`, `devlab-auth` Py, `ui`, `tokens`, `cli`) | UI Docs `:3030` · Storybook `:6005` | [UI Docs](https://ui-docs-yuvadevlab.vercel.app) · [Storybook](https://ui-storybook-yuvadevlab.vercel.app) | [Architecture](https://github.com/yuvadevlab/devlab-shared/blob/dev/docs/architecture.md) · [Deployment](https://github.com/yuvadevlab/devlab-shared/blob/dev/docs/deployment.md) |
| **[`.github`](https://github.com/yuvadevlab/.github)** | Organization Profile, Reusable CI/CD Workflows & Governance Templates | CI/CD Engine | — | [Org README](https://github.com/yuvadevlab/.github/blob/main/README.md) · [Security](https://github.com/yuvadevlab/.github/blob/main/SECURITY.md) |

---

## System Architecture

```mermaid
graph LR
    User["End Users & Operators"] -->|HTTPS| PortalWeb["Portal Web (:3000)"]
    User -->|HTTPS| FinWeb["FinAI Web (:3001)"]
    User -->|HTTPS| StudioWeb["AI Studio Web (:3002)"]

    PortalWeb --> PortalAPI["Portal API (:4000)<br/>RS256 JWKS + RBAC"]
    FinWeb --> FinAPI["FinAI API (:4001)"]
    StudioWeb --> StudioAPI["AI Studio API (:4002)"]

    FinAPI -.->|Verify RS256 JWKS| PortalAPI
    StudioAPI -.->|Verify RS256 JWKS| PortalAPI
    FinAPI -->|SSE Inference + Tool Calls| StudioGW["AI Studio Gateway (:8002)"]
    StudioGW -->|Resolve Profile & Keys| StudioAPI
    StudioGW -->|Async Telemetry Ingest| StudioAPI
```

---

## Core Engineering Principles

1. **Asymmetric Zero-Trust Identity:** `devlab-portal` signs RS256 JWTs backed by GCP Secret Manager (`JWT_PRIVATE_KEY`) and Upstash Redis (`devlab-redis`). Downstream services verify tokens offline via `/.well-known/jwks.json` using `@yuva-devlab/auth-client` and `@yuva-devlab/auth-server`.
2. **Semantic Platform CSS & Design Tokens:** Zero utility-class soup in JSX; all UI components use W3C Cascade Layers (`@layer dl-*`) and `@yuva-devlab/tokens`.
3. **Strict Modularity & Type Safety:** Shared packages stay under 250 lines per file, avoid raw string unions in favor of `enum`s/`as const`, and centralize UI copy and route/query keys.
4. **Dual-Lens Documentation (`g3doc` + UX):** Every deployed app maintains `docs/architecture.md`, `docs/deployment.md`, and `docs/features/` covering both **User Perspective (UX)** and **Technical Perspective (End-to-End Trace)**.
