(1) $bucket
-------------
==> groups documents into ranges (buckets) of a value, like an age range or a price range
==> you choose the range boundaries yourself
==> $group groups by exact values, $bucket groups by ranges
==> use case: age groups, price ranges, score levels, date periods, histogram data

(2) syntax
------------
{ $bucket: {
    groupBy: <expression>,         // the value to group by, example "$age"
    boundaries: [ b0, b1, b2, ... ],  // ascending values that define the ranges
    default: <literal>,            // optional: bucket for the values outside the boundaries
    output: { <field>: <accumulator>, ... }   // optional: what to calculate for each bucket
} }

(3) how the boundaries work
-----------------------------
==> boundaries [20, 25, 30, 40] create 3 buckets:
    [20, 25)   from 20 up to 24.99
    [25, 30)   from 25 up to 29.99
    [30, 40)   from 30 up to 39.99
==> the LOWER bound is included, the UPPER bound is excluded
==> the _id of each bucket is its lower bound (20, 25, 30)
==> the boundaries must be in ascending order, with at least 2 values, and of the same type (all numbers, or all dates)

(4) first example
-------------------
db.users.aggregate([
  { $bucket: {
      groupBy: "$age",
      boundaries: [20, 25, 30, 40],
      output: {
        count: { $sum: 1 },
        avgAge: { $avg: "$age" },
        names: { $push: "$name" }
      }
  } }
])

==> expected result with the 18 training users:
    _id 20  count 7  avgAge 22.29  names: Karim, Salma, Mohamed, Nour, Amr, Mostafa, Sara
    _id 25  count 7  avgAge 27.14  names: Ahmed, Mahmoud, Hassan, Mona, Youssef, Rania, Tamer
    _id 30  count 4  avgAge 31.5   names: Omar, Heba, Sherif, Ali
==> the order of names inside each bucket is not guaranteed
==> your own users (like megoLast, age 20) add to these counts
==> if you don't write output, you get only { count: { $sum: 1 } } by default
==> if you DO write output, the count is NOT added automatically: add count: { $sum: 1 } yourself

(5) the default bucket
------------------------
==> a value outside the boundaries, or a document without the field, has no bucket
==> without a default the pipeline FAILS with an error (no matching bucket)

db.users.aggregate([
  { $bucket: {
      groupBy: "$age",
      boundaries: [18, 25, 30, 35],
      default: "35+",
      output: { count: { $sum: 1 }, names: { $push: "$name" } }
  } }
])

==> buckets: [18,25) 7 users, [25,30) 7 users, [30,35) 3 users (Omar, Heba, Sherif)
==> default "35+": 1 user (Ali, 35), because the upper bound 35 is excluded
==> the _id of the default bucket is the default value itself ("35+")
==> RULE: the default value must be lower than the first boundary or greater than or equal to the last one, or of a different type
==> a missing or null age goes to the default bucket too

(6) buckets with no documents
-------------------------------
==> a range with no documents does NOT appear in the result
==> boundaries [0, 20, 25, 40] would not return the bucket [0, 20) if nobody is younger than 20
==> if you need every bucket in the output (for a chart), fill the missing ones in your application code

(7) bucket by a calculated value
----------------------------------
==> groupBy can be any expression, not only a field
==> example: bucket the length of the name
    { $bucket: { groupBy: { $strLenCP: "$name" }, boundaries: [0, 8, 12, 30], default: "other" } }
==> example: age after a transformation, groupBy: { $add: ["$age", 1] }

(8) bucket an array of documents (use $unwind first)
------------------------------------------------------
db.orders.aggregate([
  { $unwind: "$items" },
  { $bucket: {
      groupBy: "$items.price",
      boundaries: [0, 50, 100, 200],
      output: { count: { $sum: 1 }, skus: { $push: "$items.sku" } }
  } }
])

==> prices in the sample data: 50, 120, 10, 50, 30
==> expected: _id 0 -> 2 items (C3, D9), _id 50 -> 2 items (A1, A1), _id 100 -> 1 item (B7)
==> groupBy must give a single value: an array value does not match the boundaries and goes to the default bucket (or fails)
==> so unwind the array first

