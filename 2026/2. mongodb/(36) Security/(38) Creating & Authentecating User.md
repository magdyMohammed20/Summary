(1) the flow
--------------
==> create a user  ->  turn authorization on  ->  connect with credentials  ->  every command is checked against the user's roles
==> authentication = proving who you are (username + password)
==> authorization  = what you are allowed to do (roles and privileges, Part 2)
==> a fresh local install usually has NO users and NO authentication, so everything works without a login
==> create the first admin user BEFORE you turn authorization on, or follow the localhost exception (see 3)

(2) where a user lives (authentication database)
--------------------------------------------------
==> a user is created inside ONE database, and that database is its authentication database (authSource)
==> the identity of a user = username + database
==> "appUser" in test and "appUser" in admin are two different users
==> admin users are usually created in the admin database
==> app users are often created in the database they use (for example test)
==> roles can point to other databases, so the authentication database and the data database can differ
==> you MUST tell the client which database to authenticate against (authSource), see 7

(3) create the first admin user
---------------------------------
==> works while no users exist, or with the localhost exception once authorization is on (connect from the same machine)
use admin
db.createUser({
  user: "admin",
  pwd: passwordPrompt(),
  roles: [ { role: "userAdminAnyDatabase", db: "admin" }, { role: "readWriteAnyDatabase", db: "admin" } ]
})
==> passwordPrompt() asks for the password, so it is NOT saved in the command history or the screen
==> the result is { ok: 1 }
==> after the first user exists, the localhost exception is closed: you must log in to create more users
==> this admin manages users and has full data access: use it only for administration, not inside your application

(4) turn authorization on
---------------------------
==> edit the config file (Linux: /etc/mongod.conf, Windows: mongod.cfg in the MongoDB bin folder):
    security:
      authorization: enabled
==> restart the mongod service
==> or start manually with: mongod --auth
==> after this, a connection without credentials can still open, but almost every command fails (see 11)
==> only turn it on AFTER you created the admin user, or use the localhost exception

with Docker / docker-compose (matches your roadmap):
    services:
      mongo:
        image: mongo:7
        environment:
          MONGO_INITDB_ROOT_USERNAME: admin
          MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
        ports:
          - "127.0.0.1:27017:27017"      # local only
        volumes:
          - mongo-data:/data/db
    volumes:
      mongo-data:
==> the image creates a root user in the admin database and starts mongod with authentication enabled
==> these variables work only when the data folder is EMPTY (first start)
==> put the password in a .env file that is not in git
==> a script placed in /docker-entrypoint-initdb.d runs on the first start (use it to create the app user)
==> on Atlas, create users from the Database Access page (not with a local config file)

==> for macbook (Homebrew install): turn on MongoDB authorization

        0- create the admin user FIRST (while authorization is still off)
          terminal:   mongosh
          mongosh:    use admin
                      db.createUser({
                        user: "admin",
                        pwd: passwordPrompt(),
                        roles: [
                          { role: "userAdminAnyDatabase", db: "admin" },
                          { role: "readWriteAnyDatabase", db: "admin" }
                        ]
                      })
          ==> if you get "User admin@admin already exists", reset the password instead:
              db.changeUserPassword("admin", passwordPrompt())
          ==> then type: exit

        1- open the config file (terminal)
          open -e /opt/homebrew/etc/mongod.conf         (Intel Mac: /usr/local/etc/mongod.conf)

        2- set this inside mongod.conf (use spaces, not tabs)
          security:
            authorization: enabled

        3- restart MongoDB (terminal)
          brew services restart mongodb-community@8.0
          ==> the service name comes from: brew services list

        4- verify it works (terminal)
          mongosh

        5- run inside mongosh
          db.users.find()
          ==> expected: an authentication error (command find requires authentication)
          ==> type: exit

        6- log in as admin (terminal, NOT inside mongosh)
          mongosh -u admin -p --authenticationDatabase admin
          ==> check who you are: db.runCommand({ connectionStatus: 1 })
          ==> authInfo.authenticatedUsers must show admin

        7- create the app user (inside mongosh, logged in as admin)
          use test
          db.createUser({
            user: "appUser",
            pwd: passwordPrompt(),
            roles: [ { role: "readWrite", db: "test" } ]
          })

(5) createUser syntax
-----------------------
db.createUser({
  user: "<name>",
  pwd: passwordPrompt(),               // or a string, avoid strings in real commands
  roles: [ { role: "<role>", db: "<database>" } ],
  customData: { team: "backend" },     // optional, any info you want to store
  authenticationRestrictions: [ ... ], // optional, 
  mechanisms: [ "SCRAM-SHA-256" ]      // optional, restrict the login mechanism
})
==> run it on the database where the user should live (use test, then db.createUser)
==> roles can be a string ("read") when the role is in the SAME database, or an object { role, db }
==> the default login mechanism is SCRAM (salted challenge-response, the password is not sent in clear text)
==> the user must have the privileges to create users: the userAdmin or userAdminAnyDatabase role (or the admin we created)

(6) create an app user and a read-only user
---------------------------------------------
use test
db.createUser({
  user: "appUser",
  pwd: passwordPrompt(),
  roles: [ { role: "readWrite", db: "test" } ]
})
db.createUser({
  user: "reportUser",
  pwd: passwordPrompt(),
  roles: [ { role: "read", db: "test" } ]
})
==> both are created in the test database, so authSource=test
==> creating a user with a name that already exists in that database gives an error
==> your NestJS app uses appUser, and a reporting tool uses reportUser

