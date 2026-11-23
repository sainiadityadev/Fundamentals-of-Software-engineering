
<details>
<summary> 
    <strong style="font-size: 18px;">Connection Pool in Database</strong> 
</summary>

### The problem
Establishing a TCP connection involves overhead, a three-way handshake + protocol handshake (with databases like PostgreSQL)<br>
Closing a connection is also expensive, it involves releasing file descriptors and free the memory.<br>
Doing this for every single request wastes time and resources.

### Solution: Connection Pooling
Connection pooling is a pattern where a fixed set (pool) of TCP connections are created in advance and shared among multiple clients,<br>
rather than creating and destroying a connection for every request.
 
### How connection pooling works
A pool of connections is created once when the server starts.<br>
Each incoming request asks the pool to execute a query, <br>the pool picks an available connection internally<br>
No connection setup happens per request<br>
The connections remain open and are reused.

### Pool configuration parameters
* `max`: Maximum number of connections the pool will manage.<br>
* `connectionTimeoutMillis`: How long a client waits if all connections are busy, <br>`0` means client waits forever for a free connection.<br>
* `idleTimeoutMillis`: How long an idle (unused) connection is kept before being destroyed, `0` means idle connections are never destroyed, keep consuming memory.

If all connections are busy and a new request comes in, the client waits up to `connectionTimeoutMillis`.<br>

#### Java uses Hikari Connection Pool, Rust uses DeadPool, etc.

### Enabling TLS/SSL
A connection pool manages the lifecycle and reuse of connections.<br>
TLS determines whether the data travelling through those connections is encrypted.

When HikariCP creates a connection, it establishes a TCP connection with PostgreSQL.<br>
After that, SQL queries and their results travel over that TCP connection.<br>
Without TLS, the database communication is not encrypted at the transport layer.

When TLS enabled,<br>
TLS handshake only happens once per TCP connection, not every time a query executes.<br>
Subsequent requests reuse the already-encrypted connection.

In HikariCP, we configure TLS in JDBC connection URL,<br>
`spring.datasource.url: jdbc:postgresql://localhost:5432/mydb?sslmode=require`

</details>

<details>
<summary> 
    <strong style="font-size: 18px;">Wire protocols</strong> 
</summary>

</details>



<details>
<summary> 
    <strong style="font-size: 18px;">Database logs</strong> 
</summary>

Database data (tables, indexes) lives in files on disk.<br>
When a transaction modifies data, pages are fetched into the buffer pool (memory) and modified there, these are called dirty pages<br>
At commit time, those dirty pages need to be persisted to disk.

If database crashes mid-flush, the data files are left in a partially committed state, some pages are written but not all.<br>
It violates atomicity.

Instead of flushing full pages on every write, keep a compact journal of exactly what changed.

### WAL (Redo Logs)
The Write-Ahead Log (WAL) is a sequential log file where every change made by a transaction is recorded before,<br> those changes being applied to the actual data files.<br>
WAL entries are much smaller(it just stores what changed) than full pages, making them far cheaper to flush frequently.<br>
The WAL entry must be flushed to disk before acknowledging the commit.

On crash recovery, the database can replay the WAL to reconstruct the latest state.

The WAL is also referred to as the redo log because its primary role during crash recovery is to redo (reapply) changes.<br>

Most databases enable `fsync` for WAL writes by default (correctness over speed)<br>
PostgreSQL effectively has two cache layers: its own buffer pool + the OS page cache

#### Checkpointing
The problem is that, WAL cannot grow forever.<br>
Every time a dirty page is successfully flushed to disk (in sync with WAL), those WAL entries become unnecessary<br>
Keeping old WAL entries wastes disk space<br>
Once WAL full, it triggers a checkpoint<br>

Checkpointing is the process of flushing all dirty pages in memory to disk,<br>
after which the corresponding WAL entries can be safely discarded.

Checkpointing is I/O-intensive: CPU, RAM, and disk activity all spike simultaneously<br>
It can happen at unpredictable times, causing occasional latency spikes.

### Undo Logs
#### Why Undo logs exists?
For concurrency control,<br>
If `Transaction 1` updates a row but hasn’t committed yet, and `Transaction 2` wants to read that row,<br>
`Transaction 2` must see the old version of the row.

