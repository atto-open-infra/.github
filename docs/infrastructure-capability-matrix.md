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
