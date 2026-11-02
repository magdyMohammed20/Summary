(1) MongoDB 
-----------
==> is an open-source, document-oriented NoSQL database. Unlike traditional relational databases that store data 
in tables and rows, MongoDB stores data in flexible, JSON-like documents. This makes it ideal for handling complex, 
unstructured, and rapidly evolving data.

(2) MongoDB is a non-relational NoSQL database

(3) Collection in MongoDB like table in sql databases

(4) document in MongoDB like table row in sql databases 

(5) document consist of fields and fields consist of key/value pair

(5) for mongodb not have pre-defined schema so each document can have different structure/fields not must all documents to have same fields

(6) in mongodb we can store the related data in same document this is makes querying data faster 

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(7) SQL vs NoSQL Comparison
---------------------------
| Feature | SQL (Relational) | NoSQL (MongoDB) |
|---|---|---|
| Structure | Tables, Rows, Columns | Collections, Documents (JSON-like) |
| Schema | Fixed, predefined schema | Dynamic, schemaless |
| Relationships | Strongly relational (JOINs) | Embedded or referenced |
| Scaling | Vertical (increase server power) | Horizontal (sharding across servers) |
| Transactions | ACID transactions supported strongly | Supports multi-document ACID transactions (modern MongoDB) |
| Query Language | SQL | MongoDB Query Language (MQL) |
| Best For | Banking, ERP, highly relational data | E-commerce, social feeds, logs, rapidly evolving apps |

(8) When to Use MongoDB
-----------------------
==> Use MongoDB when:
    • Data structure evolves frequently
    • You need to store hierarchical/nested data
    • You need horizontal scalability
    • You're building catalog-like apps (products with varying attributes)
    • You want faster development with JSON-like objects

==> Avoid/Consider SQL when:
    • Complex multi-table transactions are critical
    • Data is highly normalized with strict relationships
    • Strong consistency across many entities is required

(9) MongoDB Ecosystem
----------------------
==> mongosh - MongoDB Shell for running queries from terminal
==> MongoDB Compass - GUI tool to visually browse collections/documents
==> MongoDB Atlas - Fully managed cloud database (free tier available)
==> MongoDB Drivers - Connect apps (Node.js, Python, Java, etc.) to MongoDB

(10) The _id Field
-------------------
==> Every document in MongoDB has a unique `_id` field by default
==> If not provided, MongoDB auto-generates an `ObjectId`
==> Acts as the primary key for the document
==> ObjectId is 12-byte hex string, globally unique and time-sortable