Undo log stores the previous state of rows that have been modified by active (not yet committed) transactions,<br>
enabling other transactions to read consistent older versions of the data.

Undo logs are used by MySQL(InnoDB).<br>
PostgreSQL does not, it uses MVCC for concurrency control.

>Redo brings the page forward to the most recent state.<br>
Undo removes the effects of any transactions that did not commit



</details>



<details>
<summary> 
    <strong style="font-size: 18px;">Indexes on Columns with Duplicate Values</strong> 
</summary>

If we create an index on a column that has duplicate values (a non-unique index),<br>
how is it stored in the index data structure?

**Index selectivity** refers to how well an index narrows down query results.<br>
A good index should return as small a result set as possible.

If a column has very few distinct values (e.g., a `gender` column with only 2–3 values),<br>indexing it is useless.

Columns with moderate duplication can still benefit from indexing.<br>
Like a `category` column, many rows share same `category`, but still enough distinct categories.

Instead of storing the same key multiple times,<br>
the index stores the key once and attaches a list of all row pointers associated with that key.

</details>



<details>
<summary> 
    <strong style="font-size: 18px;">Non-Key Columns in Indexes</strong> 
</summary>

A non-key column (included column) is a column added to an index not for ordering,<br>
but purely so that the index contains all the data the query needs.<br>
This transforms a regular index scan into an index-only scan.

When Are Non-Key Column Indexes Needed?<br>
Say we have a table `emp_details` with columns `id, name, ser_no, salary, country`<br>
With index on `id`<br>

Query is, `SELECT id, ser_no FROM emp_details WHERE id = ?`<br>
searching uses `id` which has an index,<br>
database performs index scan, locate the row pointer at leaf page.<br>
Query also selects `ser_no` which is not a part of the index,<br>
therefore, database must go to the Heap to fetch disk pages.<br>

If we include `ser_no` with index itself,<br>
`INDEX ON (id) INCLUDE (ser_no)`<br>
Each index entry also stores `ser_no` alongside `id`, but `ser_no` is not a searchable key.<br>
Searching still happens on the basis of `id`<br>
All columns needed by the query are already present in the leaf page, database never go to the Heap.

</details>


<details>
<summary> 
    <strong style="font-size: 18px;">Why PostgreSQL chooses a sequential scan over an index-only scan, even when an index exists on the queried column?</strong> 
</summary>

PostgreSQL and other databases have a query planner.<br>
which decides the most optimal way to execute a query.

The planner does not **blindly use an index just because one exists.**

To use a B-tree index, the database must:<br>
Load the index file from the disk to memory,<br>
traverse the B-Tree and get the row pointer from the leaf page,<br>
get the row in the heap.

Why Sequential Scan Wins on a Small Table?<br>
The entire table data fits in a single page,<br>
so database does a single I/O, fetch page from disk into memory and scans it directly.

> Index scans is useful when data is large and spread across many pages.<br> For small tables, the overhead of using an index is greater than just reading the whole table at once.

PostgreSQL maintains internal statistics about each table,<br>including an estimate of how many rows it contains.<br>
The query planner relies on these statistics to make decisions.<br>
These statistics are not updated in real time after every insert.

The Problem
start with a small table, planner caches the plan: “sequential scan is best”<br>
bulk-insert 3 million rows into the table<br>
immediately start querying the table but the statistics have not been updated yet<br>
The planner still thinks the table is small, it chooses sequential scan — now scanning millions of rows page by page<br>
queries become extremely slow.

The solution: Updating statistics
After bulk-insert, trigger a statistics refresh to inform the query planner.<br>
In PostgreSQL, `VACUUM ANALYZE` is used to recompute statistics and update query planner.

</details>



<details>
<summary> 
    <strong style="font-size: 18px;">Update in Postgres touches all Indexes</strong> 
</summary>

Tuple ID is a unique identifier assigned by the PostgreSQL to each row, <br>representing its physical position in Heap.<br>
When a row is updated, PostgreSQL does not modify the row in place<br>
Instead it, creates a new tuple (a physical copy of the row with the new values)<br>
assign new Tuple ID to this new tuple and mark the old tuple as expired.

