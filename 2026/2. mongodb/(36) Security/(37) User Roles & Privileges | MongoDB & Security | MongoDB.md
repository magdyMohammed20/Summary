(1) the model
---------------
==> privilege = resource + actions    (what you can do, and on what)
==> role       = a set of privileges, and it can inherit other roles
==> user       = credentials + a list of roles
==> user -> roles -> privileges
==> roles are enforced only when authorization is enabled (see the security intro). Without it, you can create roles and users, but nothing is checked

(2) resources (the "on what" part)
------------------------------------
{ db: "test", collection: "users" }     one collection
{ db: "test", collection: "" }          all collections in the database test
{ db: "", collection: "users" }         the collection users in ANY database
{ db: "", collection: "" }              all collections in all databases (not system collections)
{ cluster: true }                       cluster-level operations (replica set, shards, shutdown ...)
{ anyResource: true }                   everything (only the internal __system role uses it)

(3) actions (the "what you can do" part)
------------------------------------------
query and write:     find, insert, update, remove
indexes:             createIndex, dropIndex, listIndexes
collections:         createCollection, dropCollection, listCollections, collMod, renameCollectionSameDB
users and roles:     createUser, dropUser, grantRole, revokeRole, createRole, viewRole, viewUser
diagnostics:         collStats, dbStats, serverStatus
==> there are many more: check the docs for the full list for your version

(4) built-in roles (in one database)
--------------------------------------
read          find, listCollections, listIndexes, stats
readWrite     read + insert, update, remove, and create / drop collections and indexes
dbAdmin       manage indexes, stats, validation and collection settings, NOT read or write the data
userAdmin     create users and roles, grant roles (can give itself more power: treat it as very powerful)
dbOwner       readWrite + dbAdmin + userAdmin for that database

(5) built-in roles (all databases, created in admin)
------------------------------------------------------
readAnyDatabase, readWriteAnyDatabase, dbAdminAnyDatabase, userAdminAnyDatabase
clusterMonitor     read-only monitoring (used by monitoring tools)
clusterManager     manage the cluster and shards
clusterAdmin       clusterManager + clusterMonitor + hostManager + more
backup / restore   take and restore backups
root               superuser (readWriteAnyDatabase + dbAdminAnyDatabase + userAdminAnyDatabase + clusterAdmin + more)
==> avoid root and the AnyDatabase roles for applications
==> check the docs for the exact privileges of each role in your version

(6) inspect a role
--------------------
use test
db.getRole("readWrite", { showPrivileges: true })
==> shows the privileges (resource + actions) and the inherited roles
==> db.getRoles({ showBuiltinRoles: true })     // list roles of this database

(7) create a custom role
--------------------------
use test
db.createRole({
  role: "usersReader",
  privileges: [
    { resource: { db: "test", collection: "users" }, actions: [ "find" ] }
  ],
  roles: []
})

==> role: the name
==> privileges: the list of { resource, actions }
==> roles: other roles to inherit (an empty array = none)
==> a role created in the database test is stored as test.usersReader

(8) a role for your NestJS app (data access, no admin actions)
----------------------------------------------------------------
use test
db.createRole({
  role: "appDataAccess",
  privileges: [
    { resource: { db: "test", collection: "" }, actions: [ "find", "insert", "update", "remove", "listCollections" ] }
  ],
  roles: []
})
db.createUser({ user: "nestApp", pwd: passwordPrompt(), roles: [ "appDataAccess" ] })

==> the app can read and write data, but cannot create indexes, drop collections, or change the validator (no createIndex, dropCollection, collMod)
==> this matters for your $jsonSchema validator: a user with collMod can change or remove it
==> with this role, create indexes and change the validator with a separate migration user
==> if Mongoose autoIndex or autoCreate is on, the app needs createIndex / createCollection too, so turn them off in production

(9) inherit roles
-------------------
use test
db.createRole({
  role: "supportAgent",
  privileges: [
    { resource: { db: "test", collection: "orders" }, actions: [ "update" ] }
  ],
  roles: [ { role: "read", db: "test" } ]
})
==> supportAgent can read everything in test and update only orders
==> a role gets the privileges of its parents, plus its own

(10) change a role
--------------------
db.grantPrivilegesToRole("usersReader", [
  { resource: { db: "test", collection: "posts" }, actions: [ "find" ] }
])
db.revokePrivilegesFromRole("usersReader", [
  { resource: { db: "test", collection: "posts" }, actions: [ "find" ] }
])
db.grantRolesToRole("usersReader", [ { role: "read", db: "test" } ])
db.revokeRolesFromRole("usersReader", [ { role: "read", db: "test" } ])
db.updateRole("usersReader", { privileges: [ ... ], roles: [ ... ] })   // REPLACES the whole privileges / roles list
db.dropRole("usersReader")

