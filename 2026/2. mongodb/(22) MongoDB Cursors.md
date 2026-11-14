# MongoDB Cursors: A Full Lesson

## 1. What is a cursor?

A **cursor** is a pointer to the result set of a query. When you run `find()` (or `aggregate()`), MongoDB doesn't send every matching document at once. It returns a cursor, and you pull documents from it in **batches**.

Why this matters:
- A query might match millions of documents, which wouldn't fit in memory.
- Cursors let the server and client stream results efficiently.
- You can start processing before all results have been transferred.

```javascript
const cursor = db.users.find({ age: { $gt: 25 } });
```

At this point, depending on the driver, the query may not even have executed yet. Many drivers run it lazily on first iteration.

---

## 2. Iterating a cursor

### In mongosh

In the shell, a bare `find()` automatically iterates the first **20 documents** and shows a prompt (`it`) to get more:

```javascript
db.users.find()
it   // next 20
```

If you assign it to a variable, it won't auto-print, so you iterate manually:

```javascript
const cursor = db.users.find();

while (cursor.hasNext()) {
  printjson(cursor.next());
}
```

### Common iteration methods

| Method | Behavior |
|---|---|
| `hasNext()` | `true` if more documents remain |
| `next()` | returns the next document |
| `forEach(fn)` | runs a function for each document |
| `map(fn)` | transforms each document, returns results |
| `toArray()` | loads **all** remaining documents into memory |
| `itcount()` | counts remaining docs by exhausting the cursor (shell) |
| `tryNext()` | returns next doc or `null` (doesn't block, useful for tailable cursors) |

```javascript
db.users.find().forEach(doc => print(doc.name));

const names = db.users.find().map(doc => doc.name);

const all = db.users.find().toArray(); // careful with big collections!
```

> ⚠️ `toArray()` loads everything into RAM. Avoid it on large result sets.

### In Node.js (official driver)

```javascript
const cursor = collection.find({ age: { $gt: 25 } });

// 1. for await (preferred)
for await (const doc of cursor) {
  console.log(doc);
}

// 2. hasNext / next
while (await cursor.hasNext()) {
  const doc = await cursor.next();
}

// 3. forEach
await cursor.forEach(doc => console.log(doc));

// 4. toArray
const docs = await cursor.toArray();

// 5. As a stream
cursor.stream().on('data', doc => console.log(doc));
```

---

## 3. Cursor modifiers (chainable methods)

Modifiers shape the query **before** the cursor starts returning documents. Once you start iterating, you can no longer apply them.

```javascript
db.products
  .find({ category: "books" }, { title: 1, price: 1, _id: 0 }) // projection
  .sort({ price: -1 })
  .skip(20)
  .limit(10);
```

| Modifier | Purpose |
|---|---|
| `sort()` | order results |
| `limit(n)` | max documents to return |
| `skip(n)` | skip first n documents |
| `project()` / projection arg | choose fields |
| `batchSize(n)` | documents per network batch |
| `collation()` | language-specific string comparison |
| `hint()` | force a specific index |
| `maxTimeMS()` | server-side time limit |
| `comment()` | tag the query for profiling/logs |
| `explain()` | show the query plan |

**Order of application is always:** sort → skip → limit, regardless of the order you write them in.

```javascript
// These are equivalent:
db.c.find().sort({a:1}).skip(5).limit(10)
db.c.find().limit(10).skip(5).sort({a:1})
```

---

## 4. How batching works internally

When a query runs:

1. The client sends a `find` command.
2. The server returns the **first batch** (by default up to **101 documents** or **16 MB**, whichever comes first) plus a **cursor id**.
3. When the client exhausts that batch, it sends a **`getMore`** command with the cursor id.
4. Subsequent batches are up to **16 MiB** each (or `batchSize` documents).
5. When no documents remain, the server returns cursor id `0`, meaning it's closed.

```javascript
db.users.find().batchSize(500)
```

Tuning `batchSize`:
- **Larger**: fewer round trips, more memory per batch.
- **Smaller**: lower memory, more round trips.
- `limit(n)` with small n: the server may return exactly n docs in one batch and close the cursor immediately.

---

## 5. Cursor lifecycle and timeouts

- A cursor lives on the **server** and consumes resources.
- By default, an **idle cursor is killed after 10 minutes** of inactivity.
- A cursor is also closed when exhausted, when the client closes it, or when its session ends.

If you try to use a dead cursor, you'll see errors like `CursorNotFound`.

### Closing cursors explicitly

```javascript
cursor.close();
```

In Node.js:

```javascript
await cursor.close();
```

Always close cursors you don't fully exhaust (for example, when you break out of a loop early). Most drivers do this for you with `for await`, but it's good to know.

### Disabling the timeout

```javascript
db.users.find().noCursorTimeout()
```

Use sparingly: if your client crashes, the cursor lingers on the server until the session times out. Prefer processing in smaller chunks or using sessions with `refreshSessions`.

---

## 6. Cursors in aggregation

`aggregate()` also returns a cursor:

```javascript
const cursor = db.orders.aggregate([
  { $match: { status: "shipped" } },
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }
], { cursor: { batchSize: 100 }, allowDiskUse: true });

cursor.forEach(printjson);
```

Notes:
- Each result document must be ≤ 16 MB (the BSON limit), but the total result can be larger since it streams.
- Use `allowDiskUse: true` for memory-heavy stages like `$sort` or `$group` (100 MB per-stage RAM limit otherwise, depending on version).
- `$out` / `$merge` stages write results to a collection instead of returning documents.

---

## 7. Pagination patterns

### Skip/limit (simple, but slow at depth)

```javascript
const page = 5, pageSize = 20;
db.posts.find().sort({ createdAt: -1 }).skip((page - 1) * pageSize).limit(pageSize);
```

Problem: `skip(n)` still makes the server walk past n entries. It gets slower as n grows.

### Range-based (keyset) pagination: preferred for large data

```javascript
// First page
db.posts.find().sort({ _id: 1 }).limit(20);

// Next page: use the last _id you saw
db.posts.find({ _id: { $gt: lastSeenId } }).sort({ _id: 1 }).limit(20);
```

This uses an index seek, so it stays fast no matter how deep you go. For non-unique sort fields, combine with a tiebreaker:

```javascript
db.posts.find({
  $or: [
    { createdAt: { $lt: lastDate } },
    { createdAt: lastDate, _id: { $lt: lastId } }
  ]
}).sort({ createdAt: -1, _id: -1 }).limit(20);
```

---

## 8. Tailable cursors

A **tailable cursor** stays open after reaching the end of a **capped collection**, like `tail -f` on a log file. New documents inserted later are returned.

```javascript
db.createCollection("logs", { capped: true, size: 1048576 });

const cursor = db.logs.find().tailable({ awaitData: true });

while (true) {
  if (cursor.hasNext()) printjson(cursor.next());
}
```

- `tailable()` keeps the cursor open at the end.
- `awaitData` makes the server wait briefly for new data instead of returning immediately.
- Only works on **capped collections**.
- The cursor dies if the document it's positioned on is overwritten, or if the query doesn't match any document initially.

For most real-time needs today, **Change Streams** are the better, more flexible alternative (they work on any collection in a replica set or sharded cluster):

```javascript
const changeStream = db.orders.watch();
changeStream.on('change', change => console.log(change));
```

---

## 9. Consistency: what if data changes during iteration?

Cursors on standard queries are **not snapshot-isolated** by default. If documents are inserted, updated, or deleted while you iterate:

- A document that **moves** (for example, because an update grows it or changes an indexed sort key) may be returned **twice** or **missed**.
- Newly inserted documents may or may not appear.

Mitigations:
- Sort by a field that's **immutable** and indexed, such as `_id`, so documents don't move within the ordering.
- Use **snapshot read concern** inside a transaction when you need a consistent view:

```javascript
const session = client.startSession();
session.startTransaction({ readConcern: { level: "snapshot" } });
const cursor = collection.find({}, { session });
// ... iterate ...
await session.commitTransaction();
```

Keep in mind that transactions have their own time limit (60 seconds by default).

---

## 10. Counting and inspecting

```javascript
cursor.count()                  // deprecated in drivers/shell
db.users.countDocuments({age: {$gt: 25}})      // accurate, uses filter
db.users.estimatedDocumentCount()              // fast, uses metadata, no filter
```

Inspect state (shell):

```javascript
cursor.isClosed()      // true if closed
cursor.isExhausted()   // true if closed and fully read
cursor.objsLeftInBatch()  // docs remaining in the current batch
```

Analyze performance:

```javascript
db.users.find({ age: 30 }).explain("executionStats")
```

Look for `IXSCAN` (good) vs. `COLLSCAN` (full scan), and compare `totalDocsExamined` with `nReturned`.

---

## 11. Server-side cursor management

```javascript
// See open cursors on the server
db.aggregate([{ $currentOp: { allUsers: true, idleCursors: true } }])

// Server metrics
db.serverStatus().metrics.cursor
// { timedOut, open: { total, noTimeout, pinned }, ... }

// Kill a cursor manually
db.runCommand({ killCursors: "users", cursors: [NumberLong("123456789")] })
```

A high `timedOut` count or many `open` cursors signals that clients aren't closing or draining cursors properly.

---

## 12. Best practices

1. **Don't use `toArray()` on large results.** Stream with `for await`, `forEach`, or streams.
2. **Use projections** to fetch only the fields you need.
3. **Index your sort and filter fields** so sorting doesn't happen in memory (in-memory sorts are limited to 100 MB per query).
4. **Prefer keyset pagination** over big `skip()` values.
5. **Close cursors** you abandon early.
6. **Avoid `noCursorTimeout`** unless you have a good reason and handle cleanup.
7. **Tune `batchSize`** for slow consumers (process long work per document, so use smaller batches to avoid timeout).
8. **Use `maxTimeMS`** to prevent runaway queries.
9. **Sort on a stable, unique key** when iterating over data that's being modified.
10. **Use Change Streams**, not tailable cursors, for new real-time features.

---

## 13. Common errors

| Error | Cause | Fix |
|---|---|---|
| `CursorNotFound` | Cursor timed out or was killed | Reduce processing time per batch, lower `batchSize`, re-query from last `_id` |
| `Sort exceeded memory limit` | In-memory sort over 100 MB | Add an index matching the sort, or use `allowDiskUse` |
| `Cursor is closed` / `MongoCursorExhaustedError` | Reusing an exhausted cursor | Create a new cursor (or `rewind()` in some drivers) |
| Duplicate documents seen | Documents moved during iteration | Sort by `_id`, or use snapshot reads |

---

## 14. Practice exercises

1. Insert 10,000 documents into a `items` collection. Use a cursor with `batchSize(100)` to compute the average of a `price` field **without** using `toArray()`.
2. Implement keyset pagination over `items` sorted by `price` descending with `_id` as the tiebreaker.
3. Create a capped collection `events`, open a tailable cursor in one shell, and insert documents from another.
4. Run `explain("executionStats")` on a sorted query before and after adding an index. Compare `totalDocsExamined` and whether a `SORT` stage appears.
5. Simulate a `CursorNotFound`: open a cursor, wait 11 minutes (or kill it with `killCursors`), then call `next()`.

---

## Summary

- A cursor is a **server-side pointer** that streams query results in **batches** via `find` and `getMore`.
- Iterate with `next()`, `forEach()`, `for await`, or streams; avoid loading everything with `toArray()`.
- Modifiers (`sort`, `skip`, `limit`, `project`, `batchSize`) must be applied **before** iteration, and are executed in the order sort → skip → limit.
- Cursors time out after **10 minutes idle**, and should be closed when abandoned.
- Use **keyset pagination** for scale, **tailable cursors/change streams** for real-time, and **snapshot reads** for consistency.