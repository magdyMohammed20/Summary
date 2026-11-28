(1) the idea
--------------
==> projection = choose which fields (and which parts of an array) appear in the output
==> arrays have extra options: return part of the array, one element, a filtered array, a computed value
==> in the pipeline this is done with $project (or $addFields) and the array operators
==> the collection does not change, only the pipeline output

(2) sample data
-----------------
==> users: the 18 training users (skills arrays, example: Ahmed -> ["html", "css", "js"])
==> your first test user (megoLast) has NO skills field, keep that in mind (see 9)

db.orders.insertMany([
  { customer: "ali",  items: [ { sku: "A1", qty: 2, price: 50 }, { sku: "B7", qty: 1, price: 120 }, { sku: "C3", qty: 5, price: 10 } ] },
  { customer: "sara", items: [ { sku: "A1", qty: 1, price: 50 }, { sku: "D9", qty: 3, price: 30 } ] }
])

(3) include or exclude the whole array
----------------------------------------
db.users.aggregate([ { $project: { _id: 0, name: 1, skills: 1 } } ])      // include
db.users.aggregate([ { $project: { skills: 0 } } ])                       // exclude
db.users.aggregate([ { $unset: "skills" } ])                              // exclude (same idea)
==> don't mix include and exclude in one $project (the only exception is _id)

(4) $slice (part of the array)
--------------------------------
// first 2 elements
{ $project: { _id: 0, name: 1, skills: { $slice: ["$skills", 2] } } }
==> Ahmed -> ["html", "css"], Hassan (1 skill) -> ["python"] (fewer elements than N returns all of them)

// last 2 elements: a negative number
{ $slice: ["$skills", -2] }          // Ahmed -> ["css", "js"]

// skip then take: [array, position, n]
{ $slice: ["$skills", 1, 2] }        // Ahmed -> ["css", "js"]  (start at index 1, take 2)

==> index starts at 0
==> in the 3-argument form, n must be a positive number

(5) one element
-----------------
{ $project: {
    _id: 0, name: 1,
    firstSkill: { $arrayElemAt: ["$skills", 0] },
    lastSkill:  { $arrayElemAt: ["$skills", -1] }
} }
==> Ahmed -> firstSkill "html", lastSkill "js"
==> an index outside the array returns nothing (the field is not added to the output)
==> MongoDB 4.4+ also has { $first: "$skills" } and { $last: "$skills" } (array versions)

(6) size and checks
---------------------
{ $project: {
    _id: 0, name: 1,
    skillsCount: { $size: "$skills" },
    knowsJs: { $in: ["js", "$skills"] },
    hasSkills: { $gt: [{ $size: "$skills" }, 0] }
} }
==> Ahmed -> skillsCount 3, knowsJs true
==> $size and $in need a real array: a missing field gives an error (see 9)

(7) $filter (keep only the matching elements)
-----------------------------------------------
{ $project: {
    _id: 0, name: 1,
    withoutCss: { $filter: { input: "$skills", as: "s", cond: { $ne: ["$$s", "css"] } } }
} }
==> Ahmed -> ["html", "js"], Salma (only "css") -> []
==> inside $filter and $map, the loop variable is written with TWO dollar signs: $$s
==> this is the aggregation way to get what find() does with $elemMatch projection
==> the document stays in the result even when the filtered array is empty
==> to remove documents, add a $match after it: { $match: { withoutCss: { $ne: [] } } }

(8) $map (change every element)
---------------------------------
{ $project: { _id: 0, name: 1, upper: { $map: { input: "$skills", as: "s", in: { $toUpper: "$$s" } } } } }
==> Ahmed -> ["HTML", "CSS", "JS"]

(9) missing or null arrays (very important)
----------------------------------------------
==> safe size:   { $size: { $ifNull: ["$skills", []] } }
==> safe slice:  { $slice: [{ $ifNull: ["$skills", []] }, 2] }
==> check type:  { $isArray: "$skills" }
==> or filter first: { $match: { skills: { $type: "array" } } }
==> megoLast has no skills, so an unprotected $size fails the whole pipeline

(10) arrays of embedded documents
-----------------------------------
// dot notation: keep only one field of each element
db.orders.aggregate([ { $project: { _id: 0, customer: 1, "items.sku": 1 } } ])
==> ali -> items: [ { sku: "A1" }, { sku: "B7" }, { sku: "C3" } ]

