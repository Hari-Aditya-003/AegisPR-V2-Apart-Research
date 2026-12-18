# AegisPR V2 — Complete system architecture

| Field | Value |
| --- | --- |
| Status | **Proposed for owner approval** |
| Review date | 2026-12-18 |
| Scope | Consolidated AegisPR V1 and V2 product, production foundation and research roadmap |
| Companion | [decisions.md](decisions.md) |
| Implementation | Pending explicit approval of this design |

> This repository is the proposed primary development codebase for the consolidated product. This document records the architecture proposal against the inspected V1 and V2 revisions. Its companion decision log remains pending owner approval.

## Design summary

- Develop the complete system from the V2 repository, preserving V1 history and the trusted local verification workflow.
- Keep Next.js/TypeScript for the workspace and FastAPI/Python for the control plane. Add PostgreSQL, durable review/benchmark jobs, private artifacts, OIDC identity and organization/repository access controls.
- Preserve the safe public fixture experience, model-free review, exact commit pinning, deterministic evidence and optional budgeted specialist assistance. Generalized execution and generated repair enter production through the dedicated isolated runner gate.
- Resolve the documented high-priority risks before expanding public work, tenant access, paid inference or arbitrary execution. All major decisions are pending owner approval.

## V1 and V2 capability comparison

| Capability | Original V1 | Extended V2 workspace |
| --- | --- | --- |
| General model-generated tests | Implemented on trusted private Docker host with bounded test and refinement workflow | Inherited private V1 profile; public V2 profile executes only curated fixtures and performs static PR review |
| Model-proposed repair | Isolated generated patch and existing/generated/build/lint checks | Curated prewritten fixture repair; generalized repair requires future independent execution gate |
| Differential evidence | Assertion/output comparisons, two confirmation reruns for output differences, advisory intent votes, bounded mutation | Repeated curated oracle, changed-file coverage, provenance and Ed25519/RFC 8785 signed receipts |
| Providers | Configurable Nemotron via Nebius, optional distinct-model intent votes | Nebius and Vultr specialist/critic routes, shared V2 ledger and explicit per-review source consent |
| GitHub integration | Public PR URL ingestion, private operator verification | Exact submitted SHAs and allowlisted static review, App HMAC/deduplication and optional neutral publisher; live installation is pending |
| Benchmark and public access | CLI, token-free controlled judge build, seeded evaluation and static evidence site | Public API-backed fixture workspace, benchmark dashboard and external manifest intake |
| Deployment | Trusted host with orchestrator Docker socket | API separate from curated fixture worker Docker authority, public safe demo, optional trusted legacy profile |

V2 is recommended as the complete-product foundation because its repository contains V1's full history and adds the evidence/workspace features. Preserve and integrate V1's generated-test, isolated repair and CLI functionality through the approved V2 execution boundary. The original V1 repository's version-specific architecture documents describe that private workflow and its maintenance gates. See [V1 feature audit](https://github.com/Hari-Aditya-003/AegisPR/blob/db06ccc090c6c977968683152635daa14f7056f1/docs/FEATURE_AUDIT.md) and [V2 release scope](docs/v2-release.md).

## Contents

