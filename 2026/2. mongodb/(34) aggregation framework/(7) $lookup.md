(1) $lookup
-------------
==> joins documents from ANOTHER collection into the current pipeline (like a SQL LEFT OUTER JOIN)
==> for each input document, mongo finds the matching documents in the other collection
==> the matches are added to the input document as an ARRAY field
==> the other collection must be in the same database
==> use case: a post with its author, a user with their orders, an order with its product details

(2) sample data
-----------------
db.posts.insertMany([
  { title: "Intro to Mongo",    authorEmail: "ahmed@train.com",   views: 120 },
  { title: "Indexes explained", authorEmail: "ahmed@train.com",   views: 300 },
  { title: "NestJS basics",     authorEmail: "sara@train.com",    views: 210 },
  { title: "React tips",        authorEmail: "mohamed@train.com", views: 90  },
  { title: "Orphan post",       authorEmail: "nobody@train.com",  views: 5   }
])

==> users: the 18 training users (Ahmed, Sara and Mohamed are the authors)
==> "Orphan post" has no matching user on purpose, to see the unmatched case
==> a new collection has no validator, so additionalProperties: false does not affect it

(3) basic syntax (equality match)
-----------------------------------
db.posts.aggregate([
  { $lookup: {
      from: "users",                 // the other collection
      localField: "authorEmail",     // field in the current (posts) documents
      foreignField: "email",         // field in the "from" (users) documents
      as: "author"                   // name of the new array field
  } }
])

==> every post gets an "author" ARRAY with the matching user documents
==> "Intro to Mongo" -> author: [ { Ahmed Ali full document } ]
==> "Orphan post" -> author: [] (empty array, the post is NOT removed: left join)
==> the result is ALWAYS an array, even when there is only one match

(4) flatten the array with $unwind
------------------------------------
db.posts.aggregate([
  { $lookup: { from: "users", localField: "authorEmail", foreignField: "email", as: "author" } },
  { $unwind: "$author" }
])

==> one document per match, "author" becomes an object
==> documents with an empty array are REMOVED (the orphan post disappears, like an inner join)
==> to keep them: { $unwind: { path: "$author", preserveNullAndEmptyArrays: true } }
==> alternative without $unwind: { $addFields: { author: { $first: "$author" } } } (or $arrayElemAt: ["$author", 0])

(5) shape the output
----------------------
db.posts.aggregate([
  { $lookup: { from: "users", localField: "authorEmail", foreignField: "email", as: "author" } },
  { $unwind: "$author" },
  { $project: { _id: 0, title: 1, views: 1, authorName: "$author.name", city: "$author.city" } }
])

==> expected:
    Intro to Mongo     120  Ahmed Ali      cairo
    Indexes explained  300  Ahmed Ali      cairo
    NestJS basics      210  Sara Ahmed     cairo
    React tips         90   Mohamed Samir  cairo
==> the orphan post is not returned (removed by $unwind)
==> project only the fields you need: a full user document inside every post makes the result big

(6) the other direction: users with their posts
-------------------------------------------------
db.users.aggregate([
  { $lookup: { from: "posts", localField: "email", foreignField: "authorEmail", as: "posts" } },
  { $match: { posts: { $ne: [] } } },
  { $project: { _id: 0, name: 1, postsCount: { $size: "$posts" }, totalViews: { $sum: "$posts.views" } } }
])

==> expected:
    Ahmed Ali      postsCount 2, totalViews 420
    Mohamed Samir  postsCount 1, totalViews 90
    Sara Ahmed     postsCount 1, totalViews 210
==> users without posts get posts: [] and are removed by the $match
==> "$posts.views" reads the views of every post as an array, and $sum adds them
==> your own users (like megoLast) have no posts, so they are filtered out too

(7) lookup with a pipeline (conditions, let)
----------------------------------------------
db.users.aggregate([
  { $match: { city: "cairo" } },
  { $lookup: {
      from: "posts",
      let: { userEmail: "$email" },              // variables from the current document
      pipeline: [
        { $match: { $expr: { $and: [
            { $eq: ["$authorEmail", "$$userEmail"] },
            { $gt: ["$views", 100] }
        ] } } },
        { $project: { _id: 0, title: 1, views: 1 } }
      ],
      as: "popularPosts"
  } },
  { $match: { popularPosts: { $ne: [] } } },
  { $project: { _id: 0, name: 1, popularPosts: 1 } }
])

