(1) increment operator
-----------------------
==> increment / decrement the numeric value of a field by specified value

(2) increment stock of specific product with 10 products
----------------------
==> db.products.updateOne(
        { _id: ObjectId('650000000000000000000011') } , 
        { $inc: {stock: 10} } 
    )

(3) Note that if we increment stock of specific product with 10 and this product not have stock property mongo 
will add stock prop then initiate the value with 10

(4) decrement value
---------------------
==> db.products.updateOne(
        { _id: ObjectId('650000000000000000000011') } , 
        { $inc: { stock: -2 } } 
    )

(5) increment value and too update another value
----------------------------------------------------
==> db.products.updateOne(
        { _id: ObjectId('650000000000000000000011') } , 
        { $inc: { stock: 2 } , $set:{ views: 2 } } 
    )

(6) return the document after update
--------------------------------------
==> db.products.findOneAndUpdate(
        {_id: ObjectId('6ae5ae1092711b33b1753203')} , 
        { $inc: {stock: 10} } , 
        {returnDocument: "after"}
    )