(7) authenticate: 4 ways
--------------------------
(a) when you start the shell:
    mongosh -u appUser -p --authenticationDatabase test
==> -p with no value asks for the password
==> --authenticationDatabase = the database where the user was created (authSource)
==> add the database to open after login: mongosh "mongodb://localhost:27017/test" -u appUser -p --authenticationDatabase test

(b) with a connection string:
    mongosh "mongodb://appUser@localhost:27017/test?authSource=test"
==> without the password in the string, mongosh asks for it
==> mongodb://user:pass@host...  puts the password in the text (it shows in history and logs: avoid it in a terminal)

(c) inside an open shell:
    use test
    db.auth("appUser", passwordPrompt())      // authenticates against the CURRENT database
==> result: { ok: 1 }
==> to authenticate an admin: db.getSiblingDB("admin").auth("admin", passwordPrompt())
==> a failure returns: MongoServerError: Authentication failed.

(d) from the application (NestJS / Mongoose):
    MONGODB_URI=mongodb://appUser:<password>@localhost:27017/test?authSource=test
    mongoose.connect(process.env.MONGODB_URI)
==> URL-encode special characters in the password (@ becomes %40, / becomes %2F, : becomes %3A)
==> keep the URI in .env or a secrets manager, never in git
==> in NestJS: MongooseModule.forRootAsync({ inject: [ConfigService], useFactory: (c: ConfigService) => ({ uri: c.get("MONGODB_URI") }) })

(8) verify who you are
------------------------
db.runCommand({ connectionStatus: 1 })
==> look at authInfo.authenticatedUsers (user + db) and authInfo.authenticatedUserRoles
==> add showPrivileges: true to see the final privileges
==> authenticatedUsers: [] means you are connected but NOT logged in
==> a good first command after every login while you learn

(9) log out / switch user
---------------------------
db.logout()                                   // ends the authenticated session (check the docs for your mongosh version)
==> or just exit the shell and reconnect with another user (the cleanest way)
==> you can authenticate several users in the same session, and their privileges are added together
==> switching users on the same connection is for the shell only: the app uses one user per connection string

(10) the connection string, part by part
------------------------------------------
mongodb://appUser:pa%40ss@localhost:27017/test?authSource=test&tls=true
==> appUser:pa%40ss      username and encoded password
==> localhost:27017      the server
==> /test                the default database for the session (it is NOT the authentication database by itself)
==> authSource=test      the database where the user was created
==> if you skip authSource, the driver uses the database in the path, and if there is none, admin
==> a wrong or missing authSource is the most common reason for "Authentication failed"
==> for a replica set add replicaSet=<name>, and for Atlas use the mongodb+srv:// string it gives you

(11) the three common errors
------------------------------
1. MongoServerError: Authentication failed.
   ==> wrong username, wrong password, user not in that authSource database, or wrong mechanism
   ==> check: authSource, URL-encoding of the password, and db.getUsers() on the right database

2. MongoServerError[Unauthorized]: command find requires authentication
   ==> you connected WITHOUT logging in, while authorization is enabled
   ==> fix: log in (db.auth or credentials in the connection string)
   ==> the exact message wording varies by version

3. MongoServerError[Unauthorized]: not authorized on test to execute command { insert: "users", ... }
   ==> you ARE logged in, but your roles do not allow that action
   ==> fix: grant the exact missing privilege (Part 2), don't switch to a bigger role

==> errors 1 and 2 are authentication problems, error 3 is an authorization problem

(12) manage users
-------------------
use test
db.getUsers()                                            // all users of this database
db.getUser("appUser")                                    // one user
db.getUser("appUser", { showPrivileges: true })          // with the final privileges
db.changeUserPassword("appUser", passwordPrompt())
db.updateUser("appUser", { customData: { team: "api" } })
db.grantRolesToUser("appUser", [ { role: "dbAdmin", db: "test" } ])
db.revokeRolesFromUser("appUser", [ { role: "dbAdmin", db: "test" } ])
db.dropUser("reportUser")
==> db.updateUser with a roles field REPLACES the whole roles list, use grant / revoke to change one role
==> a password change does not close sessions that are already open (restart the app connections)
==> to list users of every database, use the admin database: db.getSiblingDB("admin").system.users.find() (needs privileges)

(13) practice walkthrough (all in order)
------------------------------------------
step 1: start mongod WITHOUT authorization and connect: mongosh
step 2: create the admin  ->  use admin, then db.createUser({ ... }) as in 3
step 3: create the app and report users  ->  use test, then the 2 commands in 6
step 4: turn authorization on (see 4) and restart mongod
step 5: connect WITHOUT credentials and try db.users.find()
        ==> error 2: requires authentication
step 6: log in as reportUser:  mongosh -u reportUser -p --authenticationDatabase test  (database test)
        db.runCommand({ connectionStatus: 1 })       // reportUser, role read
        db.users.find().limit(1)                     // works
        db.users.insertOne({ name: "x" })            // error 3: not authorized
step 7: log in as appUser:  insertOne works, but db.users.createIndex({ name: 1 }) is also allowed because readWrite includes index actions
        ==> use the custom role in Part 2 (21) if you want an app user that cannot create indexes or drop collections
step 8: log in as admin and run db.getSiblingDB("test").getUsers()