Why All Indexes Must Be Updated on Any `UPDATE`?<br>
say a table has three indexes: one on `column_a`, one on `column_b`, one on `column_c`.<br>
Each index stores its keys mapped to a Tuple ID, the physical pointer back to the heap row.
```
Index on A  →  key_A  →  TID (0,1)
Index on B  →  key_B  →  TID (0,1)
Index on C  →  key_C  →  TID (0,1)
```
Heap Only Tuples

</details>


<details>
<summary> 
    <strong style="font-size: 18px;">PostgreSQL vs MySQL</strong> 
</summary>

The fundamental difference is, How indexes work?<br>
The B+ tree is made up of node, each node is a page.<br>
Leaf pages contains multiple elements(key-value pairs)<br>
The key = indexed column.<br>
The value = This is where PostgreSQL and MySQL differ fundamentally.

## Indexing

In MySQL, primary index is a Clustered index, value stored in leaf nodes are actual rows.<br>
The primary index is the table itself, data lives in the index itself.<br>
Secondary index in MySQL is non-clustered index always, value is a pointer to the primary index.<br>
MySQL requires every table to have a primary key. If we don’t define one, MySQL creates one automatically.<br>
Querying on secondary index, requires two lookup.

In PostgreSQL, primary index is a non-clustered index, value stored in leaf nodes are pointers(`ctid`s) to the Heap, where rows are stored.<br>
All secondary indexes are also non-clustered index, they also contains `ctid`s pointing to heap,<br> no true clustered index exists in PostgreSQL.


## Queries Cost
```
Table T:
  PK (integer) — Primary Index
  C1 (text)    — No index
  C2 (text)    — Secondary Index

| PK | C1 | C2 |
|----|----|----|
|  1 | x1 | x2 |
|  2 | y1 | y2 |
|  3 | z1 | z1 |
```
#### Query 1: Secondary index lookup
`SELECT * FROM T WHERE C2 = 'x2';`<br>

This query in MySQL will cost in two B+Tree lookups<br>
>Two B+ tree doesn't mean two I/O, depending on B+ Tree size, it may result in many I/Os.<br>
B+ Tree lookup is `O(logN)`

In Postgres looking up any secondary index will only require one index lookup,<br> followed by a constant single I/O to the heap.<br>
PostgreSQL is winner here.

#### Query 2: Primary Key Range Scan
`SELECT * FROM T WHERE PK BETWEEN 1 AND 3;`

In MySQL, in Single B+Tree lookup, first key(`1`) is found, then traverse the linked leaf pages to find other rows,<br>

PostgreSQL, will do the same single B+ tree lookup to find first key and then traverse leaf pages,<br>
but PostgreSQL will only collect `ctid`s of rows,<br>
to get actual row data, it must fetch it from the Heap<br>

MySQL is winner here.
*TO-DO: PostgreSQL tip: Use a good FillFactor setting for update-heavy tables to reduce heap fragmentation and improve range scan performance.*

#### Query 3 : Updating a Non-Indexed Column
`UPDATE T SET C1 = 'XX1' WHERE PK = 1;`

In MySQL updating a column that is not indexed will result in only updating the leaf page of Clustered index, where the row is with the new value.<br>
No secondary index needs to be updated because all of them points to the primary index.

In PostgreSQL updating a column that is not indexed, creates a new tuple with new tuple id,<br>
and might require ALL secondary indexes to be updated with the new tuple id because they only know about the old tuple id.<br>
This results in many I/O.

PostgreSQL has an optimization to avoid updating secondary indexes, **Heap Only Tuple(HOT)**<br>
But if following conditions satisfies:<br>
If indexed column doesn't change (`UPDATE` on non-indexed column),<br>
enough free space on the same heap page to store the updated tuple.<br>
So, Instead of updating the secondary index, PostgreSQL keeps the old index entry and creates a link between the old and new tuples.


## Data types
In MySQL choosing the primary key data type is critical, as that key will live in all secondary indexes.<br>
Choosing a large primary key, causes secondary index bloat, more storage and more I/Os.

