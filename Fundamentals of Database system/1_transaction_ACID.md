# Transaction
Transaction is a collection of SQL queries treated as single unit of work.<br>
Why need transaction?<br>
Because data is structured across many tables, a single query is often insufficient to accomplish a logical task.<br> Like a Bank transfer.
```
BEGIN
  -- Query 1
  -- Query 2
  -- Query 3
  ...
COMMIT  (or ROLLBACK)
```

Every SQL statement always runs inside a transaction.<br>
If you don’t explicitly write BEGIN, <br>the database automatically wraps query in a transaction and immediately commits it.

### A common design question when building a database engine:

#### Do you write each query’s changes to disk immediately, or buffer them in memory and write everything at COMMIT?<br>

#### How Database handles writes internally?

Different databases handle writes during a transaction differently:

**Approach 1: Write to Disk Before Commit**
* The database writes changes directly to disk as queries execute, assuming a commit will happen.
* Commit is very fast.
* Rollback is expensive.
* More I/O during transaction

**Approach 2: Write to Memory First, Flush on Commit**
* All query results are held in memory during the transaction.
* Queries execute fast because no disk I/O happens during execution.
* Commit is slow — all in-memory changes must be flushed to disk at once.
* Rollback is very fast — just discard the in-memory data.

No approach is universally correct it depends on use case.

## Atomicity
If any one query fails in a transaction, the entire transaction must be rolled back.<br>
Its either all or nothing.<br>
A query may fail because of invalid SQL syntax, Constraint violation, duplicate primary key, etc.<br>

#### What if a Database crash mid-transaction?
If the database crashes before a commit, the transaction was never committed.<br>
All the successfully executed queries, must not persist.<br>
When DB restarts, it is responsible for rollback them.<br>
This rollback may take a long time.<br>

Why Atomicity matters?<br>
Lack of Atomicity will create Inconsistency.<br>
When atomicity is not enforced, partial changes persist, leading to an inconsistent state.<br>

## Isolation
Why Isolation matters?<br>
Databases handle many concurrent TCP connections, each running transactions simultaneously.<br>
When multiple transactions read and write the same data at the same time, conflicts arise.<br>
**Isolation defines, can one transaction see changes made by other concurrent transactions?**<br>
No universal right or wrong answer, it depends on use cases.<br>

### Read phenomenon
Poor Isolation leads to Read phenomenon.

#### Dirty Read
Transaction reads uncommited data by another transaction.

#### Non repeatable read
A transaction reads the same row twice within the same transaction, <br>but gets different values because another transaction modified it.

#### Phantom read
Reading a set of rows twice and getting extra (or fewer) rows<br> because another transaction inserted or deleted rows in between

#### Lost update
Two transactions read the same value, both modify it,<br> and one transaction’s update overwrites the other’s ,causing one update to be silently lost.

## Isolation levels
To prevent read phenomenon we have isolation levels,

#### Read Uncommitted
No isolation at all

#### Read committed
Each query in a transaction only sees committed changes from other transactions.<br>
Only prevent Dirty read.<br>
Default isolation level for many databases (e.g., PostgreSQL, Oracle).

#### Repeatable Read
The transaction locks every row it reads<br>
It prevents Dirty Reads, Non-Repeatable Reads, Lost Updates.<br>
Still allows: Phantom Reads (new inserted rows can still sneak in — you can’t lock what you haven’t read)<br>

PostgreSQL exception: PostgreSQL implements Repeatable Read as Snapshot Isolation.<br>
so Postgres’s Repeatable Read also prevents Phantom Reads.<br>
Postgres uses MVCC for Repeatable Read/Snapshot isolation

#### Snapshot isolation
At the start of the transaction, the database takes a logical snapshot of all committed data.<br>
Every query in the transaction only sees data as it existed at that snapshot moment<br>
Prevents: All four read phenomena

#### Serialization
Strictest isolation level.<br>

Instead of using Serializable isolation (which uses optimistic conflict detection), you can use explicit locks under a lower isolation level like Read Committed.

TO-DO<br>
Database Implementation Approaches for Isolation<br>
Pessimistic Concurrency Control (Locking) (Mutex, Semaphore)<br>
Optimistic Concurrency Control (No Locks)<br>
MVCC — Multi-Version Concurrency Control<br>

## Consistency
Consistency means getting expected results when reading data in a database.<br>
Consistency has two meanings:

### Consistency in data<br>
The data currently persisted on disk is correct and conforms to the rules defined by the data model and its constraints.<br>
Enforced through, Referential Integrity and Foreign key constraint.<br>
Two ACID properties(Atomicity and Isolation), when violated, directly cause data inconsistency.

#### What ensures data consistency?
**Atomicity**: A transaction either fully succeeds or fully fail, no partial update.<br>
**Isolation**: A transaction cannot see uncommited data.<br>
**Referential Integrity and Foreign Keys** (`CASCADE`)<br>

#### NoSQL and Data Consistency
Most NoSQL databases provide atomicity only at the single-document/collection level<br>

### Consistency in Reads<br>
After a transaction commits a change, any subsequent read must return that updated value.<br>
#### If a transaction commits a change, will a new transaction immediately see that change?<br>
Not always, and that’s the problem.<br>
With a single database server, this is trivial, every read hits the same DB<br>
But with distributed system, its difficult<br>
Both relational and NoSQL databases can suffer from read inconsistency.

Eventual consistency, system guarantees that, if updates are made, <br>all replicas will eventually converge to the same value.<br>
The moment your data exists in two places, you are inconsistent. You become eventually consistent.


## Durability
Durability is the guarantee that once a transaction is committed, its changes are permanently persisted to disk(SSD).<br>
Disk I/O is much slower than RAM.<br>
A database has many data structures to persist, like B-trees, System file, column and rows.

### Durability technique
#### Write-Ahead Log(WAL)
Instead of writing the updated data structures to disk on every commit, write a log of changes first.<br>
Entries like: “Changed column X from value A to value B” — just the changes, not the entire table.

#### Asynchronous snapshots
All writes are kept in memory first<br>
Periodically in-memory state is written to disk<br>
this reduces number of I/O.

#### Append Only File(AOF)
very similar to WAL, used by Redis.<br>
Every change is appended to a file in sequence.

### OS cache
When a database asks the OS to write data to disk, it does not write directly to disk.<br>
Instead, it writes to its own in-memory cache.<br>
The OS then tells the application: “Write successful.”<br>
**Why does the OS do this?**<br>
To batch multiple writes together and flush them to disk in one operation.

This is dangerous for DB, as it breaks durability guarantee.<br>
#### The `fsync()` command
It is a system call, that forces OS to immediately write data from its cache to disk.<br>
`fsync()` bypasses OS caching → slower writes.<br>
Trade off - Correctness over speed.

### Read Only Transactions
If an operation needs to be purely a read, declaring the transaction as read-only acts as a safety guard.<br>
Preventing accidental writes.

When a database knows that a transaction will never write, it can skip certain expensive setup steps:<br>
No need to acquire write locks<br>
No need to version the data (used in MVCC)<br>
No need to generate a Transaction ID

PostgreSQL is smart enough to do this in advance.<br>
In PostgreSQL, even without explicitly marking a transaction as read-only,<br> it is implicitly read-only until the first write operation.<br>
A Transaction ID is only issued at the point of the first write