---
title: Rejoining
taxonomy:
    category: docs
---

## 4.5.2.2.1 Crash recovery

### What a failover guarantees, and what it does not

A failover chooses availability: the cluster keeps serving from a replica, at the cost of the
transactions the old master had not sent to any replica yet. **replication-manager** then follows one
rule, whatever the replication mode:

- **The new master is the truth.** When the old master comes back, it rejoins by rewinding what no
  other server has (flashback), or by a reseed from the new master.
- **What was lost is kept, not replayed.** With `autorejoin-backup-binlog`, the old master's lost
  transactions are saved before the rejoin and shown in the lost events viewer, with the exact command
  to replay them by hand.
- **You decide.** replication-manager never replays a lost transaction by itself.

**Why not replay them automatically?** Semi-synchronous replication is a guarantee between the master
and a replica: an acknowledgement proves the transaction reached a replica. There is no such
guarantee between the master and the client: nothing tells the server, or replication-manager,
whether the application received its OK. A lost transaction may have been retried by the client on
the new master, or seen as missing and done again by a user. A payment replayed afterwards would be
charged twice. Only the application, or you, can tell whether a lost transaction was already redone,
compensated or cancelled.

**Semi-sync reduces what is lost, it does not remove it.** With MariaDB's default wait point
(`AFTER_COMMIT`), a transaction is committed on the master before a replica acknowledges it; with
`AFTER_SYNC`, a transaction written to the binary log is still committed by crash recovery when the
old master restarts. In both cases the old master can come back ahead of the new master, and the
rejoin rewinds it.


**replication-manager** <1.1 release only rejoin failed master that get equal GTID at election time in such case it can re-attach to the cluster

##### `autorejoin` (0.7)

| Item          | Value |
| ----          | ----- |
| Description   |  Used to turn out all scenarios of crash recovery |
| Type          | boolean |
| Default Value | true |

**replication-manager** 1.1, rejoining of dead master has been improved to cover more scenarios.

MariaDB clients binaries are used to remotely backup binlogs from rejoining node:

##### `autorejoin-backup-binlog` (0.7)

| Item          | Value |
| ----          | ----- |
| Description   |  Used to to fetch and save rejoining master binary logs, only delta binary logs with the last elected master are saved |
| Type          | boolean |
| Default Value | true |

*mysqlbinlog --read-from-remote-server*
they are saved into the monitoring working directory in a crash sub directory for later reuse with flashback or for the DBA eyes in case of point in time recovery.

>Note that the server-id to backup binlog used by **replication-manager** is 1000, don't use it on your database cluster nodes

**replication-manager** track different crash state for rejoin:

GTID of the new leader at time of election is equal to GTID or lower of the joiner, we proceed with rejoin.

Joiner GTID is ahead of position saved of the last election.

We first backup extra events in **replication-manager** data directory.  

If semisync replication was in sync status, **replication-manager** can do binary log flashback to come back to a physical state clients connections have never seen.  

##### `autorejoin-flashback` (1.1)
| Item          | Value |
| ----          | ----- |
| Description   |  Automatically rejoin a failed server to the current master and flashback at the time of election if new master was elected. |
| Type          | boolean |
| Default Value | false |

##### `autorejoin-flashback-on-sync` (2.1)
| Item          | Value |
| ----          | ----- |
| Description   | Use flashback only when replication state was sync on crash. |
| Type          | boolean |
| Default Value | true |

GTID is behind and semi-sync replication status at election was desynced, we can or flashback or restore from a full state transfert (SST )**replication-manager** since 1.1 force SST.

##### `autorejoin-flashback-on-unsync` (2.1)
| Item          | Value |
| ----          | ----- |
| Description   | Use flashback also when replication state was unsync on crash. |
| Type          | boolean |
| Default Value | false |


##### `autorejoin-async-flashback-drop-binlog` (4.0.1)
| Item          | Value |
| ----          | ----- |
| Description   | After the flashback of an old master that replicated asynchronously, drop its binary log and set its GTID state to the position it rejoins at. |
| Type          | boolean |
| Default Value | true |

The flashback reverses the transactions the old master committed and no replica received. repman replays the reversed events with the binary log off for that session, so the rewind itself takes no new GTID. The old master's binary log still holds the lost transactions, though, past the position it rejoins at: with `gtid_strict_mode=ON` MariaDB refuses that position (error 1947), and without strict mode the server still counts them in its `gtid_current_pos`.

So repman runs on it `RESET MASTER`, then `SET GLOBAL gtid_binlog_state` to the rejoin position, then `SET GLOBAL gtid_slave_pos` to the same position, and points it at the new master. Every statement is in the logs. It does so only when every one of these checks, made on the live server right before, holds:

