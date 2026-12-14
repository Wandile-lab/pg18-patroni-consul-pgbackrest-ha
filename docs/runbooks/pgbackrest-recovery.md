# pgBackRest Backup and Recovery Runbook

**Environment:** Local Docker lab
**Database:** PostgreSQL 18
**Cluster:** `pg18-ha`
**Backup tool:** pgBackRest 2.60.1

## 1. Scope and limitations

This runbook documents the tested local backup and isolated restore workflow.

The pgBackRest repository is the Docker named volume `pgbackrest-repo`. It is shared by the three Patroni PostgreSQL containers.

This is not off-site disaster recovery. The database and backup repository reside on the same Docker host. Loss of that host or its storage can affect both.

Silo integration and point-in-time recovery (PITR) to a selected timestamp remain outstanding.

## 2. Configuration

The pgBackRest configuration is stored at:

`config/pgbackrest/pgbackrest.conf`

Current settings:

```ini
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=2
repo1-retention-diff=4
start-fast=y
log-level-console=info

[pg18-ha]
pg1-path=/var/lib/postgresql/18/docker
pg1-port=5432
```

The repository volume is mounted at `/var/lib/pgbackrest`.

PostgreSQL WAL archiving is configured through Patroni with:

```text
archive_mode = on
archive_command = pgbackrest --stanza=pg18-ha archive-push %p
archive_timeout = 60 seconds
```

## 3. Check cluster state

Identify the current Patroni leader before performing backup operations:

```bash
docker exec patroni-1 \
  patronictl -c /etc/patroni/patroni.yml list
```

Before running pgBackRest operations that connect to PostgreSQL, identify the current Patroni leader using the cluster-state command above. Set `LEADER_CONTAINER` to the corresponding Docker container name. The examples below use `patroni-3` because it was the leader during the 14 December 2026 validation. Update this variable if leadership changes.

```bash
LEADER_CONTAINER=patroni-3
```
Run the assignment and subsequent pgBackRest commands in the same shell session. If Patroni leadership changes, identify the new leader and update the variable before running another backup.

## 4. Check backup repository

```bash
docker exec "$LEADER_CONTAINER" \
  pgbackrest --stanza=pg18-ha info
```

Confirm that the stanza is healthy and that the expected backup is listed.

## 5. Create a full backup

```bash
docker exec "$LEADER_CONTAINER" \
  pgbackrest --stanza=pg18-ha --type=full backup
```

A successful operation ends with:

```text
backup command end: completed successfully
```

The verified full backup from 10 December 2026 was:

| Field | Value |
|---|---|
| Backup label | `20261210-171304F` |
| Type | Full |
| Database size | 22.9 MB |
| File count | 979 |
| Result | Successful |

## 6. Verify WAL archiving

Run the pgBackRest check against the current primary:

```bash

docker exec "$LEADER_CONTAINER" \
  pgbackrest --stanza=pg18-ha check
```
Then check the stanza and archived WAL range:

```bash
docker exec "$LEADER_CONTAINER" \
  pgbackrest --stanza=pg18-ha info
```

The PostgreSQL archive command and archive timeout can also be inspected from the current primary:

```bash
docker exec "$LEADER_CONTAINER" \
  psql -U postgres -d postgres \
  -c "SHOW archive_mode;" \
  -c "SHOW archive_command;" \
  -c "SHOW archive_timeout;"
```

A successful `pgbackrest check` and the presence of archived WAL segments provide evidence that archiving is functioning.

## 7. Isolated restore validation

**Important:** Perform restore validation in a separate volume. Never restore over a live Patroni data directory.

The following procedure was used to validate the full backup without modifying the live cluster.

### 7.1 Create a dedicated restore volume

```bash
docker volume create pgbackrest-restore-test
```

Set ownership for the PostgreSQL operating-system user:

```bash
docker run --rm --user root \
  -v pgbackrest-restore-test:/restore \
  --entrypoint sh patroni-postgres:18-4.1.5 \
  -c 'chown postgres:postgres /restore && chmod 700 /restore'
```

### 7.2 Restore the backup

Run from the repository root:

```bash
docker run --rm --user postgres \
  -v pgbackrest-repo:/var/lib/pgbackrest:ro \
  -v pgbackrest-restore-test:/restore \
  -v "$PWD/config/pgbackrest/pgbackrest.conf:/etc/pgbackrest/pgbackrest.conf:ro" \
  --entrypoint pgbackrest \
  patroni-postgres:18-4.1.5 \
  --stanza=pg18-ha \
  --pg1-path=/restore \
  restore
```

The read-only repository mount protects the source backup during this test.

### 7.3 Start an isolated PostgreSQL instance

The restored Patroni configuration contains absolute paths referring to the original data directory. Override the HBA and ident paths for the isolated test:

```bash
docker run -d \
  --name pgbackrest-restore-validation \
  --network none \
  --user postgres \
  -v pgbackrest-restore-test:/restore \
  -v pgbackrest-repo:/var/lib/pgbackrest:ro \
  -v "$PWD/config/pgbackrest/pgbackrest.conf:/etc/pgbackrest/pgbackrest.conf:ro" \
  --entrypoint postgres \
  patroni-postgres:18-4.1.5 \
  -D /restore \
  -c hba_file=/restore/pg_hba.conf \
  -c ident_file=/restore/pg_ident.conf \
  -c listen_addresses='' \
  -c port=55432 \
  -c unix_socket_directories=/tmp
```

