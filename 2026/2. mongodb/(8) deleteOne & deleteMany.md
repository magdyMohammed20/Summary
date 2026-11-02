(1) delete first single record or document
---------------------------------------------
==> db.users.deleteOne({id: 100}) // delete document that have id 100
==> db.users.deleteOne({}) // delete first document from the collection

(2) delete multiple records or documents from collection
----------------------------
==> db.users.deleteMany({name:'magdy'}) // delete all documents that have name magdy
==> db.users.deleteMany({}) // delete all documents from the collection

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(3) Safety Precautions
-----------------------
==> NEVER run deleteMany({}) without testing first
==> ALWAYS run find({}) with same filter to preview what will be deleted
==> Use transactions carefully or soft deletes for critical data
==> Be extra cautious in production environments

(4) findOneAndDelete
--------------------
==> Deletes a single document AND returns the deleted document
==> Useful for: returning data after deletion, auditing, undo mechanisms
==> Returns null if no document matches

==> Example:
    db.users.findOneAndDelete({ email: "temp@example.com" })

(5) deleteOne/deleteMany vs drop() vs dropDatabase()
----------------------------------------------------
| Operation | What it does | Can be undone? | Notes |
|---|---|---|---|
| `deleteOne(filter)` | Deletes first matching document | No (hard delete) | Collection remains |
| `deleteMany(filter)` | Deletes all matching documents | No (hard delete) | Collection remains |
| `db.collection.drop()` | Drops entire collection + indexes | No | Collection removed completely |
| `db.dropDatabase()` | Drops entire database | No | All collections + data removed |

(6) Soft Delete Pattern (Recommended for Critical Data)
--------------------------------------------------------
==> Instead of deleting, mark as deleted
==> Add a field like `deletedAt` or `isDeleted`
==> Filter out deleted documents in queries

==> Example:
    // Soft delete
    db.users.updateOne({ _id: 123 }, { $set: { deletedAt: new Date(), isDeleted: true } })

    // Query active users only
    db.users.find({ deletedAt: { $exists: false }, isDeleted: { $ne: true } })

==> Benefits: audit trail, easy recovery, preserves relationships
