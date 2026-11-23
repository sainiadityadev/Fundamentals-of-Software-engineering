# Database Storage

### Table
A Table is made up of rows (records) and columns (fields).<br>
In document-based databases, rows are called documents, but the underlying storage concept is the same<br>

**What is a Row ID?**<br>
To uniquely identify a row internally, Most databases do not use the fields we define(like primary key)<br>
Instead, they maintain a system-generated Row ID.
Row ID is a unique identifier assigned by the database engine to each row, representing its physical position.<br>
In PostgreSQL, this is called the Tuple ID (ctid).<br>
In MySQL, the primary key acts as the Row ID

### Database Page
A page is a fixed-size unit of storage used by databases to read and write data to and from disk.<br>
Table's row, column are all stored inside a Page<br>
The database never reads a single row directly from disk. It always reads a full page<br>
Default size of a Page in Postgres is 8 KB(Configurable).

### I/O Operations
Each I/O fetches one or more pages (never a single row or single byte).<br>
We cannot selectively read part of a page, we always get the entire page, even if we only need one row from it.<br>

### Heap
Heap is the data structure on disk that stores the table data, its pages, all rows, everything.<br>
Heap is unorganized, no sorting is there<br>
When searching for a specific row, the database may have to read every page in the heap before finding it.<br>
That's why Heap scanning is expensive.<br>
Indexing is used to optimize this.

## Indexing
Index is a data structure that stores a subset of column data(`id`, `email`) along with pointers back to the heap, <br>allowing the database to quickly locate rows without scanning the entire heap.<br>
An index is not free:<br>
Index is also stored as pages on disk(separate from heap) and requires I/O to read.<br>
Index must be loaded into memory<br>
Index must be maintained every time the underlying data changes<br>
The most common index data structure is a **B-Tree**.

### Non-clustered Index
The indexing discussed above, where Heap is unorganized and to optimize scanning, we introduced index,<br>
is non-clustered indexing.<br>
Here, Heap holds all the rows and index is added beside it.<br>
In Postgresql, all indexes are non-clustered index.

### Clustered Index
In clustered indexing, no heap is there to hold rows.<br>
Instead, rows are stored inside the index itself, sorted.

#### Clustered and Non-clustered indexing just answer one question: "where do the full rows live?"
| Index              | Where Are the Full Rows Stored?                       |
|-------------------|--------------------------------------------------------|
| Non-clustered     | In the heap. The index stores keys and pointers to rows. |
| Clustered         | In the index's leaf pages, organized by the key.        |

#### Primary key Index
The index on the primary key column.<br>
Every primary key automatically gets a B-Tree index by default.<br>
In MySQL InnoDB, it creates clustered indexing, the table is B-Tree sorted by Primary key<br>
In Postgresql, it creates non-clustered indexing, B-tree values points to the heap.

#### Secondary Key Index
An index on any other column.<br>
secondary index always creates Non-clustered indexing.

#### Random UUID as primary key
> Always remember: a sorted structure hates random inserts.

Sequential keys(`1`, `2`, `3` ...) always add at the end, <br>
while random keys(`a2`, `f5`, ...) land anywhere in the middle and force the database to do page split.

Storage size matters not just for disk, but for memory usage and I/O cost.<br>
Larger keys mean fewer rows fit in a single page<br>
Fewer rows per page → more page reads for the same amount of data.

### How OS reads from Disk(Block I/O)
OS never read bit by bit from disk.<br>
Instead it reads in chunks called blocks(512 bytes or 1024 bytes).<br>
One database page is made of several disk blocks.<br>
**A block and a page are the same idea at two different levels.**
|                | Block                                      | Page                                      |
|----------------|--------------------------------------------|-------------------------------------------|
| Who defines it | Disk / OS                                  | Database                                  |
| Typical size   | 512 B to 4 KB                              | 8 KB (PostgreSQL), 16 KB (MySQL InnoDB)   |
| Meaning        | Unit of storage I/O at the device level   | Unit of storage managed by the database  |

## Row oriented Database storage
#### PostgreSQL, MySQL, SQLite, Oracle
Tables are stored row by row on disk.<br>
All columns of a row are stored contiguously, one row after another.<br>
A single row could span multiple pages if it is very large (e.g., contains BLOBs).

<img src="images/row_orienteddb.png" alt="row_db" width="60%">

