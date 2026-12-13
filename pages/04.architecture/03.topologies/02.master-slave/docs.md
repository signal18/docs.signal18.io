---
title: Master Slave
taxonomy:
    category: docs
---
| Support Status  | Test Case |  
| ----------------|-----------|
| Production      | 175 |       


**replication-manager** supports 2-node and x nodes setup, it is advised to use at least 3 nodes cluster to keep the cluster tolerant to failures when losing or stopping a slave.  

**replication-manager** can ignore slaves or have a preferred node to failover or switchover.

By default **replication-manager** assumes a flat rejoin topology but can also promote multi-tier topology with some additional settings, the scenario being that you stop a slave and his master dies or change, when the old master rejoins the topology, it can keep his slave under himself instead of switching the slave to the new master.

##### How the master is found at start (4.0.1)

When replication-manager starts, or reloads a cluster, and knows no master yet, it designates the server every replica of the cluster replicates from, directly or through an intermediate replica (multi-tier). A server is never designated, nor opened to writes, because sessions read its binary logs: replication-manager's own binlog reader, a CDC or a backup tool open such sessions on any server. Servers that no replica points to stay without a master (ERR00010, ERR00012) until replication is bootstrapped or a server rejoins. When the replicas lead to different servers, no master is designated either, and `ERR00147` names each of those servers with its replicas (4.0.4), so that you can choose the master and repoint the other replicas, or bootstrap replication. A cluster of a single server is its own master, as before.



##### `replication-multi-tier-slave` (2.0), `multi-tier-slave` (1.0)

| Item | Value |
| ---- | ----- |
| Description | Enable relay slaves topology |
| Type | boolean |
| Default Value | false |   
