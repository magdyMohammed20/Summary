(1) prepare data and collections for relations
-----------------------------------------------

==> 1) users
--------------

    db.users.insertMany([
        {
            _id: ObjectId("650000000000000000000001"),
            name: "Ahmed Ali",
            email: "ahmed@example.com",
            role: "customer"
        },
        {
            _id: ObjectId("650000000000000000000002"),
            name: "Sara Hassan",
            email: "sara@example.com",
            role: "customer"
        },
        {
            _id: ObjectId("650000000000000000000003"),
            name: "Omar Khaled",
            email: "omar@example.com",
            role: "admin"
        }
    ])

==> 2) products
-----------------

    db.products.insertMany([
        {
            _id: ObjectId("650000000000000000000011"),
            name: "Laptop Pro 15",
            category: "Electronics",
            price: 1200,
            stock: 25
        },
        {
            _id: ObjectId("650000000000000000000012"),
            name: "Wireless Mouse",
            category: "Accessories",
            price: 25,
            stock: 150
        },
        {
            _id: ObjectId("650000000000000000000013"),
            name: "Mechanical Keyboard",
            category: "Accessories",
            price: 80,
            stock: 60
        }
    ])

==> 3) orders (reference the user + the products)
----------------

    db.orders.insertMany([
        {
            _id: ObjectId("650000000000000000000031"),
            customer_id: ObjectId("650000000000000000000001"),
            items: [
                { product: ObjectId("650000000000000000000011"), quantity: 1, price: 1200 },
                { product: ObjectId("650000000000000000000012"), quantity: 2, price: 25 }
            ],
            totalPrice: 1250,
            status: "delivered",
            createdAt: new Date("2025-01-10")
        },
        {
            _id: ObjectId("650000000000000000000032"),
            customer_id: ObjectId("650000000000000000000002"),
            items: [
                { product: ObjectId("650000000000000000000013"), quantity: 1, price: 80 }
            ],
            totalPrice: 80,
            status: "shipped",
            createdAt: new Date("2025-02-03")
        },
        {
            customer_id: ObjectId("650000000000000000000033"),
            user: ObjectId("650000000000000000000002"),
            items: [
                { product: ObjectId("650000000000000000000011"), quantity: 1, price: 1200 },
                { product: ObjectId("650000000000000000000013"), quantity: 1, price: 80 }
            ],
            totalPrice: 1280,
            status: "pending",
            createdAt: new Date("2025-02-20")
        },
        {
            _id: ObjectId("650000000000000000000034"),
            customer_id: ObjectId("650000000000000000000001"),
            items: [
                { product: ObjectId("650000000000000000000012"), quantity: 3, price: 25 }
            ],
            totalPrice: 75,
            status: "cancelled",
            createdAt: new Date("2025-03-01")
        }
    ])

(2) query orders with include the customer data as array of object(only one object) in the output
-------------------------------

    db.orders.aggregate({
        $lookup:{
            from : 'users', // means relation between orders and users collections
            localField: 'customer_id', // get this from orders collection
            foreignField: '_id', // get this from users collection
            as: "customer_info"              // 'alias' : name of the new array field in the result
        }
    })

(3) query orders with include the all products fields
-----------------

    db.orders.aggregate([
        {
            $lookup: {
                from : 'products',
                localField: 'items.product', // written as this but can write 'items' when order items is array of object with id only 
                foreignField: '_id',
                as: 'purchased_products'
            }
        }
    ])