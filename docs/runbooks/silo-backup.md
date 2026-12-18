# Silo Remote Backup Runbook

**Environment:** Local Docker lab
**Database:** PostgreSQL 18
**Cluster:** `pg18-ha`
**Backup tool:** pgBackRest 2.60.1
**Object storage:** Silo (S3-compatible)
**Repository:** pgBackRest repo2

## 1. Scope and architecture

This runbook documents the integration of Silo with the three-node Patroni PostgreSQL cluster.

The configuration uses two pgBackRest repositories:

| Repository | Purpose | Storage |
|---|---|---|
| repo1 | Local backup repository | Docker named volume |
| repo2 | Silo object storage | S3-compatible bucket |

PostgreSQL WAL archiving is configured to archive WAL to both repositories.

The local Silo deployment is a single-node instance intended for integration testing. It is not a production distributed Silo deployment and does not provide protection against loss of the Docker host.

## 2. Silo deployment and security

Silo is deployed using:

`docker-compose.silo.yml`

The service uses the Silo container image and exposes its S3 API internally on port 9000.

The deployment uses:

- A dedicated Silo bucket named `pgbackrest`.
- A dedicated pgBackRest S3 user.
- A restricted bucket-access policy.
- TLS certificates signed by a locally generated lab CA.
- A trusted CA certificate mounted into the Patroni containers.
- Credentials supplied through the local `.env` file.

The `.env` file and private signing keys must never be committed to Git.

The Silo endpoint used by pgBackRest is:

`https://silo:9000`

The endpoint is reachable through the shared Docker network.

## 3. pgBackRest configuration

The configuration is stored at:

`config/pgbackrest/pgbackrest.conf`

The Silo repository uses the following settings:

```ini
repo2-type=s3
repo2-path=/
repo2-s3-bucket=pgbackrest
repo2-s3-endpoint=silo:9000
repo2-s3-region=us-east-1
repo2-s3-uri-style=path
repo2-storage-verify-tls=y
repo2-storage-ca-file=/etc/pgbackrest/certs/lab-root-ca.crt
repo2-retention-full=2
repo2-retention-diff=4

```

## 4. Backup and WAL validation

The initial Silo integration was validated using the original `pg18-ha` stanza.

A full, differential, and incremental backup were successfully created in repo2 on 15 December 2026.

A WAL archive check confirmed successful archiving to both repositories.

### WAL conflict and recovery of archiving

On 17 December, the original stanza encountered a WAL checksum conflict involving segment:

`000000460000000000000066`

The archived copies in repo1 and repo2 were identical to each other but differed from the current leader's local WAL copy. This prevented further archiving through the original stanza.

A separate stanza, `pg18-ha-pitr`, was created in both repositories. Patroni's dynamic configuration was updated to use:

`pgbackrest --stanza=pg18-ha-pitr archive-push %p`

After a Patroni reload, PostgreSQL confirmed the new archive command.

The following validation succeeded:

- Repo1 configuration check.
- Repo2 configuration check.
- WAL segment `00000047000000000000006E` archived successfully to repo1.
- The same WAL segment archived successfully to Silo repo2.

## 5. Fresh full backup to Silo

A fresh full backup was successfully completed on 17 December 2026.

| Property | Result |
|---|---|
| Stanza | `pg18-ha-pitr` |
| Repository | repo2 (Silo) |
| Backup label | `20261217-160947F` |
| Backup type | Full |
| Database size | 22.9 MB |
| Files | 983 |
| WAL start | `000000470000000000000070` |
| WAL stop | `000000470000000000000071` |
| Result | Completed successfully |

The subsequent retention expiry command also completed successfully.

## 6. Point-in-time recovery (PITR) test

### Objective

Demonstrate recovery of a deliberately dropped table from the Silo backup and archived WAL, without modifying the live Patroni data directory.

### Test procedure

1. A synthetic table named `public.pitr_recovery_test` was created in the `postgres` database.
2. A full backup was created in Silo using `pg18-ha-pitr`.
3. A marker row was inserted after the backup:

   `PITR-DEC17-RECOVERY-PROOF`

4. The recovery target was recorded:

   `2026-12-17 16:15:22.764758+00`

5. The test table was deliberately dropped from the live database.
6. The Silo backup was restored into an isolated directory:

   `/tmp/pitr-restore-20261217`

7. PostgreSQL 18.7 was started separately using port `5544` and a dedicated Unix socket directory.
8. The recovered table and its rows were queried successfully.
9. The temporary PostgreSQL instance was stopped.

### Recovery evidence

| Check | Result |
|---|---|
| Restore source | Silo repo2 |
| Backup label | `20261217-160947F` |
| Recovery target | `2026-12-17 16:15:22.764758+00` |
| Isolated restore | Successful |
| Recovered table | `pitr_recovery_test` |
| Original rows recovered | 3 |
| Post-backup marker recovered | Yes |
| Live Patroni data directory modified by restore | No |
| Temporary recovery instance stopped | Yes |

The recovered marker row had timestamp:

