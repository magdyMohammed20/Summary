(1) mongodb document
---------------------
==> flexible json like format which are the fundamental units of data and analogous to rows in relational dbs 
==> is data structure composed of field-value pairs similar to json object

(2) documents is schemaless which mean each document can have different structure (fields)

(3) document supports more datatypes (Integer - string - boolean - array - object - null - date - objectId - binary data - regex - double, ...)

(4) advantages
---------------
==> flexibilty: fields can differ accross documents in same collection
==> embeded relationships: allow storing related data together in one document 
==> rich queries: mongo provides powerful query operators to work with document structures 
==> easy of use: json like syntax is intuitive for devs familiar with js and json

(5) limits of document
------------------------
==> size limit : single document can't exceed 16 MB in size if larger you should use GridFS for storing large files 
==> schema management: lack of enforced schema can lead to inconsistent data if not carefully managed

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(6) ObjectId Deep Dive
------------------------
==> ObjectId() structure (12 bytes):
    • 4 bytes - Timestamp (seconds since Unix epoch)
    • 3 bytes - Machine identifier
    • 2 bytes - Process ID
    • 3 bytes - Counter (starts random)

==> Benefits: unique across machines, sortable by creation time, no need for central ID generator

(7) Example Document with Multiple BSON Types
-----------------------------------------------
==> {
      _id: ObjectId("..."),
      name: "Magdy",           // String
      age: NumberInt(25),      // Int32
      salary: 5000.75,         // Double
      isActive: true,          // Boolean
      tags: ["node", "mongo"], // Array
      address: { city: "Cairo", country: "Egypt" }, // Embedded Object
      createdAt: new Date(),   // Date
      bio: null,               // Null
      profilePic: BinData(0, "...") // Binary (concept)
    }

(8) GridFS (For Files > 16MB)
-----------------------------
==> What: Specification for storing large files in MongoDB
==> Why: Document size limit is 16MB. GridFS splits files into 255KB chunks
==> Collections used: `fs.files` (metadata) and `fs.chunks` (binary data)
==> Use cases: Images, videos, audio files, large PDFs
==> Note: For most web apps, cloud storage (S3, Cloudinary) is often preferred

(9) Schema Validation with $jsonSchema
---------------------------------------
==> MongoDB allows enforcing rules while keeping flexibility
==> Can validate on insert/update
==> Example idea:
    db.createCollection("users", {
      validator: {
        $jsonSchema: {
          bsonType: "object",
          required: ["name", "email"],
          properties: {
            name: { bsonType: "string" },
            email: { bsonType: "string", pattern: "^.+@.+\..+$" },
            age: { bsonType: "int", minimum: 0 }
          }
        }
      },
      validationAction: "error" // or "warn"
    })
