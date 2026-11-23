# Database Cursors

## The problem: Working with large result sets
Querying a large table, say `emp_records`, containing million of rows is expensive, even with filters.
```
SELECT * FROM emp_records WHERE salary BETWEEN 90000 AND 100000;
```
Even with this filter, the result set could still be ~1 million rows.<br>
Result set is collection of rows returned by DB after query execution.

#### What the Database Does Behind the Scenes
Builds an execution plan (decides which indexes to use)<br>
Fetches the matching rows and compiles the result set<br>
Transmits results over the network (via TCP / database protocol) to the client machine<br>
**The client must wait for all results and have enough memory to store them**<br>

#### Why this is a problem
Network transmission is heavy<br>
It consumes a lot of memory on client side.

## Cursor

A cursor is a database object that allows you to execute a query and retrieve results incrementally<br> (row by row or in small batches), rather than all at once.

**Cursor must be used within a transaction**
```
BEGIN;

DECLARE c CURSOR FOR
  SELECT * FROM emp_records WHERE salary BETWEEN 90000 AND 100000;

FETCH c;        -- fetches the first row
FETCH c;        -- fetches the second row
FETCH LAST c;   -- fetches the last row (it is expensive, as DB must scan all rows)
```
When a cursor is `DECLARE` the query is not executed yet, database only creates a query plan.<br>
Actual work happens when we `FETCH`.<br>
We can `FETCH` in batches also, `FETCH 100 FROM c;`<br>
The executor maintains its execution state so that the next `FETCH` can continue from where the previous one stopped.

### Client side cursor
A cursor where the entire result set of a query is fetched from the database<br> and delivered to the client in one go, over the network.<br>
This may cause high memory usage and network consumption.<br>
But once data is on memory, fetching any row is much faster.

### Server side cursor
A cursor that is created on the database server itself, not on the client.<br>
The query is executed on the server, but the results are not immediately sent to the client.<br>
Lazy fetching — results are pulled from the server on demand.<br>
Lower initial cost, but requires round trips for each batch fetch.

The only difference in code between a client-side and server-side cursor is giving the cursor a name.<br>
Once a name is provided, the database treats it as a server-side cursor.


### Advantages of using Cursors
#### Memory saving
Instead of loading all rows in memory of the server, where backend application is running, we can put them in small batches.<br>
Fetch 100 rows → process them → discard from memory → fetch next 100.

> If asked, How would you sort 1 billion row array?<br> Ask followup question, Where is this data stored?<br> If it's in a Database, sort it while pulling via cursor is better than load everything into memory first.

#### Pagination
cursor-based pagination can be used.

#### Cancellability
Cursor can be cancel at any time.<br>
We planned to pull 1 million rows but only needed 100,000 → cancel the cursor, rollback, and move on.

#### Use in Stored procedures
Cursors can be used inside `PL/pgSQL`.

### Disadvantages of using Cursors
#### Statefulness
A cursor is stateful: it lives on the database server and is tied to a specific transaction and TCP connection.<br>
It consumes memory.

#### Cursor leaking
If a client opens a server-side cursor and never closes it (a resource leak), <br>the server accumulates open cursors.<br>
With thousands of clients doing this simultaneously, the database can overflow and become endangered.

#### Long running transaction(server side cursor)
cursor must live inside a transaction, iterating through a large cursor means the transaction stays open for a long time.<br>
Long running transaction might disrupt Database operations like all the DDL operations(`ALTER TABLE`) are blocked.

#### No Sharing
cursors cannot be shared, Other processes or servers have no access to another process’s cursor.<br>