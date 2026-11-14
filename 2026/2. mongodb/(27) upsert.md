(1) upsert
------------
==> combined operation of insert and update it allows you update an existing document or insert a new document if it doesn't exist based on specified query


    db.users.updateOne(
        { email: "ann@example.com" },
        { $set: { name: "Ann" } },
        { upsert: true }
    )


2. Where upsert works
-----------------------
- updateOne(filter, update, { upsert: true })	      yes
- updateMany(filter, update, { upsert: true })	      yes (inserts at most one document)
- replaceOne(filter, doc, { upsert: true })	          yes
- findOneAndUpdate(..., { upsert: true })	          yes
- findOneAndReplace(..., { upsert: true })	          yes
- bulkWrite (updateOne, updateMany, replaceOne ops)	  yes
- insertOne / insertMany	                          no (they always insert)