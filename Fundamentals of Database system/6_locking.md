All databases support multiple concurrent transactions.<br>

## Pessimistic Concurrency control
Pessimistic concurrency control assumes that conflicts will happen,<br>
so it prevents them by acquiring locks before any potential conflict occurs.

### Exclusive Lock(Write Lock)
Exclusive lock is hold by a transaction when it wants to modify(`UPDATE`, `INSERT`, or `DELETE`) an item.<br>
Ensuring that other transactions do not read an intermediate (dirty) value.<br>
While an exclusive lock is held, no other transaction can read or write that item.<br>
Only one transaction can hold exclusive lock at a time.<br>

### Shared Lock(Read Lock)
A Shared Lock is hold by a transaction when it wants to read(`SELECT`) a data item. <br>
Ensuring that no other transaction can modify it during the read.<br>
While a shared lock is held on an item, no exclusive lock can be acquired on that item.<br>
Multiple transactions can hold shared lock at a time.

### Pros of Locking
Prevent dirty reads and provides data consistency.

### Cons of Locking
**Reduced concurrency**: Locks can cause transactions to wait or fail, reducing number of operations that can happen concurrently.

### How Different Databases Handle Lock Management
Every lock requires memory or disk space to be stored.<br>

SQL Server stores lock metadata in memory (RAM).<br>
Problem: Tracking millions of row-level locks quickly exhausts memory.<br>
Solution: Lock Escalation<br>
When SQL Server detects that a transaction is locking too many rows,<br>
it automatically escalates from many row-level locks to a single table-level lock.

PostgreSQL stores lock information directly on disk, within row's storage.<br>
It is memory efficient, but needs more I/O.

## Optimistic Concurrency Control
Optimistic concurrency control assumes that conflicts are rare, <br>
it allows transactions to proceed without locking. <br>
Conflict detection happens only at commit time.

Transaction reads a row and makes changes without acquiring any lock.<br>
At commit time, the database checks: “Has this row been modified by another transaction since I read it?”<br>
If no conflict → commit succeeds.<br>
If conflict detected → the transaction is rolled back and must be retried by the client.

**The client application is responsible for catching the conflict error and retrying the transaction.**

WiredTiger uses optimistic concurrency control by default.

## Deadlock
A situation where two or more processes are waiting for other to release the lock.<br>
A deadlock requires a circular dependency, Transaction A waits on B, and B waits on A at the same time.<br>
PostgreSQL automatically detects the deadlock (typically within about 1 second).<br>
Once detected, the transaction that entered the deadlock first is allowed to continue and succeed.<br>
it rolls back the transaction that entered the deadlock last.

## Two Phase Locking(2PL)
Its a concurrency control protocol in databases that regulates how transactions acquire and release locks.<br>
Phase 1 -> Growing Phase -> Transaction only acquire locks, no release.<br>
Phase 2 -> Releasing Phase -> Transaction only release locks, no new acquire.<br>

### Double Booking OR Race condition problem
In a high-traffic system, many requests can arrive within the same millisecond.<br>
two users simultaneously try to reserve the same resource(e.g., a Seat) and both succeed.<br>
Why it happens?<br>
A naive implementation that only checks availability before booking is not safe under concurrency.<br>
Without proper locking, concurrent transactions can interfere with each other.
```
Transaction T1 (User: Aditya)       Transaction T2 (User: Karan)
─────────────────────────────        ─────────────────────────────
SELECT * FROM seats WHERE id=13      SELECT * FROM seats WHERE id=13
→ Result: seat is available          → Result: seat is available

UPDATE seats SET is_booked=1,        UPDATE seats SET is_booked=1,
  name='Aditya' WHERE id=13           name='Karan' WHERE id=13

COMMIT                               COMMIT
```
Under `READ COMMITTED` isolation level<br>
a plain `SELECT` takes no lock and only sees committed data.<br>
So every request whose `SELECT` runs before the first transaction commits sees `is_booked = 0`, they run in parallel<br>
If all 100 arrive within the same few milliseconds, all of them sees `is_booked = 0`, that seat is available.<br>
For `UPDATE` database implicitly acquires an exclusive lock on row, they don't run in parallel.<br>
Request 1 updates row 13 and holds the row lock until it commits.<br>
Other requests waits for the lock to release.<br>
After request 1 commits, request 2 proceeds. DB re-checks the `UPDATE` own `WHERE` clause against the new row version. <br>
That clause is only `WHERE id = 13`, which still matches, so it runs and overwrites `name`.

#### Solution: Fix the `UPDATE` query itself
```
UPDATE seats SET is_booked=1, name = 'Aditya' WHERE id = 13 AND is_booked = 0;
```
If 1 row updated → booking succeeded.
If 0 rows updated → seat was already taken.

#### Solution: `SELECT FOR UPDATE`
`SELECT FOR UPDATE` is a SQL statement that put exclusive lock on the row before reading or modifying it.
```
SELECT * FROM seats where id = 13 FOR UPDATE;
```
It can be used to prevent double booking problem.