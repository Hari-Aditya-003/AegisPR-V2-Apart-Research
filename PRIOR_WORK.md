# Prior work and Apart Research V2 changes

## Provenance

| Item | Reference |
| --- | --- |
| Original repository | [Hari-Aditya-003/AegisPR](https://github.com/Hari-Aditya-003/AegisPR) |
| Separate V2 repository | [Hari-Aditya-003/AegisPR-V2-Apart-Research](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research) |
| Duplication date | November 10, 2026 |
| Source branch | `main` |
| Exact source commit | [`db06ccc090c6c977968683152635daa14f7056f1`](https://github.com/Hari-Aditya-003/AegisPR/commit/db06ccc090c6c977968683152635daa14f7056f1) |
| Source commit date | October 28, 2026 (as recorded in Git) |
| Inherited history | 188 commits reachable from the source branch at duplication |
| Unmodified baseline in this repository | [`prior-work-baseline-2026-11-10`](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research/tree/prior-work-baseline-2026-11-10) |
| Inherited license | [MIT](LICENSE), preserved unchanged |

This repository is a separate copy for Apart Research hackathon development. The original repository was read and copied, without writes to it. Original commit identities, authorship, timestamps, and source history are preserved.

## What counts as prior work

Everything in the baseline commit is pre-existing work. This includes the application, backend, frontend, GPU worker, verification CLI, tests, evaluation fixtures, website, deployment scripts, documentation, demos, recorded experiments, and evidence receipts. Copying or renaming the project does not make those contributions new hackathon work.

The inherited README and submission documents refer to an earlier Nebius/NVIDIA hackathon context. Their dates, results, links, model usage, private infrastructure, and limitations remain historical statements. They do not establish new V2 results, a new deployment, Apart Research endorsement, submission, or eligibility. Existing website and demo links point to the original project.

## Initial V2 changes

The repository setup changes only:

- Add the V2 title and prior-work disclosure at the top of `README.md` while retaining the original README content below it.
- Add this provenance document and mark the unchanged source commit with the baseline tag.

At the initial duplication checkpoint, application source, tests, license, configuration, and deployment files were unchanged from the baseline. Existing evidence was not rerun or revalidated by copying the repository. Subsequent V2 development is identified below.

## Recording future V2 work

Record each new contribution below with its commit or pull request, date, changed behavior or research question, and supporting test or experiment evidence. Distinguish new measurements from inherited results. The initial setup entry is administrative work only and does not establish work completed during an event's permitted period.

| Date | Contribution | Evidence | Classification |
| --- | --- | --- | --- |
| November 10, 2026 | Separate repository and prior-work documentation | Initial V2 documentation commit; baseline tag above | Repository setup only; no new functionality or research results |
| November 11, 2026 | V2 API, evidence contracts, signed receipts, bounded provider adapters, static coverage, curated remote worker, fixture evaluation, GitHub adapter, new UI and separate deployment | V2 source under `backend/app/v2`, new frontend workspace and tests; [release scope](docs/v2-release.md) | New implementation/integration work; fixture measurements and connectivity checks only, no independent real-PR accuracy claim |

The differential execution concept, seeded source pairs, original model/test/repair workflow, CUDA ranker, V1 API, and original UI were inherited. V2 integrates or extends those pieces; it does not claim to have invented them during the event. The V2.0–V3.0 document is a roadmap, and unfulfilled gates are explicitly listed in the release scope.

To inspect changes after the baseline:

```bash
git diff --stat prior-work-baseline-2026-11-10..main
git diff prior-work-baseline-2026-11-10..main
git log --oneline prior-work-baseline-2026-11-10..main
```

December 15, 2026: [Corrected benchmark F1 scoring](https://github.com/Hari-Aditya-003/AegisPR-V2-Apart-Research/issues/10) for future measurements. In-memory backend regression tests verify the scoring correction; this is not a new benchmark run, and the dated artifacts remain unchanged.
