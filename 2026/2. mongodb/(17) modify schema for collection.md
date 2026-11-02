(1) in the previous schema define we did't know how to update schema after defining so we will know here

(2) modify the schema
----------------------

    db.users.runCommand({
        collMod: 'users',
        validator:{
            $jsonSchema:{
                bsonType: 'object',
                required: ['name' , 'email' , 'address'], 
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
                },

                // this is added only
                additionalProperties: false
            }
        }
    })

(3) but after the modify if we try to insert the exact document with specificed schema will face _id additional property error
    so fix it by include the _id in the schema too
----------------------------------------------------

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
            }
        })


(4) final shape for define unique schema for collection when first create
---------------------------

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
                // prevent adding different properties to a document
                additionalProperties: false
            }
        }
    })