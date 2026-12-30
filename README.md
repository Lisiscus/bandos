# BandOS

BandOS is a mobile-first management and communication platform for a small music band. It brings merchandise inventory, sales, website content and professional communications together in a single system, with an optional, permission-aware assistant for staff.

The project is also an individual master's final project focused on **AI-assisted software engineering**: using AI throughout the development lifecycle while retaining human control over requirements, architecture, implementation, testing and security.

> **Development status:** repository preparation (PREP-001). The architecture and functional requirements have been documented; the application bootstrap and its acceptance checks are pending. The features and technology choices described below are targets, not claims of a working or production-ready system.

## Product scope

| Area | Planned capabilities |
| --- | --- |
| Identity | Individual staff accounts, administrator and manager roles, granular authorization and audit trails. |
| Inventory | Products, size/variant-level stock, SKU, price, weight, audited stock movements and a single logical warehouse. |
| Sales | Cash sales at concerts or independently of events; a future online store with guest checkout, EUR pricing, 15-minute stock reservations and weight-based EU shipping. |
| Returns | Full and partial returns, policy-based refunds and product or size exchanges. |
| CMS | A block-based editor for public website content, draft and published revisions, and controlled publication. |
| Public website | An Astro frontend, news, discography with ordered tracks, authorized audio previews, Spotify and Apple Music links, and SEO migration safeguards. |
| Communications | Professional contact management and individual or list-based email communication. |
| Assistant | Text and, in a later increment, voice requests for authorized information and narrowly scoped actions. Core workflows remain available without AI. |

The main staff workflows must be usable from mobile devices. Online payments, production mailing and real customer data are outside the initial demonstration scope.

## Roadmap

The first personal demonstration target is **30 January 2027** (R0.1). This is an incremental milestone, not the complete product or a commercial launch.

| Release | Planned scope |
| --- | --- |
| R0.1 | Reproducible bootstrap, identity and access control, catalog and inventory, cash sales, a small block CMS, the Astro public website and discography, a restricted text assistant, tests and a demonstrable vertical slice. |
| R0.2 | Online store, order fulfillment, stock reservations, weight-based shipping and returns/refunds/exchanges; payment integration in sandbox only until production prerequisites are met. |
| R0.2+ | Voice input and additional assistant actions, subject to authorization, confirmation and security validation. |
| R0.3 | Professional contacts, lists and controlled email communication. |
| R1.0 | Production readiness, operational recovery, SEO migration and approved launch. |

R0.1 prioritizes a safe read-only assistant. Draft-writing actions are optional within the first milestone and must remain disabled unless their authorization and confirmation controls pass verification. Scope may be reduced to preserve architecture, correctness and security.

