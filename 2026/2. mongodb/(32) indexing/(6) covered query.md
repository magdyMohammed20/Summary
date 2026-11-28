(1) covered query
-------------------
==> a query that mongo answers using ONLY the index, without reading the documents from the collection
==> it is the fastest type of query because it skips the FETCH step (no disk reads for documents)
==> the index already contains the values, so mongo returns them directly from the index

(2) conditions (all must be true)
-----------------------------------
==> all fields in the query filter are in the same index
==> all fields in the projection (returned fields) are in the same index
==> _id must be excluded (_id: 0) unless _id is part of the index
==> none of the indexed fields in the query or projection is an array (multikey index)

(3) example
-------------
db.users.createIndex({ country: 1, age: 1 })

// covered
db.users.find({ country: "UK", age: 30 }, { country: 1, age: 1, _id: 0 })

==> filter fields (country, age) are in the index
==> returned fields (country, age) are in the index
==> _id: 0 so mongo does not need to read _id from the document

(4) examples that are NOT covered
-----------------------------------
// 1. forgot _id: 0 (the index does not contain _id)
db.users.find({ country: "UK" }, { country: 1, age: 1 })

// 2. returns a field that is not in the index
db.users.find({ country: "UK" }, { country: 1, name: 1, _id: 0 })

// 3. no projection (returns the whole document, so mongo must fetch it)
db.users.find({ country: "UK", age: 30 })

// 4. filter on a field that is not in the index
db.users.find({ country: "UK", city: "London" }, { country: 1, _id: 0 })

(5) verify with explain
-------------------------
==> db.users.explain("executionStats").find({ country: "UK", age: 30 }, { country: 1, age: 1, _id: 0 })
==> covered query shows:
    - totalDocsExamined: 0                  // no documents were read
    - totalKeysExamined = nReturned         // only index keys were read
    - winningPlan: PROJECTION_COVERED -> IXSCAN, and there is NO FETCH stage
==> not covered query shows:
    - FETCH -> IXSCAN
    - totalDocsExamined > 0

(6) comparison
----------------
                      normal indexed query        covered query
stages                IXSCAN -> FETCH             IXSCAN only
reads documents       yes                         no
totalDocsExamined     > 0                         0
speed                 fast                        fastest

(7) covered query with _id
----------------------------
==> if you need _id in the result, add it to the index:
    db.users.createIndex({ _id: 1, country: 1 })
==> or just accept the FETCH step and keep the query as a normal indexed query

(8) covered query with sort
-----------------------------
==> sort fields can use the index order too
==> db.users.find({ country: "UK" }, { country: 1, age: 1, _id: 0 }).sort({ age: 1 })
==> with index { country: 1, age: 1 } this is covered and also needs no in-memory sort

(9) limitations
-----------------
==> arrays: if an indexed field is an array (multikey index), the query cannot be covered on that field
==> sharded collections: the shard key must be in the index
==> always check with explain, do not assume

(10) trade-offs
-----------------
==> to cover more queries you put more fields in the index, so the index gets bigger
==> bigger index = more disk and RAM, slower writes
==> don't design every index for covering, use it for hot queries that run very often with a small set of fields
==> example: list pages that return only (country, age) or autocomplete / lookup queries

(11) rules of thumb
---------------------
==> start from your real query: filter fields + sort fields + returned fields
==> put the filter and sort fields first (ESR rule), then the returned fields at the end of the index
==> always use projection to return only the fields you need (this is also needed for covering)
==> verify with explain: totalDocsExamined must be 0