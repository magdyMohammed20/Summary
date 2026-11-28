(1) what is the aggregation framework
---------------------------------------
==> a way to process documents in several steps and return a computed result
==> used for: grouping, counting, sum / average, filtering, joining collections, reshaping documents, reports
==> find() only filters and projects documents, aggregate() can also calculate and transform them
==> db.collection.aggregate([ stage1, stage2, stage3, ... ])

(2) the pipeline idea
-----------------------
==> a pipeline is an ARRAY of stages
==> documents enter the first stage, the output of each stage is the input of the next stage
==> like an assembly line (or like pipes in the terminal: cmd1 | cmd2 | cmd3)
==> the order of the stages matters

     collection -> $match -> $group -> $sort -> $limit -> result

(3) first example
-------------------
db.users.aggregate([
  { $match: { gender: "male" } },
  { $group: { _id: "$city", total: { $sum: 1 }, avgAge: { $avg: "$age" } } },
  { $sort: { total: -1 } }
])

==> $match: keep only the male users
==> $group: group by city, count the users and calculate the average age
==> $sort: the cities with the most users first
==> "$city" with a dollar sign means: the value of the field city
==> result example: { _id: "qalubia", total: 12, avgAge: 24.5 }

(4) common stages
-------------------
$match      filter documents (like find)
$group      group documents and calculate (count, sum, avg, min, max)
$sort       sort documents
$limit      keep the first N documents
$skip       skip the first N documents
$project    choose, rename or compute fields (include / exclude)
$addFields  add new fields and keep the existing ones ($set is an alias)
$unwind     split an array into one document per element
$lookup     join with another collection (like a SQL left join)
$count      count the documents that reach this stage
$facet      run several pipelines on the same input
$out        write the result into a collection (replaces it)
$merge      write the result into a collection (insert / update / merge)
$geoNear    nearest documents with the distance (must be the first stage)

(5) more examples
-------------------
// number of users in each city, top 3
db.users.aggregate([
  { $group: { _id: "$city", total: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 3 }
])

// shape the output
db.users.aggregate([
  { $match: { age: { $gte: 18 } } },
  { $project: { _id: 0, name: 1, city: 1, isAdult: { $gte: ["$age", 18] } } }
])

// count how many users know each skill (skills is an array)
db.users.aggregate([
  { $unwind: "$skills" },
  { $group: { _id: "$skills", users: { $sum: 1 } } },
  { $sort: { users: -1 } }
])

// count users older than 20
db.users.aggregate([
  { $match: { age: { $gt: 20 } } },
  { $count: "olderThan20" }
])

(6) $group accumulators
-------------------------
$sum: 1          count the documents in the group
$sum: "$field"   total of a field
$avg, $min, $max average, smallest, largest
$push            collect the values into an array (with duplicates)
$addToSet        collect the values into an array (no duplicates)
$first, $last    first / last value (use after $sort to make it meaningful)
==> _id: null    groups ALL documents into one group (totals for the whole collection)
    db.users.aggregate([{ $group: { _id: null, total: { $sum: 1 }, avgAge: { $avg: "$age" } } }])

(7) expressions and field paths
---------------------------------
==> "$field"                  the value of a field
==> "$address.city"           a nested field
==> { $multiply: ["$price", "$qty"] }      calculated values
==> { $concat: ["$name", " - ", "$city"] } build strings
==> { $cond: [ { $gte: ["$age", 18] }, "adult", "minor" ] }   if / else
==> expressions are used inside $project, $addFields and $group

(8) performance rules (very important)
-----------------------------------------
==> put $match as EARLY as you can: it reduces the documents the next stages must process
==> a $match (and $sort) at the START of the pipeline can use an index
==> $project / $limit early also reduce the work, but a $match is the main one
==> use $limit after $sort so mongo can keep only the top N in memory
==> $group and $sort without an index can use a lot of memory
==> each stage in the pipeline has a memory limit of 100 MB by default
==> for big data add the option: db.users.aggregate([...], { allowDiskUse: true })
    (the default for allowDiskUse differs by version, so check the docs for yours)
==> the mongo optimizer can reorder some stages for you, but don't depend on it

(9) explain
-------------
==> db.users.explain("executionStats").aggregate([ { $match: { city: "qalubia" } }, { $group: { _id: "$gender", total: { $sum: 1 } } } ])
==> check: the first stage should use IXSCAN (when there is an index on city), not COLLSCAN
==> db.users.createIndex({ city: 1 }) then run explain again and compare

(10) aggregate vs find
------------------------
                      find()                         aggregate()
filter / project      yes                            yes ($match / $project)
group and calculate   no                             yes ($group)
join collections      no                             yes ($lookup)
reshape documents     limited                        yes (many stages)
use for               simple reads                   reports and transformations
==> for simple filters and sorts, find() is simpler and just as fast

(11) limits and notes
-----------------------
==> a document in the pipeline output is limited to 16 MB (BSON limit)
==> $out and $merge must be the LAST stage
==> the pipeline does not change the collection unless you use $out or $merge
==> your $jsonSchema validator does not affect aggregate() results, but it applies if you write with $out or $merge into a validated collection

(12) in Mongoose / NestJS
---------------------------
==> const result = await User.aggregate([
      { $match: { gender: "male" } },
      { $group: { _id: "$city", total: { $sum: 1 } } }
    ])
==> IMPORTANT: Mongoose does NOT cast types inside aggregate()
    a string id must be converted manually: new mongoose.Types.ObjectId(id)
==> in NestJS: this.userModel.aggregate([ ... ])

(13) comparison with SQL
--------------------------
SQL                              Mongo aggregation
WHERE                            $match
GROUP BY + COUNT / SUM / AVG     $group
HAVING                           $match after $group
ORDER BY                         $sort
LIMIT / OFFSET                   $limit / $skip
SELECT (fields)                  $project
JOIN                             $lookup
DISTINCT                         $group by the field

(14) rules of thumb
---------------------
==> think of the result you want, then build the pipeline step by step
==> run the pipeline with the first stage only, check the output, then add the next stage
==> filter early with $match, shape late with $project
==> use find() for simple reads, aggregate() for calculations and reports
==> always check explain() for slow pipelines