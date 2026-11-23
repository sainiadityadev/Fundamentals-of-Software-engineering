# PostgreSQL architecture

A listener listens on a address-port pair,<br>
connections attempts to that address and port will get added to an accept queue.<br>
The application accepts connections from the queue and start reading the data stream sent on that connection.<br>

what part of your application does the accepting and what part does the reading and what part does the execution?<br>
This depends on architecture.

**PostgreSQL uses a process-based architecture for all its operations.**<br>
Every task, from serving client queries to background maintenance, is handled by a dedicated OS process.

<img src="images/pg_arc.png" width="77%">

## Postmaster Process
It is the main process that manages everything in PostgreSQL.<br>
It creates a TCP listener on the configured interface and port (default: 5432).<br>
It is responsible for forking all other processes — backend processes, background workers, auxiliary processes, etc.<br>
Acts as the entry point for all incoming client connections.

## Backend process
The postmaster process `fork()` a new backend process for every incoming connection it accepts.<br>
The connection is given to the new backend process to perform the reading of the TCP stream, request parsing,<br>
SQL query parsing, planning, execution and returning the results.<br>

Each backend process has its own private virtual memory for parsing and sorting.<br>
This memory is controlled by the `work_mem` parameter.<br>
Linux uses Copy-on-Write (CoW), private copy is made only when either process modifies a page.

The more connections the postmaster accepts the more backend processes are created.<br>
More number of connections = More number of backend processes → more memory, more CPU usage, more context switching.

The benefit of this architecture is each process has its own private virtual memory,<br>
but the problem with this architecture is scalability.<br>
With thousands of connections, all backend processes compete for CPU time, causing process starvation and degraded overall performance.

Postgres knows this limitation and that is why the number of backend processes is capped by the number of connections,<br>
the `max_connections` parameter defaults to 100.

Postgres has a feature to offload processing to a pool of worker process or threads known as background workers for parallel processing.

## Background workers
A fixed-size pool of worker processes or threads, often one per core,<br>
This keeps context switching to a minimum and allow sharing of resources.

Background workers are used for parallel query execution.<br>
Postgres introduced the parallel queries feature which allowed multiple workers to execute a single query.

#### How it works?
The backend process builds a parallel execution plan.<br>
Break a single query and execute it on multiple cores in parallel so it completes faster.<br>
Delegate the work to a fixed size pool of workers instead of connection-bound backend processes.
>Parallel queries will only get triggered if the backend process comes up with parallel plan.<br>If the query is simple and the cost seems low the backend process will likely do the work.

### Pros and Cons of Parallel Queries
parallel queries can result in higher CPU utilization compared to non-parallel queries with the same number of clients and queries.<br>
A single query will run on a single process and single CPU core but when broken into parts it will run on multiple cores consuming more CPU.<br>
While this is true in normal/low load environment, it is slightly different in high load.

When all background workers are busy in a high load environment,<br>
new parallel queries will have to wait causing only that client to experience the wait delay while the database remain stable.<br>

Compare this to when parallel queries are disabled, <br>
nothing stops the backend processes from executing all incoming queries, <br>
leading to an overall performance degradation with all the processes competing for CPU and OS context switching.<br>

>We can limit the number of backend processes with the `max_connections` parameter to avoid this problem.<br>Also, having many read replicas to distribute the load is a good idea when a single machine can't handle it.

It is a trade-off, few clients will wait when all workers are busy,<br>
but the waits can be measured, logged, understood and even in some cases tolerated.<br>
When we always let the backend process do the work everyone is competing for CPU time and we have little control.

The background worker pool is limited by the `max_worker_processes` parameter which defaults to 8.

## Shared memory (Buffer pool)
All processes (backend + background workers + auxiliary) have their own private virtual memory,<br>
but they also have access to a shared memory space.<br>
It is configured via, `shared_buffers`, default is 128 KB.

Shared memory stores,<br>
**Shared buffers** — in-memory cache of data pages,<br>
**WAL records** — write-ahead log entries before they are flushed to disk.

## Auxiliary Processes
These processes handle maintenance and system-level tasks, independent of query execution.

### Backgroud writer (`bw`)
Writes dirty pages from shared buffers to the OS filesystem cache, not directly to disk.

### Checkpointer (`cp`)
Writes dirty pages from the filesystem cache directly to disk, bypassing the OS cache using `fsync()`

### Startup process (`st`)
Runs on PostgreSQL startup, responsible for crash recovery, replay WAL logs.

### Syslogger (`lg`)
Writes database events to log files, SQL statement also if enabled.

### Autovacuum launcher (`avl`)
manages the autovacuum worker pool.

### WAL writer (`ww`)
WAL records are initially written to shared memory as transactions occur.<br>
The WAL Writer is responsible for flushing WAL records from shared memory to WAL files on disk(not filesystem cache, actual physical disk).

