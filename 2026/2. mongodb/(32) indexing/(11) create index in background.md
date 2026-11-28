(1) the problem
-----------------
==> building an index on a big collection takes time (mongo reads every document)
==> the question: can the app keep reading and writing the collection while the index is being built?
==> the answer depends on the mongo version

(2) before mongo 4.2 (old behavior)
-------------------------------------
==> foreground build (the default):
    - fast and compact index
    - locks the whole database while building (blocks reads and writes)
==> background build:
    - db.users.createIndex({ email: 1 }, { background: true })
    - does NOT block reads and writes
    - slower, and the index may be less compact
==> so in old versions you had to remember to add background: true on production

(3) from mongo 4.2 and later (current behavior)
-------------------------------------------------
==> the background option is IGNORED (no need to write it)
==> every index build uses a new optimized process
==> the build takes an exclusive lock only at the START and at the END
==> during the rest of the build, reads and writes on the collection continue normally
==> db.users.createIndex({ email: 1 })   // safe to run on a live collection

(4) what still happens during the build
-----------------------------------------
==> the shell command waits until the build finishes, but the database is not blocked
==> the build uses CPU, disk I/O and memory, so the server can get slower
==> operations that change the collection structure wait or fail (drop collection, collMod, dropIndexes ...)
==> the collection stays usable, but the new index is NOT used by queries until the build finishes
==> unique index: if duplicates are found, the build fails at the end and no index is created
==> a very long build can be slowed more if the server is busy

(5) replica set (4.4 and later)
---------------------------------
==> the index builds at the same time on the primary and the secondaries
==> before 4.4 the primary built first, then the secondaries built it later (replication lag risk)
==> commitQuorum: how many members must be ready before the build is committed
    db.runCommand({
      createIndexes: "users",
      indexes: [{ key: { email: 1 }, name: "email_1" }],
      commitQuorum: "majority"
    })
==> the default is "votingMembers" (all data-bearing voting members)
==> check your version in the docs for the exact options

(6) build several indexes together
------------------------------------
==> db.users.createIndexes([ { email: 1 }, { country: 1, age: 1 } ])
==> one scan of the collection builds all the indexes, which is faster than building them one by one

(7) monitor the build
-----------------------
==> db.currentOp({ msg: /Index Build/ })
==> look for the progress field: { done: ..., total: ... }
==> the exact filter can differ by version, so check the docs for your version

(8) cancel a build
--------------------
==> get the opid from currentOp, then:
    db.killOp(opid)
==> in 4.4 and later you can also stop it by dropping the in-progress index by name:
    db.users.dropIndex("email_1")
==> check your version for what is allowed on secondaries

(9) memory limit
------------------
==> maxIndexBuildMemoryUsageMegabytes: the RAM a build can use (the default is 200 MB)
==> if the build needs more, it uses temporary files on disk (slower)
==> an admin can raise it for a big build if the server has free RAM

(10) best practices on production
-----------------------------------
==> build the index in off-peak hours
==> check free disk space first (the index needs space, plus temporary files)
==> test on staging with data of a similar size first
==> check the load (CPU and I/O) while it runs
==> create unique indexes only after you clean the duplicates
==> after it finishes: getIndexes() and explain("executionStats") to confirm it is used

(11) in Mongoose / NestJS
---------------------------
==> Mongoose runs createIndex automatically at app startup (autoIndex is true by default)
==> on a big production collection this can slow the server on every deploy
==> in production set: mongoose.connect(uri, { autoIndex: false })
==> build the indexes manually or in a migration script instead
==> in NestJS: MongooseModule.forRoot(uri, { autoIndex: false })

(12) comparison with PostgreSQL
---------------------------------
==> normal CREATE INDEX blocks writes on the table while it builds
==> CREATE INDEX CONCURRENTLY does not block writes, but it is slower and uses more work
==> the same idea as the old foreground vs background in mongo

(13) rules of thumb
---------------------
==> mongo 4.2+: just run createIndex, you don't need background: true
==> mongo before 4.2: always use background: true on a live collection
==> an index build is safe for availability, but not free: watch the load
==> plan big builds, don't run them casually on production