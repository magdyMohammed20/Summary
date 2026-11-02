(1) define schema withing collection creation
-------------------

    db.createCollection('users' , {
        validator:{
            $jsonSchema:{
                bsonType: 'object',

                // the required fields
                required: ['name' , 'email' , 'address'], 

                // define types and validation messages
                properties:{
                    name:{
                        bsonType: 'string',
                        description: 'Name is required text field'
                    },
                    email:{
                        bsonType: 'string',
                        description: 'Email is required text field'
                    },
                    address:{
                        bsonType: 'object',
                        description: 'address is required object field',
                        properties:{
                            street: {bsonType: 'string' , description: 'street is text field'},
                            city: {bsonType: 'string' , description: 'city is text field'},
                            country: {bsonType: 'string' , description: 'country is text field'}
                        }
                    },
                    gender:{
                        bsonType: 'string'
                    }
                }
            }
        }
    })

(2) insert data
-----------------

    db.users.insertOne({
        name: "magdy mohammed",
        email: "magdy@gmail.com",
        address: {
            street: "Elsaada street",
            city: "cairo",
            country: "Egypt"
        },
        gender: 'male'
    })


(3) note that if try to insert new document but with add any different prop that don't defined in the schema like 'age' mongo will add it normally in the data
    so for prevent adding any field outside the specified schema we can add 'additionalProperties' to false 


    db.createCollection('users' , {
        validator:{
            $jsonSchema:{
                bsonType: 'object',

                ...

                additionalProperties: false // here

                
            }
        }
    })