In PostgreSQL, secondary indexes always store `ctid`s, which is fixed 4 bytes.


#### Concurrency Control
If `Transaction 1` updates a row but hasn’t committed yet, and `Transaction 2` wants to read that row,<br>
`Transaction 2` must see the old version of the row (under Read Committed isolation).

MySQL achieves this through Undo logs.<br>
When a transaction made a change to the row, the change is written directly to the page in the shared buffer pool (page always has latest data).<br>
The transaction then logs information of how to undo the latest changes to row (enough info to construct the old state) in an undo log.<br>
Concurrent transactions needing the old version of the row read the undo log and reconstruct the old row.<br>
On crash recovery, uncommitted changes are rolled back using undo logs on startup.

PostgreSQL achieves this through MVCC.
Every `INSERT`, `UPDATE`, or `DELETE` creates a new copy of the row with a new ctid.<br>
Each tuple carries metadata:<br>
`xmin` — transaction ID that created this tuple<br>
`xmax` — transaction ID that deleted/updated this tuple<br>
Concurrent transactions read the appropriate version based on their own transaction ID.

Both MySQL and Postgres require a clean up process that removes dead and unwanted data. MySQL implements a process called PURGE while PostgreSQL uses VACUUM.

## Process vs Thread Architecture
MySQL uses threads, Postgres uses processes, there are pros and cons for both.

</details>


<details>
<summary> 
    <strong style="font-size: 18px;">Distributed Transactions</strong> 
</summary>

Inside a transaction, if any of the query fails, whole transaction is ROLLBACK.<br>
This works well inside a single database system,<br>
A single dedicated TCP connection to the database handles the entire transaction,<br>
transaction can easily ROLLBACK.

This becomes a problem when we have multiple microservices.<br>
Each service has its own database and runs as its own process.

When the user places an order, the flow looks like:<br>
Order Service → creates order → commits to its own database <br>
Payment Service → charges payment → commits to its own database <br>
Shipment Service → schedules delivery → commits to its own database <br>

If payment fails, there is No global ROLLBACK.

>This is the fundamental challenge: <br>Operations that are logically one transaction are spread across multiple databases.

This is distributed transaction, a transaction that spans multiple Databases.

One solution to deal with this is,<br>
**Event-Driven Architecture with a Message Broker(Saga Pattern)**<br>
Use Kafka or RabbitMQ<br>
Each service publish an event to a topic.

</details>


<details>
<summary> 
    <strong style="font-size: 18px;">Bloom filters</strong> 
</summary>

</details>



<details>
<summary> 
    <strong style="font-size: 18px;">Hash Tables and Consistent hashing</strong> 
</summary>

### Why arrays are fast?
An array is a contiguous block of memory slots.<br>
Arrays are a property of RAM (Random Access Memory).

Every element has an index, and every index maps directly to a memory address.<br>
To access any element: `base_address + (index × element_size)` — this is an arithmetic operation done inside the CPU itself.<br>
This gives `O(1)` access time for any element regardless of array size.

The CPU can fetch any element by jumping directly to its address, no scanning required.

Array are integer indexed(0, 1, 2 ...),<br>
Most real world keys are username, employee id, UUID, they are not small integer.<br>
**This is exactly the problem hash tables solve.**

### Hash Table
A hash table is essentially a glorified array that allows non-integer keys to be mapped to array indices.<br>
How it works?
```
  Key (e.g., student ID)
        ↓
  Hash Function
        ↓
  Hash Value (a large number)
        ↓
  Modulo (array size)
        ↓
  Array Index (0 to N-1)
        ↓
  Array[index] → Value (e.g., student name)
```
That's why lookup is `O(1)`<br>

### Limitation of Hash Table
* Two different keys may produce the same hash, and therefore the same index, this is collision.
* Hash tables are arrays → they must live in RAM.
* The Resizing problem.<br>
The modulo operation(`%`) must use the current array size to compute indices.<br>
Whenever we add or remove element, array size changes, it triggers a resize,<br>
remap every single key, it is an expensive operation.<br>
Otherwise we will get wrong output<br>
`hash(key) % old_size` → some index<br>
`hash(key) % new_size` → different index<br>