- the old master was not in semi-sync at the failover;
- its lost events were copied first (`autorejoin-backup-binlog`);
- the flashback replayed exactly the transactions saved;
- they are no more than `autorejoin-async-flashback-drop-binlog-max-transactions` (below);
- its binary log carries one GTID domain only (no multi-source, no writes of another cluster);
- past the rejoin position, its binary log holds only those transactions, written by the old master itself;
- nobody reads its binary log: no replica, child cluster or replication feed connected to it.

If one fails, the binary log is kept, a warning (WARN0365) names the check and its values, and the rejoin falls back to the other methods (a reseed) as before.

What it costs: the binary logs of that server are deleted. The lost transactions stay saved by repman in the crash directory (the binlog, its decoded `.sql` and `.flashback.sql`). A point-in-time restore of that server from a backup taken before the rejoin cannot replay past the reset: repman shows a warning (WARN0364: how many transactions, the GTID, where their copy is) and a binlog gap when a backup archive is attached, until the next backup of that server.

##### `autorejoin-async-flashback-drop-binlog-max-transactions` (4.0.1)
| Item          | Value |
| ----          | ----- |
| Description   | Most lost transactions the binary log drop above is done for; above it the binary log is kept and the rejoin falls back to a reseed. 0 means the default. |
| Type          | integer |
| Default Value | 10000 |

Set `autorejoin-async-flashback-drop-binlog` to `false` to keep the old master's binary log as it is, for instance when you must keep its binlogs for an audit or an external consumer. With `gtid_strict_mode=ON` the flashback rejoin then fails and repman falls back to the other rejoin methods (a reseed).

The drop never runs when the old master was in semi-sync at the failover: MariaDB truncates the transactions no replica acknowledged when the server restarts as a semi-sync replica, so its binary log is not past the rejoin position.

GTID is ahead but semi-sync replication si not used, status at election is unknown, we restore the joiner via mysqldump from the new leader when replication-manager settings use the rejoin-mysqldump flag.

##### `autorejoin-mysqldump ` (1.1)
| Item          | Value |
| ----          | ----- |
| Description   | Automatically rejoin a failed server to the current master using mysqldump. |
| Type          | boolean |
| Default Value | false |

##### `autorejoin-zfs-flashback` (2.1)
| Item          | Value |
| ----          | ----- |
| Description   | Automatically rejoin a failed server via last ZFS snapshot |
| Type          | boolean |
| Default Value | false |

The way this is done is via creating on the joiner a database table replication_manager_schema.snapback

If none of above method is enable **replication-manager** will call external scripts

##### `autorejoin-script` (1.1)
| Item          | Value |
| ----          | ----- |
| Description   | Path to a rejoin script. |
| Type          | boolean |
| Default Value | false |

Script is passing the server to rejoin as first argument and the new master in current topology.

In some cascading failure scenarios **replication-manager** have not way to found replication position of an election, this will happen every time no slaves is available when the last master crashed. We advise 3 node cluster to limit painful reseeding of big databases.

##### `autorejoin-slave-positional-hearbeat` (2.0)

| Item          | Value |
| ----          | ----- |
| Description   | Inject PseudoGTID and use them to rejoin extra slaves for positional replication. |
| Type          | Boolean |
| Default Value | false |

### The position an old master replicates from

A MariaDB replica resumes at its `gtid_slave_pos`: what it replicated. A server that was a replica,
became master by a switchover and wrote has its own transactions only in its `gtid_binlog_pos`:
re-slaved on its old `gtid_slave_pos`, its new master would send it its own transactions again, and
it would apply them a second time and stop (an account that exists, error 1396; a duplicate key,
1062; a missing row, 1032).

So **replication-manager** reads both positions on the returning server before it re-slaves it, and
when its binary log ends on its own transactions past its replica position:

- the automatic rejoin, the rejoin of a replica pointing to the wrong source and the connection set
  before a direct dump use its current position (`MASTER_USE_GTID=SLAVE_POS, MASTER_DEMOTE_TO_SLAVE=1`
  from MariaDB 10.10, `CURRENT_POS` before), as a switchover does;
- the rejoin methods that reset its binary log (`ignore-delta-force`, `reset-master-reslave`) set
  its `gtid_slave_pos` right after the `RESET MASTER`: to what the new master received from it at the
  failover, else to its current position read before the reset;
- an operator flashback on a crash that recorded no failover GTID is refused.

MySQL and Percona Server replicate on their executed GTID set, which holds their own transactions:
unchanged.

