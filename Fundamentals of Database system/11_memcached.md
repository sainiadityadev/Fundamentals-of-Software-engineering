# Memcached architecture

Memcached is an in-memory key-value store, with no disk persistence.<br>
Its primary design goal: reduce the load on databases by caching frequently accessed data.<br>
No persistance, no complex data type.<br>
It was designed to keep things simple.

> If TTL is of 1 hour, the key may be removed earlier by LRU algorithm.<br> Memcached is transient memory (temporary storage where data can disappear, no disk persistence)<br>never assume that key will always be present even in its TTL window.

## Memory management
To avoid memory fragmentation, OS uses virtual memory.<br>
But assembling scattered physical memory fragments is expensive, it needs multiple I/Os.

Instead of asking the OS for memory every time a new item arrives,<br>
Memcached reserves memory in advance and manages that memory itself.

Memcached divides its allocated memory into fixed-size blocks called page.<br>
Each page is divided into multiple equal size chunks.

Not all items have the same size.<br>
Memcached uses Slab class for this, each page belongs to a slab class.

Let's say we have a 1 MB page belonging to Slab Class 1, where each chunk is 72 bytes.

## LRU eviction
Memory is finite. Even with TTL, memory eventually fills up.<br>
Here two design exists:<br>
- **No Eviction**: Block new inserts, client must free items.<br>
- **LRU Eviction**: remove old, unused items automatically.

Memcached chose option 2.<br>
#### How LRU works
Memcached maintains a separate doubly linked list for each slab class to track how recently its items are used.<br>
Whenever an item is read or updated, Memcached moves it to the head of the list (most recently used).<br>
When memory becomes full, Memcached evicts the item at the tail.

## Reads and Write
Memcached uses a hash table to locate where an item lives in memory.<br>

#### Hash Collisions
To prevent collisions,<br>
Each index in the hash table points not directly to a single item, but to a linked list (chain) of items.

## Threading
Memcached is a multi-threaded application.<br>
One listener thread runs an infinite loop accepting incoming TCP connections.<br>
Memcached assigns each connection to a worker thread.