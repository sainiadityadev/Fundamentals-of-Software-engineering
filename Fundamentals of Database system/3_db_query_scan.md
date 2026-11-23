# Database Query Scan

### Types of Indexes:
B-Tree Index : works like a binary search tree, narrowing the search range at each step.<br>
LSM Tree Index : Used in write-heavy systems.

Query performance:
Table `employees` with ~11 million rows. <br>
Columns: `id` (primary key, indexed), `name` (`varchar`, no index initially).

#### Case 1: Search by `id`, Select `id`
`SELECT id FROM employees WHERE id = 5000;`<br>
Searching by `id`, it already has index, therefore uses the B-Tree index on `id`.<br>
`id` is also the selected column, that means inline/index-only scan,<br>
the database retrieves it directly from the index without going to the heap.<br>

#### Case 2: Search by `id`, Select `name`
`SELECT name FROM employees WHERE id = 5000;`<br>
Uses the index on `id` to locate the row quickly.<br>
The index stores only indexed column(s).<br>
But `name` is not in the index → must go to the heap (disk) to fetch it.<br>
Extra disk read = extra cost.<br>
Fast, but its slower than case 1

> Even with an index, if selected column not stored in the index, we pay the cost of a heap fetch. <br> Avoid full table scans, Always check if your `WHERE` columns are indexed

#### Case 3: Search by `name` (No Index on `name`)
`SELECT id FROM employees WHERE name = 'xz';`<br>
search by `name`, but the `name` has no index,<br>
therefore database has no choice but to do a Full Table Scan (sequential scan).<br>
Must check all 11 million rows one by one.<br>
Full table scan is the worst case, must avoid it on large tables.

#### Case 4: Search by `name` (Index on `name`)
`CREATE INDEX employees_name ON employees(name);`<br>
`SELECT id FROM employees WHERE name = 'xz';`<br>
search by `name`, the `name` has an index.<br>
Significantly faster query.

#### Case 5: `LIKE` Query
`SELECT id FROM employees WHERE name LIKE '%Z%';`<br>
Even though name now has an index, this query cannot use the index.<br>
Why? A `LIKE '%..%'` pattern is an expression, not a literal value. The index is built on literal values, so it cannot be used to evaluate this pattern.<br>
> Having an index does not guarantee its use. If `WHERE` clause uses an expression (like `LIKE '%value%'`, functions, arithmetic),<br> the database cannot use a standard index for it — it will do a full table scan instead.

## Database Scan types

### Sequential Scan (Table Scan)
When there is no index on the column used in the `WHERE` clause, <br>
Database must scan every single row in the table one by one.

### Index scan
When an index exists on the column,<br>
the database uses the index to quickly locate the row.

### Index only scan
When all the columns requested by the query are already present in the index,<br> the database does not need to go back to the table at all.

### Bitmap index scan
Middle ground between index scan and sequential scan.<br>
say query is like `select * from table where A > 10`, `select * from table where A = 20`<br>
there are many rows where `A > 10` or `A = 10`<br>
Instead of jumping to the heap for every matching row found in the index<br>
Postgresql, Scans the index first, without going to the heap yet.<br>
For every matching row found, records which heap page that row lives on.<br>
This is stored in a bitmap<br>
After fully scanning the index, it then goes to the heap once.

## Composite Index Performance
We have a table with columns `A`, `B` and `C`<br>
three configurations are explored,<br>
Separate indexes on `A` and `B` (two individual indexes)<br>
Composite index on (`A`, `B`) only<br>
Composite index on (`A`, `B`) plus a separate index on `B`<br>

### Configuration 1: Separate Index on `A`, Separate Index on `B`
Query: `SELECT C FROM test WHERE A = 70`<br>
searching by `A`, it already has an index, use B-Tree index on `A`<br>
Since `C` is not part of the index, Postgres must jump back to the heap to fetch `C`.<br>
There could be many rows in heap where `A = 70`, so postgres uses Bitmap index scan, to batch heap lookup efficiently.<br>

Query: `WHERE A = 100 AND B = 100`<br>
Scans the `A` index → builds Bitmap `A`<br>
Scans the `B` index → builds Bitmap `B`<br>
Performs a bitwise `AND` on both bitmaps, only rows matching both conditions survive<br>
Fetches those rows from the heap.

Query: `WHERE A = 100 OR B = 100`<br>
Same process as `AND` but with a bitwise `OR` on the bitmaps.<br>
`OR` returns more rows than AND → more heap lookups → slower.<br>
`OR` always brings back more rows than `AND`, so it is more expensive.

### Configuration 2: Composite Index on (`A`, `B`) Only
A composite index stores both `A` and `B` values together in a single B-tree structure, <br>
ordered left to right: `A` first, then `B`.<br>

A composite index on (`A`, `B`) can be used for:<br>
Queries filtering on `A` alone<br>
Queries filtering on `A` AND `B`<br>