### WAL archiver (`wa`)
Once a checkpoint is created by the checkpointer process, older WAL records can be safely remove.

### WAL receiver (`wr`)
Stream WAL records from primary to standby databases to achieve replications.<br>
The auxiliary process WAL receiver runs on the replica to receive these changes and apply them to the pages in memory. 

## Autovacuum workers
The Autovacuum workers which are spawned by the autovacuum launcher(`avl`) process, take care of the vacuuming.<br>
Vacuum is the process that cleans up entries in pages that are no longer required(dead tuples).

## Write Ahead Log(WAL) 

The Write-Ahead Log (WAL) is a sequential log file where every change made by a transaction is recorded,<br> before those changes being applied to the actual data files.

**Why WAL even exists?** <br>
**WAL is the foundation of durability.**<br>
By logging changes before modifying data files, the database can always recover a consistent state after a crash.

All changes are first written to WAL before being applied to data pages.<br>
WAL is persisted to disk more frequently than data pages.

WAL related processes are, WAL writer, WAL receiver, WAL archiver.


## Multi Version Concurrency Control(MVCC)
#### The problem is how to control concurrent access?
If `Transaction 1` updates a row but hasn’t committed yet, and `Transaction 2` wants to read that row,<br>
`Transaction 2` must see the old version of the row.

One solution to this problem is to use Locks,<br>
If T1 is updating a row, T2 must either wait for T1 to finish or risk reading uncommitted data.<br>
Readers block writers and writers block readers, which kills throughput on a busy system.

PostgreSQL uses MVCC (Multi-Version Concurrency Control) avoids this by keeping multiple versions of a row or tuple.<br>
PostgreSQL does not update rows in place<br>
Every `UPDATE` or `DELETE` creates a new physical tuple (row version)<br>
Every tuple carries version metadata.<br>
`xmin`: transaction ID that created this tuple<br>
`xmax`: transaction ID that deleted or updated it (0 if still live)

# Locking mechanism in PostgreSQL
PostgreSQL uses two types of Lock,<br>
**Table level lock and Row level lock**

## Table level lock
Acquiring a table-level lock does not necessarily mean the entire table is blocked.<br>
There are 8 types of table level lock in PostgreSQL.<br>

#### ACCESS EXCLUSIVE LOCK
This is the strongest table level lock.<br>
Conflict with every other lock, nothing can happen on table if this lock is held.<br>
All `SELECT`,`UPDATE`,`INSERT` are blocked, even `VACUUM`.<br>
This lock is acquired by commands like,<br>
`DROP TABLE`, `TRUNCATE`, `ALTER TABLE`, `VACUUM FULL`, etc.

#### ACCESS SHARE LOCK
This is the lightest table level lock<br>
Acquired when a transaction is reading table, like `SELECT`, `COPY TO`.

#### ROW EXCLUSIVE LOCK
This lock is acquired by all DML commands, `INSERT`, `UPDATE`, `DELETE`, `COPY FROM`

## Row level lock

#### FOR UPDATE LOCK
This is the strongest row level lock.<br>
Normal `SELECT` can read the row<br>
If we want to block the read as well, use `SELECT FOR KEY SHARE`<br>
This lock is acquired by `DELETE`, `SELECT FOR UPDATE`.

## Which operation block which ?

### `SELECT` command
`SELECT` only acquires ACCESS SHARE table lock.<br>
It does not acquire any row level lock.

### `INSERT` command
`INSERT` only acquires ROW EXCLUSIVE table lock.<br>

### `UPDATE` / `DELETE` command
`UPDATE` or `DELETE` acquires a ROW EXCLUSIVE table lock.<br>
It also acquires row level lock on the corresponding row, so that it modify it.<br>
other transactions executing `UPDATE` or `DELETE` must wait, until transaction holding the lock COMMIT or ROLLBACK.

### `SELECT FOR UPDATE` command
`SELECT FOR UPDATE` acquires ROW SHARE table lock<br>
It also acquires a row level lock on corresponding row, without even modifying it.<br>
It is used when we read data now, and update it later safely.

## Why does all command hold Table level lock, even when they are operating on row level?<br> Why do we even need Table level lock?
Because some operations or commands can effect the entire table.<br>
Like `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`<br>

Say Tx1 is `UPDATE accounts SET balance = ? WHERE id = ?`<br>
and Tx2 is `ALTER TABLE accounts ADD column dob VARCHAR(20)`

Tx1 is modifying a row, whereas Tx2 is changing the structure of entire table,<br>
If PostgreSQL only had row-level locks, how would Tx2 communicate that it wants exclusive access to the table's structure?<br>
Would it need to acquire locks on all 1 million rows?<br>
That's why Tx1 holds table level lock, Tx2 must wait.

## Points to remember
* Lock last until the transaction either COMMIT or ROLLBACK.

* Readers never block writers, and Writers never block readers.<br>
This is MVCC, each `SELECT` sees a snapshot.

