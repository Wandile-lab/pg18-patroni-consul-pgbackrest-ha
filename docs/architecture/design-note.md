# PostgreSQL 18 Patroni HA Cluster — Architecture Design Note

**Status:** Implemented and validated in a local Docker lab
**Environment:** Docker Desktop with Linux containers, running through WSL
**Deployment scope:** Local development and operational validation; not production

## 1. Objective

Build and validate a three-node PostgreSQL 18 high-availability cluster using:

- Patroni for PostgreSQL cluster management and leader election.
- Consul as the Distributed Configuration Store (DCS).
- HAProxy for primary and replica traffic routing.
- pgBackRest for full backups and WAL archiving.

The lab also validates isolated backup restoration and recovery of a replica following timeline divergence.

## 2. Implemented topology

The environment uses Docker Compose rather than Azure virtual machines.

Two Compose files define the infrastructure:

- `docker-compose.consul.yml` — Consul server cluster.
- `docker-compose.postgres.yml` — Consul client agents, PostgreSQL/Patroni nodes and HAProxy.

### Components

| Component | Version | Responsibility |
|---|---|---|
| PostgreSQL | 18.7 | Database engine |
| Patroni | 4.1.5 | Cluster management, leader election and replica management |
| Consul | 2.0.3 | DCS and cluster coordination |
| HAProxy | 3.2 | Primary and replica traffic routing |
| pgBackRest | 2.60.1 | Backup management and WAL archiving |
| Docker Compose | 5.7.0 | Local container orchestration |

### PostgreSQL nodes

| Patroni member | Docker container | PostgreSQL role |
|---|---|---|
| pg-node-1 | patroni-1 | Dynamic |
| pg-node-2 | patroni-2 | Dynamic |
| pg-node-3 | patroni-3 | Dynamic |

Roles are determined by Patroni. No node should be assumed to remain the leader.

Each PostgreSQL/Patroni node shares a network namespace with its corresponding local Consul client agent. Patroni communicates with that local Consul agent through `127.0.0.1:8500`.

### Consul topology

The lab runs:

- Three Consul server agents.
- Three Consul client agents, one associated with each PostgreSQL node.

The three Consul servers form a Raft cluster. A quorum of two voting servers is required to maintain consensus.

The lab's Consul membership and Raft peer state were inspected and showed all three servers and all three clients alive, with one leader and two followers at the time of validation.

### Traffic routing

HAProxy exposes two local endpoints:

| Endpoint | Purpose |
|---|---|
| `127.0.0.1:5000` | Primary/write traffic |
| `127.0.0.1:5001` | Replica/read traffic |

HAProxy uses Patroni REST API health checks to identify eligible primary and replica nodes.

These endpoints are local lab interfaces, not externally exposed production endpoints.

## 3. PostgreSQL high availability

Patroni uses Consul as its DCS to coordinate cluster state and leadership.

The lab has demonstrated leader changes and replica following. HAProxy routing was also tested during failover exercises.

### Replication configuration

The cluster uses PostgreSQL streaming replication with:

- `wal_level = replica`
- `max_wal_senders = 10`
- `max_replication_slots = 10`
- `hot_standby = on`
- `wal_log_hints = on`
- `use_pg_rewind = true`

The active dynamic Patroni configuration was inspected during troubleshooting.

### Replica recovery validation

On 14 December 2026, `pg-node-2` became unable to follow the leader after timeline divergence.

At the time of recovery:

- `pg-node-3` was leader on timeline 15.
- `pg-node-1` was streaming on timeline 15 with zero reported lag.
- `pg-node-2` was stuck starting from an older timeline.

A Patroni-managed reinitialisation of `pg-node-2` was accepted and completed.

The subsequent cluster status showed all three members on timeline 15, with both replicas streaming and reporting zero lag.

The precise underlying cause of the timeline divergence was not established. The recovery demonstrates the tested reinitialisation procedure, not a proven root cause or proof that every rewind scenario will succeed.

See `docs/runbooks/pgbackrest-recovery.md` for the recovery procedure.

## 4. Backup architecture

pgBackRest manages PostgreSQL backups and WAL archiving.

The repository is stored in the Docker named volume:

`pgbackrest-repo`

The volume is mounted by all three PostgreSQL containers at:

`/var/lib/pgbackrest`

The current configuration includes:

- Full backup retention: 2
- Differential backup retention: 4
- WAL archiving enabled
- Archive timeout: 60 seconds

### Verified backup

A full backup completed successfully on 10 December 2026:

| Field | Value |
|---|---|
| Backup label | `20261210-171304F` |
| Type | Full |
| Reported database size | 22.9 MB |
| Reported file count | 979 |

WAL archiving was checked, and pgBackRest reported the stanza as healthy during subsequent inspection.

### Isolated restore

The verified full backup was restored into a separate Docker volume named `pgbackrest-restore-test`.

An isolated PostgreSQL instance was started using that restored data directory. It completed archive recovery, became ready to accept connections, and returned the expected test table and row.

The live Patroni data directories were not overwritten during this restore validation.

## 5. Storage and disaster-recovery limitations

The current backup repository is local Docker storage on the same host as the database containers.

This creates a shared failure domain: loss of the Docker host or its storage could affect both the database and its backups.

Silo/S3-compatible remote storage has not been configured or validated.

Consequently, this lab does not yet demonstrate:

- Off-site backup durability.
- Recovery after loss of the Docker host.
- Remote repository authentication or connectivity.
- Point-in-time recovery to a deliberately selected timestamp.

A successful isolated restore demonstrates that the tested local backup can be restored. It does not establish complete disaster-recovery capability.

## 6. Security and operational boundaries

This is a local learning and validation environment.

The current configuration must not be treated as production hardened. In particular:

- Database access rules require review and restriction before production use.
- Credentials must remain in the local `.env` file and must not be committed.
- The `.env` file must not be shared in logs, screenshots or documentation.
- Database, Consul and Patroni interfaces must not be exposed publicly without appropriate access controls.
- Backup storage requires an independent off-site copy for meaningful host-level disaster recovery.

## 7. Validation summary

| Capability | Evidence |
|---|---|
| Three-node Patroni cluster | Tested |
| Three-server Consul cluster | Tested |
| Consul quorum and Raft peer state | Inspected and healthy at time of check |
| PostgreSQL streaming replication | Tested |
| Patroni leader changes | Tested |
| HAProxy primary/replica routing | Tested |
| Patroni-managed replica reinitialisation | Tested on 14 December 2026 |
| pgBackRest stanza creation and check | Successful |
| WAL archiving | Successful |
| Full backup | Successful |
| Isolated restore | Successful |
| Restored PostgreSQL startup and archive recovery | Successful |
| Restored table and row verification | Successful |
| PITR to a selected timestamp | Not yet tested |
| Silo/off-site repository | Not yet configured |
| Production deployment and hardening | Not validated |
