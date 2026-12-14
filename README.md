# PostgreSQL 18 High Availability Lab

A local Docker-based PostgreSQL 18 high-availability lab using Patroni, Consul, HAProxy and pgBackRest.

**Current status:** Core high availability, full backup, WAL archiving and isolated restore workflows have been implemented and tested.

## Architecture

Three PostgreSQL 18 nodes are managed by Patroni, with Consul providing the Distributed Configuration Store (DCS).

| Component | Purpose |
|---|---|
| PostgreSQL 18 | Relational database |
| Patroni 4.1.5 | Cluster management, leader election and failover |
| Consul 2.0.3 | Distributed configuration and coordination |
| HAProxy 3.2 | Routes database traffic to primary and replicas |
| pgBackRest 2.60.1 | Full backups and WAL archiving |
| Docker Compose | Local container orchestration |

### Traffic endpoints

| Endpoint | Purpose |
|---|---|
| `127.0.0.1:5000` | Primary/write traffic |
| `127.0.0.1:5001` | Replica/read traffic |

HAProxy uses Patroni REST API health checks to identify eligible primary and replica nodes.

## Backup architecture

pgBackRest stores backups in the Docker named volume `pgbackrest-repo`, mounted by all three PostgreSQL containers.

Current configuration:

- Full backup retention: 2
- Differential backup retention: 4
- WAL archiving enabled
- Archive timeout: 60 seconds

The repository is local to the Docker host. Silo/S3-compatible remote storage has not yet been configured.

**Disaster-recovery limitation:** The database and backup repository reside on the same Docker host. Host, disk or Docker storage loss could affect both. This lab does not yet demonstrate off-site backup durability.

## Validation evidence

| Capability | Result |
|---|---|
| Three-node Patroni cluster | Tested |
| Consul cluster and Raft quorum | Tested |
| PostgreSQL streaming replication | Tested |
| HAProxy primary/replica routing | Tested |
| Patroni failover | Tested |
| pgBackRest stanza creation | Successful |
| WAL archiving and validation | Successful |
| Full backup | Successful |
| Isolated restore | Successful |
| Restored PostgreSQL startup and WAL recovery | Successful |
| Restored table and row verification | Successful |
| PITR to a deliberately selected timestamp | Not yet tested |
| Silo/off-site repository | Not yet configured |

### Verified full backup

- Backup label: `20261210-171304F`
- Date: 10 December 2026
- Type: Full
- Database size reported: 22.9 MB
- Files: 979
- Backup operation: Completed successfully

### Restore validation

The full backup was restored into a separate Docker volume, `pgbackrest-restore-test`, without overwriting a live Patroni data directory.

An isolated PostgreSQL 18 instance:

- Completed archive recovery.
- Became ready to accept connections.
- Returned `false` for `pg_is_in_recovery()`.
- Reported `/restore` as its data directory.
- Contained the restored `public.ha_test` table.
- Retained the original row: `1 | Patroni replication test`.

This validates the tested backup restore workflow. It does not establish point-in-time recovery to an arbitrary timestamp.

See [the recovery runbook](docs/runbooks/pgbackrest-recovery.md) for the procedure.

## Prerequisites

- Docker Desktop with the Linux container engine running, or a compatible Docker Engine installation.
- Docker Compose v2.
- Git.
- A local `.env` file containing the environment variables required by the Compose and Patroni configuration.

Do not commit `.env` or disclose its secrets.

## Running the lab

Run all commands from the repository root.

### 1. Configure the environment

Create and populate `.env` with the variables required by the Compose files and Patroni configuration. Keep credentials out of version control.

### 2. Build the PostgreSQL/Patroni image

The PostgreSQL nodes use a custom image built from `Dockerfile.postgres-patroni`.

```bash
docker build \
  -f Dockerfile.postgres-patroni \
  -t patroni-postgres:18-4.1.5 .
```

### 3. Start the Consul servers

Start the three Consul server agents first:

```bash
docker compose -f docker-compose.consul.yml up -d
```

### 4. Start the PostgreSQL stack

Start the Consul client agents, Patroni nodes and HAProxy:

```bash
docker compose -f docker-compose.postgres.yml up -d
```

The PostgreSQL Compose file also starts the three local Consul client agents.

Compose may report containers from the other Compose file as orphans because the lab is managed through two separate Compose files. This is expected. Do not use `--remove-orphans` as a workaround; it could remove containers belonging to the other part of the lab.

### 5. Verify cluster state

Check Patroni membership and node roles:

```bash
docker exec patroni-1 \
  patronictl -c /etc/patroni/patroni.yml list
```

A healthy cluster should show one leader and two streaming replicas.

Check Consul membership:

```bash
docker exec consul-1 consul members
```

The three Consul servers and three client agents should be present and healthy.

### 6. Connect through HAProxy

Applications can use the following local endpoints:

- Write traffic: `127.0.0.1:5000`
- Read traffic: `127.0.0.1:5001`

Use the database credentials configured locally in `.env`.

## Stopping the lab

Stop the PostgreSQL stack first:

```bash
docker compose -f docker-compose.postgres.yml down
```

Then stop the Consul server stack:

```bash
docker compose -f docker-compose.consul.yml down
```

These commands stop and remove the Compose containers and associated Compose-managed networks. They do not request removal of named volumes.

**Data safety:** Do not add `-v` to either `down` command unless you deliberately intend to remove the associated named volumes. Those volumes contain PostgreSQL data, Consul state and the pgBackRest repository.

## Documentation

- [Architecture design note](docs/architecture/design-note.md) — topology, design decisions, validation and limitations.
- [pgBackRest recovery runbook](docs/runbooks/pgbackrest-recovery.md) — backup, WAL archive verification, isolated restore and replica reinitialisation procedure.

## Security and production limitations

This repository is a learning and validation lab, not a production deployment.

Before production use:

- Restrict PostgreSQL network access and replace broad lab-only `pg_hba` rules.
- Review authentication, secret management and TLS configuration.
- Configure off-site backup storage and test its recovery procedures.
- Test point-in-time recovery against a deliberately selected recovery target.
- Establish monitoring, alerting, capacity planning and operational procedures.
- Validate failure scenarios and recovery objectives in the intended deployment environment.
