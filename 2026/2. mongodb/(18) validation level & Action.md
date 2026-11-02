(1) validation level
-----------------------
==> set's which document will be validated and when
==> have 2 values (strict - moderate)
==> strict: all inserts & updated will be validated (Default behavior)
==> moderate: all inserts are validated but for update will be validated on the documents that have the right validation schema and for documents that not have the schema will not be validated


(2) validation action
----------------------
==> used to set what should happen if validations fails
==> have 2 values (error - warn)
==> error: throw an error & stops insert or update (Default behavior)
==> warn: shows a Warning to user & proceeds with insert or update

(3) specify validation level and validation action on create collection
-----------------------

    db.createCollection('users', {
        validator: {
            $jsonSchema: {
                bsonType: 'object',
                required: ['name', 'email', 'address'],
                properties: {
                    _id: { bsonType: 'objectId' },
                    name: {
                        bsonType: 'string',
                        description: 'Name is required text field'
                    },
                    email: {
                        bsonType: 'string',
                        description: 'Email is required text field'
                    },
                    address: {
                        bsonType: 'object',
                        description: 'address is required object field',
                        properties: {
                                street: { bsonType: 'string', description: 'street is text field' },
                                city: { bsonType: 'string', description: 'city is text field' },
                                country: { bsonType: 'string', description: 'country is text field' }
                        }
                    },
                    gender: { bsonType: 'string' }
                },
                additionalProperties: false,

            }
        },
        validationLevel: 'moderate', // or 'strict'
        validationAction: 'error' // or 'warn'
    })

(4) specify validation level and validation action on Update collection
-----------------------

    db.users.runCommand({
        collMod: 'users',
        validator:{
            $jsonSchema:{
                bsonType: 'object',
                required: ['name' , 'email' , 'address'], 
                properties:{
                    _id:{
                        bsonType: 'objectId'      /////// here ////////
                    },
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
                },

                // this is added only
                additionalProperties: false
            }
        },
        validationLevel: 'strict', ////// here /////
        validationAction: 'warn' /////// here //////
    })

(5) can update with this syntax
---------------------------------

    db.users.runCommand({
        collMod: 'users',
        validationLevel: 'strict', ////// here /////
        validationAction: 'warn' /////// here //////
    })