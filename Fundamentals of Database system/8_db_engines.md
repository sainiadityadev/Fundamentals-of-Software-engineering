# Database Storage Engines
Database engines are responsible for storage of data on disk.<br>
How data is read, write at disk level.

It is separate from a DBMS system.<br>
**Database engine** - handles low level disk operations.<br>
**DBMS** - handles high level feature like client-server communication, DB protocol and query parsing.

Database engine is like a reusable library,<br>
If a new Database needs to be build, no need to start from scratch,<br>
DBMS is build on top of Database engine.

#### Why so many Database engines exists?
Different workloads need different optimizations.<br>
like write heavy workloads needs engine optimize for insert, don't care much about read speed.<br>
read heavy workloads needs engine optimized for read, can compromise with write speed.

<details>
<summary> 
    <strong style="font-size: 20px;">MyISAM</strong> 
</summary>
It is a non-transactional engine for MySQL.<br>
In this DB engine, underlying data structure is B-Tree.<br>
Each index stores exact disk offset(byte position) where a row lives<br>
This makes reads and inserts fast, because we know exactly where to go<br>
Inserts are fast because new rows are always appended to the end of the file, and EOF position is always known.

### Concept of Offset
An offset is the distance from a reference starting position to a target position.<br>
Often measured in bytes.<br>
In different contexts:<br>
**Memory**: Number of bytes from a base memory address.<br>
**File**: Number of bytes from the beginning of a file.<br>
**Database page**: Number of bytes from the beginning of a page.<br>

Let us say we have 3 rows:
| ID | Name   | Email             |
|----|--------|-------------------|
| 1  | Aditya | aditya@gmail.com  |
| 2  | Rahul  | rahul@gmail.com   |
| 3  | Amit   | amit@gmail.com    |

on disk it might look like,

<img src="./images/offset.png" width="75%">

### Update and Delete are slow in MyISAM
When a row is update, the row size might change.<br>
And changing the row size, changes the disk offset.<br>
Every index that pointed to that row’s old offset is now stale,<br>
MyISAM must update all affected indexes, this is expensive.

When a row is delete, then also disk offset of other rows might change.<br>

say we update Rahul's email, initially, his row occupies 100 bytes.<br>
changing the email, the updated row requires 150 bytes.<br>
MyISAM moves Rahul's row and stores it in the new location.<br>
Also, MyISAM must update all affected indexes, this is expensive.

### No transactional Support and Table locking
MyISAM does not support transactions<br>
MyISAM supports only table-level locking, not row-level locking<br>
This table-level locking significantly slows down concurrent write operations.

</details>


<details>
<summary> 
    <strong style="font-size: 20px;">InnoDB</strong> 
</summary>

It is a transactional engine for MySQL and MariaDB<br>
InnoDB is the default storage engine for MySQL, MariaDB.<br>
In this DB engine, underlying data structure is B+ Tree.

InnoDB always requires a primary key.<br>
If we don’t define one, InnoDB automatically creates a hidden sequential primary key.<br>
Primary key holds the row itself.<br>
Any other index created, is secondary index.<br>
Secondary index, points to the primary key and primary key hold the row.<br>
This means two lookups are required when using a secondary index.

> Too many indexes slow down writes.<br> Too few indexes slow down reads. <br>Know your query patterns.

### Transactional support and row-level locking
InnoDB is fully ACID compliant.<br>
InnoDB supports row-level locking, <br>
Transaction acquires exclusive lock,<br>only the specific row being modified is locked, not entire table.<br>


</details>


<details>
<summary> 
    <strong style="font-size: 20px;">XtraDB</strong> 
</summary>

XtraDB is a fork of InnoDB, <br> it started as an identical copy of InnoDB and was then extended with additional features.

</details>


<details>
<summary> 
    <strong style="font-size: 20px;">SQLite</strong> 
</summary>

