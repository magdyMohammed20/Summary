(1) the idea
--------------
==> by default aggregate() only RETURNS the result to the client
==> two stages can WRITE the result into a collection instead: $out and $merge
==> use cases: reports, summary collections, materialized views, copies, data migration, scheduled jobs
==> the source collection is not changed (unless you write back to it on purpose)
==> both must be the LAST stage of the pipeline
==> the aggregate call itself returns an empty result, read the data with find() on the target collection

(2) sample data (training users)
----------------------------------
==> cities and counts of all 18 users: cairo 6, qalubia 4, giza 3, alexandria 3, mansoura 2
==> average age: cairo 26, qalubia 23.25, giza 31.33, alexandria 28.33, mansoura 22
==> your own users (like megoLast in qalubia) change these numbers

(3) $out (replace the whole collection)
-----------------------------------------
db.users.aggregate([
  { $group: { _id: "$city", total: { $sum: 1 }, avgAge: { $avg: "$age" } } },
  { $out: "cityStats" }
])

db.cityStats.find().sort({ total: -1, _id: 1 })

==> creates the collection cityStats if it does not exist
==> if it exists, it is REPLACED completely by the new result
==> the replace is atomic: until the pipeline finishes, readers still see the old data
==> if the pipeline fails, the old collection stays untouched
==> existing indexes on the target collection are kept
==> if the new documents break a unique index, the pipeline fails and nothing changes
==> write to another database (4.4 and later):
    { $out: { db: "reports", coll: "cityStats" } }

(4) $merge (insert, update or merge into a collection)
--------------------------------------------------------
db.users.aggregate([
  { $group: { _id: "$city", total: { $sum: 1 }, avgAge: { $avg: "$age" } } },
  { $merge: { into: "cityStats" } }
])

==> available from 4.2
==> creates the collection if it does not exist
==> if it exists, it does NOT replace it: it matches each result document with an existing one and decides what to do
==> default match field: _id
==> default behavior: update the matched document (merge the fields), insert when there is no match

(5) $merge options
---------------------
{ $merge: {
    into: "cityStats",                // "coll" or { db: "reports", coll: "cityStats" }
    on: "_id",                        // the field(s) used to match (default _id)
    let: { ... },                     // variables for the whenMatched pipeline (optional)
    whenMatched: "merge",             // what to do when a document matches
    whenNotMatched: "insert"          // what to do when no document matches
} }

whenMatched:
==> "merge"          merge the new fields into the existing document (the default)
==> "replace"        replace the whole existing document with the new one
==> "keepExisting"   keep the old document, ignore the new one
==> "fail"           stop the pipeline with an error
==> [ pipeline ]     update with a small pipeline (see 7)

whenNotMatched:
==> "insert"         add the new document (the default)
==> "discard"        ignore it (update only the existing documents)
==> "fail"           stop with an error

(6) match on a field other than _id
-------------------------------------
db.cityStats.createIndex({ city: 1 }, { unique: true })     // required

db.users.aggregate([
  { $group: { _id: "$city", total: { $sum: 1 } } },
  { $project: { _id: 0, city: "$_id", total: 1 } },
  { $merge: { into: "cityStats", on: "city", whenMatched: "replace", whenNotMatched: "insert" } }
])

==> the "on" fields must be covered by a UNIQUE index on the target collection
==> the "on" fields must exist in every result document and must not be null or an array
==> without the index mongo returns an error

(7) accumulate: add to the existing values
--------------------------------------------
db.users.aggregate([
  { $match: { gender: "female" } },
  { $group: { _id: "$city", total: { $sum: 1 } } },
  { $merge: {
      into: "cityStats",
      whenMatched: [ { $set: { total: { $add: ["$total", "$$new.total"] } } } ],
      whenNotMatched: "insert"
  } }
])

==> inside the whenMatched pipeline: $total is the EXISTING document, $$new is the incoming document
==> use it for running totals and incremental updates (for example, only the new documents of the day)
==> use $set, $addFields or $project inside it (a limited set of stages is allowed)
==> running it twice adds the numbers twice, so protect it with a $match on a date or a processed flag

(8) $out vs $merge
--------------------
                       $out                          $merge
target exists          replaced completely           matched document by document
new collection         created                       created
update only some docs  no                            yes (on + whenMatched)
keep old documents     no (all are replaced)         yes
unmatched old docs     removed                       stay as they are
atomic                 yes (the whole replace)       no (a failure can leave partial writes)
output to another db   yes (4.4+)                    yes
use for                full rebuild (daily report)   incremental refresh, upsert

(9) verify the result
-----------------------
==> db.cityStats.find().sort({ total: -1, _id: 1 })
==> expected after the $out example (all 18 training users):
    cairo 6 (26), qalubia 4 (23.25), alexandria 3 (28.33), giza 3 (31.33), mansoura 2 (22)
==> db.cityStats.countDocuments()     // 5
==> db.cityStats.getIndexes()
==> remember the tie: alexandria and giza are both 3, so the order is not guaranteed without a second sort key

(10) materialized view pattern
--------------------------------
==> heavy aggregation -> run it on a schedule -> save with $merge or $out -> the app reads the small collection
==> the app queries cityStats with find() (fast, indexed) instead of running the heavy aggregate on every request
==> the data is only as fresh as the last run (not live)
==> schedule it with a cron job, a NestJS @Cron task (@nestjs/schedule), or Atlas triggers
==> MongoDB has no built-in automatic materialized view: on-demand materialized views are built with $merge

(11) rules and limits
-----------------------
==> $out and $merge must be the last stage
==> they cannot be used inside $facet or inside the sub-pipeline of $lookup
==> $out cannot write to a capped collection
==> the user needs write privileges on the target collection (insert, and remove for $out)
==> output documents still follow the 16 MB limit
==> a target collection with a $jsonSchema validator: $merge checks every written document against it
==> your users collection has additionalProperties: false, so a $merge into users with a new field fails validation
==> a new target collection like cityStats has no validator
==> check the docs for your version about transactions, sharded collections and exact validation behavior

(12) performance
------------------
==> $match first, so only the needed documents are processed
==> $out rebuilds the whole target, so it is expensive for big results
==> $merge touches only matched documents, better for small incremental updates
==> a unique index on the "on" field makes $merge matching fast
==> run big jobs in off-peak hours (they use CPU, I/O and write load)
==> add { allowDiskUse: true } for big groups and sorts

(13) common mistakes
----------------------
==> $out or $merge not in the last position (error)
==> expecting data in the aggregate() response (it returns nothing, read the target collection)
==> using $out on an important collection by mistake, it replaces ALL of its data (test on a new name first)
==> $merge "on" a field without a unique index
==> a missing or null value in the "on" field
==> running an accumulating $merge twice and double counting
==> forgetting that the result is a snapshot: it does not update itself when users change

(14) in Mongoose / NestJS
---------------------------
==> await User.aggregate([
      { $group: { _id: "$city", total: { $sum: 1 } } },
      { $merge: { into: "citystats" } }
    ])
==> Mongoose names collections in lowercase plural by default, so check the real collection name before using it in "into"
==> in NestJS use @Cron() from @nestjs/schedule for a nightly refresh
==> Mongoose does not cast types in aggregate()

(15) comparison with SQL
--------------------------
==> $out         ~ CREATE TABLE AS SELECT (drop and recreate)
==> $merge       ~ INSERT ... ON CONFLICT DO UPDATE (upsert) in PostgreSQL
==> materialized view ~ CREATE MATERIALIZED VIEW + REFRESH MATERIALIZED VIEW (PostgreSQL)