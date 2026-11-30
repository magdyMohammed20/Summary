(1) why a custom role
-----------------------
==> built-in roles are often too broad: readWrite includes creating and dropping collections and indexes
==> a custom role gives exactly the actions you choose, on exactly the resources you choose
==> use it for: a read-only support user, an app user that cannot change indexes or validators, a migration user, a user that sees one collection only
==> least privilege: start from nothing and add only what is needed

(2) syntax
------------
db.createRole({
  role: "<name>",
  privileges: [
    { resource: { db: "<db>", collection: "<collection>" }, actions: [ "<action>", ... ] }
  ],
  roles: [ ],                              // roles to inherit (can be empty)
  authenticationRestrictions: [ ... ]      // optional
})
==> role: the name (it cannot be the same as a built-in role name)
==> privileges: a list of { resource, actions }, each one says WHAT you can do on WHAT
==> roles: other roles whose privileges are added to this one
==> run it in the database where the role should live (use test, then db.createRole)
==> result: { ok: 1 }

(3) who can create roles
--------------------------
==> the logged-in user needs the createRole action on that database
==> roles that include it: userAdmin (on that database), dbOwner, userAdminAnyDatabase, root
==> otherwise: MongoServerError[Unauthorized]: not authorized on test to execute command { createRole ... }
==> log in as your admin first: mongosh -u admin -p --authenticationDatabase admin

(4) resources (the "on what" part)
------------------------------------
{ db: "test", collection: "users" }     one collection
{ db: "test", collection: "" }          every collection in test
{ db: "", collection: "users" }         the collection users in ANY database
{ db: "", collection: "" }              every collection in every database (not system collections)
{ cluster: true }                       cluster-level operations
==> an empty string "" means "all", not "none"
==> db and collection must both be written, even when one is ""

(5) actions (the "what you can do" part)
------------------------------------------
read and write:   find, insert, update, remove
indexes:          createIndex, dropIndex, listIndexes
collections:      createCollection, dropCollection, listCollections, collMod, renameCollectionSameDB
info:             collStats, dbStats
users and roles:  createUser, createRole, grantRole, revokeRole, viewUser, viewRole
==> there are many more actions: check the docs for the full list for your version
==> a wrong action name gives an error: Unrecognized action privilege string

useful mappings (check the docs for your version):
==> aggregate() on a collection needs find on it
==> $lookup needs find on the "from" collection too
==> $out needs insert and remove on the target (and createCollection if it does not exist), $merge needs insert and update
==> show collections / the driver listing collections needs listCollections
==> changing the validator ($jsonSchema) needs collMod

(6) example 1: read-only on one collection
--------------------------------------------
use test
db.createRole({
  role: "usersReader",
  privileges: [
    { resource: { db: "test", collection: "users" }, actions: [ "find" ] }
  ],
  roles: []
})
==> a user with this role can read test.users and nothing else
==> not the posts collection, not other databases, no insert, update or delete

(7) example 2: app role (data only, no admin actions)
-------------------------------------------------------
use test
db.createRole({
  role: "appDataAccess",
  privileges: [
    { resource: { db: "test", collection: "" }, actions: [ "find", "insert", "update", "remove", "listCollections" ] }
  ],
  roles: []
})
==> the app reads and writes the data in every collection of test
==> it cannot create indexes, drop collections, or change your $jsonSchema validator (no createIndex, dropCollection, collMod)
==> if Mongoose autoIndex or autoCreate is on, the app needs createIndex and createCollection too: turn them off in production and do index changes with a migration user

(8) example 3: migration role (schema changes only)
-----------------------------------------------------
use test
db.createRole({
  role: "schemaManager",
  privileges: [
    { resource: { db: "test", collection: "" }, actions: [ "createCollection", "createIndex", "dropIndex", "collMod", "listCollections", "listIndexes" ] }
  ],
  roles: []
})
==> used by your migration scripts or CI job: it can create indexes and change validators, but it cannot read or write the data
==> add find only if the scripts must read data

(9) example 4: inherit a built-in role and add one privilege
--------------------------------------------------------------
use test
db.createRole({
  role: "supportAgent",
  privileges: [
    { resource: { db: "test", collection: "orders" }, actions: [ "update" ] }
  ],
  roles: [ { role: "read", db: "test" } ]
})
==> supportAgent can read everything in test (inherited) and update only orders
==> inheritance adds privileges: the role gets its own plus all the inherited ones
==> a role created in a non-admin database can inherit only roles from that same database

(10) example 5: one role for several databases (create it in admin)
----------------------------------------------------------------------
use admin
db.createRole({
  role: "multiDbReader",
  privileges: [
    { resource: { db: "test", collection: "users" }, actions: [ "find" ] },
    { resource: { db: "reports", collection: "" }, actions: [ "find" ] }
  ],
  roles: []
})
==> a role created in admin can have privileges on any database, and on the cluster
==> a role created in admin can also inherit roles from other databases
==> assign it with the database written: { role: "multiDbReader", db: "admin" }

