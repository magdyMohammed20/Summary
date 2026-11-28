(1) $count
------------
==> counts the documents that reach this stage and returns ONE document with the number
==> syntax: { $count: "<fieldName>" }
==> the field name is the name of the number in the output
==> use case: how many documents match, how many users per filter, how many groups, how many array elements

(2) first example
-------------------
db.users.aggregate([
  { $count: "totalUsers" }
])

==> result: [ { totalUsers: 18 } ]
==> with a filter first:
    db.users.aggregate([
      { $match: { gender: "male" } },
      { $count: "maleUsers" }
    ])
==> result: [ { maleUsers: 12 } ]
==> your own users (like megoLast) add to these numbers

(3) the field name rules
--------------------------
==> must be a non-empty string
==> cannot start with $
==> cannot contain a dot (.)
==> the output has only that field (no _id)

(4) $count is a shortcut
--------------------------
==> these two pipelines give the same number:
    { $count: "n" }
    { $group: { _id: null, n: { $sum: 1 } } },  { $project: { _id: 0 } }
==> $count is shorter and clearer when you only need one number

(5) empty result (important)
------------------------------
db.users.aggregate([
  { $match: { city: "tokyo" } },
  { $count: "n" }
])

==> result: []  (an empty array, NOT { n: 0 })
==> $count returns NO document when no document reaches it
==> in your code read it safely: result[0]?.n ?? 0
==> or force a 0 with $facet (see 9) or with $group + $sum

(6) examples with the training data
-------------------------------------
// users older than 25 (age > 25)
db.users.aggregate([ { $match: { age: { $gt: 25 } } }, { $count: "olderThan25" } ])
==> { olderThan25: 10 }     (age 25 is not included, with $gte it is 11)

// females
db.users.aggregate([ { $match: { gender: "female" } }, { $count: "females" } ])
==> { females: 6 }

// users in cairo who know react
db.users.aggregate([ { $match: { city: "cairo", skills: "react" } }, { $count: "cairoReact" } ])
==> { cairoReact: 2 }       (Mohamed Samir and Sara Ahmed)

// users who know js (skills is an array, "js" matches an element)
db.users.aggregate([ { $match: { skills: "js" } }, { $count: "jsUsers" } ])
==> { jsUsers: 9 }

(7) count after other stages
------------------------------
// number of DIFFERENT cities (group first, then count the groups)
db.users.aggregate([
  { $group: { _id: "$city" } },
  { $count: "cities" }
])
==> { cities: 5 }

// number of different skills
db.users.aggregate([
  { $unwind: "$skills" },
  { $group: { _id: "$skills" } },
  { $count: "distinctSkills" }
])
==> { distinctSkills: 11 }  (html, css, js, react, java, spring, node, python, sql, angular, mongodb)

// total number of skill entries (one document per element after $unwind)
db.users.aggregate([
  { $unwind: "$skills" },
  { $count: "skillEntries" }
])
==> { skillEntries: 37 }
==> megoLast has no skills, so $unwind drops it, and your count may differ

// cities with at least 3 users
db.users.aggregate([
  { $group: { _id: "$city", total: { $sum: 1 } } },
  { $match: { total: { $gte: 3 } } },
  { $count: "bigCities" }
])
==> { bigCities: 4 }   (cairo 6, qalubia 4, giza 3, alexandria 3)

(8) count per group is NOT $count (use $group)
------------------------------------------------
==> $count gives ONE number for the whole input
==> for a number per group, use $group with $sum: 1
    db.users.aggregate([ { $group: { _id: "$city", total: { $sum: 1 } } }, { $sort: { total: -1, _id: 1 } } ])
==> expected: cairo 6, qalubia 4, alexandria 3, giza 3, mansoura 2
==> in 5.0 and later $group also supports the accumulator { $count: {} } (same as { $sum: 1 })
==> check the docs for your version

