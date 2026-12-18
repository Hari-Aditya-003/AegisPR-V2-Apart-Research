# AegisPR V2 — Architecture decision records (ADRs)

| Field | Value |
| --- | --- |
| Review date | 2026-12-18 |
| Status | **Proposed — awaiting project owner approval** |
| Architecture | [architecture.md](architecture.md) |
| Source baseline | V1 `db06ccc090c6c977968683152635daa14f7056f1`, V2 `6b41fb584f5b198ec9245b3d29b24ce462755296` |

These records document the rationale, alternatives, consequences and acceptance criteria for the consolidated project. A proposed decision becomes accepted after owner approval. Subsequent changes should record a dated replacement ADR and link the affected architecture section. The two local checkouts remain independent Git repositories for reproducibility.

> This repository is the proposed primary development codebase for the consolidated product. This document records the architecture proposal against the inspected V1 and V2 revisions. Its companion decision log remains pending owner approval.

## ADR-001 — Use V2 as the primary project codebase

**Status:** Proposed

**Context.** V2 was copied from the exact current V1 commit, preserves the prior history and license, and adds the V2 review workspace, fixture worker, signed receipts, budgets, model routing and evaluation. Git ancestry confirms that V1 main is already included in V2 main.

**Decision.** Organize the new workspace with both checkouts. Build the consolidated product in V2 and use V1 as the historical and trusted-host reference. Preserve the V1 CLI and trusted execution profile during future migration. Keep provenance of inherited and new research work.

| Alternative considered | Assessment |
| --- | --- |
| Consolidate development around V2 | Keeps later features, history, tests and one source of future application truth. |
| Merge both repositories as duplicate applications | Increases maintenance and contract duplication without recovering missing V1 history. |
| Rewrite into a third application | Expends effort reimplementing stable functionality and risks losing evidence reproducibility. |

