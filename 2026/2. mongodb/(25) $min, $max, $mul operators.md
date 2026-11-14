(1) $min operator
==> sets the field to the specified value only if the specified value
    is LESS than the existing value (keeps the smaller one)

(2) if user has age 30, $min with 25 changes age to 25 (25 < 30).
    $min with 32 leaves age at 30, because 32 is not less than 30.
--------------------
==> db.users.updateOne({name: "john"}, {$min: {age: 25}})

(3) $max operator
--------------------
==> Sets the field only if the specified value is greater than the existing value (keeps the larger one).

    // john's age is 30
    db.users.updateOne({ name: "john" }, { $max: { age: 32 } })  // becomes 32
    db.users.updateOne({ name: "john" }, { $max: { age: 20 } })  // stays 32

(4) $mul operator
---------------------
==> Multiplies the field’s value.

    db.products.updateOne({ sku: "A1" }, { $mul: { price: 1.1 } })   // +10%
    db.products.updateMany({}, { $mul: { price: 0.9 } })             // 10% discount