Check readiness:

```bash
docker exec pgbackrest-restore-validation \
  pg_isready -h /tmp -p 55432
```

Inspect recovery logs:

```bash
docker logs --tail 40 pgbackrest-restore-validation
```

Expected evidence includes:

```text
archive recovery complete
database system is ready to accept connections
```

### 7.4 Disable archiving on the isolated test instance

The restored instance inherits the original archive command, which references the live cluster's original PostgreSQL data path.

For this isolated validation only, change its archive command:

```bash
docker exec -u postgres pgbackrest-restore-validation \
  psql -h /tmp -p 55432 -d postgres \
  -c "ALTER SYSTEM SET archive_command = '/bin/true';" \
  -c "SELECT pg_reload_conf();"
```

This does not change the live Patroni cluster configuration.

### 7.5 Verify recovery and restored data

Check recovery state and data directory:

```bash
docker exec -u postgres pgbackrest-restore-validation \
  psql -h /tmp -p 55432 -d postgres \
  -c "SELECT pg_is_in_recovery(), current_setting('data_directory');"
```

Expected:
- `pg_is_in_recovery()` is `false`.
- The data directory is `/restore`.

List restored tables:

```bash
docker exec -u postgres pgbackrest-restore-validation \
  psql -h /tmp -p 55432 -d postgres \
  -c "\dt"
```

Verify the original test record:

```bash
docker exec -u postgres pgbackrest-restore-validation \
  psql -h /tmp -p 55432 -d postgres \
  -c "SELECT * FROM public.ha_test;"
```

Verified result:

```text
 id |         message
----+--------------------------
  1 | Patroni replication test
```

**Validation outcome:** The restored PostgreSQL instance completed archive recovery, became operational, and retained the expected application test record.

## 8. Stop the isolated test instance

Stop the validation container:

```bash
docker stop pgbackrest-restore-validation
```

The restore volume is intentionally retained for now:

`pgbackrest-restore-test`

Do not remove the production backup repository or Patroni data volumes as part of test cleanup.

If the isolated test copy is no longer required, its removal is a separate destructive operation:

```bash
docker rm pgbackrest-restore-validation
docker volume rm pgbackrest-restore-test
```

Only remove the test volume after confirming that its contents are no longer needed.

## 9. Outstanding recovery work

- Configure Silo as a remote repository.
- Validate remote authentication, connectivity and TLS requirements.
- Run a full backup to the remote repository.
- Demonstrate PITR to a deliberately selected timestamp.
- Test recovery after loss of the local Docker host or storage.
- Document recovery time and recovery point objectives.

A successful local restore proves that the tested backup can be recovered. It does not prove off-site durability or complete disaster recovery.

## Recovering a replica after timeline divergence

### Incident

On 14 December 2026, `pg-node-2` could not follow the cluster leader after timeline divergence.

Before recovery:

- `pg-node-3` was the leader on timeline 15.
- `pg-node-1` was streaming on timeline 15 with zero lag.
- `pg-node-2` was stuck starting from timeline 13.
- pgBackRest reported stanza status `ok`.
- A full backup, `20261210-171304F`, was available.

The precise cause of the timeline divergence was not established.

### Recovery procedure

**Warning:** Patroni reinitialisation replaces the target replica's existing PostgreSQL data directory. Confirm the target member before proceeding. Never target the leader or a healthy replica.

1. Check cluster membership and identify the current leader and affected replica. Run the Patroni CLI from a healthy member; this example uses patroni-1:

   ```bash
   docker exec patroni-1 patronictl \
     -c /etc/patroni/patroni.yml list
   ```

2. Confirm that the intended target is the failed replica and that a healthy leader is available.

3. Reinitialise only the affected member. Replace patroni-1 if another healthy member must be used. Use `-it` so the confirmation prompt receives interactive input:

   ```bash
   docker exec -it patroni-1 patronictl \
     -c /etc/patroni/patroni.yml reinit pg18-ha pg-node-2
   ```

4. Review the confirmation prompt carefully. Enter `y` only after verifying that the target is the intended replica.

   **Important:** Running `docker exec` without `-it` caused the confirmation prompt to abort automatically in this incident. This was an interactive-terminal issue, not a failed Patroni recovery.

5. Allow Patroni to rebuild the replica. Check progress:

   ```bash
   docker exec patroni-1 patronictl \
     -c /etc/patroni/patroni.yml list
   ```

6. Confirm that the recovered replica is streaming on the leader's timeline and that replication lag returns to zero.

### Recovery result — 14 December 2026

Patroni accepted the reinitialisation request for `pg-node-2`. During this incident, the CLI command was issued from `patroni-2`, the affected replica, and succeeded. The reusable procedure above uses a healthy member as the control node.

The subsequent cluster status showed:

| Member | Role | State | Timeline | Lag |
|---|---|---|---:|---:|
| pg-node-1 | Replica | streaming | 15 | 0 |
| pg-node-2 | Replica | streaming | 15 | 0 |
| pg-node-3 | Leader | running | 15 | — |

All three members were healthy in the reported cluster status. Both replicas were streaming with zero reported lag.

### Operational precautions

- Reinitialise only the affected replica.
- Preserve the leader, healthy replicas, Consul data and pgBackRest repository.
- Do not manually copy or edit PostgreSQL timeline history files.
- Do not delete Docker volumes as a shortcut to recovery.
- The successful procedure above was validated in this local Docker lab. Production recovery requires environment-specific review.