==> inside the sub-pipeline, use $$userEmail for the OUTER variable and "$field" for the inner (posts) field
==> use $expr to compare fields inside the sub-pipeline
==> expected:
    Ahmed Ali   -> Intro to Mongo (120), Indexes explained (300)
    Sara Ahmed  -> NestJS basics (210)
    (Mohamed Samir has only 90 views, so his list is empty and he is removed)
==> a sub-pipeline can filter, sort, limit and project the joined documents, so only the needed data comes back
==> example: the latest 2 posts per user: add { $sort: { views: -1 } }, { $limit: 2 } inside the sub-pipeline
==> use it for non-equality joins, extra conditions, and to reduce the size of the joined array

(8) combine localField / foreignField with a pipeline
-------------------------------------------------------
==> newer versions (5.0 and later) let you use localField + foreignField AND a pipeline together
==> older versions allow only one of the two forms
==> check the docs for the version you run

(9) lookup on an array field
------------------------------
==> if localField is an array, mongo matches every element of the array
==> example: orders: { items: ["A1", "B7"] } joined with products on sku, returns the products of ALL the elements
==> the matches come back in a single array (the order is not guaranteed)
==> this is the usual way to join a list of ids to the documents they point to

(10) join result types and matching rules
-------------------------------------------
==> matching is by exact value AND type: the string "abc" does not match an ObjectId("abc...")
==> store ids with the same type in both collections (a common bug: ObjectId on one side, string on the other)
==> if the local field is missing or null, it matches foreign documents where the field is also null or missing
==> unmatched documents keep an empty array (left join behavior)

(11) performance (very important)
-----------------------------------
==> $lookup runs a query on the foreign collection for EACH input document
==> create an INDEX on the foreignField: db.posts.createIndex({ authorEmail: 1 })
==> without it, every input document triggers a full collection scan of the other collection (very slow on big data)
==> use $match (and $limit) BEFORE $lookup, so fewer documents are joined
==> filter and project inside the sub-pipeline form to avoid loading big arrays
==> $lookup followed by $unwind on the same field is optimized by mongo (it avoids building the big array)
==> the "from" collection must not be sharded in older versions (check the docs for your version, newer versions relaxed it)
==> check with explain("executionStats") and look at the lookup stage and its index use

(12) limits
-------------
==> every output document is limited to 16 MB, and the "as" array counts toward it
==> a document with thousands of matches can break the limit: use the pipeline form with $limit, or $group to summarize inside the sub-pipeline
==> $lookup can not be used inside $facet in some forms (check the docs)
==> $lookup is a join, but MongoDB is not a relational database: if you join the same data on every request, consider embedding it

(13) when to embed, when to reference
---------------------------------------
==> embed: data read together and rarely changed independently (an address inside a user)
==> reference + $lookup: data shared by many documents, or that grows without limit (posts of a user)
==> $lookup is a fallback for reporting and occasional joins, not a replacement for good data modeling
==> in SQL a join is the normal way to read related tables, in Mongo the model should answer most queries without joins

(14) common mistakes
----------------------
==> forgetting that "as" is an ARRAY (author.name does not work before $unwind)
==> using the Mongoose model name instead of the real collection name in "from" (Mongoose pluralizes and lowercases)
==> types do not match (ObjectId vs string)
==> no index on foreignField
==> joining before filtering
==> $unwind without preserveNullAndEmptyArrays and then wondering where some documents went
==> loading full documents when you need two fields

(15) in Mongoose / NestJS
---------------------------
==> populate(): Mongoose runs a second query and joins in the application
    Post.find().populate("author")   // needs ref in the schema, uses ObjectId references
==> $lookup: the join runs on the database in one query
    Post.aggregate([ { $lookup: { from: "users", localField: "authorId", foreignField: "_id", as: "author" } }, { $unwind: "$author" } ])
==> in aggregate() Mongoose does NOT cast types: convert a string id with new mongoose.Types.ObjectId(id)
==> use populate for simple reads, $lookup for filtering/sorting by joined fields, reports and big joins

(16) comparison with SQL
--------------------------
SQL                                          Mongo
SELECT * FROM posts p                        db.posts.aggregate([
LEFT JOIN users u ON u.email = p.authorEmail   { $lookup: { from: "users", localField: "authorEmail", foreignField: "email", as: "author" } }
                                             ])
INNER JOIN                                   $lookup + $unwind
LEFT JOIN                                    $lookup + $unwind with preserveNullAndEmptyArrays: true
JOIN ... ON a.x = b.y AND b.views > 100      $lookup with let + pipeline
==> SQL joins are optimized by the database planner, $lookup is a pipeline stage with the rules above

(17) clean up
---------------
==> db.posts.drop()
==> db.users.deleteMany({ email: /@train\.com$/ })