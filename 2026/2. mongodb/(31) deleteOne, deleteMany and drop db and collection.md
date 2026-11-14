(1) delete any users that not have address field
--------------------------------------------------
==>  db.users.deleteMany({address:{$exists: false}})

(2) delete first matched user that not have address field
--------------------------------------------------
==>  db.users.deleteOne({address:{$exists: false}})

(3) delete first user from the collection
-------------------------------------------
==> db.users.deleteOne({})

(4) delete all users from the collection
-------------------------------------------
==> db.users.deleteMany({})

(5) remove whole collection
----------------------------
==> db.users.drop()

(6) delete the database (will drop the current selected db)
--------------------------
==> db.dropDatabase()