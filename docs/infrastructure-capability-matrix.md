# Open infrastructure capability matrix

Planning baseline, not an inventory of verified implementations. All rows begin UNASSESSED until linked to a repository, commit and executable evidence.

| Capability | Priority | Acceptance evidence |
|---|---|---|
| Local hosting and single-server deployment | P0 | Same application artifact starts and deploys |
| Typed ontology and planning | P0 | Invalid dependencies rejected; deterministic plan |
| Incremental reconciliation | P0 | Changed input updates affected resources; convergence |
| Durable actor SQLite/object storage | P0 | Crash recovery from committed checkpoint |
| Actor discovery and migration | P0 | Stable identity and fenced handoff |
| Durable messaging | P0 | Deduplication and documented delivery semantics |
| Replication and failover | P0 | Stale writer rejected under partition |
| Deployment CLI | P0 | Repeatable deploy and inspect |
| Fault simulation | P0 | Seeded replay of failure schedule |
| Preview and rollback | P1 | Isolated preview; compatible rollback |
| Scheduling and scaling | P1 | Placement respects budgets and constraints |
| Networking and TLS | P1 | Authenticated discovery and rotation |
| TenantVM isolation | P1 | Unauthorized capability denied |
| Telemetry | P1 | Correlated actor and infrastructure lifecycle events |

## Architecture
CLI -> typed ontology -> planner/reconciler/verifier -> runtime fleet -> compute/storage/network adapters.
Local hosting is the first shard. Application and infrastructure actors may coexist; TenantVMs are optional isolation boundaries, not mandatory for trusted actors.

## Inventory protocol
For each existing repo record owner, default branch, scope, dependencies, license, implementation status, CI evidence, capability rows and integration gaps. Use VERIFIED/PARTIAL/FAILED/NOT_EXECUTED/UNSUPPORTED/NOT_IMPLEMENTED only with evidence. Do not create replacement repos before inventory. Rust first, Atto later; no Python implementation.

## First integration gate
One durable application, local to three-node fleet, with recovery, migration, compatible upgrade and telemetry. Test on self-hostable infrastructure without mandatory Kubernetes. See https://github.com/atto-lang/atto-roadmap for research direction.

## First implementation evidence

All rows below are PARTIAL against the full platform target. The linked Rust CI jobs ran successfully on the reviewed PR heads; the linked commits are the merged source revisions. No current row proves actual distributed failover.

| Capability | Merged source | CI run | Scope and gap |
|---|---|---|---|
| Epoch fencing | [atto-fencing.rs](https://github.com/atto-open-infra/atto-fencing.rs/commit/29106fded415c5804d58706a8827b6b951f112cb) | [Passed](https://github.com/atto-open-infra/atto-fencing.rs/actions/runs/52187529005) | In-memory epoch rejection and overflow tests; no distributed authority |
| Local actor state | [atto-storage-sqlite.rs](https://github.com/atto-open-infra/atto-storage-sqlite.rs/commit/576de29257f2979c85030a8cce05459efca324e9) | [Passed](https://github.com/atto-open-infra/atto-storage-sqlite.rs/actions/runs/52194229010) | SQLite reopen and stale-write/revision checks; no cross-node authority |
| Conditional writes | [atto-object-store.rs](https://github.com/atto-open-infra/atto-object-store.rs/commit/401689d9b568f9afca3654e0006a25e2abb3cc9c) | [Passed](https://github.com/atto-open-infra/atto-object-store.rs/actions/runs/52194230895) | MemoryStore CAS tests; live provider adapter absent |
| Snapshot publication | [atto-checkpoint.rs](https://github.com/atto-open-infra/atto-checkpoint.rs/commit/5f36fc4db8bfb0027059003fd221c00078e7e279) | [Passed](https://github.com/atto-open-infra/atto-checkpoint.rs/actions/runs/52194436118) | Versioned manifest, checksum and CAS-race tests; no actual remote durability |
| Simulation | [atto-open-infra-simulation](https://github.com/atto-open-infra/atto-open-infra-simulation/commit/e1bb3c2e3301440945d433e2110b2beaf30dba94) | [Passed](https://github.com/atto-open-infra/atto-open-infra-simulation/actions/runs/52187559831) | Seeded event ordering only; no simulated network execution |

The cross-component [SQLite/checkpoint conformance PR](https://github.com/atto-open-infra/atto-open-infra-conformance/pull/3) pins the merged component revisions, passed [integration CI](https://github.com/atto-open-infra/atto-open-infra-conformance/actions/runs/52194559506) and merged at [5f0eb72](https://github.com/atto-open-infra/atto-open-infra-conformance/commit/5f0eb72c1df05336abb06b1b45dc93f33633f799). Qualification of real remote storage, crash durability, network partitions and actor migration remains outstanding.