(9) several counts in one query
---------------------------------
==> with $facet (every facet runs on the same input):
db.users.aggregate([
  { $facet: {
      total:   [ { $count: "n" } ],
      males:   [ { $match: { gender: "male" } }, { $count: "n" } ],
      females: [ { $match: { gender: "female" } }, { $count: "n" } ],
      over25:  [ { $match: { age: { $gt: 25 } } }, { $count: "n" } ]
  } }
])
==> result: one document { total: [{n: 18}], males: [{n: 12}], females: [{n: 6}], over25: [{n: 10}] }
==> each facet is an array: a facet with no matches is [] (the same empty case as in 5)

==> or with $group and a condition (one pass, always returns numbers):
db.users.aggregate([
  { $group: {
      _id: null,
      total:   { $sum: 1 },
      males:   { $sum: { $cond: [ { $eq: ["$gender", "male"] }, 1, 0 ] } },
      females: { $sum: { $cond: [ { $eq: ["$gender", "female"] }, 1, 0 ] } }
  } }
])
==> result: { _id: null, total: 18, males: 12, females: 6 }
==> on an empty collection this returns [] as well

(10) total count with pagination
----------------------------------
==> see the $skip and $limit lesson: $facet with data: [ sort, skip, limit ] and total: [ { $count: "count" } ]
==> total pages = Math.ceil(total / pageSize)

(11) $count vs other ways to count
------------------------------------
db.users.countDocuments({ gender: "male" })    // exact, supports a filter       -> 12
db.users.estimatedDocumentCount()              // from collection metadata, no filter, very fast
db.users.aggregate([ { $match: {...} }, { $count: "n" } ])   // when counting is a step in a pipeline

                         countDocuments        estimatedDocumentCount     $count stage
filter                   yes                   no                         yes ($match before it)
accuracy                 exact                 approximate                exact
speed on big data        depends on the filter very fast (metadata)       depends on the pipeline
use inside a pipeline    no                    no                         yes
==> countDocuments works with an aggregation internally
==> estimatedDocumentCount can be inaccurate after an unclean shutdown, and on sharded clusters with orphaned documents
==> db.collection.count() is deprecated, use the two above

(12) performance
------------------
==> $match BEFORE $count: it can use an index and reduces the work
==> $count without a filter, or with an unindexed filter, reads the whole collection (COLLSCAN)
==> for the total size of a collection with no filter, use estimatedDocumentCount()
==> with an index on the filtered field, check explain: db.users.createIndex({ gender: 1 }) then explain("executionStats")
==> $count after $unwind or $lookup processes every output document, so keep the input small
==> the result is one tiny document, so the 16 MB output limit does not matter here

(13) common mistakes
----------------------
==> expecting { n: 0 } when nothing matches (the result is an empty array)
==> reading the result as a number (it is an array with one document: result[0].n)
==> a field name that starts with $ or contains a dot
==> counting groups with $count when you wanted a count per group
==> using $count in the middle expecting the next stage to keep the documents (after $count only the count document continues)
==> forgetting that $unwind changes the number of documents (one per array element)

(14) in Mongoose / NestJS
---------------------------
==> const total = await User.countDocuments({ gender: "male" })
==> const approx = await User.estimatedDocumentCount()
==> const result = await User.aggregate([ { $match: { gender: "male" } }, { $count: "n" } ])
    const n = result[0]?.n ?? 0
==> aggregate() does NOT cast types in Mongoose: convert strings to numbers, dates and ObjectIds yourself

(15) comparison with SQL
--------------------------
SQL                                         Mongo
SELECT COUNT(*) FROM users                  { $count: "n" }  or  countDocuments()
WHERE gender = 'male'                       { $match: { gender: "male" } }, { $count: "n" }
SELECT COUNT(DISTINCT city) FROM users      { $group: { _id: "$city" } }, { $count: "n" }
SELECT city, COUNT(*) ... GROUP BY city     { $group: { _id: "$city", total: { $sum: 1 } } }
==> SQL COUNT(*) returns 0 on an empty result, Mongo $count returns no document

(16) rules of thumb
---------------------
==> need a number for the whole input: $count
==> need a number per category: $group + $sum
==> need several numbers together: $facet or $group with $cond
==> need only the collection size: estimatedDocumentCount()
==> always handle the empty result in your code