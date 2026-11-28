(1) unique index
------------------
==> used to prevent duplicate values for a specific field
==> mongo rejects any insert or update that creates a duplicate value
==> the default _id index is already unique

(2) syntax
------------
==> db.users.createIndex({ email: 1 }, { unique: true })
==> when inserting a duplicate email mongo rejects it
==> the 1 or -1 direction does not affect uniqueness

(3) example
-------------
db.users.createIndex({ email: 1 }, { unique: true })
db.users.insertOne({ name: "ali", email: "ali@mail.com" })   // ok
db.users.insertOne({ name: "omar", email: "ali@mail.com" })  // error

==> error: MongoServerError: E11000 duplicate key error collection: test.users index: email_1 dup key: { email: "ali@mail.com" }
==> E11000 is the duplicate key error code (handle it in your backend and return 409 Conflict)
==> the same error happens on updates:
    db.users.updateOne({ name: "omar" }, { $set: { email: "ali@mail.com" } })

(4) creating it on existing data
----------------------------------
==> if the collection already has duplicate values, createIndex fails
==> you must clean or delete the duplicates first, then create the index
==> find duplicates with aggregation:
    db.users.aggregate([
      { $group: { _id: "$email", count: { $sum: 1 }, ids: { $push: "$_id" } } },
      { $match: { count: { $gt: 1 } } }
    ])

(5) missing fields and null
-----------------------------
==> a missing field is indexed as null
==> so only ONE document can be without the field (or with null), the second one fails
==> db.users.insertOne({ name: "a" })  // ok
==> db.users.insertOne({ name: "b" })  // E11000 (both have email = null)
==> solution: use a partial index (see 6)

(6) unique + partial index
----------------------------
==> enforce uniqueness only on documents that match a condition
==> db.users.createIndex(
      { email: 1 },
      { unique: true, partialFilterExpression: { email: { $exists: true } } }
    )
==> documents without email are ignored by the index, so many of them are allowed
==> useful for optional fields (phone, nationalId)
==> sparse: true is the older option, partial is preferred

(7) case sensitivity
----------------------
==> by default "Ali@mail.com" and "ali@mail.com" are DIFFERENT values
==> to make it case-insensitive use collation:
    db.users.createIndex(
      { email: 1 },
      { unique: true, collation: { locale: "en", strength: 2 } }
    )
==> or normalize the email to lowercase before saving (simpler and common)

(8) unique with arrays (multikey)
-----------------------------------
==> uniqueness is checked across different documents, not inside the same document
==> a single document may repeat a value in its own array
==> two different documents cannot share the same array value

(9) insertMany behavior
--------------------------
==> default (ordered: true): stops at the first duplicate, earlier documents stay inserted
==> ordered: false: continues inserting the others and reports the errors at the end
==> db.users.insertMany([...], { ordered: false })

(10) verify
-------------
==> db.users.getIndexes()
==> the index shows: { v: 2, key: { email: 1 }, name: "email_1", unique: true }

(11) drop it
--------------
==> db.users.dropIndex({ email: 1 })
==> or by name: db.users.dropIndex("email_1")

(12) notes
------------
==> unique index vs $jsonSchema validator: a validator checks the document shape, it cannot check uniqueness. Only a unique index does
==> it is enforced by the database, so it is safe against race conditions (two requests inserting the same email at the same time). Checking with find() first in your code is NOT safe
==> a unique index is also a normal index, so it speeds up queries on that field
==> same cost as any index: slower writes, more disk and RAM
==> typical fields: email, username, phone, nationalId, slug, sku