</details>


<details>
<summary> 
    <strong style="font-size: 18px;">Why SELECT * can be slow and expensive, even if all data is already in memory after page fetch?</strong> 
</summary>

Row data is stored inside pages.<br>
When the database fetches a page into the shared buffer pool, all data (rows and columns) on that page become available in memory.

## Reasons why `SELECT *` is slow and costly
The answer lies in several layers of overhead beyond just reading the page.

### Reason 1: Loss of Index-Only Scans
Index-only scan: Database satisfies the query entirely from the index, without touching the actual table (heap).<br>
Table: `students(id, name, grade, ...)`<br>
Index on `grade` also stores `id` as non-key<br>
With `SELECT id FROM students WHERE grade > 90` → database can use the index alone<br>
With `SELECT * FROM students WHERE grade > 90` → database must go to the heap to fetch all remaining columns.<br>
`SELECT *` kills the possibility that optimizer will choose index-only scans.

### Reason 2: Deserialization Cost
Deserialization (also called decoding) is the process of converting raw bytes into structured data types (integers, strings, objects).<br>
When a page is read from disk, the raw bytes must be decoded into actual column values before they can be used.<br>
With `SELECT *`, the database must deserialize every column in every row.

### Reason 3: Not All Columns Are Stored Inline within a Page (TOAST)
In PostgreSQL, large columns(`TEXT`, `BLOB`, `JSONB`) are not stored inline within the page.<br>
They are compressed and stored in external storage, PostgreSQL called this **TOAST** storage.<br>
Pointer to these external storage is stored inside the page.<br>

PostgreSQL can avoid fetching external TOAST data for columns that aren't needed.<br>
When `SELECT *` includes such columns, DB must fetch it from TOAST, which adds overhead.<br>
And top of this, DB must also deserialize them and then further serialize the bytes and send them over the network, which adds more overhead.

If the table has very few columns with simple data types (e.g., 2–3 integers), `SELECT *` overhead is minimal.<br>
But still, as a best practice, always select columns which are needed.

</details>


<details>
<summary> 
    <strong style="font-size: 18px;">Offset based Pagination VS Cursor based pagination</strong> 
</summary>

### `OFFSET` based Pagination
Web applications often expose APIs that return data in pages<br>
`GET /articles?page=10&limit=10`<br>
Page 10 with 10 enteries per page → `OFFSET 100` (skip the first 100 rows, return the next 10).

`OFFSET x` means fetch the first x rows from the result set and discard them, then return the next `LIMIT` rows.

For example,
```
SELECT title
FROM news
ORDER BY id DESC
OFFSET 100
LIMIT 10;
```
What the database actually does:<br>
Fetch rows 1 to 110<br>
Discard rows 1 to 100 (Wasted work)<br>
Return rows 101 to 110 (Only these are needed)

As `OFFSET` increases, the database fetches more and more rows just to throw them away.<br>
The database has no way to skip directly to the specific rows without processing the ones before them.

### Keyset Pagination (Cursor-based Pagination)
Instead of telling the database how many rows to skip,<br>
tell it where you left off, using an indexed column (e.g., `id`).<br>
The client must keep track of the last `id` it received and sends it with the next request.

#### How it works:
First query, no cursor
```
SELECT id, title
FROM news
ORDER BY id DESC
LIMIT 10;
```
Returns rows with `id`'s, e.g., last `id` seen = `950`

Subsequent requests, with cursor
```
SELECT id, title
FROM news
WHERE id < 950    
ORDER BY id DESC
LIMIT 10;
```
Database uses index on `id`, jump directly to `id < 950`, read only 10 rows.<br>

The database works with only the rows it needs, no wasted reads.<br>

The `WHERE id < last_seen_id` condition, combined with `LIMIT 10`,<br> lets the database use the index to go directly to the right place.

#### Why `LIMIT` alone is efficient?
`LIMIT 10` without `OFFSET` tells the database, "Stop as soon as you have 10 rows."<br>
The database doesn't need to read beyond those 10 rows.<br>
Adding `OFFSET` breaks this behavior because the database must first count and discard the offset rows.

</details>