(1) the idea
--------------
==> updating a user's role means changing WHAT the user is allowed to do, without recreating the user
==> three commands:
    db.grantRolesToUser(...)       add roles (keeps the existing ones)
    db.revokeRolesFromUser(...)    remove roles (keeps the others)
    db.updateUser(...)             change several things, and a roles list REPLACES all the current roles
==> the user stays the same: same name, same password, same authentication database

(2) where to run it
---------------------
==> run the command in the database where the user was CREATED (the authentication database)
==> appUser was created in test, so: use test, then the command
==> analyst was created in admin, so: use admin, then the command
==> the db inside a role ({ role, db }) is a different thing: it says where the privilege applies
==> a "user not found" error usually means you are in the wrong database
==> from any database you can use: db.getSiblingDB("test").grantRolesToUser(...)

(3) who is allowed to do it
-----------------------------
==> the logged-in user needs the privileges to grant and revoke roles
==> the roles that include them: userAdmin (on that database), userAdminAnyDatabase, dbOwner, root
==> otherwise: MongoServerError[Unauthorized]: not authorized on test to execute command { grantRolesToUser ... }
==> a custom role with the actions grantRole and revokeRole on a database can do it too
==> a user who can grant roles can give itself or others more power than it has now, so give userAdmin only to administrators

(4) check the current roles first
-----------------------------------
use test
db.getUser("appUser")
db.getUser("appUser", { showPrivileges: true })
==> look at the roles list: [ { role: "readWrite", db: "test" } ]
==> showPrivileges adds the final privileges (resource + actions)
==> db.runCommand({ connectionStatus: 1 }) shows the roles of the user you are logged in as

(5) grantRolesToUser (add)
----------------------------
use test
db.grantRolesToUser("appUser", [
  { role: "read", db: "reports" }
])
==> appUser keeps readWrite on test and gets read on reports
==> several roles in one command: pass several objects in the array
==> a role given as a string applies to the CURRENT database, the object form is clearer
==> granting a role the user already has changes nothing (check the docs for your version if you need the exact behavior)

(6) revokeRolesFromUser (remove)
----------------------------------
db.revokeRolesFromUser("appUser", [
  { role: "read", db: "reports" }
])
==> removes only that role, the other roles stay
==> the role must be written with the same name and db as it was granted
==> a user can end up with no roles: it can log in, but it can do almost nothing

(7) updateUser (replace the roles list)
-----------------------------------------
db.updateUser("appUser", {
  roles: [ { role: "readWrite", db: "test" } ]
})
==> the roles list REPLACES every old role: anything not in the new list is removed
==> use it when you want to set the exact final list in one step
==> to change only one role, use grantRolesToUser / revokeRolesFromUser instead
==> fields that you do not write (password, customData) stay unchanged
==> other fields you can update: pwd, customData, authenticationRestrictions, mechanisms

(8) upgrade or downgrade a user (replace one role with another)
-----------------------------------------------------------------
// a read-only reporting user becomes a writer
db.grantRolesToUser("reportUser", [ { role: "readWrite", db: "test" } ])
db.revokeRolesFromUser("reportUser", [ { role: "read", db: "test" } ])

==> grant first, then revoke: there is no moment where the user has no access
==> or one step: db.updateUser("reportUser", { roles: [ { role: "readWrite", db: "test" } ] })
==> readWrite already includes the read privileges, so keeping both is redundant

(9) change a user's password and notes together
-------------------------------------------------
db.changeUserPassword("appUser", passwordPrompt())
db.updateUser("appUser", { customData: { team: "backend", owner: "mego" } })
==> a password change does not close the sessions that are already open: restart the app connections
==> customData is any information you want to keep with the user, it is not used for permissions

(10) when the change takes effect
-----------------------------------
==> the server keeps a cache of users and roles
==> a role change usually takes effect quickly, but a connection that is already open may keep its old privileges for a short time
==> to be sure: log out and log in again (or restart the app connection)
==> test the new privileges after the change, don't assume
==> the exact timing depends on the version and the setup, check the docs for yours

(11) update the privileges of a role instead (all its users change)
---------------------------------------------------------------------
==> if many users share a custom role, change the role once:
    db.grantPrivilegesToRole("usersReader", [ { resource: { db: "test", collection: "posts" }, actions: [ "find" ] } ])
    db.revokePrivilegesFromRole("usersReader", [ ... ])
==> every user that has usersReader gets the change
==> change the user when only one user needs it, change the role when a group needs it

(12) practice walkthrough (authorization on, logged in as admin)
------------------------------------------------------------------
step 1: log in as admin (terminal): mongosh -u admin -p --authenticationDatabase admin
step 2: use test, then:
        db.createUser({ user: "reportUser", pwd: passwordPrompt(), roles: [ { role: "read", db: "test" } ] })
step 3: db.getUser("reportUser")                   // roles: read on test
step 4: log in as reportUser (new terminal): mongosh -u reportUser -p --authenticationDatabase test
        db.users.insertOne({ name: "x" })           // fails: not authorized
step 5: back in the admin session:
        db.grantRolesToUser("reportUser", [ { role: "readWrite", db: "test" } ])
step 6: log in as reportUser again
        db.users.insertOne({ name: "x" })           // works
step 7: db.revokeRolesFromUser("reportUser", [ { role: "readWrite", db: "test" } ])
        log in again: the insert fails again
step 8: clean up: db.dropUser("reportUser"), and delete the test document
==> in step 6 and 7 reconnect before testing, see point 10

(13) common mistakes
----------------------
==> running the command in the wrong database ("User not found")
==> using updateUser with roles to add one role, and removing all the old ones by accident
==> a typo in the role name or the db, so the revoke does nothing
==> forgetting that you need userAdmin or similar privileges (Unauthorized error)
==> testing in an old session and thinking the change did not work
==> giving dbOwner or root to "fix" a permission error, instead of adding the one missing role
==> changing a user's roles in production without listing the current roles first
==> forgetting that a role on db "test" does not give anything on other databases

(14) good habits
------------------
==> list the roles before and after every change: db.getUser("name")
==> prefer grant and revoke for small changes, updateUser for setting the full list
==> keep the roles of each user in your project notes (without passwords)
==> give the least privilege that works, and review the users regularly
==> do the changes from a script saved in git, so they are repeatable and reviewable

(15) in Mongoose / NestJS
---------------------------
==> the app itself should NOT change roles: the app user should not have userAdmin or grantRole
==> roles are changed by an administrator with the shell, a script, or a migration user
==> after the roles change, restart the app connections, and the connection string stays the same

(16) comparison with PostgreSQL
---------------------------------
==> PostgreSQL: GRANT role_name TO user_name, REVOKE role_name FROM user_name, ALTER ROLE ...
==> Mongo: grantRolesToUser, revokeRolesFromUser, updateUser
==> in both, changing roles does not change the password or the user name