`2026-12-17 16:15:16.449353+00`

This is before the requested recovery target. Its presence proves that archived WAL replay recovered a transaction committed after the full backup.

### Recovered rows

| ID | Test data |
|---:|---|
| 1 | PITR recovery record alpha |
| 2 | PITR recovery record bravo |
| 3 | PITR recovery record charlie |
| 99 | PITR-DEC17-RECOVERY-PROOF |

**Result: PITR demonstrated successfully from Silo.**

## 7. Operational notes and limitations

- The local Silo deployment is a single-node integration environment, not a distributed production deployment.
- The original `pg18-ha` stanza contains historical backups. The new `pg18-ha-pitr` stanza was introduced to establish a clean archive namespace after the WAL checksum conflict.
- The active PostgreSQL archive command was changed to use `pg18-ha-pitr`.
- At the time of validation, pg-node-3 reported a pending restart for `archive_mode`; its post-restart configuration has not yet been validated.
- The original stanza's archive history should be retained as evidence; do not manually delete conflicting WAL objects.
- A successful PITR test does not by itself prove a complete three-node cluster rebuild.
- Failover followed by successful Silo archiving must still be verified.
- Distributed Silo node-failure testing requires separate compute resources.

## 8. Remaining acceptance tests

- [ ] Verify WAL archiving to Silo after a Patroni leader failover.
- [ ] Verify backups after failover.
- [ ] Test Silo node failure during backup using a distributed Silo environment.
- [ ] Test Consul server failure and record cluster behaviour.
- [ ] Rebuild PostgreSQL from Silo onto a clean, separate environment.
- [ ] Record measured failover and recovery times.
```
## 9. Post-failover backup validation

On 17 December 2026, a planned Patroni switchover was initiated with
pg-node-1 as the original leader and pg-node-2 as the requested candidate.

The switchover command returned HTTP 503 with an unknown status.
Subsequent cluster inspection confirmed that pg-node-3 had become
the leader on timeline 72.

Both pg-node-1 and pg-node-2 rejoined as streaming replicas with zero lag.

### Post-failover WAL archiving

A new test row was inserted into `public.silo_archive_probe` on pg-node-3.
After a WAL switch, PostgreSQL confirmed successful archiving:

- New leader: pg-node-3
- Timeline: 72
- Archived WAL: `000000480000000000000079`
- Archive time: 2026-12-17 16:51:18
- Failed archives reported by new leader: 0

### Post-failover full backup

A full backup was created from pg-node-3 directly into Silo repo2.

| Property | Result |
|---|---|
| Backup label | `20261217-165247F` |
| Backup type | Full |
| Database size | 22.9 MB |
| Files | 982 |
| WAL start | `00000048000000000000007B` |
| WAL stop | `00000048000000000000007C` |
| Backup result | Successful |
| Retention expiry | Successful |

**Result:** WAL archiving and full backup creation were both verified
after the Patroni leadership change.

The unexpected promotion of pg-node-3 instead of the requested
pg-node-2 remains unexplained and requires investigation.

### Post-failover pgBackRest check

On the new leader (`pg-node-3`), ran:

`pgbackrest --stanza=pg18-ha-pitr check`

Result: completed successfully in 10.475 seconds. Both repo1 and repo2 configurations passed, and WAL segment `00000048000000000000007E` was successfully archived to both repositories.

This confirms that pgBackRest configuration and WAL archiving remained operational after the leadership change.

### Consul single-server failure and recovery drill

Baseline: all three Consul servers were healthy. Consul-3 was Raft leader; Consul-1 and Consul-2 were voting followers. PostgreSQL had pg-node-1 as leader and two streaming replicas with zero lag.

Stopped the Consul-1 server container.

During the outage:
- Consul-3 retained Raft leadership.
- Consul-2 remained a voting follower.
- The two remaining servers retained quorum.
- All three Consul client agents remained alive.
- PostgreSQL retained pg-node-1 as leader; both replicas continued streaming with zero lag.
- No PostgreSQL failover occurred.

Recovery: restarted Consul-1. It rejoined as a voting follower. All three servers and all three clients reported alive. Raft commit indexes converged at 30411, with both followers zero commits behind the leader.

Result: one Consul server failure and recovery completed successfully without disrupting PostgreSQL availability.

## Clean PostgreSQL rebuild from Silo

**Date:** 2026-12-17

### Objective

Validate that a fresh PostgreSQL environment can restore and start from a full backup stored in Silo, without using the existing Patroni data directories.

### Restore source

- Stanza: `pg18-ha-pitr`
- Repository: `repo2` (Silo)
- Backup set: `20261217-165247F`
- Backup start: `2026-12-17 16:52:47 UTC`
- Database size: 22.9 MB
- Silo backup size: 3 MB

### Isolated restore procedure

A separate container, `silo-restore-test`, was created using the existing PostgreSQL 18.7 image.

The container used:
- A new, dedicated Docker volume: `silo-restore-data`.
- The existing Silo TLS CA certificate and pgBackRest configuration, mounted read-only.
- Silo credentials passed through environment variables.
- The existing Consul network to reach Silo.
- No Patroni configuration or existing PostgreSQL data volumes.

The backup was restored explicitly from `repo2`:

```bash
pgbackrest --stanza=pg18-ha-pitr --repo=2 \
  --set=20261217-165247F \
  --pg1-path=/var/lib/postgresql/18/docker restore