**Consequences and acceptance.** New features land in the approved V2 development branch. Original Git remotes and histories remain available locally. Verify V1 trusted workflow regression tests and V2 review flows. Record new contributions in `PRIOR_WORK.md`. Repository publication or rename needs an owner decision. [V2 provenance](PRIOR_WORK.md) · [Architecture §1](architecture.md#1-repository-baseline-and-project-organization).

## ADR-002 — Retain the existing technology stack and modular control plane

**Status:** Proposed

**Context.** The product needs a web workspace, HTTP API, asynchronous evidence workflow, Python-first verifier, GPU ranking, constrained execution and research tooling. The existing Next.js/React/TypeScript, FastAPI/Pydantic/Python and NumPy/CuPy stack already implements these workflows and has regression tests.

**Decision.** Retain Next.js, TypeScript, React, Python 3.12, FastAPI, Pydantic, SQLAlchemy with asyncpg, pytest, Vitest and Playwright. Run API and orchestration as different process roles sharing a modular application. Keep fixture/general execution and GPU ranking isolated service boundaries. Use domain functions, typed ports/adapters, explicit state transitions and transactional repositories. Add new libraries only for demonstrated requirements. Resolve supported patched dependency versions at implementation.

| Alternative considered | Assessment |
| --- | --- |
| Modular control plane and specialized workers | Supports independent scaling of job types and preserves current code, with explicit trust boundaries. |
| Full microservices per stage | Requires distributed state and versioned network boundaries at current small scale. |
| New frontend/backend frameworks | Adds migration and retraining cost with no demonstrated product requirement. |

**Consequences and acceptance.** Keep current entrypoints, generated API types and tests during extraction. Each module has a clear owner/interface and no privileged guest execution from the API. Profile real workload before introducing another broker, database or service. [Architecture §§3–4](architecture.md#3-target-system-architecture-and-boundaries).

## ADR-003 — PostgreSQL as authoritative production datastore

**Status:** Proposed

**Context.** Existing SQLite WAL files preserve JSON run state, feedback, delivery deduplication and budget accounting. Multi-user tenancy, independent replicas, job leasing, indexed evidence queries and cross-entity integrity need a shared transactional store.

**Decision.** Use PostgreSQL 18, SQLAlchemy async/asyncpg and Alembic. Define normalized relational tables with UUID IDs, tenant-composite foreign keys, indexed query paths, forced row-level policies and integer micro-USD accounting. Store flexible versioned metadata as JSONB. Legacy V1 trusted local profile can continue with SQLite. Migrate V2 historical records through a verified import.

| Alternative considered | Assessment |
| --- | --- |
| PostgreSQL | Transactions, constraints, RLS, queue locking, backup/PITR and existing Python libraries satisfy the needs. |
| Keep SQLite as the shared production database | Suitable for a local single-process workflow; shared multi-replica workflow and tenant isolation become harder. |
| Document store | Flexible payloads but more application-level work for relationships, cross-tenant constraints and quota transactions. |

**Consequences and acceptance.** Introduces a database service and migration discipline. Establish initial schema, indexed queries, two-tenant tests, tested import, row/spend reconciliation, signature-preserving backfill, backup and recovery before cutover. [Architecture §5](architecture.md#5-data-architecture-and-schema) · [PostgreSQL row security](https://www.postgresql.org/docs/18/ddl-rowsecurity.html).

## ADR-004 — Durable PostgreSQL jobs and ordered event log

**Status:** Proposed

**Context.** In-process FastAPI background tasks and locks can lose admitted reviews or benchmark progress during restart. External model, runner and GitHub operations can finish even if the application loses the response.

**Decision.** Store jobs, idempotency, lease/heartbeat/attempt state and append-only review events in PostgreSQL. Claim eligible work with `FOR UPDATE SKIP LOCKED`; persist state transitions, event and follow-up work atomically. Use lease fencing and operation-level idempotency/reconciliation. Separate interactive, benchmark and execution concurrency. Stream persisted events using SSE and polling fallback.

| Alternative considered | Assessment |
| --- | --- |
| PostgreSQL queue | Atomic admission with review/policy/budget metadata, manageable for the proposed initial workload. |
| In-process tasks | Easy local demo, but no durable recovery across restarts or replicas. |
| Redis/RabbitMQ/Celery or managed broker now | Viable at larger scale; introduces additional service and dual-write coordination before demand is measured. |

**Consequences and acceptance.** Workers use leases, heartbeats, capped retries, deadline and reaper. Test claim concurrency, crash after admission, expired lease, cancellation, duplicate admission, paid-call uncertainty and publication retries. Revisit broker choice if queue pressure becomes a measured bottleneck. [Architecture §§6–7](architecture.md#7-workflow-orchestration-and-failure-handling) · [PostgreSQL queue locking](https://www.postgresql.org/docs/18/sql-select.html).

## ADR-005 — Immutable evidence revisions and artifact storage

**Status:** Proposed

**Context.** AegisPR's differentiator is inspectable evidence. The existing signature scheme is implemented. Current repair logic replaces the latest receipt and the remote executor verifies a worker receipt before returning execution entries, creating a need to retain prior and raw signed envelopes.

**Decision.** Keep Ed25519 and RFC 8785 canonicalization. Preserve legacy signed bytes and legacy canonicalization. Store immutable signed manifests and large logs/diff/test artifacts by digest in tenant-private object storage. Persist revision and parent links, trusted signer identity and raw worker envelopes. Keep mutable feedback separate. Provide offline verification against independently trusted public keys and artifact digest checks.

| Alternative considered | Assessment |
| --- | --- |
| Immutable artifact + relational metadata | Efficient review lists and independent verification; clear audit history. |
| Mutable single JSON report | Simple preview storage but repair and retention complicate evidence lineage. |
| Sign only a database row | Does not independently preserve large evidence artifacts and portable verification. |

**Consequences and acceptance.** Requires object storage, lifecycle policy and key management. Verify existing receipts unchanged, reject altered artifact/manifest/key, reproduce parent lineage, rotate signing keys and restore trusted identity. Add filesystem adapter for trusted local development. [Architecture §§5, 8](architecture.md#82-proof-receipt-design) · [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.html) · [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html).

## ADR-006 — Individual OIDC identity and organization/repository authorization

**Status:** Proposed

**Context.** The existing shared owner access code covers private preview access. A team workspace needs individual identity, role/grant checks, revocation, privacy and attributable actions.

**Decision.** Use OIDC authorization-code flow with PKCE, server-side opaque sessions and CSRF protection for browsers. Issue narrowly scoped revocable tokens for CLI/CI. Apply organization membership and repository-grant authorization to every protected object, event, job and artifact. Use forced PostgreSQL RLS as a second boundary. Keep public demo as a separate constrained projection. Owner/admin access follows the capability matrix. Retain legacy code access only for trusted self-host transition.

| Alternative considered | Assessment |
| --- | --- |
| OIDC provider and application authorization | Standard identity and MFA capability with application-domain grants. |
| Continue single deployment password/code | No individual accountability or resource-scoped access. |
| Build custom password/MFA system | Adds sensitive credential lifecycle and recovery work outside core review product. |

**Consequences and acceptance.** Owner chooses an IdP based on existing accounts, region and cost. Validate issuer/audience/nonce/expiry, session rotation, CSRF, membership revocation, token scopes, two-tenant object swaps and role escalation. Private repositories require GitHub user access intersection and installation lifecycle checks. [Architecture §9](architecture.md#9-authentication-authorization-and-security) · [OAuth BCP](https://www.rfc-editor.org/rfc/rfc9700.html) · [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html).

## ADR-007 — Separate safe fixture and general execution profiles

**Status:** Proposed

**Context.** AegisPR executes tests against changed code. V2 public fixtures are committed and bounded, while V1 trusted Docker workflow can install packages and run tests. A Docker-socket worker is privileged on its host. Public/user-supplied arbitrary code needs a stronger independent environment.

**Decision.** Retain curated fixture-only worker with digest-pinned offline containers on a dedicated restricted host; keep V1 private/trusted. Implement the future general runner on dedicated hardened KVM Linux hosts with Firecracker/jailer, ephemeral per-attempt VM, strict resource/egress limits, approved dependency proxy and host-signed evidence. Require verified containment, KVM support and budget before enabling. Generated tests and patches follow the same boundary and never auto-write to a repo.

| Alternative considered | Assessment |
| --- | --- |
| Curated containers now, independently isolated VMs for future arbitrary tests | Matches current safe product and establishes explicit rollout gates. |
| Expose general Docker execution from existing host | Unsafe expansion of privilege-bearing execution boundary. |
| Buy a managed sandbox or use equivalent isolated VM platform | Potential substitute if it satisfies artifact, network, tenant, cost and attestation requirements; evaluate if KVM hosting unavailable. |

**Consequences and acceptance.** Additional runner host/guest images and proxy, cost and operations. Adversarial egress, host/socket, filesystem, cross-job canary, exhaustion and teardown tests are required. Missing trust/runner availability fails closed or yields scoped analysis-only result. [Architecture §9.4](architecture.md#94-execution-trust-boundary) · [Firecracker host recommendations](https://github.com/firecracker-microvm/firecracker/blob/main/docs/prod-host-setup.md).

## ADR-008 — Evidence-based verdict and constrained AI model gateway

**Status:** Proposed

**Context.** Existing Nebius Nemotron and Vultr MiMo routing is optional and requires consent. Model output can be useful as a hypothesis. Fixture verdicts come from deterministic repeated tests. Existing research evidence is limited to seeded cases and provider smoke tests.

**Decision.** Use model-free static/fixture review by default. Model assistance requires explicit consent and org policy, validated citations and structured output, no tools or write authority, scoped cache, bounded input/output and durable integer spending ledger. Keep $1 development cap, $0.03 per review, max three paid attempts, no automatic paid retries. Settle actual usage where known and retain uncertain reservations. Keep independent critic advisory. Choose future model routes using measured accuracy, cost and latency on equivalent tasks. Verdicts depend on trusted repeated checks and valid contract, with `ANALYSIS_ONLY`, `INCONCLUSIVE` and environment error available.

| Alternative considered | Assessment |
| --- | --- |
| Existing two-provider gateway with strict consent and deterministic evidence | Preserves research capability while controlling spending and source transmission. |
| Always-on model and critic for every review | Raises cost and privacy exposure, and models can fail even on static workloads. |
| Local model as universal prerequisite | Requires hardware capacity and quality benchmark. Existing deterministic profile works without any model. |

**Consequences and acceptance.** Record prompt/model/pricing version, consent actor and per-run budget. Test concurrent reservation/retry/cache scope, uncertain billing, injection and invalid evidence citations. Revalidate provider terms/pricing before enabling paid work. [Architecture §§8, 10](architecture.md#101-inference-spending-and-consent).

## ADR-009 — Versioned REST/SSE and GitHub App automation

**Status:** Proposed

**Context.** The frontend already consumes V2 REST and legacy V1 interfaces. GitHub supports pinned PR retrieval, webhook signatures and installation credentials. Durable async jobs require compatible transition from synchronous repair/evaluation/publication handlers.

**Decision.** Extend `/api/v2` with typed status/receipt/job/resource/auth endpoints, OpenAPI and generated frontend bindings. Keep existing URLs and bounded response compatibility through coordinated transitions. Use SSE with ordered IDs and polling fallback, same-origin browser requests, idempotency keys and cursor paging. Use GitHub App with minimum permissions, HMAC validation, delivery dedupe/admission, pinned snapshots, installation reconciliation and explicitly approved neutral check upsert. V1 stays on separate private route profile.

| Alternative considered | Assessment |
| --- | --- |
| REST/OpenAPI/SSE | Fits existing client and one-way progress, straightforward HTTP authorization and export. |
| WebSocket or GraphQL as primary interface | Additional protocol and authorization complexity with no current bidirectional collaboration requirement. |
| Personal token used globally for automation | Shared broad access, difficult installation and revocation scope. |

**Consequences and acceptance.** Contract snapshots, SSE reconnection, stale GitHub SHA, HMAC/conflicting duplicate delivery, revoked installation, permission and idempotent neutral publishing require tests. Actual App registration in staging is a separate release stage. [Architecture §6](architecture.md#6-api-contracts-and-communication) · [GitHub App best practices](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app) · [Webhook best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks).

## ADR-010 — Staged deployment with stable HTTPS and independent worker capacity

**Status:** Proposed

**Context.** V2 Compose and Dell/Cloudflare Quick Tunnel already support a preview. Production targets require stable origins, multiple failure domains, secure internal networking, independent worker scaling and controlled credentials. Optional GPU should degrade to CPU.

**Decision.** Retain Compose for local/trusted self-hosting. Use stable HTTPS ingress (named tunnel with controlled DNS or managed direct ingress), stateless API/UI replicas, private PostgreSQL/object storage, dedicated fixture/VM hosts and optional GPU. Separate local, CI, staging and production configuration. Scale worker roles on measured queue pressure. Use structured metrics/traces/logs with private endpoints. Choose actual infrastructure provider and region after budget and hardware review.

| Alternative considered | Assessment |
| --- | --- |
| Small production topology with independent roles and stable ingress | Builds on current infrastructure while supporting measurable expansion. |
| Continue public Quick Tunnel as production origin | Restart-dependent URL and single machine make operational objectives difficult. |
| Kubernetes from day one | Additional cluster/operational cost before demonstrable multi-host scheduling demand. |

**Consequences and acceptance.** Stable DNS/origin, secret rotation, TLS, CPU-only startup, health/readiness, load targets, backup restore and alerts verified in staging. Hosted HA objectives start after the necessary redundancy exists. [Architecture §§11–12](architecture.md#12-deployment-architecture-and-cicd).

## ADR-011 — Evidence-driven testing and progressive CI/CD

**Status:** Proposed

**Context.** Existing Actions and tests cover unit, frontend, GPU fallback, trusted CLI/fixture flows and audits. Real V2 E2E uses a separate Playwright config. New identity, DB, job and execution boundaries need direct regression tests.

**Decision.** Extend GitHub Actions to enforce OpenAPI compatibility, PostgreSQL migrations/isolation, concurrent jobs/ledger, fixture V2 real-stack tests, security/dependency/image scanning, immutable build provenance and staged deployment. Use protected review, environment approval, backwards-compatible migrations, health-based rollout and verified rollback. Production secrets are isolated from untrusted PR jobs. Paid research checks require approved protected environment budget.

| Alternative considered | Assessment |
| --- | --- |
| Extend existing CI and deployment workflow | Preserves working test suites and adds explicit release gates. |
| Rely on local or mocked tests | Cannot sufficiently exercise real persistence, fixture runner, ingress and restart behavior. |
| Manual deploy each service independently | Risk of version/schema mismatch and inconsistent artifact provenance. |

**Consequences and acceptance.** Pipeline time increases for integration and recovery tests. Use reusable controlled fixture images and disposable DBs for repeatability. Record exact commit/image/schema/dataset versions and retain historical evidence. [Architecture §§12–13](architecture.md#122-configuration-and-secrets).

## ADR-012 — Service objectives and retention

**Status:** Proposed

**Context.** No observed production traffic profile, legal retention requirement, region, cost ceiling or formal SLA was provided. Reliable small-team deployment needs measurable objectives from day one. Review records may contain source, logs and encrypted artifacts that require deletion policy and independent receipt verification.

**Decision.** Adopt the proposed engineering targets in architecture §2.4 for initial testing (99.9% hosted availability after redundant production topology, p95 metadata read under 500 ms at 50 concurrent UI sessions, p95 admission under 1 s, p95 progress delay under 2 s, RPO ≤ 15 min and RTO ≤ 2 h). Start with two execution slots, four source-analysis slots, one benchmark suite, bounded job queue and the V2 model-free default. Propose 7-day public demo detail retention, 30-day sensitive raw artifact retention, 180-day private sealed evidence/metadata retention, 365-day audit/ledger retention and 30-day recovery backups. Preserve trust key history; apply shorter sensitive-data retention to legacy envelopes containing raw source. Legal/contractual requirements and user-approved policy may change these values.

| Alternative considered | Assessment |
| --- | --- |
| Explicit measurable initial targets with owner approval | Provides test/recovery criteria while allowing adjustment against actual workload. |
| Undefined performance and retention | Makes it difficult to size systems, review reliability or manage sensitive data. |
| High availability and indefinite storage from the preview | Exceeds demonstrated deployment and creates uncontrolled storage/privacy burden. |

**Consequences and acceptance.** Need real hardware/traffic telemetry, selected hosting region, cost and retention approval. Run load tests and restore drills; verify lifecycle deletion, access revocation and receipt export policy. Revise targets with measured constraints and owner agreement. [Architecture §2.4](architecture.md#24-proposed-non-functional-requirements) · [Architecture §5.4](architecture.md#54-migration-retention-and-backups).

## ADR-013 — Research validation and phased product expansion

**Status:** Proposed

**Context.** The historical V1 and V2 features include scoped GPU ranking, differential verification, fixture metrics, model-provider smoke results and external dataset intake. The project roadmap includes generalized generated tests/repair, specialist comparison, private repositories, scanners, telemetry and ecosystem integrations.

**Decision.** Preserve synthetic benchmark results and inherited/new-work provenance. Release the production foundation first, then GitHub automation/private-repo controls, VM execution and generated repair, and advanced research. Require explicit dataset/license, immutable pins, independent labels, baselines, repeated outcomes, abstentions, failures and threats-to-validity for comparative claims. Generated repair verification requires both the triggering oracle and project-level required non-regression/build/type/lint/security checks in the isolated profile.

| Alternative considered | Assessment |
| --- | --- |
| Stage features by explicit engineering and evidence gates | Maintains usable scope while validating higher-risk capabilities. |
| Enable all roadmap items at initial release | Simultaneous security, integration, research and operational uncertainties increase rework. |
| Claim broad review accuracy using seeded fixtures alone | Synthetic acceptance evidence does not establish real-PR model quality or general repair efficacy. |

**Consequences and acceptance.** Each phase needs a documented release gate, approved work and actual results. Preserve raw manifests, metrics, negative cases and dated model prices. Review scope and architecture when external benchmarking, MCP/GitLab, richer scanners and research profiles have concrete requirements. [Architecture §§2, 8, 13](architecture.md#132-implementation-sequence-after-approval) · [V2 acceptance roadmap](docs/v2-release.md#roadmap-acceptance-status).

## Owner review record

| Item | Proposed resolution | Status |
| --- | --- | --- |
| ADR-001 through ADR-013 | Approve all, or list ADRs requiring revision | Pending |
| Production audience and product stages | Small team foundation with public curated demos and authorized allowlisted PR review, then private/isolated expansion | Pending |
| Hosting and KVM availability | Assess Dell capacity and dedicated production execution hosts / equivalent VM provider before provisioning | Pending |
| OIDC provider, domain/region and data retention | Choose based on existing identity account, region, privacy and approved cost | Pending |
| Production operating and inference budget | Retain current development caps and set production resource limits before paid/live rollout | Pending |

**Owner decision:** Pending.

**Approval date:** Pending.

**Implementation authorization and approved branch/release stage:** Pending.

Approve the architecture and decisions (or provide requested changes) before beginning Phase 0 implementation and runtime baseline verification. This documentation review records no accepted implementation decision on the owner's behalf.
