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

## Lifecycle and provider implementation evidence (wave 4)

All rows remain PARTIAL against the full platform target. CI links refer to tested PR heads; source links refer to merged commits. The three-process reference is a real process/TCP test on one host, not a three-machine fleet.

| Capability | Source revision | CI evidence | Scope / open gate |
|---|---|---|---|
| Provider adapters | [atto-storage-s3.rs](https://github.com/atto-open-infra/atto-storage-s3.rs/commit/2b88be9cde66fb576bb5edc25b016fa362f7fd47) | [Passed](https://github.com/atto-open-infra/atto-storage-s3.rs/actions/runs/52198359880) | Memory-backed adapter contract; live S3/R2/GCS NOT_EXECUTED |
| SQLite snapshot replication | [atto-sqlite-replication.rs](https://github.com/atto-open-infra/atto-sqlite-replication.rs/commit/9d78bc345285fbcab7056207ab116ffbc12d3343) | [Passed](https://github.com/atto-open-infra/atto-sqlite-replication.rs/actions/runs/52198357868) | Local snapshot worker; WAL shipping and remote acknowledgement qualification incomplete |
| Inbox/outbox | [atto-inbox-outbox.rs](https://github.com/atto-open-infra/atto-inbox-outbox.rs/commit/2dc959b5862d0d6dd98ef26fe7fc4bd194c3a434) | [Passed](https://github.com/atto-open-infra/atto-inbox-outbox.rs/actions/runs/52198362096) | Local atomic ledger and duplicate receipts; not atomic with distributed authority |
| Incremental planning | [atto-infra-reconciler.rs](https://github.com/atto-open-infra/atto-infra-reconciler.rs/commit/48abc90ed0926e88ae387f6d355dddc7b7d69fec) | [Passed](https://github.com/atto-open-infra/atto-infra-reconciler.rs/actions/runs/52198365324) | Pure graph planner; provider effects and recovery not executed |
| CAS ownership authority | [atto-fencing.rs](https://github.com/atto-open-infra/atto-fencing.rs/commit/55b58d00b87c1c7d4d8dbc533c9d530f77ecdd31) | [Passed](https://github.com/atto-open-infra/atto-fencing.rs/actions/runs/52198514439) | Single conditional record; trusted coordinator and provider linearizability required |
| Hibernation | [atto-hibernation.rs](https://github.com/atto-open-infra/atto-hibernation.rs/commit/1a201ee51ea52e07e15904994117787b043cdcb0) | [Passed](https://github.com/atto-open-infra/atto-hibernation.rs/actions/runs/52332337635) | Bounded local admission gate, Rust Drop and CAS sleep/wake; OresVM integration incomplete |
| Migration | [atto-migration.rs](https://github.com/atto-open-infra/atto-migration.rs/commit/3281a491c0de0d1f8811f7285d4254b4ae9b1f40) | [Passed](https://github.com/atto-open-infra/atto-migration.rs/actions/runs/52332333809) | Prepared cutover and lost receipt reconciliation; no actual heap transport |
| SQLite conditional authority | [atto-storage-sqlite.rs](https://github.com/atto-open-infra/atto-storage-sqlite.rs/commit/b2c8ac356791f141e40685574289efc7fee04658) | [Passed](https://github.com/atto-open-infra/atto-storage-sqlite.rs/actions/runs/52332634065) | Persistent CAS, concurrent connections, restart; single local authority |
| Network fault simulation | [atto-open-infra-simulation](https://github.com/atto-open-infra/atto-open-infra-simulation/commit/8c0bd32bd79956f916a7086b342f925e26a3f117) | [Passed](https://github.com/atto-open-infra/atto-open-infra-simulation/actions/runs/52332624041) | Deterministic bounded partition/crash/restart model; not actual network |
| Three-process reference | [atto-open-infra-examples](https://github.com/atto-open-infra/atto-open-infra-examples/commit/851743c9b169f9a3c2e2f27de02d718994cfaedb) | [Passed](https://github.com/atto-open-infra/atto-open-infra-examples/actions/runs/52333329092) | Actual worker and authority termination/restart, loopback TCP, persistent SQLite; no physical multi-host or quorum |

Follow-up [bucket transport hardening PR](https://github.com/atto-open-infra/atto-storage-s3.rs/pull/3) merged at [68e9fd6](https://github.com/atto-open-infra/atto-storage-s3.rs/commit/68e9fd69cf42a6a9a0fa5c019edd1c69781405d2) after [Rust and actual MinIO contract tests passed](https://github.com/atto-open-infra/atto-storage-s3.rs/actions/runs/52333455776). The first image pull failed; a pinned upstream source build succeeded. [Cross-component lifecycle fault conformance](https://github.com/atto-open-infra/atto-open-infra-conformance/pull/4) merged at [3b5b302](https://github.com/atto-open-infra/atto-open-infra-conformance/commit/3b5b302d5ca0e673b82473c1a1fa96786039f3cf) after [five integration tests passed](https://github.com/atto-open-infra/atto-open-infra-conformance/actions/runs/52333713577). No cloud credentials are required by the ordinary CI suite.

Prioritize qualified provider conditional semantics, authenticated distributed authority (quorum or qualified external store), durable lifecycle intents and mailbox settlement, real multi-host test deployment, and compiler/runtime heap restoration. Keep separate local, remote and consensus acknowledgement boundaries. Do not use a token as an authentication credential or allow authority backup rollback to reuse epochs.

## Correctness hardening (wave 5)

- [Checkpoint integrity #4](https://github.com/atto-open-infra/atto-checkpoint.rs/pull/4), merged [6aec549](https://github.com/atto-open-infra/atto-checkpoint.rs/commit/6aec549005a977a9be38dafb703ec9c8b33f81fc), [CI passed](https://github.com/atto-open-infra/atto-checkpoint.rs/actions/runs/52386631219): same journal position cannot change payload or schema, including across ownership changes.
- [Fenced transactional messaging #4](https://github.com/atto-open-infra/atto-storage-sqlite.rs/pull/4), merged [7d8ffe4](https://github.com/atto-open-infra/atto-storage-sqlite.rs/commit/7d8ffe467ef946eb5e0d75764589ddcb94ede513), [8 tests passed](https://github.com/atto-open-infra/atto-storage-sqlite.rs/actions/runs/52386759915): local SQLite Store atomically validates actor epoch/revision and persists state, inbox receipt and outbox. Tests cover competing threads, handoff, reopen and rollback. External delivery is at-least-once; snapshot replication still excludes inbox/outbox; separate CAS lifecycle authority not integrated.
- [Provider ETag ABA #4](https://github.com/atto-open-infra/atto-storage-s3.rs/pull/4): draft compatibility-changing proposal for uniquely encoded per-write bytes; [Rust and actual MinIO ABA contract passed](https://github.com/atto-open-infra/atto-storage-s3.rs/actions/runs/52386960033); offline migration review pending. Existing raw objects fail closed. Live AWS/R2/GCS remain NOT_EXECUTED.
- [Replication recovery #3](https://github.com/atto-open-infra/atto-sqlite-replication.rs/pull/3), merged [5493daa](https://github.com/atto-open-infra/atto-sqlite-replication.rs/commit/5493daa193b5bdc5cbe5202dc3e8eb216a4e2364), [three tests passed](https://github.com/atto-open-infra/atto-sqlite-replication.rs/actions/runs/52387167312): simulated lost response after successful manifest put; reopen and reconcile without duplicate generation. Memory-backed provider fault injection, not cloud fault qualification.
- [Fenced message conformance #6](https://github.com/atto-open-infra/atto-open-infra-conformance/pull/6), merged [31df6bf](https://github.com/atto-open-infra/atto-open-infra-conformance/commit/31df6bf27d9f5372edcc57c40d657aa5e2e2100e), [six tests passed](https://github.com/atto-open-infra/atto-open-infra-conformance/actions/runs/52387156593): composition of local fenced message state and checkpoint history protection, not a distributed inbox/outbox settlement protocol.

The following wave extends these earlier results.

## Actor recovery and reconciliation, 29 December 2026

| Capability | Change | CI | Tested scope and limits |
|---|---|---|---|
| Offline object import | [atto-storage-s3.rs #6](https://github.com/atto-open-infra/atto-storage-s3.rs/pull/6) | [Passed](https://github.com/atto-open-infra/atto-storage-s3.rs/actions/runs/52557622969) | Create-only import, identical retry and conflict rejection tested with MinIO. Inventory and routing cutover are manual. |
| Complete snapshot | [atto-storage-sqlite.rs #6](https://github.com/atto-open-infra/atto-storage-sqlite.rs/pull/6) | [Passed](https://github.com/atto-open-infra/atto-storage-sqlite.rs/actions/runs/52557500364) | Actor state plus received, pending and acknowledged messages. A fresh database is required. Maximum encoded size is 16 MiB. |
| Ledger publication | [atto-sqlite-replication.rs #5](https://github.com/atto-open-infra/atto-sqlite-replication.rs/pull/5) | [Passed](https://github.com/atto-open-infra/atto-sqlite-replication.rs/actions/runs/52557786759) | Separate ledger prefix, acknowledgement-only changes, recovery and cancellation before publication. In-flight provider calls can finish. |
| Resident ticket isolation | [atto-hibernation.rs #4](https://github.com/atto-open-infra/atto-hibernation.rs/pull/4) | [Passed](https://github.com/atto-open-infra/atto-hibernation.rs/actions/runs/52615592316) | Repeated attachments to the same actor epoch cannot retire each other’s work. |
| Resumable reconciliation | [atto-infra-reconciler.rs #3](https://github.com/atto-open-infra/atto-infra-reconciler.rs/pull/3) | [Passed](https://github.com/atto-open-infra/atto-infra-reconciler.rs/actions/runs/52615535309) | SQLite progress journal with a mock provider. Providers must deduplicate by run and step, and callers must serialize conflicting runs. |
| Source retirement | [atto-storage-sqlite.rs #7](https://github.com/atto-open-infra/atto-storage-sqlite.rs/pull/7) | [Passed](https://github.com/atto-open-infra/atto-storage-sqlite.rs/actions/runs/52615713137) | Permanent retirement is atomic with the final snapshot. Upgrade every writer before use. Previously dispatched effects require separate handling. |
| Fenced ledger handoff | [atto-sqlite-replication.rs #6](https://github.com/atto-open-infra/atto-sqlite-replication.rs/pull/6) | [Passed](https://github.com/atto-open-infra/atto-sqlite-replication.rs/actions/runs/52616026176) | Retry after losing either authority response. Verify the selected destination, generation, position and digest. The authority payload is reserved for the checkpoint pointer. |
| Three-worker recovery | [atto-open-infra-conformance #8](https://github.com/atto-open-infra/atto-open-infra-conformance/pull/8) | [Passed](https://github.com/atto-open-infra/atto-open-infra-conformance/actions/runs/52616316405) | Three sequential processes and separate actor databases on one host. The receiver deduplicates after a lost acknowledgement. |
| Durable signed votes | [atto-consensus.rs #3](https://github.com/atto-open-infra/atto-consensus.rs/pull/3) | [Passed](https://github.com/atto-open-infra/atto-consensus.rs/actions/runs/52616555161) | Fixed keys and two-of-three certificates. Signers reserve votes before signing. Split votes can block progress. |
| Conditional quorum transfer | [atto-fencing.rs #5](https://github.com/atto-open-infra/atto-fencing.rs/pull/5) | [Passed](https://github.com/atto-open-infra/atto-fencing.rs/actions/runs/52616785429) | Optional quorum feature verifies the intended successor and rejects conflicting conditional writes. Restrict direct access to legacy mutation paths. |
| Quorum ledger handoff | [atto-sqlite-replication.rs #7](https://github.com/atto-open-infra/atto-sqlite-replication.rs/pull/7) | [Passed](https://github.com/atto-open-infra/atto-sqlite-replication.rs/actions/runs/52616948902) | One vote leaves ownership unchanged and the source retired. Two votes allow a retry to install the selected snapshot. |
| Signed process recovery | [atto-open-infra-conformance #9](https://github.com/atto-open-infra/atto-open-infra-conformance/pull/9) | [Passed](https://github.com/atto-open-infra/atto-open-infra-conformance/actions/runs/52617147139) | Two overlapping voter pairs authorize consecutive transfers across three local processes. Separate SQLite vote journals use fixture keys on one host. |

### Operating limits

Use the handoff profile only with a trusted coordinator. Drain admissions and external delivery before retiring a source. After retirement, retry the original destination and guard on failure. Keep destination dispatch disabled until installation and ownership verification succeed. Never revive an old database by rolling it back. Preserve stable effect IDs and require durable deduplication at the receiver.

The quorum profile relies on fixed trusted membership, authorized requests, durable non-rollbackable journals and exclusive control over authority mutations. Each voter must check policy and derive the transition independently. Direct legacy writes bypass this profile. After a lost response, reuse the original intent and reconcile the committed record. A split vote can leave an actor permanently unavailable. Do not clear votes or lower the threshold to resume service.

The evidence remains PARTIAL for Atto Fabric. Live AWS, R2 and GCS tests, independent signer hosts and authenticated transport, real provider reconciliation, OresVM heap restoration and cross-compiler qualification remain open.

## Replicated authority, routing and storage experiments, 29 December 2026

| Capability | Change | CI | Tested scope and limits |
|---|---|---|---|
| Replicated control records | [atto-consensus.rs #4](https://github.com/atto-open-infra/atto-consensus.rs/pull/4) | [Passed](https://github.com/atto-open-infra/atto-consensus.rs/actions/runs/52618572538) | Opt-in etcd adapter, mutual TLS and 256 KiB records. Killed the leader of three local members, transferred ownership, removed quorum, checked write rejection and recovered on both rejoined members. |
| Placement | [atto-placement.rs #3](https://github.com/atto-open-infra/atto-placement.rs/pull/3) | [Passed](https://github.com/atto-open-infra/atto-placement.rs/actions/runs/52618396211) | Tenant, capability, capacity and distinct-zone filtering. Reservation remains the caller’s responsibility. |
| Discovery | [atto-discovery.rs #3](https://github.com/atto-open-infra/atto-discovery.rs/pull/3) | [Passed](https://github.com/atto-open-infra/atto-discovery.rs/actions/runs/52618399828) | Reject stale ownership and same-epoch wake notifications. Scope the directory and backing store by tenant. |
| Routing | [atto-router.rs #3](https://github.com/atto-open-infra/atto-router.rs/pull/3) | [Passed](https://github.com/atto-open-infra/atto-router.rs/actions/runs/52618584286) | One retry after explicit stale rejection and a newer epoch. Ambiguous replies require reconciliation. |
| Order example | [atto-open-infra-examples #9](https://github.com/atto-open-infra/atto-open-infra-examples/pull/9) | [Passed](https://github.com/atto-open-infra/atto-open-infra-examples/actions/runs/52618891125) | Local mock payment, redirect, lost reply, reopen and deduplication. Run cargo run --example order. |
| Bounded verification | [atto-open-infra-verification #3](https://github.com/atto-open-infra/atto-open-infra-verification/pull/3) | [Passed](https://github.com/atto-open-infra/atto-open-infra-verification/actions/runs/52618709038) | TLC explored 1,680 distinct states for one epoch. Lowering the threshold to one violated the single-certificate invariant as expected. |
| Durability profiles | [atto-storage.rs #3](https://github.com/atto-open-infra/atto-storage.rs/pull/3) | [Passed](https://github.com/atto-open-infra/atto-storage.rs/actions/runs/52619305562) | Host policy verifies evidence for a single operation. Trusted receipt provenance and membership are preconditions. |
| Incremental ledger upload | [atto-sqlite-replication.rs #8](https://github.com/atto-open-infra/atto-sqlite-replication.rs/pull/8) | [Passed](https://github.com/atto-open-infra/atto-sqlite-replication.rs/actions/runs/52619484046) | An edit in a 320 KiB payload required two 64 KiB block uploads, excluding indexes. Full reads remain necessary. No remote block deletion. |
| Local sandbox forks | [atto-storage-sqlite.rs #8](https://github.com/atto-open-infra/atto-storage-sqlite.rs/pull/8) | [Passed](https://github.com/atto-open-infra/atto-storage-sqlite.rs/actions/runs/52619626707) | Nested copy-on-write payloads, bounded orphan deletion, persistent tombstones and rollback. No live mailbox, authority or runtime heap transfer. |
| Replicated order recovery | [atto-open-infra-examples #11](https://github.com/atto-open-infra/atto-open-infra-examples/pull/11) | [Passed](https://github.com/atto-open-infra/atto-open-infra-examples/actions/runs/52622468264) | Three mTLS etcd processes on one runner. The standby restored a private SQLite database after worker and leader loss. The conditional payment record kept its modification revision. A second worker loss after transfer recovered at epoch 3. |
| Peer partition and lost response | [atto-open-infra-examples #11](https://github.com/atto-open-infra/atto-open-infra-examples/pull/11) | [Passed](https://github.com/atto-open-infra/atto-open-infra-examples/actions/runs/52624565320) | All peer TCP relays disconnected on one host. Three members remained alive and refused linearizable reads. After reconnection a waiting supervisor recovered at epoch 2 with an unchanged simulated receiver receipt version. No live payment service. |

### Deployment boundaries

The Raft test ran on one host. Configure a dedicated CA per cluster, a trusted cluster ID and least-privilege credentials. The adapter checks the response cluster ID. It cannot undo a write sent to a misconfigured endpoint. After timeouts reconcile the committed record before retrying. The signed ownership profile and the etcd control store have separate qualification tests. A majority of ownership votes does not establish payload replication.

Open gates include independent machines and signer processes, key rotation, membership changes, tenant authorization, multi-host failover of the order workload with a real idempotent receiver, real provider reconciliation, live cloud storage, remote reclamation, OresVM restoration and cross-compiler qualification.