1. [Repository baseline and project organization](#1-repository-baseline-and-project-organization)
2. [Product requirements and release scope](#2-product-requirements-and-release-scope)
3. [System architecture and technology stack](#3-target-system-architecture-and-boundaries)
4. [Module structure and design patterns](#4-module-structure-and-design-patterns)
5. [Data architecture and schema](#5-data-architecture-and-schema)
6. [API contracts and communication](#6-api-contracts-and-communication)
7. [Workflow orchestration and failure handling](#7-workflow-orchestration-and-failure-handling)
8. [Evidence, verification and research semantics](#8-evidence-verification-and-research-semantics)
9. [Authentication, authorization and security](#9-authentication-authorization-and-security)
10. [External services and dependencies](#10-external-services-and-dependency-contracts)
11. [Scalability, performance and reliability](#11-scalability-performance-and-reliability)
12. [Deployment architecture and CI/CD](#12-deployment-architecture-and-cicd)
13. [Testing strategy and implementation plan](#13-testing-strategies-and-implementation-plan)
14. [Architecture risks and approval](#14-architecture-review-risks-and-approval)

## 1. Repository baseline and project organization

The consolidated local workspace is organized into two independent Git checkouts with the shared architecture proposal.

| Repository | Inspected revision (main) | Purpose |
| --- | --- | --- |
| [AegisPR](https://github.com/Hari-Aditya-003/AegisPR/tree/db06ccc090c6c977968683152635daa14f7056f1) | [`db06ccc090c6c977968683152635daa14f7056f1`](https://github.com/Hari-Aditya-003/AegisPR/commit/db06ccc090c6c977968683152635daa14f7056f1) | Original V1 implementation, CLI, research evidence, trusted generated-test and repair flow |
| [AegisPR-V2-Apart-Research](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research/tree/6b41fb584f5b198ec9245b3d29b24ce462755296) | [`6b41fb584f5b198ec9245b3d29b24ce462755296`](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research/commit/6b41fb584f5b198ec9245b3d29b24ce462755296) | Proposed primary development codebase containing V1 and the extended V2 workspace |

Git confirms that the original main commit is an ancestor of V2 main. V2 adds 37 commits, with changes across 90 files. A file-by-file merge or a second application rewrite would duplicate inherited work. Develop future changes in the V2 checkout, retain V1 as the reproducibility baseline, and preserve the MIT license, baseline tag and prior-work history. Publication or a future repository rename requires a separate decision by the owner. See [prior-work disclosure](PRIOR_WORK.md).

```text
AegisPR-Complete-Project/
├── architecture.md                 # consolidated system design (this document)
├── decisions.md                    # proposed architecture decision records
├── AegisPR/                        # original Git repository, V1 reference
└── AegisPR-V2-Apart-Research/      # proposed primary codebase, independent Git repository
```

### 1.1 Implemented capabilities and required work

| Product area | Existing implementation | Required work in the proposed system |
| --- | --- | --- |
| V1 verification | GitHub ingestion, impact analysis, Nemotron hypotheses and tests, differential Docker execution, repair verification, CLI and local history | Keep trusted self-host profile working. Migrate reusable verification semantics through explicit adapters. |
| Public demo | 12 committed Python/Node fixtures, three base and three head executions, receipt, prewritten fixture repair | Durable admission, quotas, immutable revisions, public data projection and worker recovery |
| V2 PR review | Owner-only allowlisted public PRs, exact distinct SHAs, bounded changed-file retrieval, static diagnostics, SARIF and incremental fingerprints | Tenant identities, snapshot lineage, repository grants, reliable ingestion and explicit skipped-file coverage |
| AI proposals | Nebius Nemotron and Vultr MiMo with typed specialist output, source consent, independent advisory critic and SQLite spending ledger | Transactional tenant quotas, versioned model registry, scoped cache, privacy controls, measured quality and safe handling of ambiguous billing |
| GPU | CUDA lexical context ranking with CPU fallback, runtime resource display | Private service identity, bounded calls, health, provenance and measurements before capacity expansion |
| Evidence | Ed25519/RFC 8785 receipts, worker nonce and signature checks, signed review snapshots | Durable raw worker receipts, key lifecycle, immutable evidence revisions, artifact access and retention |
| GitHub App | HMAC verification, delivery deduplication, pinned source reads, optional neutral check publication | Live installation lifecycle, repository authorization, delivery recovery, correct check upsert, explicit publish permission |
| Evaluation | Seeded fixture suite, benchmark dashboard, external manifest validation | Durable benchmark jobs, licensed external cases, independent labels, baselines, ablations and confidence reporting |
| Data | SQLite WAL stores V1 and V2 JSON records, feedback, deliveries and model spend | Versioned migrations, normalized relational data, durable job control and backups |
| Operations | Docker Compose, Cloudflare Worker/Quick Tunnel, Nginx, separate fixture/GPU services, GitHub Actions | Stable HTTPS origin, independent failure domains, infrastructure configuration, observability and release gates |

Evidence for existing behavior is in [V2 release scope](docs/v2-release.md), [deployed architecture](docs/release-architecture.md), [V1 feature audit](https://github.com/Hari-Aditya-003/AegisPR/blob/db06ccc090c6c977968683152635daa14f7056f1/docs/FEATURE_AUDIT.md) and [V1 architecture](https://github.com/Hari-Aditya-003/AegisPR/blob/db06ccc090c6c977968683152635daa14f7056f1/docs/architecture.md). The November 13 fixture report records 36 reviews and 216 checks on synthetic cases. It reports 24 seeded regressions, three unchanged outcomes and nine abstentions, with zero model calls. ReviewBench intake was a small, static compatibility check. These are historical recorded measurements without a fresh runtime verification in this architecture review. [Fixture results](evals/results/2026-11-13-dell-fixture-summary.json) · [External intake](evals/results/2026-11-13-reviewbench-intake.json).

## 2. Product requirements and release scope

AegisPR helps a developer or reviewer assess a specific pull-request change by collecting inspectable evidence about what was reviewed, which checks ran, how base and head behaved, and what remains uncertain. Developers can evaluate a repair against the same evidence and decide whether to apply it.

### 2.1 Actors

| Actor | Primary goals |
| --- | --- |
| Visitor / researcher | Run curated fixtures, inspect proof, verify a receipt, view measured fixture benchmarks |
| Developer | Submit and track a pinned PR review, examine findings and coverage, request a supported repair or run trusted pre-push verification |
| Reviewer / maintainer | Evaluate evidence and proposed repair, acknowledge or suppress findings, publish an explicitly approved neutral check |
| Organization owner / administrator | Manage members, authorized repositories, GitHub installation, source-sharing policy, budgets and retention |
| Platform operator | Deploy, monitor, rotate keys, enforce global capacity and security policy, recover services |
| GitHub App / CI / CLI | Submit authorized pinned reviews or read scoped reports using machine credentials |

### 2.2 Functional requirements and acceptance

| ID | Requirement | Acceptance condition |
| --- | --- | --- |
| FR-01 | Reproducible inputs | Record repository identity, immutable base/head commit SHAs, policy, tool and dataset versions. Reject a stale or incomplete PR snapshot. |
| FR-02 | Safe public demonstration | Only committed fixture IDs execute anonymously. Provide fresh proof, limited fixture repair and dedicated capacity without credentials or model spending. |
| FR-03 | Source review | Account for every changed file as analyzed or skipped with reason. Bound diffs and cite source/evidence for each finding. Export SARIF. |
| FR-04 | Differential verification | Same oracle and environment on base/head, repeated checks, explicit error/flakiness and intent policy. Trusted source analysis returns `ANALYSIS_ONLY` when runtime evidence is unavailable. |
| FR-05 | Evidence and lineage | Persist observations, commands, tool/image versions, hashes, timestamps, outcome and limitations. Verify signed receipts offline with independent public-key trust. |
| FR-06 | Model assistance | Optional specialist routing and critic, explicit consent, redaction, validated structured responses, per-run and aggregate budgets. Findings remain advisory until independently justified. |
| FR-07 | Repair | Curated repair first. Later, user-selected generated repair in the isolated profile must rerun the original oracle and required non-regression checks. Explicit human-controlled export. |
| FR-08 | Repository automation | Install GitHub App, process verified and deduplicated webhook, reject stale updates, expose neutral evidence checks with publication permission. |
| FR-09 | Report workflow | Queue and live progress, history, proof, coverage, feedback, model-cost summary, repair and benchmark dashboards accessible to authorized actors. |
| FR-10 | Research evaluation | Dataset and harness digests, independent labels for real PRs, raw outcomes, denominators, abstentions, cost, time, repeated comparisons and limitations. |
| FR-11 | Access and privacy | Per-user identity and repository-scoped organization permissions. Isolate tenant records and artifacts. Enforce consent, audit, revocation and defined retention. |
| FR-12 | Developer compatibility | Preserve existing V1 trusted-host CLI/API and V2 workspace contracts through a tested transition. GPU accelerator optional. |

### 2.3 Delivery stages

| Stage | Product scope | Exit gate |
| --- | --- | --- |
| Existing preview | Anonymous fixtures, owner-only public allowlisted static PR review, signed evidence, V1 trusted installation | Baseline behavior recorded and regression fixtures retained |
| Production foundation | Authenticated organization workspace, authorized public repositories, model-free by default, durable PR/fixture/benchmark jobs, signed evidence and controlled fixture repair | Integration, tenant authorization, recovery, backup, performance and release acceptance in sections 11–13 |
| GitHub automation and private repositories | App installation, verified deliveries, approved check publishing, private repository access | Installation and revocation tests, permission/visibility mapping, privacy and retention approval, provider consent tests |
| General verification and repair | Isolated Python/Node installation and test execution on pinned repositories, test generation, independently measured oracle and repair checks | VM isolation and containment gate, repeatable evidence, supported toolchain matrix, mandatory human review |
| Advanced research and ecosystem | Richer dependency context, scanners, independent benchmarks, pre-push V2/CI integration, MCP/GitLab adapters, GPU/SQL/API/performance research | Explicitly scoped research datasets, methods, budget and independently assessed results |

Each stage depends on its prior acceptance gates. Repository breadth, private-code processing, arbitrary execution and external writes are controlled feature flags. V1 can run on a trusted operator's host throughout this transition. [Existing roadmap](docs/v2-release.md#roadmap-acceptance-status).

### 2.4 Proposed non-functional requirements

Actual traffic, data retention obligations, hosting budget and geographic requirements are unknown. The following are initial engineering targets for approval and subsequent load testing. Sizing is based on a small team/operator deployment with measured scaling as adoption grows.

| Dimension | Initial objective |
| --- | --- |
| Reliability | Hosted API/UI 99.9% monthly availability target after stable multi-host deployment. Current single Dell preview is best-effort. |
| Read performance | p95 < 500 ms for authorized run metadata and cursor-paginated summaries at 50 concurrent active UI sessions, excluding full artifact downloads and third-party latency. |
| Job admission | p95 < 1 s for a valid submission or verified webhook against healthy DB. Asynchronous jobs report queue and progress. |
| Progress | First persisted event within 2 s of job claim, updates visible within 2 s p95, resumable stream and polling fallback. |
| Queue | Initial caps of two execution slots, four source-analysis slots and one benchmark suite. Tune after actual CPU/RAM, Docker/VM and API rate measurements. |
| Bounded work | Initially max 100 changed files, 120,000 diff characters, 64 KiB ordinary request body, 1 MiB webhook/receipt body. Explicit skips or rejection for oversize input. |
| Execution latency | Curated no-model fixture p95 < 90 s at normal load. Static source review p95 < 120 s when GitHub healthy. Future general verification time budget initially 10 min with explicit timeout. |
| Cost | V2 development defaults of USD 1 deployment cap, USD 0.03 per review, max three provider attempts. Production caps approved per deployment/organization. |
| Data durability | Acknowledged review admission and events survive process restart. Sealed evidence immutable. Target RPO ≤ 15 min, RTO ≤ 2 h for production data. |
| Security | Default-deny access and egress, isolated execution, no cross-tenant reads or writes, no provider transmission without valid consent. |
| Accessibility | Keyboard-operable workspace and readable responsive proof, accessible controls, progress announcements and reduced motion. |

Targets are acceptance criteria for future measurements and do not assert achieved SLAs. See [ADR-012](decisions.md#adr-012--service-objectives-and-retention).

## 3. Target system architecture and boundaries

Use a modular Python application as the control plane, with independently deployable orchestration workers and separate execution and ranking services. A single source tree provides shared domain logic and typed contracts. PostgreSQL is the authoritative relational store and durable work queue. Evidence artifacts use a private object store. A public HTTPS gateway exposes only the intended web and API routes.

```mermaid
flowchart LR
  V[Visitor / developer / reviewer] --> Edge[HTTPS edge / Nginx]
  GH[GitHub App] -->|signed webhook| Edge
  CLI[CLI / CI] -->|scoped token| Edge
  Edge --> UI[Next.js web UI]
  Edge --> API[FastAPI control plane]
  UI -->|same-origin REST / SSE| API
  API <-->|OIDC login| IDP[Identity provider]
  API --> PG[(PostgreSQL)]
  API --> OBJ[(Private artifact store)]
  W[Orchestration / job workers] <-->|leases and state| PG
  W --> OBJ
  W --> GAPI[GitHub REST API]
  W --> MG[Model gateway module]
  MG -->|consented bounded request| M[Nebius / Vultr]
  W --> R[Private GPU ranker / CPU fallback]
  W --> FI[Dedicated curated fixture worker]
  FI --> C[Pinned offline containers]
  W -. approved future workload .-> EX[Dedicated VM runner host]
  EX --> VM[Ephemeral microVM per execution]
  EX -. controlled build phase .-> DP[Dependency proxy]
  API --> OB[Metrics / logs / tracing]
  W --> OB
  EX --> OB
```

The model gateway is a module of the trusted backend worker. The fixture runner and future VM runner have separate service credentials and hosts or trust zones. The public web gateway, application API and orchestration process never require a Docker socket, KVM device or arbitrary command privileges.

| Component | Owns | Interface and restrictions |
| --- | --- | --- |
| Edge / ingress | TLS, route allowlist, WAF, request/connection limits, origin authentication | UI, `/api/v2/*`, narrowly enabled auth and webhook endpoints. Only trusted proxy metadata is used. |
| Frontend | Workspace, guide, review list/detail, evidence timeline, repair comparison, benchmarks, configuration forms | Same-origin generated typed API client. No direct database, provider, GitHub installation or runner credentials. |
| API | Identity/session, authorization, request validation, quotas, idempotency, job admission, read/export projections | OpenAPI JSON REST and SSE. Short bounded transactions. No untrusted code execution. |
| Orchestration workers | State machine, PR ingestion, scans, context retrieval, model budget, execution requests, deterministic adjudication and publication | Claims durable jobs. Uses scoped DB role and integration ports. No Docker host authority. |
| Evidence domain | Evidence IDs and provenance, immutable report revisions, receipt signing/verification, SARIF | Explicit evidence references, raw artifact digests and trusted key IDs. Feedback stored independently. |
| GPU ranker | Bounded lexical context scoring and accelerator metadata | Private `/health` and ranking endpoint. Token/mTLS protected. CPU fallback in control plane. |
| Curated fixture service | Fixed fixture selection, pre-pulled image execution, signed result | Private allowlisted request by fixture ID and nonce. Dedicated operator-controlled container host. |
| Future VM execution service | Guest provisioning, isolated build/test, teardown, host-side metrics, signed result | Bounded authenticated job manifest, approved image and toolchain. Isolated network with no access to DB, secrets or API admin privileges. |
| Storage | PostgreSQL relational state, queue, audit metadata; object storage for encrypted blobs and large logs | No public bucket or direct browser DB access. Short-lived artifact grants after permission checks. Separate service identities. |
| Observability | Service health, sanitized logs, traces, metrics, alerting | Internal operator access. Avoid user source/diff/secret content in logs and metric labels. |

### 3.1 Technology stack

| Layer | Proposed choice | Product requirement / justification |
| --- | --- | --- |
| Web | Existing Next.js App Router, React, TypeScript, React Flow where impact graphs require it, existing CSS | Existing workspace, public guide and interactive proof are implemented here. Reuse accessible UI, types and tests. |
| API and orchestration | Python 3.12, FastAPI, Pydantic, Uvicorn, httpx | Existing verifier, HTTP adapters, typed schemas, CLI and async IO share these tools. Use multiple process types and avoid event-loop blocking. |
| Persistence | PostgreSQL 18 (supported minor version pinned at implementation), SQLAlchemy 2 async + asyncpg, Alembic | Transactional tenant relations, job leases, integrity constraints, row-level policies, audit and budget admission. SQLAlchemy/asyncpg already declared. Alembic is a proposed addition. |
| Queue | PostgreSQL jobs table with indexed `FOR UPDATE SKIP LOCKED`, leases, retries and transactional admission | Review, repair and benchmark jobs require durable handoff and moderate concurrency. A separate broker is unnecessary until profiling shows queue contention. |
| Artifact storage | S3-compatible private object storage in production and constrained filesystem adapter for local fixture development | Logs and evidence grow independently of metadata. Immutable content hashes and authorized downloads must work across multiple workers. |
| Authentication | Standards-compliant OIDC provider, authorization-code flow with PKCE, server-side opaque sessions | Team access, external identity/MFA and revocation. Select provider using existing owner account and hosting constraints. |
| Execution | Existing digest-pinned Docker for curated fixtures; Firecracker on dedicated KVM-enabled Linux hosts for general untrusted execution after containment tests | The product needs to execute changed code under controlled independent boundaries. Existing fixture host is suitable for committed fixtures. VM deployment requires validated KVM support and hardened hosts. |
| Model inference | Existing HTTP adapters for NVIDIA Nemotron via Nebius Token Factory and MiMo via Vultr | Reuse provider support and independent critic family with optional paid inference. Model selection requires equivalent-task measurements and verified pricing. |
| Ranking | Existing NumPy CPU ranker and CuPy CUDA ranker (optional) | Context prioritization already implemented. Preserve CPU fallback to keep review available without CUDA. |
| Ingress and deployment | OCI images, Docker Compose for development/self-hosting, Nginx, stable named HTTPS tunnel or direct managed TLS ingress, pinned images | Existing operational model. Production application/worker roles can be scaled independently across hosts. |
| Observability | OpenTelemetry instrumentation, Prometheus-compatible internal metrics, structured JSON logs, alert routing | Trace async jobs through APIs, workers, provider calls and execution while measuring queue delay, failures, cost and resource use. |
| Testing / CI | pytest, Vitest, Playwright, GitHub Actions; image/dependency/secret scans, migration and recovery suite | Retain the existing tooling and extend against new persistence, security boundaries and real controlled V2 acceptance. |

Runtime and dependency baselines are Python 3.12 and Node 22 in [current CI](.github/workflows/ci.yml), with pinned package versions in [backend requirements](backend/requirements.txt), [frontend lockfile](frontend/package-lock.json) and [GPU requirements](gpu-worker/requirements.txt). Resolve and security-audit the dependency graph at implementation time, then review upgrades against tests. Kubernetes, Kafka, Redis, a vector database and additional services have no current measured requirement. [ADR-002](decisions.md#adr-002--retain-the-existing-technology-stack-and-modular-control-plane) · [PostgreSQL queue locking](https://www.postgresql.org/docs/18/sql-select.html) · [Firecracker host requirements](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md).

## 4. Module structure and design patterns

Keep the existing V2 frontend app routes (`/`, `/guide`, `/reviews/[id]`, `/benchmarks`, `/settings`) and existing V1 `/legacy` UI for trusted deployments. Use the V2 checkout as the root for all future application changes. The following tree is the intended layout after an incremental refactor.

```text
AegisPR-V2-Apart-Research/
├── frontend/
│   ├── app/                  # Next.js routes and layouts
│   ├── components/           # Existing workspace, proof, timeline, resource and review UI
│   ├── features/             # Review, repair, settings, benchmark orchestration
│   ├── lib/                  # Auth/session helpers, generated OpenAPI client, UI adapters
│   ├── tests/                # Vitest component and client tests
│   ├── e2e/                  # Browser and legacy regression flows
│   └── v2-e2e/               # Real V2 browser acceptance
├── backend/
│   ├── app/
│   │   ├── main.py            # Trusted private V1 entrypoint
│   │   ├── cli.py             # Existing developer CLI
│   │   ├── config.py          # Typed deployment configuration
│   │   ├── schemas/          # Shared/legacy Pydantic contracts
│   │   ├── v2/
│   │   │   ├── api.py        # FastAPI factory and router registration
│   │   │   ├── routers/      # Auth, reviews, demo, evidence, benchmarks, settings, GitHub
│   │   │   ├── domain/       # Reviews, findings, coverage, execution verdicts, policy
│   │   │   ├── workflows/    # Review, repair, publication, benchmark jobs and handlers
│   │   │   ├── ports/        # Repository, provider, ranking, executor, storage interfaces
│   │   │   ├── persistence/  # SQLAlchemy models, repositories, transactional job/ledger code
│   │   │   ├── auth/         # Identity, membership, repository grants, session policy
│   │   │   ├── service.py    # Existing review orchestration, extracted incrementally
│   │   │   ├── analysis.py   # Rules and SARIF normalization
│   │   │   ├── evidence.py   # Signing, adjudication, revision models
│   │   │   ├── models.py     # Existing specialist routing, provider adapters and schemas
│   │   │   ├── github_app.py # GitHub installation, pinned source, publish adapter
│   │   │   ├── execution.py  # Explicit fixture/VM execution port and validation
│   │   │   ├── evaluation.py # Benchmark and manifest handling
│   │   │   ├── runtime.py    # Bounded resource reporting
│   │   │   └── worker.py     # Existing curated fixture service entrypoint
│   │   ├── agents/           # V1 orchestrator and reusable domain logic
│   │   ├── github/           # URL parser and GitHub client
│   │   ├── services/         # V1 adapters and ranking/budget/store functions
│   │   ├── verification/     # Existing differential, mutation, local and GPU checks
│   │   └── evaluation/       # Seeded dataset handling
│   ├── migrations/           # Alembic versioned schema and data migrations
│   └── tests/                # Unit, contract, PostgreSQL, security and migration tests
├── gpu-worker/               # Existing service and tests
├── executor-worker/          # Future isolated VM host runner, guest harness and tests
├── demo-repositories/        # Trusted demonstrations
├── evals/                    # Pinned datasets, run manifests and historical results
├── website/                  # Existing static public guide and evidence
├── prompts/                  # Version-controlled prompt templates
├── deploy/                   # Environment overlays, gateway, infrastructure and runbooks
├── scripts/                  # Developer commands and acceptance utilities
├── .github/workflows/        # Build, verify, publish and deploy
├── docs/                     # Existing documentation and release notes
├── compose.v2.yaml           # Local development / trusted fixture profile
├── docker-compose.yml        # Existing V1 trusted deployment
└── LICENSE, PRIOR_WORK.md, SECURITY.md
```

The current files remain entrypoints as responsibilities are extracted. Implementation should introduce only modules needed by the current release stage. Avoid parallel implementations of the same verifier, URL parser or evidence policy.

- Domain functions should be deterministic and independent of HTTP, database and provider SDKs. Pure adjudication receives explicit evidence, oracle validity and executor trust.
- Application workflows coordinate stages using typed commands and explicit ports for GitHub, model inference, ranking, artifact storage and execution. Adapters implement those ports. Repository methods own transaction boundaries with a unit of work.
- Jobs follow a persisted state machine with version-checked mutations. Business state, progress events and follow-up job insertion are committed together. External side effects use idempotency records, leases and narrowly scoped credentials.
- API schemas and generated TypeScript types form the interface contract. UI page components handle presentation and interaction, and backend authorization/outcome policy remains central.
- Strategy implementations select language test harnesses or provider/model routes from explicit allowlists. Dependency inversion allows fake adapters for testing and provider migration. Use feature flags and explicit deployment profiles to isolate capabilities.

## 5. Data architecture and schema

### 5.1 Existing stores and migration source

The V2 `ReviewStore` uses `v2-reviews.sqlite3` with `v2_reviews(id,payload,created)`, `v2_feedback(run_id,finding_id,state)`, `v2_deliveries(id,digest)` and `v2_benchmarks(id,payload)`. `v2-inference.sqlite3` contains `inference_costs`. V1 `VerificationStore` uses `verification_runs` and its own inference ledger. Reviews embed mutable execution data, findings, events and the latest receipt JSON. [V2 store](backend/app/v2/store.py) · [V1 store](https://github.com/Hari-Aditya-003/AegisPR/blob/db06ccc090c6c977968683152635daa14f7056f1/backend/app/services/store.py) · [Budget store](backend/app/services/inference_budget.py).

### 5.2 Logical schema for the production foundation

Use UUID primary keys, `timestamptz` UTC timestamps, `bigint` for integer micro-USD/byte/token counts, `integer` for bounded counts and `jsonb` for versioned extension data. SHA-1 Git commit IDs are lowercase 40-character hex in current GitHub scope. SHA-256 digests are lowercase 64-character hex. External GitHub IDs use `bigint` where appropriate. Required fields are `NOT NULL` unless marked optional. PK = primary key, FK = foreign key, UQ = unique key. Monetary values are integer micro-USD; USD decimals are formatted at the API boundary.

Every tenant-owned record has an `org_id` FK and an indexed UQ `(org_id,id)` when it has a UUID ID. References between tenant-owned records use composite FKs `(org_id, referenced_id)` to prevent cross-tenant linkage. Apply explicit `CHECK` constraints for state, enums, nonnegative costs, sizes and repeat counts. Global catalog data is read-only to runtime accounts. A system demo organization holds curated public fixtures, and public routes project only fields from explicitly marked public demo runs. Organization access requires validated membership and repository grant, never a client-supplied `org_id` alone.

| Table | Key fields and integrity |
| --- | --- |
| `users` | `id uuid PK`, `issuer text`, `subject text`, `display_name text`, `email text optional`, `status text`, timestamps. UQ `(issuer,subject)` for stable IdP identity. |
| `organizations` | `id uuid PK`, `slug text UQ`, `name`, `status`, `policy_version int`, `created_at`. One separately configured demo organization. |
| `memberships` | `org_id FK`, `user_id FK`, `role` (`owner/admin/reviewer/developer/viewer`), `state`, `created_at`. PK `(org_id,user_id)`. |
| `sessions` | `id uuid PK`, `user_id FK`, `token_hash UQ`, `active_org_id optional`, CSRF binding, `created_at`, `expires_at`, `last_seen_at`, `revoked_at optional`. Store digest of opaque random token. |
| `api_tokens` | `id uuid PK`, `org_id FK`, `subject_user_id optional FK`, `label`, `token_hash UQ`, `scopes text[]`, expiry/revocation/last-use timestamps. Repository restrictions via `api_token_repositories`. |
| `api_token_repositories` | `org_id`, `token_id`, `repository_id`; composite FKs to token/repository; PK `(org_id,token_id,repository_id)`. |
| `github_installations` | `id uuid PK`, `org_id FK`, `github_installation_id bigint UQ`, account ID/name, permission snapshot, `status`, `verified_at`, `revoked_at optional`. Installation secrets held in secret service. |
| `repositories` | `id uuid PK`, `org_id FK`, `installation_id optional FK`, `provider` (initially github), `external_repo_id bigint`, owner/name, visibility, `enabled`, `updated_at`. UQ `(org_id,provider,external_repo_id)`. |
| `repository_grants` | `org_id`, `repository_id FK`, `user_id FK`, `permission` (`read/review/maintain`), `created_at`; membership FK `(org_id,user_id)`, PK `(org_id,repository_id,user_id)`. |
| `pull_requests` | `id uuid PK`, `org_id`, `repository_id FK`, `number int`, `title`, `state`, current base/head SHAs, `observed_at`. UQ `(org_id,repository_id,number)`. |
| `pr_snapshots` | `id uuid PK`, `org_id`, `pull_request_id FK`, `base_sha`, `head_sha`, `diff_artifact_id FK`, `file_count int`, `snapshot_digest`, `retrieved_at`. UQ `(org_id,pull_request_id,base_sha,head_sha,snapshot_digest)`. Require base ≠ head, immutable after insertion. |
| `fixture_catalog` | PK `(dataset_digest,fixture_id)`, language, label, source/test digests, immutable manifest reference and version. |
| `policy_versions` | `id uuid PK`, `org_id`, `version int`, `rules jsonb`, `created_by optional user FK`, `effective_at`. UQ `(org_id,version)`, immutable. |
| `reviews` | `id uuid PK`, `org_id`, `pr_snapshot_id optional FK`, `pull_request_id optional FK` during admission, `(dataset_digest,fixture_id) optional FK`, `requested_by optional user FK`, `mode` (`fixture/pr`), `profile` (`curated/static/isolated`), `visibility` (`private/public_fixture`), `base_sha optional`, `head_sha optional`, `policy_id FK`, `job_state`, `verdict optional`, `previous_review_id optional FK`, `created_at`, `started_at optional`, `completed_at optional`, `row_version int`. PR requires a known PR and intended exact SHAs; fixture requires catalog entry. Snapshot is required before PR analysis starts. Public visibility requires system demo org, fixture profile and model-free policy. |
| `review_consents` | `id uuid PK`, `org_id`, `review_id FK`, `actor_user_id FK`, consent purpose, approved provider/model set and data scope, policy version, `granted_at`, `revoked_at optional`. Check scope and current org policy before each send. |
| `review_files` | `id uuid PK`, `org_id`, `review_id FK`, `path text`, `previous_path optional`, change type, analysis state, skipped reason optional, `added_lines integer[]`, category, `patch_artifact_id optional FK`, parser/rule version. UQ `(org_id,review_id,path)`. |
| `evidence_items` | `id uuid PK`, `org_id`, `review_id FK`, `ref text` (e.g. `E-diff-1`), kind, provenance, `artifact_id optional FK`, `metadata jsonb`, observed timestamp. UQ `(org_id,review_id,ref)`. Immutable once created. |
| `findings` | `id uuid PK`, `org_id`, `review_id FK`, `file_id optional FK`, fingerprint, rule/category/severity/claim, source line optional, confidence/provenance, evidence status. UQ `(org_id,review_id,fingerprint,occurrence_key)`. Stable fingerprint for cross-run matching and distinct occurrence key for multiple lines. |
| `finding_evidence` | `org_id`, `review_id`, `finding_id`, `evidence_id`. PK `(org_id,review_id,finding_id,evidence_id)` and review-scoped composite FKs to finding/evidence. |
| `finding_feedback` | `id uuid PK`, `org_id`, `review_id`, `finding_id`, actor FK, disposition (`open/acknowledged/suppressed`), reason optional, `created_at`. Append-only history. Same-review FK to finding. Latest disposition projected separately. |
| `test_plans` | `id uuid PK`, `org_id`, `review_id FK`, source type (`curated/generated/existing`), hypothesis and contract reference, harness digest, bounded test command specification and optional artifact, policy/validation result. |
| `repairs` | `id uuid PK`, `org_id`, `review_id FK`, `requested_by optional user FK`, `parent_receipt_id FK`, `finding_id optional FK`, patch artifact/digest, provenance, `state`, `verdict optional`, timestamps. Curated repair is explicit, and generated patch requests require approved profile. |
| `executions` | `id uuid PK`, `org_id`, `review_id FK`, `plan_id FK`, `repair_id optional FK`, `branch` (`base/head/repair`), `repeat_no int`, `attempt_no int`, result class, invoked and resolved commit SHA, environment digest, test digest, exit code optional, wall/CPU ms, peak RSS bytes, stdout/stderr/worker-receipt artifact FKs, runner ID, timestamps. Unique logical identity `(org_id,review_id,plan_id,branch,repeat_no,attempt_no)` for base/head with an equivalent repair-specific unique index including `repair_id` for repair rows. |
| `artifacts` | `id uuid PK`, `org_id`, object key, SHA-256, media type, bytes, data classification, storage state, `created_at`, `expires_at optional`. UQ `(org_id,object_key)`, namespace scoped to tenant, immutable content. |
| `signing_keys` | `key_id text PK`, issuer/role (`api/worker`), algorithm, public key, valid-from/to, revocation state and audit metadata. Private key material held by signing service or protected signer volume. |
| `receipts` | `id uuid PK`, `org_id`, `review_id FK`, revision int, parent receipt optional FK, digest, signer key FK, schema/canonicalization, signed artifact FK, `sealed_at`. UQ `(org_id,review_id,revision)` and `(org_id,review_id,digest)`. Parent constrained to same review. Signed bytes immutable. |
| `budget_accounts` | `id uuid PK`, scope kind (`deployment/org`), `org_id optional FK`, currency, period start/end, limit/charged/reserved amounts, row version. One constrained account per scope/period. V2 lifetime cap can use a non-expiring period. |
| `model_catalog` | `id uuid PK`, provider/model/family, model and prompt configuration version, price snapshot, valid dates, currency and capabilities, unique `(provider,model,version)`. |
| `model_invocations` | `id uuid PK`, `org_id`, `review_id FK`, `consent_id FK`, `model_catalog_id FK`, operation key, task, status (`reserved/sent/complete/rejected/uncertain/cache`), reservation, token counts, settled charge optional, prompt/version digest, scoped fingerprint, validated response artifact optional, timestamps. UQ `(org_id,review_id,operation_key)`. |
| `budget_reservations` | `invocation_id FK`, `budget_account_id FK`, reserved and settled integer amounts, settlement state. PK `(invocation_id,budget_account_id)`. Server binds deployment and org account to the authorized invocation. |
| `jobs` | `id uuid PK`, `org_id`, type (`review/repair/benchmark/publish/cleanup`), exactly one applicable target FK (review/repair/benchmark/publication), `dedupe_key`, priority, state, attempt/max_attempts, `available_at`, `lease_owner optional`, `lease_token uuid optional`, `lease_expires_at optional`, `heartbeat_at optional`, `last_error_code optional`, deadline and timestamps. UQ `(org_id,dedupe_key)`. Cleanup jobs have a separate bounded target. |
| `review_events` | `org_id`, `review_id FK`, `seq bigint`, event type, stage, sanitized `payload jsonb`, timestamp. PK `(org_id,review_id,seq)`. Ordered append-only progress events; larger evidence in artifacts. |
| `webhook_deliveries` | `id uuid PK`, `installation_id optional FK`, `org_id optional FK`, `provider`, external delivery ID, payload digest, event/action, admission state, `review_id optional FK`, received/processed timestamps. UQ `(provider,external_delivery_id)`. Unmatched deliveries restricted to platform audit. |
| `idempotency_requests` | `org_id`, stable principal ID or demo nonce, route, key hash, request digest, result ref and status, created/expiry timestamp. PK `(org_id,principal,route,key_hash)`. |
| `publications` | `id uuid PK`, `org_id`, `review_id FK`, `installation_id FK`, approval actor FK, head SHA, receipt revision, check ID optional, state, operation key, timestamps. UQ `(org_id,review_id,head_sha,receipt_revision)`. |
| `benchmark_runs` | `id uuid PK`, `org_id`, requester FK, dataset digest, harness digest, profile, repeat count, state, completed/total, report artifact optional, config snapshot, timestamps. |
| `benchmark_cases` | `org_id`, `benchmark_id FK`, case ID, `repetition int`, `review_id optional FK`, independent label, result, duration, cost. PK `(org_id,benchmark_id,case_id,repetition)`. |
| `audit_events` | `id uuid PK`, `org_id optional`, actor kind/ID, action, target type/ID, correlation ID, outcome, safe metadata, timestamp. Append-only permissions. Platform-scope access is logged. |

Use additional same-review composite FKs for `review_files`, `findings`, `evidence_items`, `test_plans`, `repairs`, `receipts` and executions. Define a unique `(org_id,review_id,id)` tuple wherever referenced. Creation and transition logic validate that `reviews.pull_request_id` equals the referenced `pr_snapshots.pull_request_id`, that policy/provider permission is effective, that receipt ancestry is acyclic and that a revision links to its immediate predecessor. A foreign key for session `active_org_id` must point to an organization in which the session user has active membership. Use `RESTRICT` on sealed evidence and key references; versioned retention operations handle approved deletion explicitly.

```mermaid
erDiagram
  USERS ||--o{ MEMBERSHIPS : joins
  ORGANIZATIONS ||--o{ MEMBERSHIPS : contains
  USERS ||--o{ SESSIONS : authenticates
  ORGANIZATIONS ||--o{ REPOSITORIES : owns
  GITHUB_INSTALLATIONS o|--o{ REPOSITORIES : authorizes
  REPOSITORIES ||--o{ REPOSITORY_GRANTS : grants
  USERS ||--o{ REPOSITORY_GRANTS : receives
  REPOSITORIES ||--o{ PULL_REQUESTS : has
  PULL_REQUESTS ||--o{ PR_SNAPSHOTS : pins
  PR_SNAPSHOTS o|--o{ REVIEWS : reviewed
  FIXTURE_CATALOG o|--o{ REVIEWS : supplies
  ORGANIZATIONS ||--o{ REVIEWS : owns
  POLICY_VERSIONS ||--o{ REVIEWS : governs
  REVIEWS ||--o{ REVIEW_FILES : covers
  REVIEWS ||--o{ FINDINGS : contains
  REVIEWS ||--o{ EVIDENCE_ITEMS : collects
  FINDINGS ||--o{ FINDING_EVIDENCE : cites
  EVIDENCE_ITEMS ||--o{ FINDING_EVIDENCE : supports
  FINDINGS ||--o{ FINDING_FEEDBACK : receives
  REVIEWS ||--o{ TEST_PLANS : proposes
  TEST_PLANS ||--o{ EXECUTIONS : runs
  REVIEWS ||--o{ REPAIRS : requests
  REPAIRS o|--o{ EXECUTIONS : checks
  REVIEWS ||--o{ RECEIPTS : seals
  SIGNING_KEYS ||--o{ RECEIPTS : signs
  ARTIFACTS ||--o{ RECEIPTS : stores
  REVIEWS ||--o{ REVIEW_EVENTS : emits
  REVIEWS ||--o{ JOBS : schedules
  REVIEWS ||--o{ MODEL_INVOCATIONS : requests
  MODEL_INVOCATIONS ||--o{ BUDGET_RESERVATIONS : reserves
  BUDGET_ACCOUNTS ||--o{ BUDGET_RESERVATIONS : limits
  BENCHMARK_RUNS ||--o{ BENCHMARK_CASES : measures
  REVIEWS o|--o{ BENCHMARK_CASES : supports
  REVIEWS ||--o{ PUBLICATIONS : publishes
```

### 5.3 Indexes, consistency and access

| Access path | Proposed index / constraint |
| --- | --- |
| Review history | `(org_id,created_at DESC,id DESC)` and `(org_id,pull_request_id,created_at DESC,id DESC)` |
| Execution review lookup | `(org_id,review_id,plan_id,branch,repeat_no)` and `(org_id,repair_id)` |
| Coverage/finding filtering | `(org_id,review_id,state)` on files, `(org_id,review_id,category,severity)` and `(org_id,fingerprint)` on findings |
| Job claim and recovery | Partial index `(priority DESC,available_at,id)` for ready jobs, partial `(lease_expires_at)` for running jobs, `(org_id,state,type)` for quotas |
| Events | Ordered PK `(org_id,review_id,seq)` for SSE, indexed creation time for retention |
| Feedback/receipts | `(org_id,review_id,finding_id,created_at DESC)` and unique revision tuple |
| Model accounting | `(org_id,review_id,status)`; account rows locked in deterministic order for reservation; cache index `(org_id,scoped_fingerprint)` |
| Webhook/publication | Unique delivery ID and operation key, indexes by installation/repository and state |
| Audit and expiry | `(org_id,created_at DESC)`, `(expires_at)` where eligible, `(org_id,class,created_at)` for artifacts |

Application-level RBAC/repository authorization is required on all reads, writes, events, downloads and job authorization. Enable and force PostgreSQL row-level security for tenant-owned tables. API runtime role owns no tables and has no `BYPASSRLS`. Tenant context is set transaction-locally from validated membership. Pool connections cannot retain tenant context across transactions. Use separate role/service for job lease dispatch, migration ownership and signing. Dispatch has only the enqueue/claim metadata permissions it needs. Worker operations run within a job-scoped tenant context and must check current authorization before sensitive external work. Public access uses fixed demo-org scope and dedicated read projections. [PostgreSQL row-level security](https://www.postgresql.org/docs/18/ddl-rowsecurity.html).

### 5.4 Migration, retention and backups

1. Inventory SQLite versions, schema, row counts, active jobs, budget totals and signing identity. Take consistent backups of SQLite DBs and all referenced artifacts. Preserve signing keys with restricted encrypted backup and record trust fingerprints.
2. Implement Alembic migration scripts and import tooling in a disposable PostgreSQL environment. Map historical reviews, repair data, findings, feedback, delivery digests, benchmarks and cost rows into an owner-approved legacy organization. Public flags are preserved only for proven curated fixture records. Unattributed rows are restricted to legacy owner access pending classification.
3. Import stable IDs with a mapping for legacy event/finding collisions. Preserve existing signed envelope and canonicalization exactly in immutable artifacts. Legacy signatures remain independently verifiable. Historical worker signatures, prior repair payloads or trust details that the current code did not retain must be marked unavailable. In-flight jobs are marked interrupted or deliberately readmitted under new idempotency keys. Never silently convert unknown usage to zero.
4. Test row counts, aggregate spend, receipt verification, linkage, repository scope, duplicates and representative history/CLI paths. Rehearse restore and rollback. In a planned cutover, pause new writes, drain or mark interrupted jobs, take final consistent export, import and verify, switch API/worker DB configuration, then resume. V1 trusted local SQLite can remain independent until its separate migration is justified.
5. Keep original data as an access-restricted recovery snapshot during the approved rollback window. Rollback before new writes is a configuration switch. After new writes, preserve/export/reconcile them or roll forward to avoid loss.

Proposed retention policy (owner approval required): public demo run details 7 days, private raw diffs/logs/model response artifacts 30 days, private sealed evidence and review metadata 180 days, audit/budget metadata 365 days, DB and object recovery backups 30 days. Keep public trusted keys for as long as receipts need verification. Legal holds and organization-configured extensions are explicit exceptions. Receipt exports are portable, and expired artifacts return 410 with manifest and digest where still retained. A receipt containing raw confidential data follows the stricter raw-data retention period, or contains only digests and bounded redacted summaries in the new schema. Purges invalidate download grants and account for backup expiration. Before production, confirm region, privacy requirements and jurisdiction-specific retention with the owner.

## 6. API contracts and communication

Keep `/api/v2` as the product API version and retain current V1 routes only on the trusted private profile. Existing V2 URLs and response fields remain compatible wherever security and durable asynchronous behavior allow. Introduce additive fields and a controlled UI/server transition for breaking behavior. FastAPI/Pydantic generate and publish an OpenAPI contract, with generated TypeScript types in CI. All state-changing authenticated requests require a CSRF token for browser sessions or a scoped machine token; public demo mutations use a limited demo session/nonce and origin validation.

### 6.1 Conventions

- JSON uses UTF-8, snake_case, UTC ISO-8601 timestamps, UUID run/job IDs, lowercase hex SHAs, explicit nulls for unfinished values and bounded enums. The server rejects unexpected mutation fields and validates all input against the profile policy.
- Authentication is a same-origin session cookie or `Authorization: Bearer <scoped-api-token>`. Private tenant context is selected via a validated active session organization or a token-bound organization. For machine requests the organization belongs to the token. Each route checks repository permission after tenant identification.
- Mutating endpoints supporting retries accept `Idempotency-Key` (up to 128 safe ASCII characters). It is required for authenticated job-admission/repair/publication requests after the client migration. Same principal/route/key with the same canonical request receives the same accepted resource; a different digest yields 409. Public demo admissions use a short-lived server-issued demo nonce and equivalent scoped key.
- 202 means the request and job were committed durably. Return `Location` and an ID; status endpoints supply progress. A completed action returns 200/201. Retryable capacity pressure is 429/503 with `Retry-After`. Requests are validated with 400/422, unsigned/expired credentials 401, role failure 403, unknown or unauthorized private object 404, stale SHA/conflict 409, oversized body 413 and expired retained artifact 410.
- Standard error response includes `error.code`, `error.message`, `error.request_id`, optional allowlisted field violations and `retryable`. Maintain a string `detail` during compatibility transition. Avoid stack traces and sensitive provider/source details. Use cursor pagination ordered by `(created_at,id)`, default 30/max 100. Existing clients can consume bounded arrays until migrated. Cursor-auth scope and sort/filter parameters are bound server-side.
- Read views return summaries by default, with evidence artifacts and bounded detail fetched under authorization. Dynamic private responses `Cache-Control: no-store`, immutable public catalog safe for short shared caching. SSE has `text/event-stream`, no edge buffering, reconnect support and a heartbeat. Do not put session or access tokens in URLs.

### 6.2 Current V2 endpoints and target contracts

`Public` means curated demo or sanitized reference only. `Read` and `Review` denote organization/repository capabilities in section 9; `Admin` includes owner/admin. The webhook uses its own signature and installation policy. Every private route requires resource authorization for its IDs. API shapes below are design contracts; current handlers are in [V2 API](backend/app/v2/api.py), and UI bindings in [v2-api.ts](frontend/lib/v2-api.ts).

| Method and path | Access | Request / response (target) |
| --- | --- | --- |
| `GET /health` | Public | Minimal service state/version; no sensitive host details |
| `GET /api/v2/runtime` | Public sanitized; Admin detail | Allowed aggregate utilization and sampled timestamp/scope |
| `GET /api/v2/learn` | Public | Dated fixture metrics, model catalog and disclosed defaults |
| `GET /api/v2/demo` | Public | Trusted fixture catalog with IDs, language, title, category, dataset digest |
| `POST /api/v2/demo` | Public limited | `{fixture_id}` → 202 demo review and job reference |
| `GET /api/v2/demo/{id}` | Public limited | Public fixture projection by ID; dedicated demo quota |
| `GET /api/v2/demo/{id}/receipt` | Public limited | Sealed public fixture receipt; 409 until sealed |
| `GET /api/v2/demo/{id}/sarif` | Public limited | Scoped fixture diagnostics in SARIF 2.1.0 format |
| `POST /api/v2/demo/{id}/repair` | Public limited | `{}` → durable curated repair job; idempotent, only verified fixture regression |
| `GET /api/v2/public-key` | Public | Current signer key, ID, algorithm and independent trust instructions |
| `POST /api/v2/verify-receipt` | Public limited | Bounded envelope → `{verified,key_id,reason?}`; validates pinned trusted keys, discards submitted content |
| `GET /api/v2/config` | Read-scoped effective settings; Admin detail | Enabled profiles, eligible model routes and limits for the caller; Admin additionally sees authorized repository configuration and aggregate ledger summaries |
| `POST /api/v2/reviews` | Review | Mode-specific input → 202 review/job reference |
| `GET /api/v2/reviews` | Read | Authorized review summaries with cursor/status/repository filter |
| `GET /api/v2/reviews/{id}` | Read | Review detail, coverage summary, job state/verdict, evidence/revision references and latest authorized feedback |
| `GET /api/v2/reviews/{id}/events` | Read | SSE progress events with `Last-Event-ID` cursor |
| `GET /api/v2/reviews/{id}/receipt` | Read | Latest signed revision envelope; 409 until sealed |
| `GET /api/v2/reviews/{id}/sarif` | Read | SARIF bound to review SHAs, stable finding fingerprints and evidence references |
| `POST /api/v2/reviews/{id}/feedback` | Reviewer/Admin/Owner with repository review permission | `{finding_id,state,reason?}` → saved feedback disposition and actor/time |
| `POST /api/v2/reviews/{id}/repair` | Review with repair policy | Curated `{}` or future `{finding_id}` → 202 repair/job reference, validated profile and predecessor |
| `GET /api/v2/benchmarks/job` | Admin | Current scoped benchmark job or null; compatibility |
| `POST /api/v2/benchmarks/job` | Admin | `{repeats:1..3,dataset_id?}` → 202 benchmark ID/progress |
| `GET /api/v2/benchmarks` | Admin | Cursor-paginated scoped benchmark summaries and raw report reference |
| `POST /api/v2/models/evaluate` | Admin | Existing fixture-evaluation route transitions to the same durable benchmark admission (202) |
| `POST /api/v2/reviews/{id}/publish` | Maintain with publish policy | `{installation_id,receipt_revision?}` → 202 publication job; verify current head and installation scope |
| `POST /api/github/webhook` | GitHub | Raw signed body + delivery/event headers; 2xx after durable admission or verified duplicate/ignored disposition |

For repair/evaluation/publication, existing V2 handlers currently return synchronous data. Introduce the asynchronous job contract with coordinated UI and API revision negotiation. During transition a compatibility handler may wait only within a bounded response window or the updated client follows `Location`. Avoid returning an old response shape with a fabricated completed result.

### 6.3 Proposed additional endpoints

| Method and path | Access | Contract |
| --- | --- | --- |
| `GET /auth/login`, `GET /auth/callback` | Browser | Start OIDC redirect and validate state/nonce/PKCE exchange. Issue secure session after identity verification. |
| `POST /auth/logout` | Session | Revoke session and clear cookie. |
| `GET /api/v2/me` | Session/token | Current identity, allowed memberships, permissions and active org |
| `GET /api/v2/organizations` | Session | Membership-scoped organization list |
| `POST /api/v2/organizations/{org_id}/select` | Session | Switch active org after membership verification |
| `GET/POST /api/v2/organizations/{org_id}/members` | Admin | List members or invite identified user with allowlisted role |
| `PATCH/DELETE /api/v2/organizations/{org_id}/members/{user_id}` | Admin/Owner | Change role/remove membership; retain at least one owner; revoke affected grants and sessions |
| `GET /api/v2/repositories` | Read | Authorized installed/allowlisted repo list, cursor |
| `GET /api/v2/repositories/{id}/pulls/{number}` | Read | Current base/head SHA and bounded PR metadata for pinned submission |
| `POST /api/v2/repositories/{id}/enable`, `POST /api/v2/repositories/{id}/disable` | Admin | Enable/disable after installation and policy validation |
| `GET/PUT /api/v2/repositories/{id}/grants` | Admin | List/replace repository grants with version precondition |
| `GET /api/v2/github/installations` | Admin | Installation status and authorized repository list |
| `POST /api/v2/github/installations/authorize` | Owner | Initiate GitHub App installation flow with state binding |
| `GET /api/v2/github/installations/callback` | Owner | Validate state, identity and installation against GitHub before linking |
| `GET /api/v2/policy`, `PUT /api/v2/policy` | Admin (owner for spending/sharing) | Read/update versioned model consent, quotas, profiles and policy fields; require previous version |
| `GET/POST /api/v2/tokens`, `DELETE /api/v2/tokens/{id}` | Admin | Issue scoped optional repository-bound high entropy token once, list metadata or revoke |
| `GET /api/v2/reviews/{id}/findings`, `GET /api/v2/reviews/{id}/files` | Read | Paginated evidence and coverage details, filter by category/status |
| `GET /api/v2/reviews/{id}/receipts`, `GET /api/v2/reviews/{id}/receipts/{revision}` | Read | Revision metadata list or immutable signed envelope |
| `GET /api/v2/public-keys/{key_id}` | Public | Independently distributable signer metadata (historic key included), revocation status |
| `GET /api/v2/jobs/{id}`, `POST /api/v2/jobs/{id}/cancel` | Read/Review or Admin for benchmark/publish | Scoped status, cancel request persisted, deterministic terminal outcome |
| `GET /api/v2/repairs/{id}` | Read | Repair status, patch digest and check outcomes |
| `GET /api/v2/benchmarks/{id}` | Admin | Durable progress or report reference |
| `GET /api/v2/artifacts/{id}` | Read | Authorized bounded content stream or short-lived signed download URL, digest and size |
| `GET /api/v2/audit` | Admin | Redacted cursor-paginated organization audit trail |
| `GET /readyz`, `GET /livez`, `GET /metrics` | Internal operator/network only | Readiness, liveness and metrics (dependency checks bounded) |

Public demo job progress is projected via its own run endpoint, and public fixture receipt history can be exposed through `/api/v2/demo/{id}/receipts/{revision}` with the same demo-only authorization. Private job and artifact endpoints never accept a public demo ID as an access grant. V1 `/api/verifications`, `/api/verifications/{id}`, `/events`, `/findings`, `/impact`, `/repair` and `/api/budget` retain trusted-host semantics and existing schemas through `app.main`. V1 is a distinct deployment profile with private ingress.

### 6.4 Core JSON examples

A review submission uses a pinned PR and explicit model policy. The server derives organization, repository permission and effective policy.

```http
POST /api/v2/reviews
Content-Type: application/json
Idempotency-Key: review-client-request-001
```

```json
{
  "mode": "pr",
  "pull_request_url": "https://github.com/example-org/example-repo/pull/42",
  "base_sha": "1111111111111111111111111111111111111111",
  "head_sha": "2222222222222222222222222222222222222222",
  "use_models": false,
  "allow_external_code": false
}
```

```http
HTTP/1.1 202 Accepted
Location: /api/v2/reviews/8d64ddc1-3b4b-4d6b-ab11-097c15b06256
```

```json
{
  "id": "8d64ddc1-3b4b-4d6b-ab11-097c15b06256",
  "job_id": "2324986a-bd17-4ed6-b0e9-c1d057df281c",
  "schema": "aegispr.review.v2",
  "mode": "pr",
  "status": "QUEUED",
  "job_state": "QUEUED",
  "verdict": null,
  "created_at": "2026-12-18T12:00:00Z"
}
```

Fixture mode receives `{ "mode": "fixture", "fixture_id": "py-coupon-floor" }` for authorized reviews. Public demo accepts only `fixture_id`. Mode-specific validation rejects incompatible fields and model use without consent. Existing review response also includes `coverage`, `findings`, `events`, `executions`, `model_invocations`, `incremental`, `repair`, `receipt`, `cost`, `policy` and `limitations` where available. During the migration, the API retains these fields when returning the existing full review view and adds `job_state`, `verdict`, and evidence revision references. A later version can use a summary projection by default with explicit detail expansion.

```json
{
  "error": {
    "code": "STALE_PR_SHA",
    "message": "Pull request commits changed. Refresh and submit the current SHAs.",
    "request_id": "406c02cd-a5e0-4cf1-824c-50cf8fb97509",
    "retryable": false
  },
  "detail": "Pull request commits changed. Refresh and submit the current SHAs."
}
```

SSE carries monotonically increasing per-review sequence IDs, typed events and no raw credentials or source beyond the authorized view. Use a transactionally committed event log and reconnect with `Last-Event-ID`. A stream returns a reset indication if the cursor is outside retained history, and the client reloads the current snapshot. Browser sessions use native same-origin SSE or existing authenticated fetch streaming; polling every 2–5 s with backoff is a degraded mode.

```text
id: 17
event: review.stage
data: {"seq":17,"stage":"static_analysis","state":"completed","review_id":"8d64ddc1-3b4b-4d6b-ab11-097c15b06256","timestamp":"2026-12-18T12:00:05Z"}

```

### 6.5 Private service contracts

| Service | Contract and verification |
| --- | --- |
| Existing fixture worker | `POST /execute` with `{fixture_id,nonce,repair}` and bearer service token on isolated network; target adds job identity/dataset digest and idempotent operation record. Returns signed envelope with matching nonce, fixture, repair flag, dataset digest and ordered repeated results. Verify schema, trusted key, exact branch/repeat set, test/image digests, output caps and request binding. Preserve raw worker envelope. |
| GPU ranker | Reuse existing `/rank` and `/health` contract from `gpu-worker/app/main.py`: bounded documents/query and result order with accelerator/device metadata. Add service identity, response validation and deadline; CPU fallback produces provenance. |
| General runner (future) | `POST /internal/v1/executions` accepts a versioned manifest with job/attempt ID, nonce, approved image/toolchain digest, exact source/test artifact digests, fixed harness/command allowlist, resource/deadline policy and branch/repetition. Async 202 plus status or callback tied to job/attempt. Returns signed host-observed manifest with source/test/image hashes, exit status, bounded logs/metrics and teardown result. Uses scoped one-use artifact grants. No client-controlled arbitrary image, mounts or unrestricted network. |
| Model gateway | Internal typed `review(task, scoped_context, evidence_ids, changed_lines, consent, operation_key)`; provider-specific OpenAI-compatible HTTPS call. Strict schema/citation validation, reservation before sending, pricing version, result and accounting persisted. |
| Storage adapter | `put_immutable`, `get_authorized`, `verify_digest`, `expire`; objects written before DB reference is committed; unreferenced uploads staged and cleaned by TTL. |

Existing worker implementation is in [execution.py](backend/app/v2/execution.py) and [worker.py](backend/app/v2/worker.py). Browser-to-control-plane uses REST/SSE; job coordination uses PostgreSQL transactions and leased rows; runner/GitHub/provider calls use authenticated HTTPS over bounded timeouts. UI status does not depend on an open provider or runner connection.

## 7. Workflow orchestration and failure handling

### 7.1 Review sequence

```mermaid
sequenceDiagram
  actor User
  participant API as Control API
  participant DB as PostgreSQL
  participant W as Job worker
  participant GH as GitHub
  participant R as Runner
  participant S as Evidence signer
  User->>API: POST pinned review (idempotency key)
  API->>DB: Authorize and commit review + job + event
  API-->>User: 202 with review/job IDs
  W->>DB: Claim eligible leased job
  W->>GH: Retrieve exact authorized base/head + complete file list
  W->>DB: Save immutable snapshot, coverage, candidate evidence
  opt Explicit model consent and available budget
    W->>DB: Reserve and settle bounded model invocation
    W->>DB: Save validated advisory proposals
  end
  alt Curated fixture or approved isolated execution
    W->>R: Signed or authenticated job manifest
    R-->>W: Signed repeated results and artifact digests
    W->>DB: Validate and record executions
  else Static PR review
    W->>DB: Record analysis-only limitation
  end
  W->>S: Seal manifest with evidence hashes and verdict
  S-->>W: Signed receipt
  W->>DB: Commit terminal state + receipt + final event
  User->>API: GET review or resume SSE
  API-->>User: Findings, verdict, coverage and evidence
```

Fixture reviews use the committed fixture catalog in place of GitHub ingestion. Model-free reviews avoid paid provider calls. A GitHub webhook submits the same pipeline after signature, delivery and installation validation. Review IDs identify executions for a particular snapshot and policy. Re-running the same PR intentionally uses a new idempotency key and retains independent evidence. Previously reviewed PRs retain their original SHAs, and a new head creates a new run and incremental finding comparison.

### 7.2 Durable state machine

Separate operational state (`QUEUED`, `RUNNING`, `RETRY_WAIT`, `CANCEL_REQUESTED`, `SUCCEEDED`, `FAILED`, `CANCELLED`) from evidence verdict. `SUCCEEDED` means the workflow reached a valid conclusion including `ANALYSIS_ONLY` or `INCONCLUSIVE`. A runner failure can produce a sealed `ENVIRONMENT_ERROR`; unexpected workflow failures record a terminal error and retain partial evidence with explicit limitations. Preserve existing V2 `status` as a compatibility projection of job state and terminal verdict. Cancellation stops scheduling work, signals any runner, preserves billed usage and records partial evidence. Do not invent a proof result after cancellation.

```mermaid
stateDiagram-v2
  [*] --> QUEUED
  QUEUED --> RUNNING: lease claimed
  QUEUED --> CANCELLED: cancel
  RUNNING --> SUCCEEDED: valid terminal evidence
  RUNNING --> RETRY_WAIT: retryable error or expired lease
  RETRY_WAIT --> QUEUED: backoff elapsed
  RUNNING --> FAILED: exhausted or terminal error
  RUNNING --> CANCEL_REQUESTED: cancel
  RETRY_WAIT --> CANCELLED: cancel
  CANCEL_REQUESTED --> CANCELLED: teardown / deadline handled
  SUCCEEDED --> [*]
  FAILED --> [*]
  CANCELLED --> [*]
```

Review execution uses a worker with `SELECT ... FOR UPDATE SKIP LOCKED` and commits a unique lease token, attempt number and deadline before work begins. Initial lease 60 seconds, heartbeat every 15 seconds, with renewals bounded by the job deadline. Multiple workers can claim separate jobs. A reaper releases expired leases and marks exhausted work interrupted. State updates include lease-token match and expected row version so a timed-out worker cannot commit stale results. Cancellation and crash recovery are tested at every external side-effect boundary.

Admission inserts idempotency, review/job and initial event in one transaction. Use capacity counters under row locks or transactional quota checks to avoid concurrent over-admission. Events append in the same transaction as state updates. Workers persist stage checkpoints and immutable artifacts. Reclaimed jobs resume from valid checkpoints or produce a new explicitly labeled attempt. Artifact digests and unique operation keys prevent repeated logical results. External services must be independently checked because a database transaction cannot atomically include an HTTP request. [Queue locking reference](https://www.postgresql.org/docs/18/sql-select.html).

| Failure | Recovery policy |
| --- | --- |
| API process exits after accepting review | The committed job remains available; clients recover by idempotency key or review list. |
| Worker exits during GitHub read or static scan | Reclaim lease and retry safe read work with exponential jittered backoff, max three attempts per stage. Persist snapshot only after exact-SHA verification. |
| GitHub rate limit or changed PR | Honor `Retry-After` and rate reset with bounded retry. Stale or unauthorized snapshot is terminal; prompt for fresh SHA. |
| GPU health or timeout | CPU ranking fallback with real accelerator metadata and no successful GPU claim. |
| Runner timeout or lost response | Stop/expire job and confirm teardown via lease, status and host sweeper. Reject stale nonce/attempt result. Retry only a bounded isolated fresh instance after prior attempt is fenced. |
| Paid provider response uncertain | Persist conservative reservation and ambiguous result, prevent automatic paid retry. Explicit new attempt requires consent, budget and distinct operation key. |
| DB/object storage unavailable | Admission fails 503. Already committed work retries safe operations. Sealing waits for verified artifact persistence or records incomplete evidence. |
| GitHub publication timeout | Reconcile by stored check ID or `external_id` and exact SHA before attempting upsert. No blind repeat of external writes. |
| Benchmark interrupt | Resume incomplete `(case,repetition)` rows with unique logical keys and no duplicate metrics. |

### 7.3 Repair and benchmark jobs

Fixture repair uses a prewritten patch, parent receipt digest, three repeated repair checks, and a separate immutable revision. Request must reference a verified curated fixture regression and be explicitly initiated. An approved generated repair workflow must pin the selected finding and original test, validate bounded patch paths and changes, apply only inside a fresh isolated workspace, and rerun regression oracle, existing relevant suite, build/type/lint and security checks where supported. Store every command and check outcome. Mark `FIX_VERIFIED` only if required checks pass with valid evidence. A skipped required check produces an incomplete or inconclusive repair. Export a patch for human review. Any repository write and merge integration requires its own future authorization decision.

Benchmark orchestration expands a pinned dataset into unique case/repetition jobs with shared lower-priority quota. A coordinator aggregates complete results, records failures and abstentions in denominators, and signs a versioned report with raw run references. Benchmark jobs never bypass execution capacity limitations. Paid evaluation requires an independent approved budget and source consent per dataset/repository.

## 8. Evidence, verification and research semantics

### 8.1 Classification policy

Model proposals, static rules and SARIF are candidate observations. Verdicts are determined by validated contracts, trusted execution, completeness and repeat stability. Maintain existing statuses in the UI and distinguish run operational state from verdict.

| Observed evidence | Verdict |
| --- | --- |
| Complete static review without any trusted runtime check | `ANALYSIS_ONLY` with coverage and findings |
| Consistent base pass, head fail, valid contract and trusted equivalent environment | `REGRESSION_FOUND` |
| Consistent base pass, head fail without established contract, or base fail/head pass | `BEHAVIOR_CHANGE_INTENT_UNKNOWN` in V2 (V1 can report behavior change/inconclusive under legacy semantics) |
| Consistent base fail/head fail | `PRE_EXISTING_FAILURE` with limitations on oracle validity |
| Consistent base pass/head pass | `VERIFIED_WITHIN_SCOPE` |
| Missing repeats, unstable result, invalid/uncertain oracle, or untrusted/invalid runner evidence | `INCONCLUSIVE` unless environment failure is established |
| Required dependency/environment failure, timeout or execution error | `ENVIRONMENT_ERROR` |
| Approved repair passes every mandated check under valid contract | `FIX_VERIFIED` within stated scope |

Existing curated V2 uses three results per side and evaluates `case.intent` and worker provenance. Intent labels originate in fixture metadata. General tests require independently justified contracts, equal environment digests, matched inputs and repeated outcomes (minimum three per side for confirmation). Test generation cannot build a contract from the expected behavior of one revision alone. Any broader performance, GPU, security, SQL or API claim must state its measured workload and limitations. [V2 adjudicator](backend/app/v2/evidence.py) · [V1 verification semantics](https://github.com/Hari-Aditya-003/AegisPR/blob/db06ccc090c6c977968683152635daa14f7056f1/docs/verification.md).

### 8.2 Proof receipt design

Retain Ed25519 plus RFC 8785 canonical JSON for portable evidence. Preserve legacy canonicalization for already-signed records. Each new signed envelope records schema, canonicalization, signer key ID, payload digest and signature, with the following fields in the payload:

- Review and revision IDs, parent receipt digest for repair/revision, exact repository/base/head identity or fixture dataset and source digest.
- Effective policy and consent decision, profile, tool versions, harness/command digest, image or guest environment digest, time and stage outcomes.
- Coverage counts with per-file status, findings and cited evidence IDs, validated model metadata, actual accelerator, executed test plan/contract, per-side repeat status and observed values.
- Signed worker envelope hash and identity, raw artifact hashes/lengths/visibility, bounded redacted summaries and limitations, verdict and budget accounting snapshot.

Seal only after the referenced artifacts are durable and their hashes checked. Retain immutable previous receipts and raw verified worker signatures rather than replacing them on repair. The independent verifier uses a trusted key distributed through the owner-controlled release or configured trust store, checks algorithm/schema/canonicalization and key identity, verifies signature and digest, and optionally verifies downloaded artifact hashes. Retain public key history and publish revocations/rotation dates. A valid signature attests to integrity and signer identity. Correctness depends on the contract, honest trusted runner and evidence quality. The `notice` field in older envelope models is informational; put all security-relevant metadata inside the protected payload. [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.html) · [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html).

### 8.3 Research quality

Retain the 12 seeded cases as deterministic acceptance fixtures. Version dataset license, PR SHAs, labels, harness and thresholds. External ReviewBench-compatible evaluation requires permitted dataset use, independent labels, reproducible snapshot access, pre-registered inclusion/exclusion, a model-free baseline and comparable settings across model families. Report precision/recall/F1 with denominators, false positives, abstention, latency, cost and intervals where supported. Preserve failures and negative results. Measure critic ablation, context retrieval, candidate-to-verification conversion, flakiness and repair generalization separately. Operational GPU utilization is infrastructure telemetry. Ranker speed/quality and inference model quality require distinct experiments.

## 9. Authentication, authorization and security

### 9.1 Human identity and machine access

The current V2 API uses a deployment-wide bearer access code, and the frontend stores it in session storage. This permits owner-scoped preview operation. Replace it in the production foundation with OIDC authorization-code flow plus PKCE (S256), a random state and nonce bound to the login transaction. Validate issuer, audience, signature, expiry, nonce and redirect allowlist. Identify users by issuer + subject. The API issues an opaque high-entropy session cookie (`__Host-aegispr`, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`) and stores only token hash on the server. Rotate on login/privilege change. Proposed inactivity/absolute expiry 30 minutes/12 hours, revoke on logout, role change or compromise; require MFA/step-up via IdP for owner-level actions where supported. Browser mutations require CSRF token and exact origin validation. Avoid OAuth tokens in browser storage. A legacy bearer access code is limited to trusted single-owner/self-host migration profile with TLS and explicit deprecation. [Current API](backend/app/v2/api.py) · [Frontend auth helper](frontend/lib/api.ts) · [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) · [OAuth security BCP](https://www.rfc-editor.org/rfc/rfc9700.html).

CLI/CI use individually revocable high-entropy scoped bearer credentials with stored digest, expiry (initially 30 days maximum), organization and repository restriction, and audit trail. GitHub webhook identity is verified with HMAC-SHA256 on raw bytes before parsing. The App uses short-lived scoped installation credentials for authorized automation and GitHub user authorization when acting on a user's behalf. Repository links, installation ownership and user permissions are checked independently. Never use a GitHub App installation token alone to imply a human's visibility rights. For private repositories, intersect App grants, verified GitHub user access and local org/repo permission, and reconcile on changes. Runners/ranker use separate service identities, private networks and mTLS between hosts or time-bounded scoped credentials. [GitHub App best practices](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app).

### 9.2 Role/capability matrix

`✓` requires an active organization membership and applicable repository grant. Owner/admin repository administration is explicitly scoped to their org. Platform operator access is limited to operational metadata and audited break-glass for any customer data.

| Action | Visitor | Viewer | Developer | Reviewer | Admin | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Curated public demo / public receipt | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Read authorized PR review and artifacts | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| Submit PR/fixture review, request supported repair | — | — | ✓ | ✓ | ✓ | ✓ |
| Acknowledge/suppress finding with audit | — | — | — | ✓ | ✓ | ✓ |
| Publish neutral GitHub check with repository `maintain` grant and enabled policy | — | — | — | ✓ | ✓ | ✓ |
| Manage authorized repo list/grants, token scopes, benchmark jobs, view org audit | — | — | — | — | ✓ | ✓ |
| Manage ordinary member roles | — | — | — | — | ✓ | ✓ |
| Manage ownership, install App, enable external source sharing/spending policy | — | — | — | — | — | ✓ |

Developer feedback can use a separate issue/comment mechanism in the future. Current `POST .../feedback` transitions to reviewer authorization. Suppression affects review display only and leaves signed evidence intact. Admin cannot assign an owner role without owner authorization or remove the last owner. A repository grant of `read`, `review` or `maintain` caps capabilities even for a higher role, except explicit repo administration. Token permissions equal the intersection of token scopes, principal role and resource grants.

### 9.3 Threat model and controls

| Threat / boundary | Required controls and verification |
| --- | --- |
| Malicious PR, dependencies or generated test | Keep source-review static. Run committed fixtures on isolated runner. General execution requires independent VM boundary, no host socket, restricted guest identity/egress, bounded resources and teardown canaries. |
| Cross-tenant object access / privilege escalation | Central authorization on all routes and artifacts, forced RLS, composite tenant keys, isolation tests with two orgs and revoked members. Default deny unknown resources. |
| Prompt injection / unsafe provider output | Treat source, diffs, logs and comments as untrusted data. Strip/redact likely secrets, send bounded consented context, no model tools or write access. Validate schema, citation IDs, changed locations and policy. |
| Accidental source sharing / leaked credentials | Model-free default, per-run explicit consent, per-repo and org policy, provider allowlist, encrypted secrets, audit consent, block sensitive/private data unless approved. Cache by tenant, policy, model/prompt version and source digest. |
| SSRF, path traversal, archive bombs | Parse exact HTTPS GitHub PR URL, fixed API hosts, deny redirects to arbitrary origins, reject private/link-local/metadata destination, safe relative paths, bounded archive/decompression/file/log limits, disable unsafe Git hooks/submodules unless approved. |
| Duplicate/replayed webhook | Verify HMAC on raw body using constant-time compare, allowed event/action/installation/repo, unique delivery ID/digest, atomic admit. Conflicting replays rejected and audited. Respond after persistence within GitHub timeout. |
| Stale or tampered output | Pin base/head and recheck PR after ingest and before publication. Job nonce, lease fencing, signed runner envelopes, test/image digests, immutable receipt chain and independent trusted key. |
| Resource or spending exhaustion | Distributed quota/admission policy, request/capacity/body/log limits, max attempts, fair queues and provider reservation. Rate limit trusted client IP or anonymous demo identity, with separate global caps. |
| Session theft, XSS, CSRF | Secure HttpOnly cookie, CSRF for mutation, strict CSP and safe rendering of diffs/SARIF/logs, TLS/HSTS, no tokens in URLs, exact origin/CORS, session expiration and rotation. |
| Compromised worker or secrets | Separate accounts/network, no application DB/provider key in guest, secret manager or protected signer keys, short-lived artifact access, rotation and logged access. |
| Supply-chain compromise | Pin lockfiles, image digests and CI action commit SHAs, review workflow changes, SBOM, dependency/container scans, signed build provenance and minimal repo permissions. |
| Data exposure through logs/telemetry | Use controlled structured logs, sanitize message/error fields, drop source, keys, auth headers and prompt text by default. Public runtime shows limited aggregate measurements only. |

Security guidance reviewed against [GitHub webhook validation](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries), [OWASP REST access and resource testing](https://cheatsheetseries.owasp.org/cheatsheets/REST_Assessment_Cheat_Sheet.html) and [Firecracker production host recommendations](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md).

### 9.4 Execution trust boundary

**Curated profile.** Keep fixture IDs and immutable pinned dataset digest as the entire public execution input. Use pre-pulled image digest, network disabled, read-only root FS, non-root UID, dropped capabilities, `no-new-privileges`, PID/CPU/memory/tmpfs/output/time limits, and a dedicated restricted fixture host. Existing code uses a Docker socket in the fixture worker, which grants privileged authority on that host. Keep the worker inaccessible from the internet and configure production to reject local fallback when remote executor or trust key is unavailable. Pin image/runtime and record actual executor provenance. Cap stdout/stderr while streaming to avoid unbounded capture.

**Future isolated profile.** Dedicated KVM-capable Linux execution hosts, using Firecracker/jailer and regular host/guest kernel and microcode patching. Provision fresh microVM per branch/repetition (or certified clean snapshot), immutable image, unique UID/context and ephemeral scratch disk. Enforce deadline, vCPU/RAM, disk/log/output, PID and IO limits from outside guest. Fetch pinned source from authorized broker by digest before boot; verify archive paths, symlinks and size. Resolve approved locked dependencies through allowlisted, rate-limited artifact proxy in a separate build phase with deny-default networking and no repository/provider credentials inside VM. Runtime test phase has no internet, service/metadata access or persistent host mounts. Treat test output as untrusted guest input; host collector measures exit, deadline, actual resource consumption, test/input/environment hashes and creates signed result. Teardown and garbage-collect every instance even on timeout, worker crash or cancellation. KVM availability, runner budget, host hardening and adversarial egress/cross-job/teardown tests are preconditions. [Firecracker production setup](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md).

## 10. External services and dependency contracts

| Integration | Use and credentials | Resilience / release condition |
| --- | --- | --- |
| GitHub REST + Git | PR metadata, bounded diff/source snapshots and exact commit identities. App installation token scoped to authorized repositories/read permissions. Trusted V1 Git clone isolated by profile. | API rate limit, bounded pagination, re-check exact SHAs before and after ingestion, skip/truncation reason, conditional cache scoped to repository. GitHub files API has a documented 3,000-file overall maximum. Preserve app cap of 100 until paginated coverage is verified. |
| GitHub App webhooks | `pull_request` opened/reopened/synchronize and installation/repository access changes. HMAC, delivery ID, registered installation and permission mapping. | Durable event admission within 10 s, verify signature and dedupe before queueing. Redelivery/reconciliation for missed deliveries, revocation processing. |
| GitHub Checks | Neutral check containing proof link/digest and human-review language. `checks:write` only for enabled publication identity and target repository. | Verify exact current head and receipt, explicit approval, operation-key reconciliation/upsert, audit. Registration and live staging install test required. |
| Nebius Token Factory | Existing OpenAI-compatible Nemotron Lightning ordinary category, Super candidate for tests/repair. Server-side `NEBIUS_API_KEY`. | Verified model IDs and rates on release, strict time/length budgets, no automatic paid retry, source consent. |
| Vultr Inference | Existing MiMo Flash independent critic using `VULTR_API_KEY`. | Separate failure handling. Critic advisory. Never silently route to different provider/model without appropriate consent and budget. |
| OIDC identity provider | Identity, MFA/session initiation. OIDC client secret server-side and redirect configuration. | Verify issuer/JWKS with cache/rotation and fail closed for unauthorized sessions. Choose provider based on owner account, residency and pricing. |
| PostgreSQL and object storage | Durable relational state, work queue, encrypted private artifact objects. | Backup and recovery, health checks, scoped DB/storage identities, encryption, retention, stale upload cleanup. |
| Cloudflare Worker / HTTPS edge or managed ingress | Existing V2 route exposure, TLS and rate limiting. | Stable named tunnel/DNS or direct HTTPS, authenticated origin, private operator routes, no Quick Tunnel dependency for production SLO. |
| NVIDIA driver/Container Toolkit and CuPy | Optional Dell CUDA lexical ranker. | CPU fallback, validate hardware compatibility and role-specific health. Public demo and source review work on CPU. |
| OCI registry and package/dependency proxy | Build pinned service and fixture images; future approved guest dependencies. | Verify digests/SBOM/signatures, allowlist, separate build-time egress, registry snapshots, no runtime dynamic image pulls. |
| SARIF and external scanners | Existing SARIF export/normalization; later scanner adapter for allowlisted tools | Validate safe paths, changed-line coverage, schema and resource cap; static observations retain provenance. |
| External datasets / ReviewBench | Independent licensed research cases and pins | Verify license and snapshot feasibility; maintain exclusions and raw manifests. No provider calls until budget and consent granted. |

External contract references: [GitHub PR files](https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#list-pull-requests-files) · [GitHub webhook best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks) · [Installation tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app). Provider IDs, endpoints and dated pricing sources are recorded in [current model catalog](backend/app/v2/models.py). Current pricing and model availability must be revalidated before paid operation. No new third-party account, token, purchase, deployment or inference is required to approve the design.

### 10.1 Inference spending and consent

Each request enters the single model gateway. Verify run consent, approved provider/model, organization policy, source classification, max token/input/output bounds and current rate version. Atomically reserve against deployment and organization accounts and per-review limit in a fixed lock order, count paid attempts, then commit before provider call. Deduplicate each logical invocation across job retries. Settle actual reported token usage where valid; retain pessimistic reservation as uncertain when response/usage is ambiguous. Reconcile billed amounts separately and block new reservations if caps would be exceeded. App-side limits are conservative admission accounting; actual provider invoices and provider limits remain independent.

Retain $1 lifetime development cap, $0.03 review cap and three provider attempts initially. Public demo and default source review use zero model calls. Scoped caching includes org, repository/source digest, model/pricing/prompt schema version, consent and policy; validate cached output and log cache hit without spending. Private source-sharing stays disabled until owner and user approval. Consent revocation blocks future sends and cache reuse, and records previous transmissions for privacy/audit follow-up. Model responses remain candidates and cannot upgrade verdicts or trigger execution/write-back automatically.

## 11. Scalability, performance and reliability

### 11.1 Initial sizing and bottlenecks

Start load testing on 2 API replicas (1–2 vCPU/1 GiB each), 2 source workers (2 vCPU/2 GiB each), PostgreSQL (2–4 vCPU/4–8 GiB, SSD, backup/PITR), separate fixture host with 2 slots, optional single GPU ranker, and private object storage. These are test configuration estimates; measure on the actual Dell and eventual hosting environment. Do not assume one Dell supports all production replicas or KVM isolation. A fixture worker currently serializes through one semaphore and runs six sequential checks. At 10 s per check, the test-time budget alone can reach 60 s before provisioning/cleanup. A typical faster workload should be measured before increasing concurrency. A 12-case benchmark with three repetitions schedules 36 reviews and 216 checks. With two slots and assumed 60 s per fixture, that is about 18 minutes of execution slot time across the suite; actual durations and retries vary. Queue benchmark work at lower priority to maintain interactive latency.

Set explicit limits per demo session, user, org, repo, job type and deployment. Initial trial caps are two active reviews per user, four per org and 10 anonymous demo starts per minute globally with a smaller per-session burst; reserve one fixture slot for public/interactive requests and pause benchmark admission under pressure. Bound total ready queue (initially 100), worker concurrency, request deadlines, DB pools and artifact bytes. Use global backpressure and return 429/503 with retry guidance. Reconcile active quotas against persisted lease state.

### 11.2 Scaling and optimization paths

- API replicas remain stateless apart from PostgreSQL session data. Scale with p95 request latency, CPU and active streams. Bound concurrent SSE and poll/event query rate. Use a DB notification hint for committed events if measurements justify it; event log remains source of truth.
- Scale source and execution workers independently by eligible queue length, oldest job age, worker utilization and external rate limits. Use per-tenant fairness and one benchmark coordinator. Test additional workers for throughput and budget/lease correctness.
- Bound GitHub fetches by count, bytes and timeout; scope conditional caches to tenant and immutable SHA. Cache static results by tool/policy/version and input hash where safe. Use actual dependency neighborhoods before expanding to AST/function-level context. Avoid shared mutable Git worktrees and untrusted shared package cache.
- Keep bulk logs, diffs and signed artifacts out of hot list queries. Page review history and finding details; append progress events rather than rewriting a JSON run document on every stage. Use indexes and query plans, bounded DB connections and transaction latency metrics.
- Optimize base/head test provisioning by verified immutable images or clean snapshots, use matched environment digests and record repeated tests. Parallelize within quota when proven deterministic and reproducible. Ranker batching/CPU fallback is evaluated before adding GPUs. Provider calls stay bounded by consent, actual price and latency.
- Consider a dedicated queue broker if measured PostgreSQL queue locks or event volume remain a bottleneck after indexing, cleanup and partitioning. Consider an orchestrator such as Kubernetes when multi-host scheduling/rolling-release overhead becomes a measured operational constraint. Establish trigger metrics and revisit ADRs before introducing services.

### 11.3 Failure domains, observability and recovery

Production API readiness checks PostgreSQL schema/connectivity and artifact capability within a short timeout. Optional model/GPU outage degrades individual features and is surfaced with real provenance. Fixture/general runner readiness gates their own profiles. Keep liveness independent of remote provider status. Use structured metrics with request/job correlation IDs, bounded labels and no source content.

| Metrics and alert | Initial trigger / response |
| --- | --- |
| HTTP latency, errors and saturation | p95 > 500 ms for reads or > 1% 5xx over 5 min when traffic is meaningful; inspect dependency and DB spans |
| Queue depth, oldest age and stuck leases | Interactive oldest job > 120 s, expired lease count rising; throttle, recover, add worker capacity |
| Execution failures, timeouts, cleanup | Any failed teardown or suspected guest egress disables execution profile and pages operator |
| Database storage, connections, locks | Sustained > 80% capacity or lock/pool waits affecting SLO; tune/scale and investigate |
| Provider spend and quota | 80% of effective budget alert; at cap block admission. Report uncertain usage and reconciliation |
| GitHub calls and delivery | Rate-limit pressure, stale SHA rate, missed deliveries and repeated check publication failures |
| Receipt integrity | Any mismatch or untrusted signer result is a security event; fail closed, quarantine evidence |
| GPU | Accelerator fallback rate, rank time, queue and VRAM; keep CPU route available |
| DR | Backup older than RPO window or failed restore drill; investigate before release |

Log retention and access follow section 5.4. Trace review/job identity through GitHub ingestion, workflow, runner and signing. Run restore drills for PostgreSQL, immutable object manifests and signing keys, including evidence verification and lease reconciliation. Multi-host API/worker redundancy and durable storage are required for the proposed high-availability target; a single development machine is an acknowledged failure domain.

## 12. Deployment architecture and CI/CD

### 12.1 Environment topology

| Environment | Deployment |
| --- | --- |
| Local development | Existing V2 Compose profile with CPU ranking option, local PostgreSQL and fixture-only worker. File artifact adapter or test object-store endpoint. Test IdP or local OIDC configuration. Model-free default. |
| CI | Disposable PostgreSQL, mocked external HTTP or committed fixtures, ephemeral key pairs, real fixture/test-container integration where required. No production credentials. |
| Staging | Separate HTTPS domain, DB, object bucket, secret namespace and GitHub test installation. Dedicated runner host and controlled load/security probes. |
| Production | Stable HTTPS ingress, stateless web/API replicas, private managed or replicated DB, separate worker pool, dedicated fixture/VM hosts, object store, identity provider, private metrics. Provider/GitHub integration enabled only after staging tests. |
| Trusted V1 | Existing private Compose or local CLI operated on a trusted host; isolated credentials, volumes, routes and execution authority. |

```mermaid
flowchart TB
  Internet[Public internet / GitHub] --> TLS[Stable HTTPS ingress]
  TLS --> WEB[Web replicas]
  TLS --> API[API replicas]
  subgraph PrivateControl[Private control network]
    API --> DB[(PostgreSQL with backups)]
    API --> Obj[(Encrypted artifact store)]
    Workers[Orchestration replicas] --> DB
    Workers --> Obj
    Telemetry[Private observability]
    Workers --> Telemetry
    API --> Telemetry
  end
  Workers -->|authenticated bounded request| FixtureHost[Dedicated fixture host]
  Workers -. conditional future .-> VMHost[Separate hardened execution host]
  Workers -->|optional| GPUHost[Private GPU worker]
  Workers -->|allowlisted HTTPS| Services[GitHub and model providers]
  VMHost -->|build-only controlled egress| Proxy[Dependency proxy]
  VMHost -->|scoped artifact grants| Obj
```

Current V2 [Compose](compose.v2.yaml) binds frontend/api loopback, mounts Docker socket only in the fixture worker, requires GPU runtime and uses separate volumes. [Online runbook](deploy/README.md) describes Nginx and a Quick Tunnel whose URL changes on restart. Use a named tunnel with controlled DNS or a managed stable ingress, authenticate origin connectivity and expose webhook path only for registered App. Preserve evidence and signing keys across redeployments. Keep worker/GPU/database/internal metrics endpoints off the public gateway. Dedicated execution host deployment must be gated on KVM validation, host isolation, region and cost.

### 12.2 Configuration and secrets

Maintain versioned, documented example configuration with environment-specific overrides. Keep secret values in an operator secret store or protected runtime injection. Separate database roles, API/session secrets, GitHub App private key and webhook secret, model API keys, worker credentials and receipt signing keys. Rotate independently and audit access. Browser build contains only public endpoint/config values. Validate production config at startup with strict mode: require real authentication settings, allowed HTTPS origins, remote fixture worker trust, enforced quota settings and storage/DB configuration. Missing optional provider or GPU credentials makes only that feature unavailable.

Pin service runtime images by version/digest and run as non-root with read-only filesystems, restricted tmpfs, capabilities dropped and resource limits. The dedicated execution host has intentionally distinct privileged components under audited operator control. Encrypt service connections crossing hosts and encrypted storage/backups. Manage DNS, ingress, hosts, database and object policy as version-controlled infrastructure configuration once hosting provider is selected. Compose remains practical for local and trusted self-host use. Scale to multi-host infrastructure before claiming production HA targets.

### 12.3 CI/CD stages

Existing [GitHub Actions CI](.github/workflows/ci.yml) runs Python/JS tests, typecheck/build, GPU CPU fallback, CLI Docker acceptance, dependency audits and the keyless V1-style judge stack. Existing separate V2 Playwright config targets `v2-e2e`; the default Playwright command targets `e2e`. Add an explicit real V2 acceptance job. Retain static site workflow and historical evidence tests.

| Pipeline stage | Required work / release gate |
| --- | --- |
| PR quality | Lint/typecheck, backend pytest (current minimum coverage 80%), unit and contract tests, frontend Vitest/typecheck/build, CLI and GPU CPU-fallback tests, website tests |
| Contract and migrations | OpenAPI compatibility + generated frontend contract check, clean PostgreSQL schema upgrade, test migration from SQLite fixtures/legacy receipts, tenant policy tests |
| Security | Secret scanning, dependency and image audits, workflow permissions, pin third-party Actions by commit SHA, SBOM and signed image provenance. Block high/critical release vulnerabilities pending documented remediation/approved risk. |
| Integration | Disposable DB and object storage, mocked GitHub/provider contracts including failure, durable job worker, real pinned offline fixture runner, budget/replay/concurrency/crash tests |
| Browser acceptance | V2 real-stack Playwright for visitor, authenticated developer/reviewer/admin, report/repair/receipt and benchmark. Preserve V1 trusted profile acceptance. |
| Build | Build reproducible multi-component OCI images once for exact commit, tag manifest with commit/digest, scan/sign/publish to private registry using short-lived CI identity. |
| Staging | Apply compatible migrations as a dedicated job, deploy immutable images, smoke fixture, receipt verify, auth/role tests, model-free PR and GitHub sandbox webhook, queue/recovery/load/restore checks |
| Release approval | Protected main/branch review and environment approval, record image digests/schema version, verify health, security gates and rollback readiness |
| Production deploy | Progressive API/UI/worker rollout (canary or blue/green), drain compatible jobs, only intended feature flags, readiness and alert gates, rollback on failed smoke or sustained error threshold |

Use expand/contract migrations for compatible rolling releases. New writes and schema changes require tested backward compatibility or a controlled maintenance window. Rollback restores previous image digests/configuration with compatible schema. Destructive schema rollback only after data reconciliation and verified backup. Production credentials never enter untrusted PR jobs; paid/provider and live GitHub tests run only in protected opt-in staging with approved budgets. Record each release version, commit, dataset/harness digest and migration ID. Verify the receipt signing trust chain survives upgrades.

## 13. Testing strategies and implementation plan

### 13.1 Acceptance test matrix

| Test layer | Cases required |
| --- | --- |
| Domain unit | Base/head status matrix, uncertainty/invalid oracles, repeated/flaky outcomes, path/diff parser, same-file occurrence fingerprints, receipt canonicalization, invalid citations and redaction |
| Persistence | PostgreSQL constraints, same-review references, tenant RLS and pool isolation, job claim with parallel workers, lease expiry, idempotency and event order, budget reservation race, immutable receipts |
| Integration | GitHub auth/installation revocation, incomplete file coverage, stale SHA, webhook raw HMAC/duplicates/conflicts, provider timeout/uncertain charge, worker signature/nonce mismatches, GPU fallback |
| Contracts | OpenAPI and generated frontend types, legacy V1 and V2 shapes, expected error status/body, SSE reconnect/cursor/heartbeat, schema and body limits |
| End-to-end | Anonymous curated fixture and repair, visitor cannot read private review, authenticated pinned PR, model-free and consent-gated modes, role/feedback/receipt export, benchmark job, cancel and retry paths |
| Security | Cross-tenant ID swap for every route and artifact, vertical escalation, CSRF, XSS in diff/logs, SSRF, traversal, expired token, secret/path/log redaction, unauthorized publication |
| Runner containment | Malicious canaries for egress, metadata/host/socket access, filesystem escape, fork/CPU/memory/disk/log exhaustion, poisoned dependency/cache, timeout and teardown. Required before enabling future isolated profile. |
| Recovery | Kill API/worker during admission and execution, restore DB/object/signing backup, database failover, stale lease fencing, no double paid call, no duplicate check, durable benchmark resume |
| Load | 50 sessions, burst of 100 queued jobs, long SSE connections, overlapping benchmark/interactive work, p95 latency, fairness, bounded memory, throughput and cost |
| Research | Seeded suite with reproducible manifests, independently labeled real PR benchmark, precision/recall/abstention, repeated runs and comparative/ablation metrics. |

Existing tests provide the regression baseline in [backend tests](backend/tests/), [frontend tests](frontend/tests/), [V2 browser tests](frontend/v2-e2e/) and [GPU tests](gpu-worker/tests/). Establish a reproducible baseline after approval with `make test`, V2 browser acceptance against the running fixture stack and dependency audit. The present review is a repository and design inspection. No runtime test suite, deployment, paid call or new research run was performed.

### 13.2 Implementation sequence after approval

| Phase | Deliverables | Acceptance before next phase |
| --- | --- | --- |
| 0 — baseline | Reproduce current model-free V1/V2 tests, preserve provenance, audit dependency locks, capture deployment inventory and create working branch | Clean baseline report and owner-approved ADRs |
| 1 — persistence and workflow | PostgreSQL/Alembic, repository adapters, idempotent job/event/lease/benchmark control, SQLite import and budget ledger, immutable receipt revisions/object artifacts | Migration/rollback drill, parallel worker and crash recovery, evidence signature compatibility |
| 2 — identity and access | OIDC sessions/scoped API tokens, role/repository policies, tenant RLS, public demo projections, frontend/API contracts | Cross-tenant and authorization tests, consent and rate/idempotency guardrails |
| 3 — production foundation | Dedicated fixture runner, CPU/GPU profiles, stable ingress, secrets, metrics, backups, staging/production release pipeline | Real V2 E2E, load checks, backup restore and incident procedures |
| 4 — GitHub lifecycle and privacy | Register authorized staging App, installation/scope reconciliation, reliable webhook/check publishing, controlled private-repo support | Live staging integration, no stale writes, explicit repository visibility, retention and consent acceptance |
| 5 — isolated generated execution | Dedicated VM executor, dependency proxy, versioned language harness, host-signed evidence, user-selected test/repair workflow | Adversarial containment/teardown, repeat stability, required non-regression checks, result calibration |
| 6 — research expansion | Licensed real-PR dataset, baseline and critic ablations, incremental scanner/context improvements, optional ecosystem adapters | Independent labels, complete raw evidence and reproducible reporting |

Phase 1 initially remains private/model-free until phase 2 authorization is in place. Deploy public features only from the completed foundation gate. Implement each phase in a reviewed branch, small logical changes, and updated ADR status. Measure and review risk at each release rather than treating the entire roadmap as a single deployment.

## 14. Architecture review, risks and approval

### 14.1 Source-reviewed gaps and mitigations

The implementation review found concrete coverage gaps that drive the proposed design. Severity is an architecture assessment, and runtime exploitability or incidence has not been tested here.

| Priority | Risk / evidence from repository | Impact | Mitigation / release gate |
| --- | --- | --- | --- |
| Critical | Trusted V1 executor and V2 fixture worker have host-equivalent Docker socket authority. V2 currently restricts fixture inputs. [Compose](compose.v2.yaml) | Exposure of arbitrary untrusted execution can threaten host and other workloads | Keep curated allowlist, separate host, isolate V1; general execution requires dedicated VM and containment tests (phase 5). |
| Critical | Single owner bearer code, no per-user/org/repo membership store. [API](backend/app/v2/api.py) | Shared access and no tenant boundary | OIDC, scoped tokens, RBAC, repo-level grants, forced RLS, BOLA tests before team/public product release. |
| High | Review `BackgroundTasks`, in-process benchmark job/lock, repair locks and rate buckets. [API](backend/app/v2/api.py) | Lost/stuck jobs on restart, duplicate work, multi-replica quota races | Durable PostgreSQL job/lease state, atomic admission, public/tenant quotas, explicit recovery and fencing. |
| High | SQLite rewrites full JSON review payload on progress and scans recent history; V2 budget separate file. [Store](backend/app/v2/store.py) | Write contention, limited history/query and multi-user scaling, cross-store coordination | Normalized PostgreSQL, immutable artifacts, cursor paging, event log and ledger transactions. |
| High | Repair calls `seal` on mutable review, replacing latest receipt; remote worker signature verified then result list returned. [Service](backend/app/v2/service.py) · [Executor](backend/app/v2/execution.py) | Previous signed payload and worker envelope may be unavailable for independent audit | Append-only receipt revisions, parent digest and retained raw worker envelope, rotation + migration tests. |
| High | GitHub App requires live install and registration, publisher posts check runs after checking head and lacks durable publication upsert record. [App adapter](backend/app/v2/github_app.py) | Missed events, duplicate writes, unauthorized/stale repo operations | Verified lifecycle, transactional delivery/job, permission checks and publication reconciliation. |
| High | Paid model ledger is shared locally, provider timeouts retain conservative reservations, no organization-scoped consent/cache identity. [Models](backend/app/v2/models.py) | Spending race during migration, accidental source sharing in multi-user deployment | Single transactional ledger, scoped cache, operation idempotency, explicit consent and uncertain settlement handling. |
| High | Fixture subprocess captures output before checking size and worker has one execution semaphore. Benchmark executes many fixture reviews and uses a separate admission path. [Executor](backend/app/v2/execution.py) · [Evaluation](backend/app/v2/evaluation.py) | Resource exhaustion, long queue and interactive starvation | Stream output cap, bounded fair queues and shared quotas, benchmark case scheduling, capacity tests. |
| High | Current online origin relies on a Dell Quick Tunnel updated after restart. [Deployment runbook](deploy/README.md) | Single-origin downtime and unavailable webhook | Stable named ingress, staging/production separation, restore/failover plan, separate execution resources. |
| Medium | Exact GitHub retrieval currently reads one page of up to 100 files and rejects incomplete file count. [App adapter](backend/app/v2/github_app.py) | Large PR rejection and provider rate/size pressure | Keep safe cap, paginated bounded fetch and complete accounting before increasing cap. |
| Medium | Findings use fingerprint derived from rule/path/claim as ID and incremental lookup scans recent 100 global runs. [Analysis](backend/app/v2/analysis.py) · [Service](backend/app/v2/service.py) | Multiple occurrence ambiguity and lost incremental context | Stable fingerprint + occurrence ID, repository/snapshot-scoped history, explicit lifecycle and tests. |
| Medium | V2 Compose requires GPU service and health even though ranker can use CPU. [Compose](compose.v2.yaml) | Deployment unnecessary dependency on CUDA/runtime availability | Dedicated optional GPU profile and tested CPU-only startup. |
| Medium | Default V2 public API health/runtime expose some host/provider metadata; public aggregate metrics configurable. [API](backend/app/v2/api.py) | Excess infrastructure visibility | Minimal public status and authenticated metrics/readiness. |
| High | Existing fixture records and provider smoke tests are limited synthetic/connectivity evidence. [Release scope](docs/v2-release.md) | Overconfident product accuracy or repair claim | Preserve evidence limits, independent data/labels, abstention, measured comparisons and scoped language. |
| Medium | Real V2 browser acceptance has separate config from default CI. [CI](.github/workflows/ci.yml) · [V2 config](frontend/v2.playwright.config.ts) | Production path regression can escape existing CI coverage | Explicit V2 controlled real-stack CI and rollout gate. |

### 14.2 Decisions requested from project owner

The companion [decisions.md](decisions.md) records the alternatives, rationale, tradeoffs and acceptance criteria. The proposed design is ready for architecture review. Implementation can begin after the owner approves the proposed plan and records the authorized release stage in the decision log.

| Approval item | Recommended choice | Decision / owner input |
| --- | --- | --- |
| Source of truth | V2 repository as main development base, V1 preserved as reference and trusted profile | Pending |
| Product scope | Production foundation first (curated fixtures + authorized public PR static review), private/automated/VM research stages as gated extensions | Pending |
| Target deployment | Keep self-host preview, design stable multi-host production foundation; select hosting/region and actual infrastructure budget before provisioning | Pending |
| Identity & privacy | OIDC with individual accounts, org/repo authorization, model-free default. Select IdP and obtain retention/source-sharing policy approval before team/private data use | Pending |
| Persistence | PostgreSQL durable jobs and ledger, encrypted private artifact store, immutable receipt history, legacy data migration | Pending |
| Execution | Dedicated curated worker now, Firecracker on validated dedicated KVM hosts only after containment tests | Pending |
| Model spend | Retain V2 dev caps and explicitly consented routes; approve different production limits before paid evaluation | Pending |
| Objectives | Initial proposed latency, capacity, availability, RPO/RTO and data retention targets (sections 2.4 and 5.4) | Pending |

**Review conclusion:** The consolidated architecture builds on the implemented V2 workspace and preserved V1 verification logic. The most important release blockers are durable execution/job state, individual access and tenant isolation, immutable evidence lifecycle, operational availability, and independent isolation for arbitrary code. The owner can approve the proposal as written or request changes to the ADRs and release gates. This review involved source inspection and documentation creation. The repository revisions reviewed in this proposal provide the baseline for subsequent approved work.