* Every SQL command in PostgreSQL acquires a table level lock.<br>
What if the `WHERE` condition matches no rows?<br>
`SELECT/UPDATE/DELETE ... WHERE id = 4ucd748;`<br>
Does PostgreSQL still acquire any lock?<br>
Yes, it still acquires a table level lock.

* Table locks are stored in memory in postgreSQL,<br>
memory requirements for table level lock are low compared to row level lock.<br>

* Row level locks are stored in disk in postgreSQL,<br>
Row locks are memory intensive and an SQL server may run out of memory.

## Scenario 1: Transaction 1 executes a normal `SELECT`

**Transaction 1:**
```sql
BEGIN;

SELECT * FROM accounts WHERE id = 1;
```
PostgreSQL acquires:
- Table lock: ACCESS SHARE
- Row lock: None

>A normal `SELECT` doesn't acquire row level locks.<br>
It relies on MVCC to read a consistent version of the data.

Another transaction wants to `UPDATE` the same row, it can lock the row, because Transaction 1 has no row level lock.<br>
Therefore Both can execute concurrently, no conflict.<br>
Transaction 1 continues to see the old row version according to its snapshot. Transaction 2 creates a new row version.

Another transaction executes `SELECT FOR UPDATE` on the same row,<br>
this transaction can hold row level lock, as a normal `SELECT` doesn't lock the row.<br>
therefore execute concurrently.

Another transaction executes `DELETE` on the same row<br>
`DELETE` can lock and delete the row.<br>
Transaction 1 can still read the older visible version of that row.

Another transaction executes `ALTER TABLE`, this transaction must wait for Transaction 1 to end.<br>
Transaction 1 holds `ACCESS SHARE`<br>
Transaction 2 needs `ACCESS EXCLUSIVE`<br>
These two table locks conflict.


## Scenario 2: Transaction 1 executes `UPDATE`
**Transaction 1:**
```sql
BEGIN;

UPDATE accounts
SET balance = 6000
WHERE id = 1;
```
PostgreSQL acquires:
- Table: ROW EXCLUSIVE
- Row: FOR NO KEY UPDATE

Another transaction `UPDATE` the same row, must wait.<br>
As Transaction 1 already locks the row for update.<br>
After Transaction 1 commits, Transaction 2 can continue.<br>
Under READ COMMITTED, PostgreSQL rechecks the updated row against the `UPDATE`'s `WHERE` condition.

Another transaction can `UPDATE` a different row in table,<br>
It doesn't conflict with table level lock.

Another transaction executes normal `SELECT` on the same row,<br>
Transaction 1 has modified row 1 but has not committed yet.<br>
Transaction 2's ordinary `SELECT` doesn't wait for Transaction 1.<br>
Instead, it reads the previously committed version of the row.<br>
This is MVCC.

Another transaction executes `SELECT FOR UPDATE`, must wait for Transaction 1 to finish.<br>
Transaction 1 holds FOR NO KEY UPDATE.<br>
Transaction 2 requests FOR UPDATE.<br>
These row locks conflict.<br>

Another transaction executes `DELETE`, must wait for Transaction 1 to finish.<br>
`DELETE` requires a FOR UPDATE-strength row lock.<br>
That conflicts with Transaction 1's FOR NO KEY UPDATE.

Another transaction executes `INSERT`, it targets a new row<br>
no conflict, can execute concurrently.

## Scenario 3: Transaction 1 executes `SELECT FOR UPDATE`

**Transaction 1:**
```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;
```
PostgreSQL acquires:
- Table: ROW SHARE
- Row: FOR UPDATE

>This is different from a normal `SELECT`.<br>
`SELECT` just reads the row, it doesn't lock the row,<br>
if another transaction wants to modify the row, it can update it and create a new version of the row,<br>
even if the transaction that ran `SELECT` has not finished yet.<br>
`SELECT FOR UPDATE` reads the row, but it also locks the row,<br>
if another transaction wants to modify the row, it must wait, until transaction finishes.

Another transaction executes normal `SELECT`, can execute concurrently,<br>
Even though Transaction 1 holds the strongest row-level lock,<br>
Transaction 2's normal `SELECT` does not wait.<br>
`FOR UPDATE` does not block ordinary `SELECT`

Another transaction executes `UPDATE` on the same row, must wait for Transaction 1 to finish.<br>
Transaction 1 has `FOR UPDATE` on the row<br>
Transaction 2 wants to modify row.<br>
The locks conflict.

Another transaction executes `DELETE` on the same row, must wait for Transaction 1 to finish.<br>
`DELETE` needs a FOR UPDATE-strength row lock, which conflicts with Transaction 1's existing lock.

Another transaction executes `SELECT FOR UPDATE` on same row, must wait for Transaction 1 to finish.<br>
Both transactions want an exclusive row lock of the same type.