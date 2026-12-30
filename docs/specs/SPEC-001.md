# SPEC-001 — Project Bootstrap

**Version:** 0.1
**Date:** 2026-12-30
**Status:** Draft for explicit owner approval — implementation not started
**Tracking:** [BOOT-001 / Issue #2](https://github.com/Lisiscus/bandos/issues/2)
**Predecessor:** PREP-001 / Issue #1; local preparation commit reported as `e9cdbf904134612eca5edb815ab3532cfd213bdd`
**Architecture approval:** G0-BOOT-001 (bootstrap baseline only)
**Target:** R0.1 January demonstration, 16-hour initial implementation timebox (estimate, not guarantee)

## 1. Purpose

Establish a minimal, reproducible and secure-by-default monorepo foundation that runs the public Astro website, React management dashboard and Express API locally, verifies a real PostgreSQL connection, and provides automated checks for future vertical features. A new developer or academic evaluator should be able to clone the committed repository, follow documented commands and verify the same baseline without production credentials or external paid services.

This specification implements infrastructure and operational scaffolding only. It must not be used to claim that business features, authorization or production security gates are complete.

## 2. Inputs and preconditions

- Review the current repository documents: [ARD](../requirements/ARD.md), [functional design](../requirements/functional-design.md), [SAD](../architecture/SAD.md), [ADR](../architecture/ADR.md), [domain model](../architecture/domain-model.md), [DevSecOps audit](../security/devsecops-audit.md), [delivery plan](../planning/delivery-plan.md), [AGENTS.md](../../AGENTS.md) and [.github/copilot-instructions.md](../../.github/copilot-instructions.md).
- Read [G0-BOOT-001](../architecture/G0-Bootstrap-Approval.md) and reconcile any material conflict before implementation. This specification becomes active only upon explicit owner approval.
- Confirm PREP-001 changes and their reviewed commit are available in the branch being developed. Last reported state: local commit created, not pushed; public evaluation access must be verified before closing PREP-001 remotely.
- Record baseline tool versions and worktree state. Reported targets: Node.js 26.15.1, npm 12.2.3; Git, Docker and Docker Compose installed (Docker daemon reportedly reachable). Recheck locally and in CI rather than assuming compatibility.
- Define the acceptance checks and their expected failure conditions before implementation. No production secrets, accounts, assets or personal data are needed.

## 3. Scope

### In scope

- npm Workspaces, package manifests, one root lockfile, runtime/package-manager pinning and root commands.
- TypeScript strict/ESM configuration; minimal Astro SSR (Node adapter), React + Vite dashboard and Express 5 API; Tailwind CSS in the frontends.
- Shared Zod/OpenAPI 3.1 transport contract package with a small technical API contract.
- Modular Clean Architecture skeleton only where needed for the technical health check; composition and import boundaries.
- Docker Compose PostgreSQL, Prisma compatibility check and infrastructure-only connection adapter; isolated test database and a repeatable migration workflow with no speculative business entities.
- Explicit environment contract, safe configuration validation, separate public/admin origins, local process startup, liveness/readiness and error responses.
- Vitest, Supertest, Playwright and real PostgreSQL integration checks; lint, format check, typecheck, build and import rules.
- GitHub Actions verification pipeline, dependency and secret review, SAST baseline, least-privilege permissions and reviewed immutable action references.
- README setup instructions and sanitized AI/verification evidence.

### Out of scope

- Account registration, login, sessions, MFA, roles or authorization implementation (AUTH-001); Better Auth remains a candidate for its own spike.
- Catalog, inventory, sales, orders, stock reservations, payments, shipping, returns, CRM, mailing, CMS, discography, assistant, voice, social integrations and business data model migrations.
- Production hosting, deployment workflows or public staging exposure, production TLS/domain changes, commercial activity, real customer/contact data and SEO cutover.
- Worker/queue/broker, outbox, feature-complete observability, backups for production, PWA/offline workflows and speculative shared abstractions.
- Full G0/G1 approval or certification. Production-grade identity, permissions, backup/restore and other applicable gates remain for later specifications.

Do not create all ERD tables, placeholder business routes, dummy successful operations, or packages with no actual consumer. Use minimal technical screens and checks only.

## 4. Technical design

### 4.1 Workspace and dependency baseline

```text
apps/web/              Astro + Node adapter, React islands, Tailwind CSS
apps/admin/            React + Vite, Tailwind CSS
apps/api/              Express 5 + TypeScript/ESM, Prisma infrastructure adapter
packages/contracts/    Zod DTO schemas, OpenAPI 3.1 technical contract
infra/                 Docker Compose and local infrastructure instructions
.github/workflows/     Continuous integration
```

The root npm package must remain `private: true`. Use npm only and one committed root `package-lock.json`. Add the four required workspace manifests with stable names and explicit local dependencies; use a single root installation. Compile/typecheck and consume shared contracts through their public exports (no source deep imports). Pin the Node/npm target and record how developers and CI reproduce it; use supported stable dependency versions, not `latest` tags or unreviewed prereleases. Verify peer dependencies, ESM interoperation, Prisma runtime/client generation (as applicable), actual SSR build and Playwright browser installation. Do not use `--force` or `--legacy-peer-deps` to hide incompatibility. If the approved runtime or major technology is incompatible, stop, record the reproduction and propose an ADR amendment; do not silently change the stack.

### 4.2 Dependency boundaries

Business modules will be named by capability as they are introduced. A minimal technical health use case/port and external Prisma adapter are sufficient to demonstrate dependency inversion; do not manufacture a domain aggregate for infrastructure status. Express maps requests to application/technical health behavior; composition wires dependencies. The pure domain/application code must not import Express, Prisma, frontend frameworks or external provider SDKs. Web/admin may import shared transport contracts, not server internals or generated database models. Add a check that rejects at least one deliberately invalid boundary import in a controlled fixture and accepts a valid one; never commit broken source to simulate evidence.

### 4.3 Local topology and network boundaries

- Run Node applications locally with a Docker Compose PostgreSQL service, pin a reviewed supported PostgreSQL image version (prefer immutable digest after verification; record the actual choice).
- Bind the database to loopback only when host Node processes require access; do not publish it on all interfaces. Use non-production, local-only credentials, generated or explicitly synthetic in ignored local configuration. Prefer separate runtime and migration roles with least privilege; document observed privileges and isolate test/migration permissions from runtime.
- Use distinct web and admin origins; document actual local hostnames/ports and proxy routing. For end-to-end checks use the appropriate origin or proxy; do not rely on ports alone to isolate future administrative cookies. Neither API server nor development servers should be exposed to the Internet/LAN by default.
- No public admin routes or business functionality in this cut. Restrict CORS to explicitly configured origins if required, never a permissive wildcard with credentials. Same-origin proxying does not replace future authorization.

### 4.4 Environment contract

The following names are the initial contract; finalize the exact port values and optional settings during the approved implementation plan. Keep server secrets separate from frontend-visible settings. Document required versus optional variables, consumer, type and safe defaults. Add no provider key or auth secret until its consuming feature exists.

| Variable | Consumer | Rule |
| --- | --- | --- |
| `NODE_ENV` | Node processes | Validate supported environment names; separate development, test and production behavior. |
| `DATABASE_URL` | API | Required when connecting to DB; never browser-visible, never logged. Runtime connection only. |
| `MIGRATION_DATABASE_URL` | Migration tooling | Separate privileged local/CI migration connection if required by selected Prisma setup. Never used by web/admin or API runtime. |
| `TEST_DATABASE_URL` | Integration test setup | Required for real DB tests; explicit isolated test DB; reject matching runtime/prod DB and fail closed before destructive actions. |
| `PUBLIC_ORIGIN` | API / web configuration | Explicit valid local public origin for this cut. |
| `ADMIN_ORIGIN` | API / admin configuration | Explicit distinct allowed admin origin for this cut. |
| `INTERNAL_API_URL` | Astro server | Local/internal API URL; not passed through client bundles. |
| `API_PORT` | API | Valid documented local port; default proposed in implementation plan. |

Use `.env.example` with names, comments and non-secret placeholders only. Actual `.env` files remain ignored and are never committed. If Compose needs additional DB initialization variables, document them and keep sensitive values in ignored local configuration. Fail startup on missing or invalid required configuration with a safe error, not a stack trace containing credentials. Do not assume framework-specific env-loading behavior: explicitly test it. Future auth/AI flags and credentials are deferred.

### 4.5 Technical HTTP contract

The existing SAD distinguishes liveness from readiness; implement only the following non-business endpoints. Validate response DTOs using the shared contract and document them in OpenAPI 3.1. Use JSON and `Cache-Control: no-store`; no configuration, connection string, host, stack trace, private state or dependency internals in response bodies.

| Endpoint | Condition | HTTP | Body (proposed exact contract) |
| --- | --- | --- | --- |
| `GET /health` | Process responding, regardless of DB status | 200 | `{"status":"ok"}` |
| `GET /ready` | Required local DB is reachable and minimal check succeeds | 200 | `{"status":"ready"}` |
| `GET /ready` | DB unavailable or check fails/times out | 503 | `{"status":"not_ready"}` |

Use a bounded, configurable readiness timeout and avoid blocking indefinitely. An unknown route must return 404 (not a fake success); unhandled errors return sanitized structured responses. Log minimal redacted diagnostics without exposing secret values. For automated tests use a deterministic fake for the health application behavior, Supertest for HTTP contracts and real PostgreSQL for readiness. Failure-path integration should use an invalid/unavailable isolated test endpoint or controlled local DB outage; restore the service and verify readiness recovers. No destructive changes to a real DB.

### 4.6 Database initialization and migration

Validate PostgreSQL and Prisma version compatibility, client/config generation and connectivity using a real disposable database. Use a minimal schema/configuration required by the selected supported Prisma version; do not introduce dummy business entities or generate identity/inventory tables. Establish and document version-controlled migrations as business modules introduce schema. If Prisma supports an empty migration history, demonstrate the documented initialization/migration command succeeds for an empty database (and reruns safely), or use an explicit baseline migration only if required and justified. Do not fabricate a migration or schema diff merely to demonstrate a command. Validate isolation, runtime/migration credentials and absence of destructive unapproved operations. Later modules own their own migrations.

### 4.7 Minimal frontends

Public web: render a semantic Astro page on the server with a small visible status or technical placeholder, verify Node-SSR production build/start and at least one meaningful non-business React island interaction if needed to demonstrate integration. Dashboard: render a React/Vite shell with a clear "development bootstrap — no authenticated functionality" message and a simple API readiness status with loading, success and failure states. Both use responsive semantic layouts; no fake band content, customer data or apparent operational administration. Demonstrate Tailwind build output and mobile viewport usability. Web/admin must not connect directly to PostgreSQL. No private routes, browser secrets, tokens or localStorage persistence.

### 4.8 Root command contract

Implement and document the following root npm scripts. Each must run actual work, propagate failures and not silently skip required workspace checks. Use names consistent across README and CI; a justified variant requires an explicit spec amendment before implementation.

| Command | Required behavior |
| --- | --- |
| `npm ci` | Reproduce install from the single root lockfile and fail if manifests and lockfile diverge. |
| `npm run dev` | Start the three local applications together (or via documented root orchestration), with clear errors and clean shutdown. Database started separately via documented Compose command. |
| `npm run lint` | Lint applicable source and enforce import/dependency boundaries. |
| `npm run format:check` | Check formatting without modifying files. |
| `npm run typecheck` | Validate strict TypeScript and Astro types across relevant workspaces. |
| `npm run test` | Run meaningful deterministic unit/component/contract checks and applicable fast HTTP tests. |
| `npm run test:integration` | Run real isolated PostgreSQL integration and HTTP readiness checks; fail if required DB is unavailable. |
| `npm run test:e2e` | Run Playwright smoke tests against the local apps, including mobile viewport and failure feedback as specified. |
| `npm run build` | Build all three applications and shared contract package as needed; verify the Astro SSR output and backend startup. |

Document Compose start/stop, database initialization/migration command, separate test DB setup and individual workspace commands where useful. Support Windows PowerShell (`npm.cmd` where the shim is blocked) and CI Linux; avoid POSIX-only root scripts unless documented and a compatible equivalent exists. Do not use destructive reset commands as normal setup.

### 4.9 CI and public-source protection

Create a verification-only workflow for reviewed pushes and pull requests. In CI: checkout, use approved Node/npm and `npm ci`, start isolated PostgreSQL and test environment, run formatting/lint/typecheck/import checks, unit/contract/API/integration tests, builds and Playwright smoke checks, and scan for secrets, dependencies and applicable static security issues. Use pinned reviewed immutable action references, minimal token permissions (`contents: read` unless explicitly justified otherwise), scoped test-only configuration and no production environment or credentials. Do not use `pull_request_target` to run untrusted code with elevated privileges. Prefer free local/CI tools, not paid features; record tools and versions rather than assuming advanced repository features are available. Fail on detected secrets and applicable unresolved high/critical risks; any allowed dependency exception requires explicit documented human review, owner, mitigation and expiry. Treat scan availability/failure honestly. Do not publish sensitive logs or artifacts. Continuous deployment, branch protection configuration and production approvals are outside this specification.

## 5. Acceptance criteria and traceability

Every criterion is mandatory unless the owner explicitly approves a revised specification. Evidence references must point to real outputs, test names or a sanitized CI run. Initial status for all criteria: **Not verified**.

| ID | Acceptance criterion and evidence | Traceability |
| --- | --- | --- |
| AC-01 | Clean checkout after commit; Node/npm target recorded and compatible; `npm ci` succeeds twice from committed single root lockfile without manifest/lockfile mutation; no nested lockfiles or unintended package publication. | ADR-004/006/011, NFR-DEV-002 |
| AC-02 | Four workspace manifests are recognized; contracts can be imported via public exports by intended apps; strict TS/ESM, lint, formatting and typecheck run with no failures. | ADR-001/004/006, NFR-ARCH-001/003 |
| AC-03 | Controlled boundary fixture verifies forbidden inward-layer or frontend-to-backend import fails, valid import passes; no speculative business modules or direct ORM imports in clients. | ADR-001, NFR-ARCH-001/002 |
| AC-04 | Docker Compose configuration validates; pinned PostgreSQL starts, health becomes ready, runtime/migration/test isolation verified; no DB binding to public interface. | ADR-005/011, SEC-16/18 |
| AC-05 | Prisma supported version/config/client tested against isolated PostgreSQL; documented clean initialization/migration path runs and reruns safely; no tables for future business specs; test setup rejects runtime/prod DB target. | ADR-005, NFR-OPS-001 |
| AC-06 | Example environment contract documented; missing/invalid required configuration produces safe startup failure; synthetic credentials stay ignored/no values in logs/client outputs. Verify distinct local origins and allowed-origin behavior where enabled. | SEC-16, NFR-SEC-002/003 |
| AC-07 | Supertest and contract tests verify exact health/readiness HTTP status, safe response, no-store, 404/500 behavior; real DB test proves 200 ready and 503 on unavailable DB while process health remains 200, then recovers. | SAD health/readiness, SEC-19, NFR-ARCH-003 |
| AC-08 | Astro SSR page built and served by Node adapter; React island integration demonstrated; admin SPA builds and displays readiness/loading/failure states; one mobile viewport smoke test per frontend passes. Neither UI implies authenticated operational features. | ADR-002/003, NFR-UX-001 |
| AC-09 | Documented root dev command runs three applications with clean shutdown; every mandatory root command runs real checks and returns nonzero on genuine failure; all three production builds pass. | ADR-011, NFR-OPS-001 |
| AC-10 | Vitest/Supertest tests and Playwright smoke checks pass; real DB integration is not mocked or silently skipped; TDD Red–Green–Refactor evidence exists for config validation, technical health/readiness and UI behavior; infrastructure checks recorded before/after where possible. | ADR-013, NFR-DEV-001 |
| AC-11 | CI push/PR workflow runs clean install, quality gates, isolated DB integration, build, browser smoke and security scans with least privilege; workflow uses reviewed pins and no production credentials. Actual CI green result verified after authorized push, otherwise criterion remains pending. | SEC-16/17, NFR-OPS-001/DEV-002 |
| AC-12 | Dependency/secret/SAST review is recorded; built frontend bundles and tracked files contain no synthetic canary secret or configured sensitive values; no unresolved applicable high/critical risks without explicit reviewed mitigation. No real data or external services. | SEC-16/17, NFR-DEV-002 |
| AC-13 | README accurately documents Windows/Linux prerequisites, setup, environment, Compose, migrations, isolated testing, scripts and known limitations; diagrams/docs links work; no unverified completion claims. AI log records decisions, tests, rejected suggestions and limitations. | ADR-011/013, NFR-DEV-001/002 |
| AC-14 | Human review verifies approved scope, actual checks, sanitized diff and clean state; all required criteria satisfied before issue closure. Document compatibility decisions and deferred AUTH/INV/other scope. | AGENTS.md Definition of Done, G0-BOOT-001 |

## 6. Implementation tasks and initial time budget

Use the existing GitHub Issue #2 and the task IDs below; do not create duplicate tickets unless the owner asks. Timeboxes total 16 hours and may be re-estimated after the compatibility spike. If the timebox is exceeded, report blockers or revise the plan; never remove a mandatory quality gate merely to finish on time.

| Task | Work | Estimate | Criteria |
| --- | --- | ---: | --- |
| BOOT-001.1 | Read docs, verify worktree and tools, define checks, spike runtime/package compatibility, workspace manifests and lockfile. | 3 h | AC-01/02 |
| BOOT-001.2 | Minimal API and frontends, strict TS/ESM, Tailwind, shared contracts, import checks. | 3 h | AC-02/03/07/08 |
| BOOT-001.3 | Compose PostgreSQL, Prisma config, isolated DB and env contract; migration readiness. | 3 h | AC-04/05/06 |
| BOOT-001.4 | TDD technical behavior, integration and Playwright smoke coverage, root commands/build checks. Start tests before each implementation increment, not after it. | 3 h | AC-07/08/09/10 |
| BOOT-001.5 | Verification CI, secret/dependency/static checks, safe actions and artifact review. | 2 h | AC-11/12 |
| BOOT-001.6 | README, AI development evidence, fresh setup rehearsal and human review. | 2 h | AC-13/14 |

Dependencies: 1 before 2/3; 2 and 3 supply 4; 4 before full CI; documentation and security checks evolve throughout. The task grouping does not override TDD order. Any necessary additional abstraction, library or architecture change must be justified and approved.

## 7. Verification evidence and change control

- Before each increment, note criterion, test/check, expected outcome and risk. For executable behavior run Red for the intended missing/incorrect behavior, implement minimal Green, refactor and rerun. Document infrastructure/config checks before/after and documentation link consistency instead of artificial Red tests.
- Record actual commands, exit status, representative sanitized output and test IDs, dependency/version decisions, important AI prompts or summarized suggestions, rejected proposals, human review and unresolved limitations in `docs/ai-development/`. Do not publish raw sensitive prompts or secrets. Do not claim independent review when self-reviewing.
- A clean local run is not evidence of a CI result. A failed/missing mandatory check blocks closure; do not turn off tests, lower security protections, use force installs or fabricate outputs to pass.
- Keep short-lived reviewed branches, preserve existing user modifications, avoid unrelated refactors, and request approval before commit/push/deploy as defined in AGENTS.md. Do not rewrite history. A reviewable local commit and verified CI on an authorized push are required for completion.
- The approved scope must be versioned. If a necessary choice exceeds this spec (e.g. runtime incompatible, new external service, incompatible dependency major, altered security boundary), report evidence and propose a revised specification/ADR for explicit approval. Do not treat a provisional selection as verified compatibility.

## 8. Definition of Done and handoff

SPEC-001 is done when AC-01 through AC-14 are verified, relevant mandatory TDD/acceptance evidence exists, repository/CI security checks pass, the README enables repeatable local bootstrap, the owner reviews the implementation, and the task is updated in GitHub. All actual commands, tests and remaining limitations are reported. No real commerce, identity, inventory, assistant or deployment capability is implied. AUTH-001 is the next vertical specification; INV-001 follows under its own requirements and tests.

**Approval:** pending explicit owner approval of this version. Record the date and reviewed revision before implementing. The separate owner approval of the stack does not itself approve every new technical detail or acceptance criterion in this draft.
