(1) TTL index (Time To Live)
------------------------------
==> a special single-field index that makes mongo delete documents automatically after a period of time
==> no need to write a cron job or a cleanup script
==> typical use: sessions, OTP codes, password reset tokens, temporary logs, cache data

(2) syntax
------------
==> db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
==> the document is deleted 3600 seconds (1 hour) after the date stored in createdAt
==> the field MUST be a Date type, not a string or a number

(3) example
-------------
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 60 })
db.sessions.insertOne({ user: "ali", createdAt: new Date() })

==> after about 60 seconds (+ the delay in point 4) the document is removed automatically
==> new Date() is the current time in mongosh

(4) how the deletion works
----------------------------
==> a background thread (TTL monitor) checks the TTL indexes every 60 seconds
==> so deletion is NOT instant: the document may stay up to ~1 minute (or more under heavy load) after it expires
==> do not rely on it for exact timing: if you need exact expiry, also filter in your query
    db.sessions.find({ expiresAt: { $gt: new Date() } })
==> on a replica set the delete happens on the primary and is replicated to secondaries

(5) expire at a specific time
-------------------------------
==> use expireAfterSeconds: 0 and store the exact expiry date in the field
==> db.otps.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 })
==> db.otps.insertOne({ code: "1234", expiresAt: new Date(Date.now() + 5 * 60 * 1000) })  // expires after 5 minutes
==> useful when each document has a different lifetime

(6) rules and limits
----------------------
==> only on a SINGLE field (a compound index cannot be a TTL index)
==> the field must be a Date (or an array containing dates: the earliest date is used)
==> if the field is missing or is not a date, the document never expires
==> the _id field cannot have a TTL index
==> not supported on capped collections
==> a TTL index on a field that already has a normal index with the same key is not allowed: you cannot create two indexes on the same key pattern with different options

(7) change expireAfterSeconds
-------------------------------
==> createIndex with a new value gives an error (index already exists with different options)
==> option 1 (recommended, no rebuild):
    db.runCommand({
      collMod: "sessions",
      index: { keyPattern: { createdAt: 1 }, expireAfterSeconds: 7200 }
    })
==> option 2: drop the index and create it again

(8) TTL + partial index
-------------------------
==> expire only the documents that match a condition
==> db.logs.createIndex(
      { createdAt: 1 },
      { expireAfterSeconds: 86400, partialFilterExpression: { level: "debug" } }
    )
==> only "debug" logs are deleted after 1 day, the other logs stay forever

(9) common pattern: update the date to extend the life
--------------------------------------------------------
==> session timeout that renews on activity:
    db.sessions.updateOne({ user: "ali" }, { $set: { lastActive: new Date() } })
==> with an index on lastActive, the session expires after the period of inactivity

(10) verify
-------------
==> db.sessions.getIndexes()
==> the index shows: { key: { createdAt: 1 }, name: "createdAt_1", expireAfterSeconds: 3600 }

(11) drop it
--------------
==> db.sessions.dropIndex({ createdAt: 1 })
==> or by name: db.sessions.dropIndex("createdAt_1")

(12) notes
------------
==> expireAfterSeconds is in seconds: 60 = 1 minute, 3600 = 1 hour, 86400 = 1 day, 2592000 = 30 days
==> deletes are real deletes (data is gone), so use it only for data you are sure you don't need
==> the deletions count as normal write operations (they use I/O and appear in the oplog)
==> compare with other expiry options:
    - TTL index: automatic, per-document, delay up to ~60 seconds
    - capped collection: fixed size, oldest documents are overwritten (not time-based)
    - manual deleteMany with a cron job: full control but extra code