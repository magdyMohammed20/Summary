(1) collections
-----------------
==> like table in relational database which can store related data 
    stores data as json like objects which referred to as documents

(2) create collections
-------------------------
==> use collections_db : use this for create and select new database
==> db.users.insertOne({ name: 'Magdy'}) : insert to collection for create it and mongo will automatic create unique id for inserted data

(3) create empty collection
------------------------------
==> db.createCollection('collection_name')

(4) show collection of current selected db
-------------------------------------------------
==> show collections

(5) show collection data (show all documents)
--------------------------
==> db.users.find()

(6) numbers of documents that inside collection
-------------------------
==> db.users.countDocuments()

(7) capped collection (fixed size collection)
---------------------
==> db.createCollection("logs", {
        capped: true,
        size: 1048576,   // max size in bytes (required when capped)
        max: 5000,        // optional: max number of documents
    })

(8) delete collection
----------------------
==> db.logs.drop()

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(9) Implicit vs Explicit Creation
----------------------------------
| Method | When | Notes |
|---|---|---|
| Implicit (`insertOne/insertMany`) | Quick prototyping | Easiest way; MongoDB creates collection automatically |
| Explicit (`createCollection`) | When you need options | Needed for capped collections, schema validation, collation, or specific settings |

(10) Capped Collections - Use Cases & Limitations
---------------------------------------------------
==> Use Cases:
    • Application logs
    • Audit trails
    • Message queues
    • Recent activity feeds

==> Limitations:
    • Cannot freely delete single documents (or it's inefficient)
    • Cannot shard capped collections
    • Documents are removed automatically when size/max reached (oldest first - FIFO)
    • Updates that increase document size may fail

(11) Collection Naming Rules
-----------------------------
==> Must start with a letter or underscore
==> Cannot contain `$` (reserved)
==> Cannot contain null character
==> Max length varies, but keep short and readable
==> Avoid names starting with `system.` (reserved for MongoDB)
==> Case-sensitive (`Users` != `users`)
==> In some OS/filesystems, be cautious with special chars

(12) countDocuments() vs estimatedDocumentCount()
--------------------------------------------------
| Method | Accuracy | Speed | Notes |
|---|---|---|---|
| `countDocuments(filter)` | Exact count based on query/filter | Slower for large collections | Respects query conditions, scans/indexes as needed |
| `estimatedDocumentCount()` | Approximate total count | Much faster | Uses collection metadata, ignores filters, best for total counts |
