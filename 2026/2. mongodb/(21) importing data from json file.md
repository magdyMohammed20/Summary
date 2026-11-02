(1) main steps for import single object and array of data
----------------------------------------------------------
==> run (mongoimport --version) // for check if mongo import tool already installed

==> create json file in 'download' folder

    [
        {"name":"Ali Hassan","email":"ali@test.com","gender":"male","address":{"street":"12 Pyramids St","city":"Giza","country":"Egypt"}},
        {"name":"Sara Ahmed","email":"sara@test.com","gender":"female","address":{"street":"45 Nile Corniche","city":"Cairo","country":"Egypt"}},
        {"name":"Omar Khaled","email":"omar@test.com","gender":"male","address":{"street":"8 Beach Rd","city":"Alexandria","country":"Egypt"}}
    ]

==> run (mongoimport --db myapp --collection users --file ~/Downloads/users.json --jsonArray) for create myapp db and import the data inside users collection

==> or if single object use (mongoimport --db myapp --collection users --file ~/Downloads/user.json) instead

==> run (mongosh)

==> use myapp                   // switch to the database you imported into

==> db.users.countDocuments()   // should be 3

==> db.users.find()             // view the documents