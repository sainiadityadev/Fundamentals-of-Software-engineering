## Database Partitioning

A table grows to millions or hundreds of millions of rows.<br>
Even with an index, larger tables mean larger indexes.<br>
Eventually, the database performs a full index scan, which is slow.

>"The quickest way to query a table with a billion rows is to avoid querying a table with a billion rows.” <br>Partitioning is the mechanism that makes this possible. <br>The database avoids scanning large amounts of irrelevant data.

Partitioning breaks a large table, into smaller pieces(Partitions), within the same database.<br>
Each partition holds a subset of the data<br>
So that a query only works with relevant data rather than entire table.

Partitioning reduces the number of rows the database needs to work with.<br>
If an index also exists on the partition, it finds the exact row within that narrowed set.

### Horizontal or Row partitioning
Split the table by rows within same database.<br>
Customers with IDs 1–1000 → Partition 1<br>
Customers with IDs 1001–2000 → Partition 2<br>

#### Range partitioning
Data is partitioned based on a range of values in a column.<br>
Customers with IDs 1–1000 → Partition 1<br>
Customers with IDs 1001–2000 → Partition 2<br>

```
CREATE TABLE customers(
    ...
    val INTEGER NOT NULL;
) PARTITION BY RANGE (val);

CREATE TABLE customers00_1000 PARTITION OF customers FOR VALUES FROM (0) TO (1000);
CREATE TABLE customers1000_2000 PARTITION OF customers FOR VALUES FROM (1000) TO (2000);
```

#### List partitioning
Data is partitioned based on specific values in a column, not a range.<br>
All customers from California → Partition 1<br>
All customers from India → Partition 2

```
CREATE TABLE customers(
    ...
    region TEXT NOT NULL;
) PARTITION BY LIST (region);

CREATE TABLE customers_north PARTITION OF customers FOR VALUES IN ('DELHI', 'UTTARAKHAND');
CREATE TABLE customers_south PARTITION OF customers FOR VALUES IN ('CHENNAI', 'BENGALURU');
```

#### Hash partitioning
A hash function is applied to a column value, and the resulting hash determines which partition the row belongs to.<br>
Apache Cassandra uses hash partitioning extensively to distribute data across nodes in a cluster.<br>

```
CREATE TABLE customers(
    ...
    user_id BIGINT NOT NULL;
) PARTITION BY HASH (user_id);

CREATE TABLE customers_p0 PARTITION OF customers FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE customers_p1 PARTITION OF customers FOR VALUES WITH (MODULUS 3, REMAINDER 1);
CREATE TABLE customers_p2 PARTITION OF customers FOR VALUES WITH (MODULUS 2, REMAINDER 2);
CREATE TABLE customers_p3 PARTITION OF customers FOR VALUES WITH (MODULUS 1, REMAINDER 3);

```

Schema change in Parent/Master table is propagate automatically to child tables.

#### Partition pruning
Partition Pruning is a query optimization technique where PostgreSQL automatically excludes irrelevant partitions from a query’s execution plan based on the `WHERE` clause.<br>
Always ensure `enable_partition_pruning = ON` in PostgreSQL.<br>
Otherwise partition has NO benefit at all.

### Vertical partitioning
Split the table by columns.<br>
main table retains the frequently accessed, compact columns.<br>
Rarely accessed columns (like BLOB) is moved into a separate table or table space.

Main table is compact and fast on the primary SSD, and the BLOB table is accessed only when needed.<br>
It increases query speed and IO performance.

Postgresql has No syntax or configuration for Vertical partitioning.<br>
Developer must design it.

### Pros of Partition
#### Improved query performance
working with smaller partitions is faster than working with massive table.<br>
Performance is visible when system is memory bound or I/O bound.
#### Rarely accessed data is archived

### Cons of partition
#### Update that moves row across partitions are slow
In a regular (non-partitioned) table, updating a row is simple: locate the row, modify it in place.<br>
In a partitioned table, if an update changes the partition key value of a row, <br> the row must physically move from one partition to another.

#### Queries May Accidentally Scan All Partitions
Partitioning only helps performance if the query includes a `WHERE` clause that the database can use to identify the target partition, <br> this is called partition pruning.<br>
If a query does not filter by the partition key (or uses a condition like `id > 1` that matches everything), <br>the database must scan all partitions.

## Database Sharding
Partitioning breaks a large table, into smaller pieces(Partitions),<br>
Sharding takes the concept of partitioning further,<br> by distributing partitions across multiple independent database machines(**Shards**).<br>
Unlike horizontal partitioning, the table name stays the same, what changes is the DB server holding the data.

Shard Key(or partition key) is the column used to decide which shard a particular row belongs to.

When data is distributed across multiple database shards,<br> the system needs a reliable, repeatable way to answer:<br>
“Given this input, which database node should I query?”<br>
the same input might be sent to different nodes on different requests, causing data inconsistency.<br>
Consistent hashing solves this by ensuring the same input always maps to the same node.

#### Consistent Hashing
A technique that takes an input and maps it to a specific database node (shard).

### Pros of Sharding
#### Scalability
harding provides horizontal scalability,<br> instead of one machine bearing all the load, the load is distributed across multiple machines.<br>
#### Security control
Different shards can be made accessible to different clients<br>
Example: VIP customers can be stored in a dedicated shard with restricted access,<br> while regular customers reside in other shards.

### Cons of Sharding
#### Cross-Shard Transactions are Nearly Impossible
If we need to insert into two tables that live on two different shards<br> and want it to be a single atomic operation, this is extremely difficult.<br>
Sharding breaks ACID atomicity across shards.<br>
We deal with two separate database transactions on two separate systems.

#### Schema changes are risky
If we need to alter the schema, we must apply the change across all shards.

#### Join across shards are difficult

#### Query on non-shard key is very expensive
A customer table is sharded by customer ID across two shards.<br>
we want to search by customer name.<br>
Since name is not the sharding key, we must query both shards regardless — expensive and slow.<br>

**Sharding is a complex architecture to design**<br>
Consider other optimizations like partitioning, caching, read-write replica before sharding.