// a flat array of values
db.orders.aggregate([
  { $project: { _id: 0, customer: 1, skus: { $map: { input: "$items", as: "i", in: "$$i.sku" } } } }
])
==> ali -> skus ["A1", "B7", "C3"]
==> in a nested project the new "skus" array holds plain strings, not objects

// filter the elements by a condition
db.orders.aggregate([
  { $project: { _id: 0, customer: 1,
      bigItems: { $filter: { input: "$items", as: "i", cond: { $gte: ["$$i.qty", 2] } } } } }
])
==> ali -> A1 (qty 2) and C3 (qty 5), sara -> D9 (qty 3)

// calculate from the array
db.orders.aggregate([
  { $project: { _id: 0, customer: 1,
      itemsCount: { $size: "$items" },
      total: { $sum: { $map: { input: "$items", as: "i", in: { $multiply: ["$$i.qty", "$$i.price"] } } } } } }
])
==> ali -> itemsCount 3, total 270 (2*50 + 1*120 + 5*10)
==> sara -> itemsCount 2, total 140 (1*50 + 3*30)

(11) sort and trim an array (MongoDB 5.2+)
--------------------------------------------
{ $project: { _id: 0, customer: 1,
    cheapestFirst: { $sortArray: { input: "$items", sortBy: { price: 1 } } } } }
==> check the docs for your version: before 5.2 use $unwind + $sort + $group with $push
==> combine with $slice for "top 2 items": { $slice: [ { $sortArray: {...} }, 2 ] }

(12) $unwind vs array operators
---------------------------------
==> array operators ($filter, $map, $size, $slice): the array stays inside the same document
==> $unwind: one output document per element
    { $unwind: "$skills" } then { $group: { _id: "$skills", users: { $sum: 1 } } }
==> use array operators when you need a per-document result (count, filtered list, total)
==> use $unwind when you need to group or count ACROSS documents (most popular skill)
==> $unwind drops documents with a missing or empty array unless you add preserveNullAndEmptyArrays: true
==> includeArrayIndex: "pos" adds the element index

(13) projection in find() (a different syntax)
------------------------------------------------
==> db.users.find({}, { name: 1, skills: { $slice: 2 } })              // first 2 skills
==> db.users.find({}, { name: 1, skills: { $slice: -2 } })             // last 2 skills
==> db.users.find({}, { name: 1, skills: { $slice: [1, 2] } })         // skip 1, take 2
==> db.users.find({ skills: "css" }, { "skills.$": 1 })                // the first matching element
==> db.orders.find({}, { items: { $elemMatch: { qty: { $gte: 2 } } } })  // the first element that matches
==> $elemMatch and positional $ in find return only the FIRST match, $filter in aggregation returns ALL matches
==> check the docs for how other fields behave with $slice in older versions

(14) $slice in find vs aggregation
------------------------------------
find projection:        skills: { $slice: 2 }
aggregation $project:   skills: { $slice: ["$skills", 2] }
==> same idea, different syntax

(15) common mistakes
----------------------
==> forgetting $ before the field name inside an expression ("skills" is text, "$skills" is the field)
==> one dollar sign instead of two for the loop variable ($s instead of $$s)
==> $size on a missing field
==> mixing include and exclude in one $project
==> expecting $filter to remove the whole document (it only empties the array)
==> a negative n in the 3-argument $slice
==> expecting dot notation "items.sku" to give a flat array of strings (it gives objects, use $map for that)

(16) performance
------------------
==> $match first, so fewer documents reach the array operators
==> trim big arrays early with $project / $slice to reduce memory
==> projection does not use an index to compute array values
==> a covered query is not possible on an array field (multikey index)

(17) in Mongoose / NestJS
---------------------------
==> User.aggregate([ { $project: { _id: 0, name: 1, topSkills: { $slice: ["$skills", 2] } } } ])
==> Mongoose does not cast types in aggregate()
==> results are plain objects, not Mongoose documents

(18) comparison with SQL
--------------------------
==> SQL has no array columns in standard form: skills would be a child table joined to users
==> $filter ~ WHERE on the child table, $size ~ COUNT(*) ... GROUP BY, $unwind ~ the JOIN itself
==> PostgreSQL has real array columns with functions like array_length and unnest (like $unwind)