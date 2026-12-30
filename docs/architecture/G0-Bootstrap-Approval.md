# BandOS — G0 Bootstrap Architecture Approval

**Record:** G0-BOOT-001  
**Date:** 2026-12-30  
**Status:** Bootstrap technology baseline approved by project owner; full G0 design gate remains open  
**Related issues:** [PREP-001 #1](https://github.com/Lisiscus/bandos/issues/1), [BOOT-001 #2](https://github.com/Lisiscus/bandos/issues/2)  
**Source documents:** ARD v0.4, SAD v0.2, ADR v0.2, functional design v0.4, DevSecOps audit v0.1, January delivery plan v0.2, AGENTS.md v0.1 (use their current repository revisions).

## 1. Decision and evidence

The project owner explicitly accepted the proposed technology stack on 2026-12-30 ("Aceptamos el stack"). This approves the baseline required to prepare and, after separate specification approval, implement SPEC-001. It does not certify compatibility, implementation, security, deployment readiness or completion of all G0 conditions.

PREP-001 local verification was reported by the developer through an AI-assisted review. The reported clean local commit is `e9cdbf904134612eca5edb815ab3532cfd213bdd` (`chore: complete repository preparation`). At the time of the report the branch was one commit ahead of `origin/main` and no push had occurred. The reported environment is Node.js 26.15.1, npm 12.2.3, Git 2.56.1.windows.2, Docker 29.10.2 (daemon reachable) and Docker Compose 5.8.1. These are reported observations, not independently reproduced checks. The review reported no missing relative Markdown links, no matching credential/secret patterns and a valid ERD PDF. A pattern scan does not prove that the repository contains no sensitive information.

## 2. Accepted baseline and ADR reconciliation

| ADR | Approval for bootstrap | Remaining validation / boundary |
| --- | --- | --- |
| ADR-001 | Accepted: modular monolith; SOLID, Clean Architecture, domain-first/Screaming Architecture. | Enforce actual dependency boundaries in code. |
| ADR-002 | Accepted: Astro SSR, Node adapter, React islands where interactivity is needed. | Confirm compatible versions and production build; actual CMS, shop and SEO later. |
| ADR-003 | Accepted: React + Vite dashboard, responsive approach. | Exact libraries, accessibility and workflows as specified later. |
| ADR-004 | Accepted: Express 5, strict TypeScript/ESM, REST, Zod/OpenAPI 3.1; Node.js 26.15.1 and npm 12.2.3 are bootstrap targets. | Validate actual runtime and dependency compatibility; record exact versions after successful checks. |
| ADR-005 | Accepted subject to compatibility: PostgreSQL + Prisma; ORM confined to infrastructure. | Validate selected stable versions, configuration and a real isolated DB check; no business schema yet. |
| ADR-006 | Accepted: single Git repository, npm Workspaces, single root lockfile, private root npm package and public GitHub repository during academic development/evaluation. | Publish only reviewed, sanitized artifacts. Reassess visibility after evaluation. |
| ADR-007 | Not closed: identity candidate Better Auth, MFA and detailed permission matrix. | AUTH-001; identity and MFA spike, no custom authentication primitives. |
| ADR-008 | Assistant containment principles retained; provider/model/STT not approved. | AST-001/AST-002; no provider credentials or assistant implementation in bootstrap. |
| ADR-009 | Domain consistency requirements retained. Transaction details not closed by this decision. | INV/POS/shop/returns specifications; no stock or commerce schema in bootstrap. |
| ADR-010 | CMS, authorized media and SEO migration goals retained; infrastructure/provider still open. | CMS/WEB/REL-002; no live migration. |
| ADR-011 | Accepted for local development and CI: Docker Compose, GitHub Actions, portable Node applications. Tailwind CSS, Vitest, Supertest and Playwright accepted as implementation baseline. | Hosting, external services, production topology, budget, deployment and operational recovery gates remain open. |
| ADR-012 | Incremental January demo planning retained; BOOT-001 is a bounded first specification. | R0.1 target remains 2027-01-30; scope and estimates reviewed at each increment. |
| ADR-013 | Confirmed: SDD and mandatory TDD for executable behavior, reproducible acceptance checks for configuration/infra, consistency review for documentation. | Record real evidence; no bypass of required checks. |

## 3. G0 status and limitations

**Bootstrap authorization:** the approved stack and architectural boundaries are sufficient to draft SPEC-001. Implementation may start only after the owner has reviewed and approved the specification and its acceptance criteria. No further technology preference questionnaire is needed for this limited scope.

**Full G0 remains open.** Final role/permission matrix and risk acceptance; real-data categories, retention and integration policies; commercial/legal/provider decisions; production hosting and budget; actual site URL inventory and media rights; operational thresholds and final academic scope all require separate decisions or evidence at the relevant gates. Do not equate G0 bootstrap approval with G1 secure-base approval or G2–G6 readiness. No real payment, mailing, personal data processing, live provider activation, public staging or production cutover is approved here.

Historical versions cited by the documents were reported unavailable locally. Preserve that traceability limitation; do not fabricate them.

## 4. Repository documentation update

Insert this record into `docs/architecture/` and link it from the current `docs/architecture/ADR.md` and `docs/architecture/SAD.md`. Update only the decision status/approval note and relevant bootstrap scope in existing documents. Keep ADR IDs, prior history, pending decisions and source status intact. In `docs/requirements/ARD.md`, distinguish bootstrap approval from full G0 and retain all functional requirements. In `docs/planning/delivery-plan.md`, reference SPEC-001 without committing later features to it. Do not replace newer local documents with older copies.

Changes are documentation-only: check consistency and relative links; review sanitized public content; record the actual diff and verification. Commit and push only under the repository's human-approval rules. An approval record is not evidence that these edits or any tests have already been performed.