SQLite is a lightweight and local database.<br>
It is not a client-server database,<br>
it runs locally(inside browsers, mobile apps), storing data directly on disk.<br>
SQLite uses a B-Tree as its default storage engine.

#### Contrast with MySQL
MySQL was designed to separate concerns, the database layer and the storage engine layer are independent.<br>
This is why MySQL can swap storage engines (e.g., InnoDB, MyISAM).<br>
SQLite was not built that way.

SQLite supports full ACID transactions.<br>
SQLite is serverless, there is no separate server process.<br>

iOS and Android both use SQLite as the default local database<br>
Data is stored directly in a single file on disk.<br>

No row level locking are there in SQLite,<br> as it was designed from the perspective of only one user accessing the database.<br>
Multi-user concurrent access is not the intended use case.<br>
If we need multiple users connecting simultaneously, we need a client-server DBMS such as Postgresql, MySQL, etc.

</details>

<details>
<summary> 
    <strong style="font-size: 20px;">LevelDB</strong> 
</summary>

LevelDB is a key-value storage engine.<br>
It is not a full featured RDBMS.<br>
LevelDB does not support transactions.<br>
It was designed like, keep it simple and fast.
#### Why LevelDB was built? B-Tree insert performance
Every insert into a B-tree can trigger a rebalance of the tree, which may take `O(logN)` in worst case.<br>
LevelDB achieves this in `O(1)` because there is no tree to balance.

Also, Random in-place updates on SSDs disk, decreases their lifespan.

### No Update, only insert
In LevelDB, an update is treated as a new insert, old value is not overwritten in place.<br>
This is LSM Tree model.<br>
This model is best suited for write-heavy workloads, not for applications that frequently insert and then delete data.<br>
Old versions of data are not immediately deleted.

When a data is inserted, it first goes into the RAM.<br>
What if the process crashes while data is still in the RAM?<br>
To address this, every write is also written to Write-Ahead-Log (WAL) on disk immediately.<br>
WAL can be used to recover lost data, if DB crash.


</details>

<details>
<summary> 
    <strong style="font-size: 20px;">RocksDB</strong> 
</summary>

RocksDB is built on top of LevelDB, developed by Facebook<br>

### One of the major feature added on top of LevelDB, by RocksDB.
RocksDB added full transactional support.<br>
This was a major milestone, a database that is:<br>
Fast on Inserts<br> No B Tree, yet fully transactional.

### MyRocks (MySQL)
A storage engine called MyRocks was built on top of RocksDB.<br>
It allows MySQL, MariaDB, and Percona to use RocksDB as their storage backend instead of InnoDB (which uses B-Trees).

### MongoRocks (MongoDB)
MongoDB integrated RocksDB as an optional storage engine.<br>
This gave MongoDB the benefits of LSM-Tree storage.

</details>

## Two Major Categories of Database Storage Engines
### B-Tree
B-Tree databases are optimized for both reads and writes in a balanced manner.<br>
Like Postgresql, MySQL, Oracle, etc.

### LSM Tree
LSM Trees are designed for high write performance.<br>
Instead of updating data in place (like B-Trees),<br>
it write data to memory first, then to disk in batches.<br>
Like Cassandra, RocksDB, MongoDB, etc.

## CouchDB - HTTP native Database
CouchDB exposes its database directly over the HTTP protocol<br>
We can query, insert, and manage data using HTTP methods (`GET`, `POST`, `PUT`, `DELETE`)

No need to build a REST API layer just to talk to a database<br>
The database IS the web server

## MySQL Storage Engine Architecture
MySQL’s architecture is pluggable<br>
different tables in the same database can use different engines.<br>
All available engines can be seen using, `SHOW ENGINES;`
```
CREATE TABLE emp(
    id int PRIMARY KEY,
) ENGINE=MyISAM;
```

PostgreSQL does not have a pluggable storage engine architecture like MySQL.<br>
PostgreSQL uses Heap storage.