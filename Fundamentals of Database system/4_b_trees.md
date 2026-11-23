# B Trees and B+ Trees
## B Trees
Each node in B Tree is a Page.<br>
A page contains many elements(`key` and `value` pairs)<br>
`key` is the indexed column value ,and `value` is the data pointer, it points to the row(or it is the row itself).<br>
B-trees are a type of M way trees.

### Limitation of B-Tree
In a B-Tree, every node (internal or leaf) stores both the key and its associated value.<br>
When a Page is read, all keys and values are loaded in memory.<br>
But only Keys are required to traverse, value is not needed.

When an index is created on a `String` field(like UUID)<br>
Those `String` values are stored in every node of B-Tree, hence less elements fits per page.<br>
We need more pages, which means more disk I/O. Therefore slower queries.

## B+ Trees
B+ Trees designed to eliminate the limitations of B-Trees.<br>
B+ Tree is exactly like a B-Tree, but with one structural difference:<br>
Internal nodes (including the root) store only keys.<br>
Leaf nodes store both keys and their associated values.

In B-Trees, each node stores both Keys and values(data pointers), which makes a node heavier.<br>
In B+ Trees, internal nodes are slim, they only hold keys and child pointers.<br>
Since internal nodes are smaller, more keys can fit into a single page (node).<br>
That means, more keys can be fetched in a single I/O.

### Leaf Nodes
All values (data records or pointers to data records) are stored in the leaf nodes.<br>
Leaf nodes are linked together in a doubly or singly linked list.<br>
Once a key is found in leaf node, we can traverse forward (or backward) through the linked list to find all adjacent keys in sorted order.<br>
> **This makes range queries in B+ Trees, extremely efficient.**

### Page size capacity
The number of elements that fit in one page depends on the data type of the indexed column.<br>
If data type is small integer, like an integer id(`4 bytes`), that means key is just `4 bytes` a lot of elements can be stored inside one page.<br>
But if data type is UUID or variable length String, key is large, then very few elements can be stored inside a page.<br>
That's why it is recommended, Never index a `BLOB` field — it defeats the purpose of the index entirely.

### B+ Trees in MongoDB (WiredTiger)
MongoDB uses B+ trees internally through its storage engine called WiredTiger.<br>
WiredTiger also supports a variant called the Log-Structured Merge Tree (LSM Tree), which does not use leaf pointers.<br>
Why?<br>
Because range queries are not primary use case in MongoDB.

<img src="images/bplustree.png" width="90%">

### Multilevel indexing
B-tree/B+ tree database index is a form of multilevel indexing.<br>
instead of searching a large index directly, use a smaller index to locate the relevant part of it<br>
Root node, tells about location of internal pages.<br>
internal pages further tells the location of leaf pages.<br>

## Indexing Design: Postgresql vs MySQL(InnoDB)

All the indexes in Postgresql(Primary index, secondary index) are non-clustered by default.<br>
The leaf nodes of B+ tree, stores a pointer to the Heap, where actual row is stored.

Primary index in MySQL is clustered and Secondary index are non-clustered.<br>
The leaf nodes of B+ tree formed by primary index, stores the row itself, no heap.<br>
The leaf nodes of B+ tree formed by secondary index, stores a pointer to the primary key index.

say we have a table `users` with `id, name, email, country, salary` with primary index on `id` and secondary index on `email`<br>

#### Query 1 : `SELECT * FROM users WHERE id = 34`
**MySQL InnoDB approach** : search the primary key `id` in B+ tree and gets the complete row.<br>
**Postgresql approach** : search the primary key `id` in B+ tree, get the pointer to heap and then fetch the complete row from Heap. 

#### Query 2 : `SELECT * FROM users WHERE email = adi@gmail.com`
**MySQL InnoDB approach** : search for `email` in B+ tree formed by indexed `email` column, <br>gets the primary key `id` correspond to `email`.<br>
now search for `id` in B+ tree by indexed `id` column, and gets the complete row.<br>
MySQL search the secondary index `email` to get the primary index `id`, and then does a second look up to find the row.<br>
**Postgresql approach** : search the `email` in B+ tree by indexed `email` column, gets the pointer to heap, fetches the complete row.