```

### Restore completed successfully:
- 982 files restored.
- Restore size: 22.9 MB.
- pgBackRest reported: restore command end: completed successfully.

### PostgreSQL startup and validation
The restored PostgreSQL 18.7 instance started independently using pg_ctl on port 5545.

Archiving was disabled for this isolated test instance to prevent it from writing test WAL into the shared backup repositories.

The following query confirmed that PostgreSQL had completed recovery:

```
SELECT version(), pg_is_in_recovery(), pg_postmaster_start_time();
```

Result:
- PostgreSQL 18.7.
- pg_is_in_recovery() = false.
- Server started successfully at 2026-12-17 17:46:30 UTC.

### Restored application data

The restored public schema contained:

| Table | Restored rows |
| --- | --- |
| ha_test | 1 |
| silo_archive_probe | 2 |

The restored `silo_archive_probe` records were:

| ID | Created at (UTC) |
| --- | --- |
| 1 | 2026-12-17 16:45:16.273392 |
| 34 | 2026-12-17 16:51:10.114303 |

Both records predate the selected full backup.

### Outcome
PASS — clean PostgreSQL database rebuild from Silo demonstrated.

A fresh, isolated PostgreSQL environment restored the selected full backup, started successfully, completed recovery, and exposed the expected application tables and records.

The existing Patroni cluster and its data volumes were not used as the restore target or modified by this test.

### Scope limitation
This test demonstrates a standalone PostgreSQL rebuild from Silo. It does not demonstrate rebuilding a complete three-node Patroni cluster on fresh machines. That remains a separate infrastructure-recovery exercise.

## 10. Patroni planned switchover and automatic failover drill

**Date:** 2026-12-18

### Planned leadership transfer

A Patroni switchover was initiated while `pg-node-1` was the current leader.

The CLI returned `503, Switchover status unknown`. However, subsequent cluster inspection confirmed that leadership had transferred to `pg-node-2`, and the cluster subsequently converged on timeline 97:

| Member | Role | State | Timeline |
|---|---|---|---|
| pg-node-1 | Replica | streaming | 97 |
| pg-node-2 | Leader | running | 97 |
| pg-node-3 | Replica | streaming | 97 |

Both replicas reported zero replication lag.

### Post-switchover backup validation

The pgBackRest check was run on the new leader, `patroni-2`.

Result: PASS.

- Both local repository (`repo1`) and Silo (`repo2`) configuration checks succeeded.
- WAL segment `0000006100000000000000A8` was successfully archived to both repositories.
- The check completed successfully.

This verified backup and WAL archiving functionality after the leadership transfer.

### Automatic failover drill

The current leader, `patroni-2`, was stopped to simulate an unexpected leader failure.

Patroni automatically promoted `pg-node-1` to leader on timeline 98. `pg-node-3` remained available as a streaming replica with zero reported lag.

The observed cluster state was:

| Member | Role | State | Timeline |
|---|---|---|---|
| pg-node-1 | Leader | running | 98 |
| pg-node-3 | Replica | streaming | 98 |
| pg-node-2 | Unavailable | stopped | — |

**Result: PASS — automatic leader failover demonstrated.**

### Former leader recovery observation

After `patroni-2` was restarted, `pg-node-2` did not promptly return to a healthy Patroni replica state.

Observed behaviour:

- Patroni repeatedly reported `Still starting up as a standby`.
- PostgreSQL rejected local connections with `Consistent recovery state has not been yet reached`.
- Patroni continued to report the member as `starting`, with unknown receive and replay LSNs.
- A query against the new leader's `pg_stat_replication` showed a replication connection for `pg-node-2` in `streaming` state, but direct PostgreSQL connection attempts to node 2 still failed.

The conflicting observations do not establish that node 2 completed recovery or became a healthy replica.

**Result: INCOMPLETE — former leader recovery requires further investigation.**

No reinitialisation or destructive recovery operation was performed as part of this drill.

### Drill outcome and limitations

- Planned leadership transfer: demonstrated.
- Post-switchover pgBackRest check: passed.
- WAL archiving to Silo after switchover: passed.
- Automatic failover after leader container stop: demonstrated.
- Remaining replica availability during failover: demonstrated through `pg-node-3`.
- Former leader recovery: unresolved.
- Failover detection and recovery duration: not formally measured.
- Silo node failure during an active backup: not tested.
- Full three-node Patroni rebuild on fresh infrastructure: not tested.

The automatic failover test demonstrates that the cluster can promote another node and retain a streaming replica when its leader container is stopped. It does not establish that all three members can reliably recover and rejoin after a failure.
