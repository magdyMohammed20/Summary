(1) run mongo shell
---------------------
==> brew services start mongodb-community@8.0     # start the server in the background
==> brew services list                             # confirm it says "started"
==> mongosh                                        # open the shell

(2) list all available databases that have at least one collection and at least one document
--------------------------------------------------------------------------------------------------
==> show dbs

(3) list current selected db
------------------------------
==> db

(4) show collection of current selected db
-------------------------------------------------
==> show collections

(5) select database (if not exist will create new one and select it)
----------------------------------------------------------------------------
==> use db_name

(6) create collection and insert data
------------------------------------------
==> db.users.insertOne({id: 1 , name:'magdy'})

(7) drop database
------------------
==> db.dropDatabase()




------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(8) Local vs MongoDB Atlas
---------------------------
| Aspect | Local (mongod/mongosh) | MongoDB Atlas (Cloud) |
|---|---|---|
| Setup | Install locally with Homebrew | Create cluster on mongodb.com |
| Access | localhost:27017 | Via internet with connection string |
| Free Tier | Always free | Free M0 cluster available |
| Use Case | Learning/Development | Production/Team collaboration |
| Security | Minimal by default locally | IP whitelist, users/roles, TLS by default |

(9) Connection String Structure
--------------------------------
==> Format:
    mongodb://[username:password@]host[:port]/[database][?options]
    mongodb+srv://[username:password@]cluster.mongodb.net/[database][?retryWrites=true&w=majority]

==> Parts:
    • mongodb:// or mongodb+srv:// (SRV for Atlas)
    • credentials (optional locally, usually required on Atlas)
    • host/cluster address
    • database name (optional)
    • query params (options like authSource, retryWrites)

(10) DB Creation Nuance
------------------------
==> `use mydb` does NOT create a database immediately
==> The database is only created when you insert the FIRST document into a collection
==> Similarly, collections aren't persisted until data exists
==> Use `show dbs` to see only databases with at least one collection containing documents

(11) Common Gotchas & Tips
--------------------------
==> DB/Collection names are case-sensitive
==> Avoid spaces and special characters
==> System collections start with `system.` (don't modify them)
==> `test` DB is used by default if none selected
==> When connecting from apps, always use environment variables for credentials