It CANNOT be used for:<br>
Queries filtering on `B` alone<br>
This is because the index is sorted by `A` first.<br>
Without filtering `A`, there is no meaningful starting point in the index tree for `B`.

Query: `WHERE A = 70`<br>
PostgreSQL uses the composite index (`A` is the leftmost column).<br>
Performs a Bitmap Index Scan on the composite index → Bitmap Heap Scan.

Query: `WHERE B = 100`<br>
PostgreSQL ignores the composite index entirely.<br>
Performs full table scan.<br>

Query: `WHERE A = 70 AND B = 80`<br>
PostgreSQL uses the composite index fully.

Query: `WHERE A = 70 OR B = 80`<br>
PostgreSQL does not use the composite index.<br>
Falls back to a full table scan.

### Configuration 3: Composite Index on (`A`, `B`) + Separate Index on `B`
Query: `WHERE A = 70`<br>
Uses the composite index (`A` is leftmost).

Query: `WHERE B = 100`<br>
Now uses the separate index on `B`.

Query: `WHERE A = 70 AND B = 80`<br>
Uses the composite index (both columns).

Query: `WHERE A = 70 OR B = 80`<br>
Now PostgreSQL can use both indexes:<br>
Uses the composite index for the `A` condition (left side).<br>
Uses the separate index on `B` for the `B` condition.

## Create index Concurrently
### The Problem: Standard Index Creation on Production Databases
Creating an index on a large table in a production environment can take a very long time.<br>
During a standard `CREATE INDEX`, write operations are blocked on that table.<br>
Reads(`SELECT`) are allowed, but writes(`INSERT`, `UPDATE`, `DELETE`) are blocked.<br>
#### Why this is a Problem?
It causes downtime for write operations, which is unacceptable in live systems<br>
In a production environment, we cannot afford to:<br>
Pause the database<br>
Lock all write transactions<br>

#### Solution: `CREATE INDEX CONCURRENTLY`
Instead of a single scan that locks writes, it performs multiple scans of the table.<br>
It waits for all active write transactions to finish, then resumes.<br>
This allows both reads and writes to continue uninterrupted while the index is being built.

## Working with Billion Row Table
#### “How large will this table grow over time, in 1, 3, or 4 years? Will it reach a billion rows?”
#### Strategies for handling extremely large tables efficiently.

### Strategy 1 : Avoid Billion rows table(Database redesign)
The best solution is to question whether the large table is necessary at all.<br>
#### Normalization 
Normalization says: "user's name is already stored in the Customers table. Why should I store it again in Orders?"

#### Denormalization
Denormalization says: "I frequently need user's name when fetching orders. Let me store it in Orders too, even though it creates duplication."

### Strategy 2 : Indexing
Instead of scanning all billion rows, the database uses the index to jump directly to the relevant rows.

### Strategy 3 : Partitioning (Split the Table on Disk)
Partitioning divides a large table into smaller segments(**Partitions**) stored on disk<br>
All still within one database instance on one machine.

Horizontal partitioning splits the table by rows, rows 1–1M go to Partition 1, rows 1M–2M go to Partition 2<br>

We must define a partition key, the column used to determine which partition a given row belongs to.

### Strategy 4 : Sharding
Sharding takes the concept of partitioning further<br> by distributing partitions across multiple independent database machines(**Shards**).

customers 1–100,000 live in Database/Shard 1; customers 100,001–200,000 live in Shard 2.

### Strategy 5 : Parallel Processing (Map Reduce)
Divide the billion-row table into hundreds of chunks.<br>
Distribute the chunks across a cluster of machines<br>
Process all chunks concurrently using multi-processing and aggregate results<br> this is the MapReduce model.

## Effect of Random Values(UUID, Emails) on Database index performance
An index is a separate data structure (typically a B+ tree) maintained by the database.<br>
Index entries must always be ordered (sorted).<br>
Without ordering, the index is useless.

>Databases love ordered inserts. Sequential writes are the ideal workload for B+ tree indexes.

### Page Split
Say page capacity is 2 elements per page.<br>
Inserting the sequence: `10`, `90`, `80`, `40`<br>

`10`	Goes into Page 0. [10]<br>
`90`	Fits in Page 0, 90 > 10. [10, 90]<br>
`80`	Must go between 10 and 90. Page 0 is full → PAGE SPLIT. New Page 1 created. [10, 80] [90]<br>
`40`	Must go before 80. Page 0 is full → PAGE SPLIT again. [40] [10, 80] → rearranged

### Buffer pool problem
The database uses a shared buffer pool, an in-memory cache (LRU — Least Recently Used) shared across all database processes.<br>
When a page is needed, it is fetched from disk into the buffer pool.<br>
With random values, each new insert could land on any page in the index<br>
If the buffer pool is full, the LRU page is flushed to disk.<br>
I/O Thrashing = continuously fetching and flushing pages due to poor access locality.

