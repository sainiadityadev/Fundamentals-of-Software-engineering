Database Replication
Replication is the process of sharing and synchronizing data across multiple database instances.

Purpose of Replication:
Provide fault tolerance(system continues working even if a node fails)
Improves local read performance for users in each geographical region.

Master follower replication
One master node that accepts all write(`INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`) operations.
There are multiple replica nodes that receives copy of those writes from master.
Replica nodes are read only.
Only master node accepts writes, there are no write conflicts.

The master pushes all writes to replica nodes over a TCP connection.
A specific database user is used for this replication connection.
replication takes time to propagate across nodes.
This leads to Eventual Consistency.
All replicas will eventually reflect the same data,
but at any given moment, different replicas may be slightly out of sync.

Synchronous vs Asynchronous replication

When a client writes data, when exactly is it considered “done”?
Does the client wait until the replica nodes also confirm the write?
Or is the client unblocked as soon as the master confirms?

Synchronous replication
The client must wait for the write to be committed<br> on the master node and on the replica nodes before being unblocked (i.e., before receiving a success response).
This is not eventual consistency.<br>
It Guarantees strong consistency, once a transaction commits, every node has the same data.

The “How Many Replicas?” Problem
If you have, say, 7 standby replicas, should the client wait for all 7 to confirm before being unblocked?<br>
Waiting for all 7 = extreme performance hit, but maximum consistency.<br>
This is overkill in most real-world scenarios.<br>
Say we have 2 high priority node and 5 low priority nodes.<br>
We can configure the client to wait for 2 high priority nodes before unblocking the client.

Apache Cassandra uses a similar concept called Quorum.
A write is considered successful only after a majority (quorum) of nodes confirm the write.

Asynchronous replication
Asynchronous replication means the client is unblocked as soon as the master node commits the write.
Background processes handle the replica writes asynchronously.
Data on replicas may be slightly behind the master, this is Eventual Consistency.
But client experiences faster response times, it does not wait for replicas.


Pros of Database Replication
#### Horizontal scalability
Replication enables horizontal scalability, distributing load across multiple database instances.

#### Scalable Read
Read replicas can serve read queries, offloading the master node.

#### Scalable write(but caveat)
Multi-master replication allows writes to be distributed across multiple nodes.<br>
But this is very complex to implement.

#### Region based queries
Replicas can be placed in different geographic regions,<br> allowing applications to connect to a nearby database instead of one on the other side of the world.
Why this matters?<br>
Because of **Database protocols(like Postgresql wire protocol)** are inherently very chatty, many small messages per query.<br>
Database protocols are built on top of TCP, which further adds overhead of ACK.<br>
So that's why keep application close to the database. The closer, the better.

Cons of Database Replication
#### Slower writes in Synchronous replication
The master must wait for acknowledgement from the replicas, before confirming transaction to client.<br>
Till then client must wait.

#### Eventual Consistency(Depends on the use case)