(1) $limit and $skip
----------------------
==> $limit: { $limit: N }   keep only the first N documents that reach this stage
==> $skip:  { $skip: N }    drop the first N documents, pass the rest
==> used for: top N results, pagination, "next page" buttons
==> without $sort the order is NOT guaranteed, so the "first N" can change between runs

(2) syntax
------------
db.users.aggregate([
  { $sort: { age: -1, name: 1 } },
  { $skip: 5 },
  { $limit: 5 }
])

==> $skip: a non-negative integer (0 is allowed, it skips nothing)
==> $limit: a positive integer (0 gives an error in aggregation)
==> in find(), limit(0) means "no limit", but in aggregate it is an error

(3) sorted training data (age descending, then name ascending)
-----------------------------------------------------------------
 1  Ali Mahmoud     35
 2  Sherif Fathy    31
 3  Heba Samy       30
 4  Omar Khaled     30
 5  Tamer Nabil     29
 6  Rania Essam     28
 7  Youssef Hassan  28
 8  Hassan Tarek    27
 9  Mona Ali        27
10  Mahmoud Saad    26
11  Ahmed Ali       25
12  Mostafa Ezzat   24
13  Sara Ahmed      24
14  Amr Wael        23
15  Mohamed Samir   22
16  Nour Hany       22
17  Salma Fouad     21
18  Karim Adel      20
==> your own users (like megoLast, age 20) shift these positions, so the results on your database may differ

(4) top N: $sort + $limit
---------------------------
db.users.aggregate([
  { $sort: { age: -1, name: 1 } },
  { $limit: 3 }
])
==> expected: Ali Mahmoud, Sherif Fathy, Heba Samy (the 3 oldest)
==> use a second sort key (name or _id) to break ties: Heba and Omar are both 30
==> without the tie-breaker, the order of equal values can change between runs, and pages can overlap or miss documents

(5) pagination: $skip + $limit
--------------------------------
==> formula: skip = (page - 1) * pageSize
==> page size 5:

page 1: { $skip: 0 },  { $limit: 5 }   -> Ali, Sherif, Heba, Omar, Tamer
page 2: { $skip: 5 },  { $limit: 5 }   -> Rania, Youssef, Hassan, Mona, Mahmoud
page 3: { $skip: 10 }, { $limit: 5 }   -> Ahmed, Mostafa, Sara, Amr, Mohamed
page 4: { $skip: 15 }, { $limit: 5 }   -> Nour, Salma, Karim (only 3 left)
page 5: { $skip: 20 }, { $limit: 5 }   -> empty result

==> an empty result means you went past the last page
==> the sort must be identical on every page request

(6) the order of the stages matters
-------------------------------------
{ $skip: 3 },  { $limit: 5 }   -> skip 3, then take 5          -> returns 5 documents
{ $limit: 5 }, { $skip: 3 }    -> take 5, then skip 3 of them  -> returns only 2 documents
==> for pagination always use $skip THEN $limit
==> $sort must come BEFORE both, otherwise you skip and limit random documents

(7) filter first
------------------
db.users.aggregate([
  { $match: { gender: "male" } },
  { $sort: { age: -1, name: 1 } },
  { $skip: 5 },
  { $limit: 5 }
])
==> $match first: fewer documents to sort and skip
==> expected males sorted: Ali 35, Sherif 31, Omar 30, Tamer 29, Youssef 28, Hassan 27, Mahmoud 26, Ahmed 25, Mostafa 24, Amr 23, Mohamed 22, Karim 20
==> this query returns: Hassan Tarek, Mahmoud Saad, Ahmed Ali, Mostafa Ezzat, Amr Wael

(8) total count with the page ($facet)
----------------------------------------
db.users.aggregate([
  { $match: { gender: "male" } },
  { $facet: {
      data:  [ { $sort: { age: -1, name: 1 } }, { $skip: 5 }, { $limit: 5 } ],
      total: [ { $count: "count" } ]
  } }
])
==> returns ONE document: { data: [ ...5 users... ], total: [ { count: 12 } ] }
==> total pages = Math.ceil(total / pageSize), here ceil(12 / 5) = 3
==> total is an empty array when nothing matched, so read it safely: total[0]?.count ?? 0
==> the whole result of $facet must fit in 16MB, and the stages inside a facet can't use indexes
==> another option: run a countDocuments() query in parallel with the page query

