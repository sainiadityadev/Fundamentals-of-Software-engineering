# Redis architecture
Redis is an in-memory key value store that functions simultaneously as:<br>
cache<br>
database(with optional persistance)<br>
a message broker(via pub/sub)

Relational Database, there must be a structure of table or schema before inserting data.<br>
Non-relational database, offers flexibility where we can store data with a rigid schema.<br>
Key-value model, offers maximum flexibility, the value can be anything.

## Single threaded architecture
Redis is fundamentally a single-threaded system for processing user commands.<br>
That's why, no race conditions, no complex locking mechanisms.<br>

Scaling is achieved via clustering and replication (multiple Redis instances), not by adding threads.

Redis does use a small number of background threads for:<br>
- Writing to disk (persistence)
- Expiring keys (background key expiry checking)

## Optional Durability
By default, Redis is in-memory only, if the server restarts, all data is lost.<br>
To address this, Redis added optional persistence to disk.<br>
Two persistence mechanisms are provided:

#### Journaling (AOF - Append Only File)
Every individual operation(key inserted, key deleted, key updated, etc) is logged to disk.<br>
This log allows the database to reconstruct its state after a restart.<br>
A background thread performs the disk writes asynchronously.

#### Snapshotting (RDB - Redis Database File)
Redis periodically takes a full snapshot of the in-memory data and writes it to disk in a binary format.<br>
Performed by a background thread.

## Transport protocol
Redis communicates over raw TCP.<br>
Redis follows a request-response model (similar to HTTP): the client sends a command, the server send response in RESP format.

#### RESP (Redis Serialization Protocol)
Redis give response in its own message format, RESP<br>
It is a binary serialization protocol.<br>
Redis driver speaks RESP protocol for the application.

## Publish Subscribe Model
Redis supports a Pub/Sub messaging model, similar to Kafka but simpler.<br>
Topics are called **Channel** in Redis.<br>

A client subscribes to a channel.<br>
Redis Pub/Sub uses a push model (server pushes data to subscribers).

## Replication and Clustering
Redis support master-replica pattern.<br>
One master node handles all writes<br>
All replica nodes replicate data from the master node.<br>
Data replication across replicas is eventually consistent.