(1) the problem
-----------------
==> npm run start:dev gives: MongoServerError: Authentication failed (code 18)
==> MongoDB is reachable, but it rejected the user, password, or login database
==> reason in this project: the user "test" did not exist in the database nest_mongo_tutorial,
    and the URI had no authSource

(2) log in as admin (terminal, NOT inside mongosh)
----------------------------------------------------
mongosh -u admin -p --authenticationDatabase admin
==> check the keyboard language is English before typing the password
==> if "Authentication failed": go to (3), otherwise skip to (4)

(3) recover the admin login (only if (2) failed)
--------------------------------------------------
a. open the config
   open -e /opt/homebrew/etc/mongod.conf        (Intel Mac: /usr/local/etc/mongod.conf)

b. comment out the two lines (spaces, no tabs)
   #security:
   #  authorization: enabled

c. restart MongoDB
   brew services restart mongodb-community@8.0

d. open mongosh with no login, then reset the admin password
   mongosh
   use admin
   db.getUsers()
   db.changeUserPassword("admin", passwordPrompt())
   ==> if admin does not exist, create it:
       db.createUser({
         user: "admin",
         pwd: passwordPrompt(),
         roles: [
           { role: "userAdminAnyDatabase", db: "admin" },
           { role: "readWriteAnyDatabase", db: "admin" }
         ]
       })

e. stay in this session and do step (4) now, then come back to (5)
   ==> never leave authorization off: anyone who can reach the port can read and change the data

(4) create the app user inside the project database
-----------------------------------------------------
use nest_mongo_tutorial
db.createUser({
  user: "test",
  pwd: "test123",
  roles: [ { role: "readWrite", db: "nest_mongo_tutorial" } ]
})
==> expected: { ok: 1 }
==> the database is created automatically with the user
==> "UserNotFound" from changeUserPassword means the user does not exist: use createUser, not changeUserPassword
==> "already exists": db.changeUserPassword("test", "test123")
==> for anything real use pwd: passwordPrompt() and a strong password

(5) turn authorization back on (only if you did step 3)
---------------------------------------------------------
a. exit mongosh (type: exit)
b. open the config again and remove the # signs
   security:
     authorization: enabled
c. restart
   brew services restart mongodb-community@8.0

(6) check that the user exists
--------------------------------
mongosh -u admin -p --authenticationDatabase admin
use nest_mongo_tutorial
db.getUsers()
==> expected: user: 'test', db: 'nest_mongo_tutorial'

(7) test the login in the terminal
------------------------------------
mongosh "mongodb://test:test123@127.0.0.1:27017/nest_mongo_tutorial?authSource=nest_mongo_tutorial"
db.runCommand({ connectionStatus: 1 })
==> authInfo.authenticatedUsers must show the user test
==> if this fails, the problem is the user or password, not the NestJS code

(8) update app.module.ts
--------------------------
import { Module } from '@nestjs/common';
import { MongooseModule } from '@nestjs/mongoose';
import { UserModule } from './users/users.module';

@Module({
  imports: [
    MongooseModule.forRoot(
      'mongodb://test:test123@127.0.0.1:27017/nest_mongo_tutorial?authSource=nest_mongo_tutorial',
    ),
    UserModule,
  ],
  controllers: [],
  providers: [],
})
export class AppModule {}
==> authSource = the database where the user was created (here nest_mongo_tutorial)
==> the db inside roles only says where the privileges apply

(9) run the app
-----------------
npm run start:dev
==> expected: MongooseModule dependencies initialized, with no "Unable to connect" error

(10) if it still fails
------------------------
==> Authentication failed        wrong user, password, or authSource: repeat (6) and (7)
==> timeout / ECONNREFUSED       MongoDB is not running: brew services list, then restart it
==> not authorized on ...        the login works but the role is missing: grant readWrite on that database
==> works in mongosh, not in Nest   typo in the URI, special characters in the password (URL-encode: @ %40, / %2F, : %3A)
==> "mongosh -u ..." gives a JS syntax error   you typed it inside mongosh: run it in the terminal (prompt ends with % or $)

(11) later improvements
-------------------------
==> move the URI to .env and read it with @nestjs/config (keep .env out of git)
    MONGODB_URI=mongodb://test:test123@127.0.0.1:27017/nest_mongo_tutorial?authSource=nest_mongo_tutorial
==> rename the user from test to something like nestApp, to avoid mixing it with the database name test
==> in schemas use required (not rquired) and username!: string
==> do not use the admin user in the application

(12) clean up (when you finish practicing)
--------------------------------------------
mongosh -u admin -p --authenticationDatabase admin
use nest_mongo_tutorial
db.dropUser("test")
db.dropDatabase()