Track progress in [GitHub Projects](https://github.com/users/Lisiscus/projects/1/views/1?system_template=kanban), [Issues](https://github.com/Lisiscus/bandos/issues) and [Milestones](https://github.com/Lisiscus/bandos/milestones). The next implementation specification is [SPEC-001 — Project Bootstrap](https://github.com/Lisiscus/bandos/issues/2).

## Architecture

BandOS is designed as a **modular monolith** with two frontend applications and shared transport contracts. Business capabilities are expressed as modules, not as independent microservices.

```mermaid
flowchart LR
    Visitor[Public visitor] --> Web[Astro website]
    Staff[Authorized staff] --> Admin[React dashboard]
    Web -->|Public API| API[Modular Express API]
    Admin -->|Authenticated API| API
    API --> DB[(PostgreSQL)]
    API -.->|Restricted adapters| Services[Optional external providers]
```

This is the proposed logical architecture; it does not describe an already deployed environment.

- **SOLID and Clean Architecture:** domain and application layers own business rules and use cases. Infrastructure and presentation depend inward through narrow ports and adapters.
- **Screaming Architecture:** features and modules are named after business capabilities such as inventory, sales, content and identity. Cross-module collaboration uses explicit contracts.
- **Server-side authority:** inventory consistency, financial calculations and authorization are enforced in the backend, not in frontend components or model outputs.
- **Shared contracts:** clients consume validated DTOs and API schemas, not domain entities or ORM models.
- **Public/private separation:** the public website consumes published content; the administrative interface and its API require independent authorization. The assistant reuses permitted application use cases and never gains direct database, shell or unrestricted network access.

## Technology baseline

The following stack is the approved bootstrap baseline recorded in [G0-BOOT-001](docs/architecture/G0-Bootstrap-Approval.md). Exact compatible versions will be verified and pinned during SPEC-001. This approval does not close full G0 or authorize authentication, inventory, commerce or other implementation specifications.

| Layer | Planned technology |
| --- | --- |
| Runtime and workspace | Node.js (26.15.1 bootstrap target), npm Workspaces, strict TypeScript and ESM |
| Public frontend | Astro SSR with React islands, Tailwind CSS |
| Dashboard | React, Vite, Tailwind CSS |
| API | Express 5 and TypeScript |
| Database | PostgreSQL, Prisma (compatibility to verify) |
| Contracts | Zod and OpenAPI 3.1 |
| Authentication | Better Auth candidate; identity and MFA validation required |
| Automated testing | Vitest, Supertest, Playwright and isolated PostgreSQL integration tests |
| Local infrastructure | Docker Compose |
| CI/CD | GitHub Actions |
| External services | AI/STT, object storage, email and payment providers behind application ports; providers not yet selected |

Hosting and production deployment decisions remain open. No external service subscription is required by this README.

## Repository structure

```text
bandos/
├── apps/
│   ├── web/                # Public Astro application
│   ├── admin/              # React management dashboard
│   └── api/                # Modular backend and use cases
├── packages/
│   └── contracts/          # Shared API contracts and DTOs
├── docs/                   # Requirements, architecture, specifications and AI evidence
├── infra/                  # Local infrastructure and deployment configuration
├── .github/
│   └── workflows/          # Planned CI/CD workflows
├── .env.example            # Environment variable contract (pending bootstrap)
├── .gitignore
├── AGENTS.md               # Repository-wide engineering and agent instructions
├── package.json            # Root workspace configuration
└── README.md
```

The directory layout is the current structural baseline. Workspace manifests, source files, workflow definitions and a root lockfile will be added through approved specifications. Repository-wide Copilot instructions belong at `.github/copilot-instructions.md`.

## Getting started

### Prerequisites

- Git and a terminal (Windows PowerShell or a Linux shell).
- Node.js and npm; the runtime target will be confirmed through the bootstrap compatibility check.
- Docker with Docker Compose for the planned local PostgreSQL environment.

### Clone and inspect the repository

```bash
git clone https://github.com/Lisiscus/bandos.git
cd bandos
git status
node --version
npm --version
docker --version
docker compose version
```

On Windows PowerShell, use `npm.cmd` instead of `npm` if script execution policy blocks the npm PowerShell shim. A missing Docker installation must be resolved before running the relevant database acceptance checks.

### Bootstrap pending

The application cannot yet be started from a clean checkout. SPEC-001 will establish and verify workspace manifests, the single root `package-lock.json`, dependency installation, local database configuration, the environment variable contract and reproducible development commands.

The root scripts for development, linting, type checking, testing and building, as well as `npm ci` and the CI pipeline, will be documented here once they exist and have been verified. Do not execute undocumented scripts or supply production secrets to local development.

## Documentation and working agreements

Read [AGENTS.md](AGENTS.md) before making changes and consult the [project documentation](docs/) for the latest requirements (ARD), functional design, architecture (SAD), decisions (ADRs), domain model and ERD, DevSecOps review, delivery plan and approved specifications. These are maintained with their approval status and version history; some supporting documents are still being organized during PREP-001.

### Spec-Driven Development (SDD)

1. Select the corresponding GitHub Issue and read the applicable requirements and architecture decisions.
2. Define scope, acceptance criteria, invariants, dependencies and security gates in an approved specification.
3. Plan small implementation increments and review the plan before changing behavior.
4. Implement only the approved scope using TDD, then validate, review and update affected documentation.
5. Close the task only when its required checks and acceptance criteria are satisfied.

### Mandatory Test-Driven Development (TDD)

All new or changed executable behavior, including bug fixes, must follow Red–Green–Refactor: write and run a test that fails for the expected reason, implement the smallest correct change, refactor and rerun checks. Configuration and infrastructure changes require predefined reproducible acceptance checks; documentation-only changes require consistency and link review.

The planned quality strategy includes unit, API/database integration, contract, component, end-to-end and negative security tests. Concurrency and transactional behavior require tests against isolated PostgreSQL. No unrun test or quality gate may be reported as passed.

### AI-assisted development

AI tools support requirements analysis, specification writing, implementation, test design, review and documentation. Record meaningful AI contributions, decisions, rejected suggestions, verification evidence and limitations without publishing private information. Human review remains mandatory for material decisions and specification approval. AI-generated code must meet the same quality and security requirements as human-authored code.

Keep changes small, use Conventional Commits and preserve existing user-authored work. Consult the working rules in `AGENTS.md` before committing or deploying.

## Security and public repository policy

The repository is public during academic development and evaluation. This does **not** make the dashboard, database, staging environment or operational data public.

- Use synthetic users, orders, stock and contact records for development, tests and demonstrations.
- Never commit secrets, credentials, real customer/contact information, private band assets, backups, raw prompts or sensitive logs.
- Plan least-privilege CI, reviewed dependency and action versions, secret scanning and dependency security checks.
- Enforce deny-by-default authorization, validated inputs, secure session handling and appropriate request limits.
- Keep assistant tools allowlisted and bound to the current actor, with reauthorization and explicit confirmation for permitted effects. No AI-driven design, permission, payment or refund changes.
- Use only original or authorized media. Real payments, production mailing and public staging exposure require separate approval and relevant security gates.
- Verify URL mappings, canonical tags, redirects, indexing controls and rollback readiness before replacing the current public website. SEO rankings are not guaranteed.

Security controls are requirements until supported by verified implementation and test evidence. Do not treat the repository as production-ready. Never include secret values or personal data in public issue reports.

## Author and project context

Developed by Isaac Berraco ([GitHub: Lisiscus](https://github.com/Lisiscus)) as an individual master's final project and a practical tool for a music band.
