1. Removing fields with
------------------------
==> $unset deletes a field from documents. The value you give it is ignored, so by convention people use "" (or 1, true).

    // Remove one field from one document
    db.users.updateOne({ name: "john" }, { $unset: { age: "" } })

    // Remove several fields at once
    db.users.updateOne({ name: "john" }, { $unset: { age: "", gender: "" } })

    // Remove from ALL documents
    db.users.updateMany({}, { $unset: { age: "" } })

    // Remove a nested field (dot notation)
    db.users.updateOne({ name: "john" }, { $unset: { "address.street": "" } })


2. Behavior to know
--------------------
==> Missing field: no error, nothing happens (modifiedCount: 0).
==> $unset vs $set: null: $set: { age: null } keeps the field with a null value. $unset removes it entirely. They behave differently in queries: { age: null } matches both null and missing fields, but { age: { $exists: false } } matches only missing ones.
==> Array elements are not removed: on an array position, $unset sets the element to null and keeps the array length.


3. Renaming fields with $rename
---------------------------------

    // Syntax: { $rename: { <oldName>: <newName> } }
    db.users.updateMany({}, { $rename: { gender: "sex" } })

    // Rename several fields
    db.users.updateMany({}, { $rename: { gender: "sex", name: "fullName" } })

    // Rename a nested field
    db.users.updateMany({}, { $rename: { "address.country": "address.nation" } })

4. Moving a field between levels
----------------------------------

    // Move city up to the top level
    db.users.updateMany({}, { $rename: { "address.city": "city" } })

    // Move a top-level field into the address subdocument
    db.users.updateMany({}, { $rename: { zip: "address.zip" } })