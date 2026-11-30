(1) the idea
--------------
==> "assigning a user to a database" has TWO separate meanings in MongoDB
    1. WHERE the user is created: the authentication database (authSource)
    2. WHICH databases the user can work on: the db field inside each role
==> they can be the same database or different databases
==> this is why you can log in against one database and read or write in another

(2) where the user is created (authentication database)
----------------------------------------------------------
use test
db.createUser({ user: "appUser2", pwd: passwordPrompt(), roles: [ { role: "readWrite", db: "test" } ] })

==> the user is stored in the database you are "in" when you run createUser (here: test)
==> the user's identity is username + that database: appUser2@test
==> appUser2@test and appUser@admin are two DIFFERENT users with different passwords and roles
==> to log in you must authenticate against the same database: authSource=test
==> mongosh -u appUser2 -p --authenticationDatabase test

(3) which databases the user can work on (roles)
--------------------------------------------------
roles: [ { role: "readWrite", db: "test" } ]
==> role: what the user can do
==> db:   the database where the role applies
==> the db in a role is NOT the authentication database: it only limits where the privileges work

example: read and write in test, read only in reports
use admin
db.createUser({
  user: "analyst",
  pwd: passwordPrompt(),
  roles: [
    { role: "readWrite", db: "test" },
    { role: "read", db: "reports" }
  ]
})
==> analyst@admin logs in with authSource=admin
==> after login: it can write in test, read in reports, and has NO access to any other database
==> the privileges of several roles are added together (there is no deny)

(4) a role string without db
------------------------------
roles: [ "readWrite" ]
==> a role written as a plain string applies to the CURRENT database (where the user is created)
==> in test this means { role: "readWrite", db: "test" }
==> write the object form { role, db } so the database is always visible and the command is safe to copy to another database
==> the "AnyDatabase" roles (readWriteAnyDatabase ...) must be created in admin and apply to every database

(5) two common designs
------------------------
design A: create the user in the database it works on
==> use test, createUser with roles on test only
==> login: --authenticationDatabase test
==> simple, one user per database, easy to see who belongs to what
==> good for small projects and one-app-one-database setups

design B: create all users in admin
==> use admin, createUser with roles on the databases they need
==> login: --authenticationDatabase admin
==> one central place for all users: easy to list, review, and remove
==> good for several databases, several apps, a team
==> many teams prefer this, but both are valid: pick ONE and stay consistent, so the authSource is never a guess

(6) list the users
--------------------
use test
db.getUsers()                                       // users created in test
db.getSiblingDB("admin").getUsers()                 // users created in admin, without switching database
db.getUser("appUser", { showPrivileges: true })     // one user with the final privileges
db.runCommand({ usersInfo: { forAllDBs: true } })   // users from every database (needs privileges, check the docs for your version)
==> each user shows user, db (the authentication database), and roles
==> db.getUsers() shows only the CURRENT database: a user you "can't find" is usually in another database

(7) change the databases of an existing user
-----------------------------------------------
use admin
db.grantRolesToUser("analyst", [ { role: "read", db: "test" } ])         // add access
db.revokeRolesFromUser("analyst", [ { role: "read", db: "reports" } ])    // remove access
db.updateUser("analyst", { roles: [ { role: "readWrite", db: "test" } ] })  // REPLACES the whole roles list
==> run it in the database where the user was created (the authentication database)
==> these commands change what the user can do, NOT where the user lives

(8) you cannot move a user to another authentication database
----------------------------------------------------------------
==> there is no command to move or rename a user between databases
==> to change it: create the user again in the new database, then drop the old one
use admin
db.createUser({ user: "appUser", pwd: passwordPrompt(), roles: [ { role: "readWrite", db: "test" } ] })
use test
db.dropUser("appUser")
==> update every connection string, because authSource changes from test to admin
==> in a real system do it with the app stopped or with two users for a short time

(9) connection string: three database values
----------------------------------------------
mongodb://analyst:<password>@localhost:27017/test?authSource=admin
==> analyst           the username
==> /test             the default database for the session (where commands run)
==> authSource=admin  the database where the user was created (where it is checked)
==> three different things: the authentication database, the default database, and the databases in the roles
==> if authSource is missing, the driver uses the database in the path, and if there is none, admin
==> a wrong authSource is the most common cause of "Authentication failed"

(10) see it work (authorization must be enabled)
---------------------------------------------------
mongosh "mongodb://analyst@localhost:27017/test?authSource=admin"   (asks for the password)
> db.users.find().limit(1)                        // works: readWrite on test
> db.getSiblingDB("reports").sales.find()         // works: read on reports
> db.getSiblingDB("reports").sales.insertOne({})  // fails: read only on reports
> db.getSiblingDB("other").stuff.find()           // fails: no role on other
MongoServerError[Unauthorized]: not authorized on other to execute command { find: "stuff", ... }
==> check at any time: db.runCommand({ connectionStatus: 1, showPrivileges: true })

(11) practice
---------------
step 1: log in as the admin (terminal): mongosh -u admin -p --authenticationDatabase admin
step 2: create the user in admin with roles on two databases (the analyst example in 3)
step 3: insert some data in each database
        use test      ->  db.users.insertOne({ name: "x" })
        use reports   ->  db.sales.insertOne({ total: 10 })
step 4: exit and log in as analyst with authSource=admin
step 5: run the four commands in (10) and read each result
step 6: log in again with authSource=test and see "Authentication failed", because analyst is not in test
step 7: clean up
        use admin
        db.dropUser("analyst")

(12) design rules
-------------------
==> one user per application or person, with roles only on the databases it needs
==> never reuse the admin user in an application
==> keep a list of users, their authentication database, and their roles in your project docs (without passwords)
==> use design B (all users in admin) when you have several databases, and design A when you have one
==> remember: authentication database = where the user is checked, role db = where the privileges apply

(13) common mistakes
----------------------
==> creating the user in test and logging in with authSource=admin, or the opposite ("Authentication failed")
==> thinking that the db in the role is where to authenticate
==> using db.getUsers() in the wrong database and thinking the user does not exist
==> using updateUser with roles and removing the old roles by accident (it replaces the list)
==> writing roles as plain strings and ending up with the wrong database
==> expecting to rename or move a user (drop and create it again)
==> forgetting to update the connection string after recreating a user in another database

(14) comparison with PostgreSQL
---------------------------------
==> PostgreSQL roles and users belong to the whole server, not to a database
==> the databases a role can use are controlled with GRANT CONNECT ON DATABASE and the pg_hba.conf rules
==> in Mongo the user is stored in one database, and the roles say where its privileges apply