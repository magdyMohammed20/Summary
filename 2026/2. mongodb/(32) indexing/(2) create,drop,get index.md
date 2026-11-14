(1) explaining 
-----------------
==> run ( db.users.explain().find({country:"UK"}) ) or ( db.users.find({country:"UK"}).explain() )
==> will get info about the executed query (Like: stage which is the COLLSCAN Or IXSCAN) and others

(2) create index
------------------
==> db.users.createIndex({ country: 1 }) // country can be 1 as ASC or -1 as DESC
==> (db.users.explain("executionStats").find({ country: 1 }) ) // explain execution stats

(3) get all indexes list
-------------------------
==> db.users.getIndexes() // will get all fields that we made indexes for it

(4) drop an index
------------------
==> db.users.dropIndex({ country: 1 }) // value of index here must be like the value of creation the index in 'createIndex'

(5) after create the index for specific field can use (db.users.explain().find({country:"UK"})) again for check the stage which must be 'IXSCAN' and other info too

(6) when to use indexes (comparison)
--------------------------------------

USE an index when:
==> the collection is read-heavy (many find operations, few writes)
==> the collection is large (thousands to millions of documents)
==> the field is used often in find filters, sort, or $lookup
==> the field has high selectivity (many distinct values) like: email - username
==> the query returns only a small part of the collection

AVOID an index when:
==> the collection is write-heavy (logs - events)
==> the collection is small (collection scan is already fast)
==> the field is rarely or never queried
==> the field has low selectivity (few distinct values) like: gender - isActive
==> the query returns most of the collection (index gives no benefit)

cost of an index:
==> faster reads
==> slower inserts and deletes (all indexes must be updated)
==> updating an indexed field also updates its index
==> extra disk space and RAM usage

rules of thumb:
==> index the fields you filter and sort on frequently
==> don't index every field (each index slows writes and uses storage)
==> prefer high selectivity fields (email is better than gender)
==> always verify with db.users.explain("executionStats").find({...}) instead of guessing
==> review indexes from time to time and drop the unused ones