==> grant and revoke change one part, updateRole replaces the complete list
==> dropping a role removes it from the users that had it

(11) assign roles to users
----------------------------
db.createUser({ user: "reportUser", pwd: passwordPrompt(), roles: [ { role: "read", db: "test" } ] })
db.grantRolesToUser("reportUser", [ { role: "usersReader", db: "test" } ])
db.revokeRolesFromUser("reportUser", [ { role: "read", db: "test" } ])
db.getUser("reportUser", { showPrivileges: true })     // roles + the final privileges
==> a user can have several roles from different databases: the privileges are added together (there is no "deny")
==> MongoDB roles only ALLOW: you can't create a rule that blocks something, so give less instead

(12) where a role lives (scope)
---------------------------------
==> a role created in the admin database can include privileges on ANY database, and the cluster
==> a role created in another database (like test) can only have privileges on that database
==> a role can inherit roles from other databases only if it is created in admin
==> authenticate against the database where the user was created: authSource=test (or admin) in the connection string

(13) practice: test that it works (authorization must be enabled)
-------------------------------------------------------------------
mongosh "mongodb://reportUser@localhost:27017/test?authSource=test"
> db.users.find().limit(1)                  // works (read)
> db.users.insertOne({ name: "x" })         // fails
MongoServerError[Unauthorized]: not authorized on test to execute command { insert: "users", ... }

==> check the current user: db.runCommand({ connectionStatus: 1, showPrivileges: true })
==> a "not authorized" error means: the user has no privilege for that action on that resource. Fix it by granting the exact action, not a bigger role

(14) restrict fields: use a view
----------------------------------
==> roles work on collections, not on fields: you cannot say "read name but not email"
==> create a view that exposes only the safe fields, and give the role access to the view only
use test
db.createView("usersPublic", "users", [ { $project: { _id: 0, name: 1, city: 1, skills: 1 } } ])
db.createRole({
  role: "publicUsersReader",
  privileges: [ { resource: { db: "test", collection: "usersPublic" }, actions: [ "find" ] } ],
  roles: []
})
==> a user with only this role can read usersPublic, and not users (no email or age)
==> the validator does not apply to a view (it only reads)
==> check the docs for index and performance behavior of views in your version

(15) limit where a user can connect from
------------------------------------------
db.createUser({
  user: "nestApp",
  pwd: passwordPrompt(),
  roles: [ "appDataAccess" ],
  authenticationRestrictions: [ { clientSource: [ "10.0.0.5", "10.0.0.0/24" ], serverAddress: [ "10.0.0.10" ] } ]
})
==> the user can log in only from those client addresses, to that server address
==> useful on top of the firewall for service accounts

(16) design rules
-------------------
==> start with no access and add the exact actions you need
==> one user per application / service / person, never a shared admin account
==> app user: data access only, migration user: indexes and validators, admin user: users and roles, used by humans only when needed
==> avoid readWriteAnyDatabase, dbOwner, and root for services
==> keep role definitions in a script in git, so they are reviewable and repeatable
==> review users and roles regularly (db.getUsers(), db.getRoles())
==> remember the roles are checked on every command: a missing action shows up as an Unauthorized error in the app logs

(17) common mistakes
----------------------
==> expecting roles to work while authorization is NOT enabled (nothing is blocked)
==> authSource wrong: "Authentication failed" even with the correct password
==> using updateRole when you only wanted to add one privilege (it replaces the whole list)
==> giving the app dbOwner to "fix" an Unauthorized error
==> forgetting that roles only add permissions, there is no deny
==> a role created in a non-admin database that tries to grant privileges on another database (error)
==> the app needs createIndex or createCollection because Mongoose autoIndex / autoCreate is on, and fails after you remove those actions

(18) comparison with PostgreSQL
---------------------------------
==> PostgreSQL: CREATE ROLE, GRANT SELECT, INSERT ON users TO app_role, REVOKE, and row level security policies
==> Mongo: createRole with privileges (resource + actions), grantRolesToUser
==> PostgreSQL can grant per column and per row (policies), Mongo grants per collection (use views for field limits)

(19) clean up (when you finish practicing)
--------------------------------------------
use test
db.dropUser("reportUser")
db.dropUser("nestApp")
db.dropRole("usersReader")
db.dropRole("appDataAccess")
db.dropRole("supportAgent")
db.dropRole("publicUsersReader")
db.usersPublic.drop()