### Query 1
`SELECT name FROM employees WHERE ssn = 666`<br>
Start sequential scan from the first page.<br>
Read Page 1 → SSNs are 111, 222 → not found.<br>
Read Page 2 → SSNs are 333, 444 → not found.<br>
Read Page 3 → SSN 666 found!<br>
`name` is already in memory (same page) → no extra I/O needed.

Once the target row is found,<br> fetching additional columns is free because the entire row is already in memory from the page read.<br>
`SELECT *` is relatively cheap in row-oriented storage because all columns of a row live in the same page. <br>
Reading one page gives you everything.

### Query 2
`SELECT SUM(salary) FROM employees`<br>
Read Page 1 -> Extract salary values for rows present there -> but also pulled `name`, `DoB`, `SSN`, which are unused.<br>
Read Page 2 -> same issue.<br>
Continue until all pages are read.

We only need the salary column, but we are forced to read all columns of every row. <br>
This is wasteful I/O for aggregate queries.

#### When to use Row oriented DB ?
Row Oriented Database are best for **Online Transaction Processing (OLTP)** <br> 
any system with frequent reads and writes on individual rows.<br>
banking, e-commerce.

## Column oriented Database storage
#### ClickHouse, Cassandra, Amazon Redshift, Google BigQuery
Tables are stored column by column on disk. <br>All values of a single column are stored contiguously, followed by all values of the next column, and so on.<br>
Row IDs are stored alongside every column so the database can reconstruct which column values belong to the same row.

<img src="images/column_orienteddb.png" alt="col_db" width="60%">

### Query 1
`SELECT name FROM employees WHERE ssn = 666`<br>
Database knows to only read the SSN column structure on disk.<br>
Read SSN Block 1 → finds values like 555, 444, 333, 222, 111 → no 666.<br>
Read SSN Block 2 → finds 666 → also retrieves its Row ID (e.g., Row 1006).<br>
Now jump to the First Name column structure, use Row ID 1006 to locate the exact block.<br>
Read that block → retrieve the `name`.

### Query 2
`SELECT * FROM employees WHERE id = 4` <br>
Read the ID column → find Row ID for id = 1<br>
Jump to First Name column block → read.<br>
Jump to Last Name column block → read.<br>

This causes massive disk thrashing<br>
`SELECT *` is inefficient in column oriented Database.

### Query 3
`SELECT SUM(salary) FROM employees` <br>
Database goes directly to the Salary column on disk.<br>
Read salary blocks sequentially → sum all values.<br>

That's why Column Oriented DBs are excellent for **Online Analytical Processing(OLAP)**<br>
any system which uses Heavy analytics and aggregations on few columns<br>
Like Data warehouse, reporting system.

## Mixed storage engines
Some databases allows us to choose storage engines per table.<br>
Like, SingleStore DB, allows us to choose row or column orientation per table.

## More about Database Page

### Buffered pool
The buffer pool is a region of memory allocated by the database to hold pages read from disk.<br>

#### How a read works
User requests a row from a table<br>
DB identifies the page where row lives<br>
DB asks OS to read the page<br>
OS checks it cache first, if not found, issues a physical disk read<br>
The Page is then placed in buffered pool,<br>
Not just the requested row, but all the rows in that page becomes accessible.

#### How a write works
User updates a row<br>
DB identifies the page where row lives<br>
DB asks OS to read the page<br>
Page is loaded in buffered pool<br>
DB updates row in the memory(not immediately on disk)<br>
A journal entry(like WAL) is written to disk to record change.<br>
The page stays in memory and can receive more writes before being flushed back to disk.<br>
This approach minimizes the number of disk I/O operations.

### Page Content
What stores in a page depends on Database type

#### Row Store DB(OLTP)
Stores all column values of a row in a single page.<br>
Optimized for write-heavy workload.

#### Column Store DB(OLAP)
Stores all values of a column in a single page.<br>
Optimized for analytical queries (`SUM`, `AVG`)

#### Key Goal: Pack the data so that a single page read returns as much useful information as possible.

### MVCC
**Row** : What the user sees.<br>
**Tuple** : Physical instance of row, stored in a page.

#### One row can have multiple Tuples (MVCC)
PostgreSQL uses MVCC (Multi-Version Concurrency Control)<br> to allow concurrent transactions to read consistent data without blocking writes.

Active tuple — the current version of the row (1 per row).<br>
Old tuples — older versions kept alive so active transactions can still read them.<br>
Dead tuples — versions no longer needed by any transaction; awaiting VACUUM cleanup.