(11) example 6: hide fields with a view
-----------------------------------------
==> roles work on collections, not on fields: you cannot say "name yes, email no"
use test
db.createView("usersPublic", "users", [ { $project: { _id: 0, name: 1, city: 1, skills: 1 } } ])
db.createRole({
  role: "publicUsersReader",
  privileges: [ { resource: { db: "test", collection: "usersPublic" }, actions: [ "find" ] } ],
  roles: []
})
==> a user with only this role can read usersPublic, and cannot read users (no email, no age)

(12) role names and references
--------------------------------
==> a role is identified by its name AND its database: usersReader@test
==> role "usersReader" in test and "usersReader" in admin are two different roles
==> when you assign a role of the same database, a string is enough: roles: [ "usersReader" ]
==> otherwise use the object form: roles: [ { role: "usersReader", db: "test" } ]
==> a role from another database must be written with its db, or you get: No role named usersReader@<db>

(13) assign the role to a user
--------------------------------
use test
db.createUser({
  user: "support",
  pwd: passwordPrompt(),
  roles: [ { role: "usersReader", db: "test" } ]
})
==> or to an existing user: db.grantRolesToUser("support", [ { role: "usersReader", db: "test" } ])
==> the user is created in test, so the login uses authSource=test

(14) inspect roles
--------------------
db.getRole("usersReader")                                  // the role
db.getRole("usersReader", { showPrivileges: true })        // with its privileges and the inherited ones
db.getRoles()                                              // custom roles of this database
db.getRoles({ showBuiltinRoles: true })                    // custom and built-in roles
db.getUser("support", { showPrivileges: true })            // the final privileges of a user
==> reading roles needs the viewRole action (included in userAdmin and the other admin roles)

(15) test the role (authorization on)
---------------------------------------
terminal:  mongosh -u support -p --authenticationDatabase test
mongosh:   use test
           db.users.find().limit(1)                // works
           db.users.insertOne({ name: "x" })       // fails
           db.posts.find()                         // fails
==> error: MongoServerError[Unauthorized]: not authorized on test to execute command { insert: "users", ... }
==> the error names the exact action and collection that is missing: that is the privilege to add if it is really needed
==> check at any time: db.runCommand({ connectionStatus: 1, showPrivileges: true })

(16) change or delete a role
------------------------------
db.grantPrivilegesToRole("usersReader", [ { resource: { db: "test", collection: "posts" }, actions: [ "find" ] } ])
db.revokePrivilegesFromRole("usersReader", [ { resource: { db: "test", collection: "posts" }, actions: [ "find" ] } ])
db.updateRole("usersReader", { privileges: [ ... ] })    // REPLACES the whole privileges list
db.dropRole("usersReader")
==> grant and revoke change one part, updateRole replaces the complete list
==> dropping a role removes it from every user that had it
==> a role that is used by another role cannot be dropped before you remove it from that role (check the error message)

(17) practice walkthrough
---------------------------
step 1: log in as admin: mongosh -u admin -p --authenticationDatabase admin
step 2: use test, then create usersReader (example 1)
step 3: create the user: db.createUser({ user: "support", pwd: passwordPrompt(), roles: [ { role: "usersReader", db: "test" } ] })
step 4: open a second terminal: mongosh -u support -p --authenticationDatabase test
        run db.users.find().limit(1), db.users.insertOne({ name: "x" }), db.posts.find()
step 5: in the admin session add posts:
        db.grantPrivilegesToRole("usersReader", [ { resource: { db: "test", collection: "posts" }, actions: [ "find" ] } ])
step 6: log in as support again and run db.posts.find(): it works now (reconnect before testing)
step 7: clean up
        db.dropUser("support")
        db.dropRole("usersReader")

(18) common mistakes
----------------------
==> a typo in an action name (Unrecognized action privilege string)
==> a collection: "" resource when you meant one collection, or the opposite
==> creating the role in test and assigning it from admin without writing the db
==> trying to inherit a role from another database in a non-admin database
==> giving the app all of readWrite, then wondering why it can change the validator or drop collections
==> forgetting that roles only add privileges: there is no deny, so make the role small
==> testing in an old session after changing the role (reconnect first)
==> forgetting listCollections or createIndex, then the driver or Mongoose fails with Unauthorized after you remove readWrite
==> creating a role with the same name as a built-in role

(19) design rules
-------------------
==> one role for one job (usersReader, schemaManager, appDataAccess), named by what it does
==> start with the smallest set of actions and add one at a time from the Unauthorized errors
==> separate the app role, the migration role, and the admin role
==> keep the createRole scripts in git, so the roles are reviewable and repeatable
==> review the roles with db.getRoles({ showPrivileges: true }) from time to time

(20) in Mongoose / NestJS
---------------------------
==> the app user gets a custom role like appDataAccess, and the connection string uses that user
==> in production: mongoose.connect(uri, { autoIndex: false, autoCreate: false }) so the app does not need createIndex or createCollection
==> index and validator changes go through the schemaManager user in a migration script or a CI job
==> a missing action shows up as an Unauthorized error in the app logs: read the action name and add only that

(21) comparison with PostgreSQL
---------------------------------
==> PostgreSQL: CREATE ROLE support; GRANT SELECT ON users TO support;
==> Mongo: createRole with privileges (resource + actions), then assign it to a user
==> PostgreSQL grants per column and per row (policies), Mongo grants per collection (use views to limit fields)