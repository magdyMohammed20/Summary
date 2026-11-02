(1) update single record or document
--------------------------
==> db.users.updateOne(
        {_id: 100},
        { $set : {age : 50 , gender: 'female'}}
    ) // find first record with id 100 and update age to 50 and gender to female

(2) update many records or document
---------------------------
==> db.users.updateMany(
        {gender: 'male'},
        {$set: {age: 24}}
    ) // find all records that have gender male and set age of them to 24

(3) replace specific record or document
------------------------------------------
==> db.users.replaceOne({name:'mego2'} , {}) // reset or replace first finded record that have name mego2
==> db.users.replaceOne({name:'mego2'} , {age: 30}) // replace first finded record that have name mego2 by {age : 30}



------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(4) Update Operators ($set and others)
----------------------------------------
==> $set - Set/update a field value
==> $inc - Increment/decrement numeric value
==> $mul - Multiply numeric value
==> $unset - Remove a field from document
==> $rename - Rename a field

==> Examples:
    db.users.updateOne({ _id: 1 }, { $inc: { age: 1 } })      // increment
    db.users.updateOne({ _id: 1 }, { $unset: { tempField: "" } }) // remove field
    db.users.updateOne({ _id: 1 }, { $rename: { oldName: "newName" } })

(5) Array Update Operators
---------------------------
==> $push - Add element to end of array (allows duplicates)
==> $addToSet - Add element only if it doesn't already exist
==> $pull - Remove all elements matching a condition/value
==> $pop - Remove first (-1) or last (1) element
==> $each - Used with $push/$addToSet to add multiple elements

==> Examples:
    db.users.updateOne({ _id: 1 }, { $push: { hobbies: "reading" } })
    db.users.updateOne({ _id: 1 }, { $addToSet: { hobbies: "reading" } }) // no duplicate
    db.users.updateOne({ _id: 1 }, { $pull: { hobbies: "gaming" } })
    db.users.updateOne({ _id: 1 }, { $push: { hobbies: { $each: ["swim", "run"] } } })

(6) upsert Option
------------------
==> upsert: true -> If no document matches filter, insert a new document
==> Combines update + insert behavior
==> With $setOnInsert you can set fields only on insert

==> Example:
    db.users.updateOne(
      { email: "test@example.com" },
      { $set: { lastLogin: new Date() }, $setOnInsert: { createdAt: new Date() } },
      { upsert: true }
    )

(7) updateOne/Many vs replaceOne - Key Differences
---------------------------------------------------
| Aspect | updateOne/Many | replaceOne |
|---|---|---|
| Scope | Modifies only specified fields | Replaces entire document |
| Unspecified fields | Kept as-is | Removed (lost) |
| Operators | Uses update operators ($set, $inc...) | Just pass new document |
| _id | Preserved | Must be preserved or will be lost/wrong |
| Use case | Partial updates | Full document replacement |

(8) Understanding Update Results
---------------------------------
==> updateOne returns acknowledgment object:
    {
      acknowledged: true,
      matchedCount: 1,    // documents matched filter
      modifiedCount: 1,   // documents actually changed
      upsertedId: null,   // set if upsert created document
      upsertedCount: 0
    }

==> Always check matchedCount/modifiedCount in real apps
