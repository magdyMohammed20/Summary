(1) multikey index
--------------------
==> an index on a field that holds an ARRAY
==> mongo creates one index entry for EACH element of the array, all pointing to the same document
==> it is created automatically: there is no special syntax or option
==> db.products.createIndex({ tags: 1 })
==> mongo detects the array and marks the index as multikey by itself

(2) example
-------------
db.products.insertOne({ name: "laptop", tags: ["tech", "work", "sale"] })
db.products.createIndex({ tags: 1 })

==> index entries: "tech" -> laptop, "work" -> laptop, "sale" -> laptop
==> db.products.find({ tags: "tech" })                    // uses the index (IXSCAN)
==> db.products.find({ tags: { $in: ["tech", "work"] } }) // uses the index
==> db.products.find({ tags: { $all: ["tech", "sale"] } }) // uses the index

(3) array of embedded documents
---------------------------------
db.orders.insertOne({
  customer: "ali",
  items: [ { sku: "A1", qty: 2 }, { sku: "B7", qty: 1 } ]
})

==> db.orders.createIndex({ "items.sku": 1 })   // use dot notation (multikey)
==> db.orders.find({ "items.sku": "A1" })

(4) $elemMatch (match on the SAME array element)
---------------------------------------------------
==> db.orders.find({ "items.sku": "A1", "items.qty": { $gt: 1 } })
    // can match sku from one element and qty from another element
==> db.orders.find({ items: { $elemMatch: { sku: "A1", qty: { $gt: 1 } } } })
    // both conditions must be true in the SAME element
==> use $elemMatch when conditions must apply to one element
==> with a compound index { "items.sku": 1, "items.qty": 1 } it also gives tighter index bounds

(5) compound multikey index
-----------------------------
==> db.users.createIndex({ tags: 1, age: 1 })   // allowed: only ONE field is an array
==> RULE: in a compound index, at most ONE indexed field can be an array in the same document
==> db.users.insertOne({ tags: ["a", "b"], scores: [1, 2] })
    with index { tags: 1, scores: 1 } -> error: cannot index parallel arrays
==> the check is on each document: it happens when you insert/update a document where 2 indexed fields are both arrays
==> if the collection already has such a document, createIndex fails

(6) unique multikey index
---------------------------
==> db.users.createIndex({ emails: 1 }, { unique: true })
==> uniqueness is checked across DIFFERENT documents, not inside the same document
==> two documents cannot share the same array value
==> one document can repeat a value inside its own array

(7) verify
------------
==> db.products.explain("executionStats").find({ tags: "tech" })
==> check: stage IXSCAN, and isMultiKey: true
==> multiKeyPaths shows which field is the array, e.g. { tags: ["tags"] }
==> db.products.getIndexes() does NOT show that it is multikey, use explain

(8) cost (very important)
---------------------------
==> an array with 100 elements = 100 index entries for ONE document
==> the index gets much bigger than a normal index (more disk and RAM)
==> every insert / update / delete of the document updates all those entries (slower writes)
==> updating the array (push / pull) updates the related entries in the index
==> very large arrays are a bad idea: they hurt the index and the document size (16MB limit)

(9) limitations
-----------------
==> a compound index cannot have 2 array fields (parallel arrays)
==> a hashed index cannot be multikey
==> the shard key cannot be a multikey index
==> covered queries do not work on the array field itself (mongo still needs to read the documents)
==> $size cannot use an index for the size of the array
    (store the length in a separate field and index it if you need that query)
==> the index stores each element, so the order and the number of repeats inside the array are not tracked

(10) when to use it
---------------------
USE it when:
==> you search for documents by a value inside an array: tags, categories, roles, skills
==> arrays are small or medium and queries on them are frequent

AVOID it when:
==> the array is huge (thousands of elements) or changes very often
==> you never query by the array values

(11) alternative design
-------------------------
==> if the array grows without limit (comments, logs, events), use a separate collection with a reference
    db.comments.createIndex({ postId: 1 })
==> same as a one-to-many relation in SQL: a child table with a foreign key and an index on it

(12) drop it
--------------
==> db.products.dropIndex({ tags: 1 })
==> or by name: db.products.dropIndex("tags_1")