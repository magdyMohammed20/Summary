(1) transforming data
-----------------------
==> changing the SHAPE or the VALUES of documents inside the pipeline
==> examples: pick fields, rename, compute new fields, change types, clean strings, build nested objects, transform arrays
==> the collection itself does not change (only $out / $merge write to a collection)
==> main stages: $project, $addFields ($set), $unset, $replaceWith ($replaceRoot)

(2) $project (choose + compute)
---------------------------------
db.users.aggregate([
  { $project: { _id: 0, name: 1, city: 1, isAdult: { $gte: ["$age", 18] } } }
])

==> 1 = include a field, 0 = exclude a field
==> _id is included by default, use _id: 0 to remove it
==> you can add computed fields and rename fields in the same stage
==> rename: { $project: { fullName: "$name", town: "$city" } }
==> RULE: don't mix include and exclude in one $project (the only exception is _id)
==> the output has ONLY the fields you list

(3) $addFields / $set (add and keep everything)
-------------------------------------------------
db.users.aggregate([
  { $addFields: { ageNextYear: { $add: ["$age", 1] } } }
])

==> keeps all the existing fields and adds the new ones
==> if a field with the same name exists, it is overwritten
==> $set is an alias of $addFields (more readable when you only update values)
==> use $project when you want a small output, use $addFields when you want the full document plus extras

(4) $unset (remove fields)
----------------------------
db.users.aggregate([
  { $unset: ["email", "skills"] }
])
==> one field: { $unset: "email" }
==> use it when it is easier to say what to remove than what to keep

(5) string transformations
----------------------------
db.users.aggregate([
  { $project: {
      _id: 0,
      nameUpper: { $toUpper: "$name" },
      firstName: { $arrayElemAt: [{ $split: ["$name", " "] }, 0] },
      info: { $concat: ["$name", " (", { $toString: "$age" }, ") - ", "$city"] }
  } }
])

==> "Ahmed Ali" -> nameUpper "AHMED ALI", firstName "Ahmed", info "Ahmed Ali (25) - cairo"
==> $split cuts a string into an array, $concat joins strings (use $toString for numbers)
==> $concat returns null if any part is null or missing
==> $trim, $ltrim, $rtrim remove spaces, $toLower is the opposite of $toUpper
==> $substrCP cuts a part of a string (see the previous lesson)

(6) conditions: $cond and $switch
-----------------------------------
// if / else
{ $cond: [ { $gte: ["$age", 25] }, "25+", "under 25" ] }

// several branches
db.users.aggregate([
  { $project: {
      _id: 0, name: 1, age: 1,
      level: { $switch: {
        branches: [
          { case: { $lt: ["$age", 25] }, then: "junior" },
          { case: { $lt: ["$age", 30] }, then: "mid" }
        ],
        default: "senior"
      } }
  } }
])

==> Ahmed (25) -> "mid", Mohamed (22) -> "junior", Omar (30) -> "senior"
==> the branches are checked in order, the first true case wins
==> always add a default, otherwise an unmatched value gives an error

(7) numbers
-------------
==> { $round: ["$avgAge", 1] }              round to 1 decimal place
==> { $add: [...] }, { $subtract: [...] }, { $multiply: [...] }, { $divide: [...] }
==> { $toInt: "$age" }                      28.0 (double) -> 28
==> age is stored as a double in mongosh, so { $toString: "$age" } gives "25" not "25.0"

(8) type conversion
---------------------
==> $toString, $toInt, $toDouble, $toDate, $toObjectId, $toBool
==> safe version with a fallback for bad values:
    { $convert: { input: "$age", to: "int", onError: 0, onNull: 0 } }
==> $toInt on a bad string like "abc" gives an error, $convert with onError avoids it
==> $type returns the type of a value: { $type: "$age" }

(9) dates
-----------
==> the creation time is inside every ObjectId
db.users.aggregate([
  { $project: {
      _id: 0, name: 1,
      createdAt: { $toDate: "$_id" },
      createdDay: { $dateToString: { format: "%Y-%m-%d", date: { $toDate: "$_id" } } },
      createdYear: { $year: { $toDate: "$_id" } }
  } }
])
==> $dateToString formats a date, $year / $month / $dayOfMonth extract parts
==> add timezone: { $dateToString: { format: "%Y-%m-%d", date: "$createdAt", timezone: "Africa/Cairo" } }
==> your own date fields work the same way (they must be Date type, not strings)

(10) nested objects (build a new shape)
-----------------------------------------
db.users.aggregate([
  { $project: {
      _id: 0,
      fullName: "$name",
      location: { city: "$city" },
      profile: { age: "$age", gender: "$gender" }
  } }
])
==> output example: { fullName: "Ahmed Ali", location: { city: "cairo" }, profile: { age: 25, gender: "male" } }
==> read a nested field with dot notation: "$profile.age"