Before it re-slaves the returning server, the rejoin also lists the transactions it holds prepared
(`XA RECOVER`; `pg_prepared_xacts` on PostgreSQL). They survive a restart and keep their locks, and a
replication applying the same rows waits on them: they are shown as WARN0400 until none is left.
replication-manager never commits or rolls them back: that belongs to their application.

### Lost events not captured

The lost events are read from the old master with `mariadb-binlog --read-from-remote-server`. A client
older than the server can refuse it (`Master reported unrecognized MariaDB version`): the binary log
is then read again with the replication protocol, which does not depend on the client's version.

When the capture still fails, the crash keeps the reason: the lost events viewer shows **not
captured** with it (what the old master held past the failover position is unknown, not zero), and
WARN0182 stays open until a capture of that crash succeeds. Re-arm the rejoin of the server to capture
again while its binary log still holds the events.

### A diverged replica

A replica whose replication stopped on a data divergence error (duplicate key 1062, row not found
1032, an account, database, table, column or key that exists or is missing: 1396, 1007, 1008, 1050,
1051, 1146, 1054, 1060, 1061, 1091, 1677) no longer matches its master, and replication does not repair
it. It is shown as ERR00150, an error in the default alert triggers, with what to do.

##### `autorejoin-diverged-slave-reseed` (3.1.56, 4.0.4)
| Item          | Value |
| ----          | ----- |
| Description   | Reseed, once, a replica whose replication stopped on a data divergence error, with the armed rejoin reseed method, when `autorejoin` is on. |
| Type          | boolean |
| Default Value | true |

The reseed uses the first armed of `autorejoin-mysqldump`, `backup-load-script`,
`autorejoin-logical-backup`, `autorejoin-physical-backup`: the replica's data is replaced with the
master's, rows written on the replica only included. Without `autorejoin` or any of them, or with
this switch off, nothing is reseeded: ERR00150 tells to reseed the replica by hand (server menu,
Reseed). A reseed that did not repair it is not retried by itself: a divergence that comes back on
that replica before it has replicated an hour without one is left to you (something writes to the
replica, or a replication filter differs), ERR00150 says so; after an hour of replication, a new
divergence is reseeded again.

When you upgrade, a cluster that has `autorejoin` and one of these reseed methods on starts reseeding
its diverged replicas. Set `autorejoin-diverged-slave-reseed = false` before the upgrade to keep only
the state.

The lost events capture reads the old master's binary log with the replication account
(`replication-credential`), the account `mariadb-binlog` uses: it needs the `REPLICATION SLAVE`
privilege (`BINLOG MONITOR` too from MariaDB 10.5).

## 4.5.2.2.2 All cluster down

The default rejoining method is to not promote a slave as a master when the no crash information state can be found and to wait for the old master to recover.

##### `failover-restart-unsafe` (2.1)
| Item          | Value |
| ----          | ----- |
| Description   | Failover when cluster down if a slave is start first. |
| Type          | boolean |
| Default Value | false |

High availability when false

|  Master/Slave/Kill  | Read/Write/Err |
|---------------------|----------------|
| MS-MK-MS            | RW-RW-RW       |
| MS-MK-KK-KS-MS      | RW-RW-EE-RE-RW |
| MS-MK-KK-MK-MS      | RW-RW-EE-RW-RW |
| MS-KM-SM            | RW-RW-RW       |
| MS-KM-KK-KM-SM      | RW-RW-EE-RW-RW |
| MS-KM-KK-SK-SM      | RW-RW-EE-RE-RW |

Change the `failover-restart-unsafe` to flavor HA against protecting over data lost and do failover on first slave to ping: after a full DC crash or if the master never show up. It was reported to work with PeaceMaker when **replication-manager** is failover and the last node available is a slave. This mode rediscover the master from this slave from the replication information.     

High availability when true

|  Master/Slave/Kill  | Read/Write/Err | Lost |
|---------------------|----------------|------|     
| MS-MK-MS            | RW-RW-RW       |      |
| MS-MK-KK-KM-SM      | RW-RW-EE-RW-RW | L    |
| MS-MK-KK-MK-MS      | RW-RW-EE-RW-RW |      |
| MS-KM-SM            | RW-RW-RW       |      |
| MS-KM-KK-KM-SM      | RW-RW-EE-RW-RW |      |
| MS-KM-KK-MK-MS      | RW-RW-EE-RW-RW | L    |


This setup can possibly elect a very late slave as first leader and when no crash information state is found for rejoining the old master than the replication-manager will provision it using full state transfer via mysqldump or external script
