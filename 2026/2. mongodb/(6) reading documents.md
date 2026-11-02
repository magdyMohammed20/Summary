(1) insert one
-----------------
==> db.users.insertOne({name:'magdy'})

(2) insert many
-----------------
==> db.users.insertMany([{name:'magdy'} , {name: 'hossam'}])

(3) find all data
------------------
==> db.users.find()

(4) return first inserted document
------------------
==> db.users.findOne()

(5) find multiple data
--------------------------------
==> db.users.find({name: 'magdy'}) // find all records with name magdy

(6) find single data
----------------------
==> db.users.findOne({gender: 'male'}) // find first record with gender male
==> db.users.findOne({_id: ObjectId("6ad3f318e0667f6168db1441")}) // find record with specific id

(7) find with AND
--------------------
==> db.users.findOne({name: 'magdy' , gender: 'male'}) // find first record with name 'magdy' and gender male
==> db.users.find({name: 'magdy' , gender: 'male'}) // find all records with name 'magdy' and gender male

(8) projection
----------------
==> mechanism used to specify which fields of a document should be included or excluded from the result set when performing a query
==> for exlude field set value to 0 or false and if include set value to 1 or true
==> EX: db.users.find({gender:'male'} , {gender:false}) // find record that have gender male and exclude the gender field from search result
==> EX: db.users.find({gender:'male'} , {gender:0}) // find record that have gender male and exclude the gender field from search result
==> EX: db.users.find({gender:'male'} , {_id: 0 , gender: 0}) // find record that have gender male and exclude the gender and _id fields from search result

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(9) Comparison Operators
-------------------------
==> $eq - Equal to (same as default)
==> $ne - Not equal to
==> $gt - Greater than
==> $gte - Greater than or equal
==> $lt - Less than
==> $lte - Less than or equal

==> Examples:
    db.users.find({ age: { $gt: 25 } })
    db.users.find({ age: { $gte: 25, $lte: 35 } }) // between 25 and 35

(10) Logical Operators
-----------------------
==> $and - All conditions must match (often implicit)
==> $or - At least one condition must match
==> $not - Inverts the condition
==> $nor - None of the conditions match

==> Examples:
    db.users.find({ $or: [{ name: "magdy" }, { age: { $gt: 30 } }] })
    db.users.find({ age: { $not: { $lt: 18 } } })

(11) Sorting, Limiting, Skipping (Pagination)
----------------------------------------------
==> .sort({ field: 1 })  // ascending
==> .sort({ field: -1 }) // descending
==> .limit(n)           // limit results
==> .skip(n)            // skip results

==> Example (pagination):
    // Page 2, 5 items per page: skip 5, limit 5
    db.users.find().sort({ createdAt: -1 }).skip(5).limit(5)

(12) Projection Deep Dive
--------------------------
==> Include/Exclude rules:
    • Can include specific fields: { name: 1, age: 1 }
    • Can exclude specific fields: { password: 0 }
    • Cannot mix include/exclude except for _id: { name: 1, _id: 0 } is OK
    • Works with nested fields: { "address.city": 1 }

(13) findOne() vs find() Return Types
--------------------------------------
==> find() -> returns a Cursor (can iterate, chain methods)
==> findOne() -> returns a single document object OR null (no cursor)
==> This is why findOne() can't use .sort()/.limit() the same way directly