(11) $replaceWith (make a new document the root)
--------------------------------------------------
db.users.aggregate([
  { $replaceWith: { $mergeObjects: [ { name: "$name" }, { city: "$city", age: "$age" } ] } }
])
==> the result documents contain only the fields of the new object (_id is gone)
==> $replaceRoot: { newRoot: <expression> } is the older name of the same stage
==> $mergeObjects merges several objects into one
==> typical use: bring a nested object or a joined document ($lookup) up to the top level

(12) transform arrays
-----------------------
db.users.aggregate([
  { $project: {
      _id: 0, name: 1,
      skillsUpper: { $map: { input: "$skills", as: "s", in: { $toUpper: "$$s" } } },
      withoutCss: { $filter: { input: "$skills", as: "s", cond: { $ne: ["$$s", "css"] } } },
      skillsCount: { $size: "$skills" },
      firstSkill: { $arrayElemAt: ["$skills", 0] },
      knowsJs: { $in: ["js", "$skills"] },
      skillsText: { $reduce: {
        input: "$skills", initialValue: "",
        in: { $concat: [ "$$value", { $cond: [{ $eq: ["$$value", ""] }, "", ", "] }, "$$this" ] }
      } }
  } }
])

==> for Ahmed (skills: html, css, js):
    skillsUpper ["HTML","CSS","JS"], withoutCss ["html","js"], skillsCount 3,
    firstSkill "html", knowsJs true, skillsText "html, css, js"
==> $map changes every element, $filter keeps the elements that match, $reduce collapses the array to one value
==> inside them use $$name for the loop variable ($$s), and $$value and $$this in $reduce
==> $size, $arrayElemAt, $in need a real array: a document WITHOUT skills gives an error
    safe: { $size: { $ifNull: ["$skills", []] } }
==> your first test user (megoLast) has no skills, so this matters

(13) handling missing values
------------------------------
==> { $ifNull: ["$city", "unknown"] }       a fallback for null or missing
==> { $cond: [{ $eq: [{ $type: "$skills" }, "array"] }, { $size: "$skills" }, 0] }
==> clean data first with a $match: { skills: { $type: "array" } }

(14) complete example: transform then group
---------------------------------------------
db.users.aggregate([
  { $match: { gender: "male" } },
  { $addFields: { level: { $switch: {
      branches: [ { case: { $lt: ["$age", 25] }, then: "junior" }, { case: { $lt: ["$age", 30] }, then: "mid" } ],
      default: "senior"
  } } } },
  { $group: { _id: "$level", total: { $sum: 1 }, names: { $push: "$name" } } },
  { $sort: { total: -1, _id: 1 } }
])
==> with the 12 training males the expected result is: mid 5, junior 4, senior 3
    junior (under 25): Mohamed, Karim, Mostafa, Amr
    mid (25-29): Ahmed, Youssef, Hassan, Tamer, Mahmoud
    senior (30+): Omar, Ali, Sherif
==> your own male users add to these counts

(15) $project vs $addFields vs $unset
---------------------------------------
                   $project                $addFields / $set          $unset
keeps other fields only the listed ones    yes                        yes (except removed)
adds computed      yes                     yes                        no
removes fields     yes (by omission)       no                         yes
use for            small clean output      enrich the document        drop a few fields

(16) performance
------------------
==> transform AFTER $match, so fewer documents are processed
==> a $project or $unset early can reduce memory when documents are big
==> transforming a field in the first stage ($addFields then $match on it) prevents index use on that new field
==> filter on the original indexed field first, then compute

(17) in Mongoose / NestJS
---------------------------
==> User.aggregate([ { $project: { _id: 0, name: 1, level: { $cond: [{ $gte: ["$age", 25] }, "25+", "under 25"] } } } ])
==> Mongoose does not cast types in aggregate(): convert strings with $toObjectId or new mongoose.Types.ObjectId(id)
==> the results are plain objects (not Mongoose documents, no getters or virtuals)

(18) comparison with SQL
--------------------------
SQL                                   Mongo
SELECT name, city                     { $project: { name: 1, city: 1 } }
SELECT name AS fullName               { $project: { fullName: "$name" } }
SELECT *, age + 1 AS next             { $addFields: { next: { $add: ["$age", 1] } } }
CASE WHEN ... THEN ... END            $cond / $switch
UPPER(name), CONCAT(a, b)             $toUpper, $concat
CAST(age AS varchar)                  $toString
COALESCE(city, 'unknown')             $ifNull

(19) rules of thumb
---------------------
==> build the pipeline step by step, check the output after each stage
==> use $addFields to enrich and $project to shape the final output
==> convert types explicitly, don't depend on automatic conversion
==> guard against missing fields with $ifNull before using array operators
==> keep expensive transformations after $match and $limit