(9) buckets by date
---------------------
==> boundaries can be dates too:
    boundaries: [ new Date("2026-01-01"), new Date("2026-04-01"), new Date("2026-07-01"), new Date("2026-10-01"), new Date("2027-01-01") ]
==> each bucket is a quarter, and its _id is the start date
==> all boundaries and the groupBy values must be Date type, not strings

(10) sort and limit the result
--------------------------------
==> the result is sorted by the bucket _id (ascending) by default
==> to sort by size: add { $sort: { count: -1 } } after $bucket
==> to rename _id: add { $project: { _id: 0, from: "$_id", count: 1 } }
==> check the position of the default bucket in your output, and sort it yourself if the order matters

(11) $bucketAuto
------------------
==> the same idea, but mongo calculates the boundaries for you and tries to put a similar number of documents in each bucket
db.users.aggregate([
  { $bucketAuto: {
      groupBy: "$age",
      buckets: 3,
      output: { count: { $sum: 1 }, avgAge: { $avg: "$age" } }
  } }
])
==> the _id of each bucket is { min: ..., max: ... }
==> the max of a bucket is excluded, except in the LAST bucket where it is included
==> the sizes are roughly equal, not exact: documents with the same value always stay in the same bucket
==> the requested number of buckets can be smaller if there are not enough distinct values
==> optional: granularity (like "R5" or "POWERSOF2") to round the boundaries to a number series
==> there is no default option: every document is placed in some bucket

(12) $bucket vs $bucketAuto vs $group
---------------------------------------
                    $bucket                  $bucketAuto               $group
boundaries          you define them          mongo calculates          exact values
bucket size         can be uneven            roughly equal             one group per value
default bucket      yes                      no                        no
use for             known ranges (age groups) even distribution        categories (city, gender)

(13) alternative with $switch
-------------------------------
==> the same result with $addFields + $switch + $group (see the transforming data lesson)
==> $bucket is shorter and clearer for ranges on one numeric or date value
==> use $switch when a bucket depends on several fields, or you need custom labels like "junior" and "senior"

(14) several summaries together ($facet)
------------------------------------------
db.users.aggregate([
  { $facet: {
      byAge:  [ { $bucket: { groupBy: "$age", boundaries: [20, 25, 30, 40], default: "other" } } ],
      byCity: [ { $group: { _id: "$city", total: { $sum: 1 } } } ]
  } }
])
==> runs both pipelines on the same input and returns one document with two arrays
==> useful for dashboards: several charts from one query
==> each facet has the 16MB output limit

(15) performance
------------------
==> put $match BEFORE $bucket (it can use an index and reduces the work)
==> $bucket itself does not use an index to build the buckets, it reads all the input documents
==> $push of all the names makes the result big on large collections: use $sum, $avg or $max instead when you only need numbers
==> check with explain("executionStats").aggregate([...])

(16) common mistakes
----------------------
==> boundaries not ascending, or with mixed types (numbers and strings)
==> forgetting the default and getting an error when one document is outside the ranges
==> expecting the upper bound to be included (the age 30 goes to the bucket starting at 30)
==> writing groupBy: "age" instead of "$age"
==> expecting count when you defined output without it
==> choosing a default value inside the boundaries range

(17) in Mongoose / NestJS
---------------------------
==> User.aggregate([ { $bucket: { groupBy: "$age", boundaries: [20, 25, 30, 40], default: "other" } } ])
==> Mongoose does not cast types in aggregate(), so use real numbers and real Date objects in the boundaries

(18) comparison with SQL
--------------------------
==> SELECT CASE WHEN age < 25 THEN '20-24' WHEN age < 30 THEN '25-29' ELSE '30+' END AS grp, COUNT(*)
    FROM users GROUP BY grp
==> in PostgreSQL you can also use width_bucket(age, 20, 40, 4) for equal-width buckets

(19) rules of thumb
---------------------
==> choose the boundaries from your real data (check min and max with $group first)
==> always add a default if the data may be incomplete
==> remember: lower bound included, upper bound excluded
==> use $bucketAuto when you only need an even split and don't care about the exact limits