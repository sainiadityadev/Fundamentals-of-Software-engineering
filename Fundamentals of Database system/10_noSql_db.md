# NoSQL Database
Every database has two layers:

The API Layer
We communicate with this to database as a developer.<br>
Like SQL(Postgresql, Mysql), Document API(MongoDB).

The Storage engine
How data is stored on disk.<br>
Data format(rows, documents), Page, Indexes, Write-Ahead-Log(WAL), etc.

Storage engine does not care whether we are storing rows, document or graph node.<br>
To it, Everything is bytes inside a page.

The storage engine internals are fundamentally similar in both SQL and NoSQL.
Real difference between SQL and NoSQL are

Data format
how data is organized and returned to application.
Relational DB organize data in form of Tables, rows, columns.
NoSQL DB have documents(BSON), graph, key value, etc.

The API layer
how application communicates with the database.
Relational DB uses SQL.
NoSQL DB uses custom API(get and set documents)

how MongoDB stores documents is fundamentally no different from how MySQL or PostgreSQL store rows.<br>
Eventually everything lives on disk

> The number one job of a developer is to minimize disk I/O.

## WiredTiger

MongoDB is a document-based NoSQL database.<br>
WiredTiger is storage engine used by MongoDB.<br>
Users submit data as JSON documents.

### Documents and Collection

| Relational database (SQL) | Document database (NoSQL) |
|---|---|
| Table | Collection |
| Row / Record | Document |
| Column | Field |

Collections are schema-less: documents within the same collection can have entirely different fields.

Users submit data as JSON documents.<br>
WiredTiger stores documents in BSON(Binary JSON) format.<br>
This allows much faster traversal compared to plain JSON.<br>
When returning data to the user, WiredTiger converts BSON back to JSON.

### Document level locking
WiredTiger introduces document level locking(similar to row-level locking).

### Compression
WiredTiger introduces document compression.<br>
JSON documents have highly repetitive field names, compression is very effective.<br>
Without compression data looks like,
```
{
  "firstName": "Aditya",
  "lastName": "Saini",
  "profession": "Developer"
},
{
  "firstName": "Karan",
  "lastName": "Kumar",
  "profession": "CA"
}
```
After compression,
```
{Aditya, Saini, Developer}
{Karan, Kumar, CA}
```
It has major effect on I/O,
If one uncompressed page holds 3 documents, <br>
a compressed page might hold 20 documents. <br>A single I/O now returns 20 documents instead of 3, massive improvement.

### Clustered collections
WiredTiger does not use Offset based storage,<br>
Instead it stores all data inside a B+ Tree, using the `_id` field.<br>
the `_id` field becomes the clustered index.<br>
Leaf page stores the BSON document data.<br>
All documents are physically ordered by `_id` in the leaf pages.<br>
Leaf pages linked together via linked list.<br>
**Cost: `O(logN)`**, single B+ Tree traversal.

#### Secondary index
Secondary indexes now must point to the `_id` value (since that’s where the data is).<br>
**Cost: `O(logN) + O(logN)`**<br>
If `_id` is large (e.g., a UUID or a long string),<br> every secondary index stores a copy of that large value as its pointer.<br> With many secondary indexes and millions of documents, index size explodes.

**This is exactly similar to MySQL's InnoDB.**