(9) performance
-----------------
==> $sort + $limit together: mongo keeps only the top N in memory (it does not sort everything)
==> an index that matches the sort removes the in-memory sort completely:
    db.users.createIndex({ age: -1, name: 1 })
==> the optimizer can also move $limit before $skip (with limit + skip) to reduce the work
==> $skip is SLOW on big values: mongo must still walk past all the skipped documents
    $skip: 100000 reads and discards 100000 documents (or index entries) before returning your page
==> the deeper the page, the slower the query
==> the 18 training users are too few to feel this, but a collection with millions of documents will

(10) better pagination for big data: keyset (range) pagination
-----------------------------------------------------------------
==> instead of skipping, remember the last item of the previous page and continue after it
==> page 1:
    db.users.aggregate([ { $sort: { _id: 1 } }, { $limit: 5 } ])
==> page 2 (lastId = the _id of the last document of page 1):
    db.users.aggregate([ { $match: { _id: { $gt: lastId } } }, { $sort: { _id: 1 } }, { $limit: 5 } ])
==> uses the _id index, so every page costs about the same
==> if you sort by another field, add _id as a tie-breaker and match on both:
    { $match: { $or: [ { age: { $lt: lastAge } }, { age: lastAge, _id: { $gt: lastId } } ] } }
==> limitations: no jumping to page 10 directly, only next / previous
==> good for: infinite scroll, feeds, "load more" buttons, big collections

(11) skip / limit in find()
-----------------------------
==> db.users.find().sort({ age: -1, name: 1 }).skip(5).limit(5)
==> in find(), the order is always sort -> skip -> limit, whatever the order you write in the chain
==> in aggregate(), the order is exactly the order of your stages
==> db.users.find().limit(5) returns the first 5 in natural order (not guaranteed)

(12) other uses
-----------------
==> the largest / smallest document: { $sort: { age: -1 } }, { $limit: 1 }
==> top 3 cities by user count:
    db.users.aggregate([
      { $group: { _id: "$city", total: { $sum: 1 } } },
      { $sort: { total: -1, _id: 1 } },
      { $limit: 3 }
    ])
==> expected with the training data: cairo 6, qalubia 4, giza 3
==> sample a few documents quickly while testing: { $limit: 10 } as the first stage

(13) common mistakes
----------------------
==> paginating without $sort (pages can repeat or miss documents)
==> sorting by a non-unique field only (add name or _id as a tie-breaker)
==> $limit before $skip in a pagination pipeline
==> $limit: 0 (error in aggregation)
==> a negative number in $skip or $limit
==> very large $skip values on big collections
==> changing the sort order between page requests

(14) in Mongoose / NestJS
---------------------------
==> User.aggregate([ { $sort: { age: -1, name: 1 } }, { $skip: (page - 1) * limit }, { $limit: limit } ])
==> User.find().sort({ age: -1, name: 1 }).skip((page - 1) * limit).limit(limit)
==> validate page and limit in your DTO: page >= 1, limit between 1 and a maximum like 100
==> always cap the limit so a client can't request 1,000,000 documents at once
==> Mongoose does not cast types in aggregate(), so convert numbers from query strings with Number() first

(15) comparison with SQL
--------------------------
SQL                                   Mongo
SELECT ... ORDER BY age DESC          { $sort: { age: -1 } }
LIMIT 5                               { $limit: 5 }
OFFSET 5                              { $skip: 5 }
LIMIT 5 OFFSET 5                      { $skip: 5 }, { $limit: 5 }
==> the SQL offset has the same performance problem, and keyset pagination is the common fix there too

(16) rules of thumb
---------------------
==> $match -> $sort -> $skip -> $limit is the standard pagination order
==> always add a unique tie-breaker to the sort
==> use an index that matches the sort
==> for small pages and small collections, skip / limit is fine
==> for deep paging on big data, use keyset pagination
==> always cap the maximum limit