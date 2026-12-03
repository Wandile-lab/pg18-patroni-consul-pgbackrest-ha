# PostgreSQL 18 Patroni HA Cluster — Architecture Design Note

**Status:** Proposed — pending validation  
**Environment:** Azure lab  
**Region:** Spain Central

## 1. Objective

Deploy a three-node PostgreSQL 18 high-availability cluster using Patroni for database orchestration and Consul as the Distributed Configuration Store (DCS).

The lab will integrate pgBackRest with Silo as the remote backup repository, supporting backup, recovery and point-in-time recovery (PITR) testing.

## 2. Node topology

The cluster will use three Azure virtual machines on the existing private subnet.

| Node | Private IP | Planned components |
|---|---|---|
| Node 1 | 10.10.1.10 | PostgreSQL 18, Patroni, Consul, HAProxy |
| Node 2 | 10.10.1.11 | PostgreSQL 18, Patroni, Consul, HAProxy |
| Node 3 | 10.10.1.12 | PostgreSQL 18, Patroni, Consul, HAProxy |

Each node will run a Consul server agent, forming a three-member Consul cluster.

## 3. Distributed Configuration Store

Consul will serve as Patroni's DCS.

The three Consul servers will maintain cluster coordination and provide a quorum of two. Patroni will use Consul to coordinate leader election and maintain PostgreSQL cluster state.

If one Consul server becomes unavailable, the remaining two can maintain quorum. Loss of a second server would prevent the cluster from maintaining quorum and coordinating normal leadership changes.

## 4. Backup architecture

pgBackRest will manage PostgreSQL backups and WAL archiving.

Silo will serve as the remote backup repository through its S3-compatible API. Database nodes will communicate with the repository over the network using authenticated access and TLS where supported.

The exact Silo endpoint, bucket/repository configuration, credentials and network requirements must be validated before deployment.

## 5. Network access

The existing Azure VNet and subnet will provide private connectivity between the three nodes.

Node 1 has a public IP intended for controlled administrative SSH access. Nodes 2 and 3 will remain private-only.

Database, Patroni, Consul and HAProxy traffic will use private network communication. Required ports and source restrictions will be documented before VM deployment.

## 6. Constraints, assumptions and outstanding validation

This design is intended for a resource-constrained Azure lab. Running PostgreSQL, Patroni, Consul and HAProxy on each VM is a deliberate cost-saving decision. Its performance and operational suitability remain to be tested.

The following items are outstanding and must be verified before VM deployment:

- Azure capacity: Confirm available regional vCPU quota and compatible VM SKU availability.

- Resource requirements: Assess whether the selected VM size provides sufficient CPU and memory for all colocated services.

- Consul: Validate cluster formation, connectivity and quorum behaviour.

- PostgreSQL and Patroni: Validate replication, leader election, failover and switchover.

- Silo integration: Confirm the actual endpoint, S3 API compatibility, authentication, TLS requirements and network reachability.

- pgBackRest: Validate repository configuration, WAL archiving, backup execution, restoration and PITR.

These are design assumptions and planned validation activities, not completed test results.
