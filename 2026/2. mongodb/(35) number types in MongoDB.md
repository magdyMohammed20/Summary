(1) number types in MongoDB
-----------------------------
==> MongoDB has 4 numeric BSON types (JavaScript has only one: Number)

type       bsonType     $type alias   $type code   size      range / precision
Int32      "int"        "int"         16           4 bytes   -2,147,483,648 to 2,147,483,647
Int64      "long"       "long"        18           8 bytes   about -9.22e18 to 9.22e18
Double     "double"     "double"      1            8 bytes   64-bit float, about 15-17 significant digits
Decimal128 "decimal"    "decimal"     19           16 bytes  34 significant digits, exact decimal math

==> "number" is an alias that matches ALL four types (use it in $type and in $jsonSchema)

(2) creating each type in mongosh
-----------------------------------
db.nums.insertMany([
  { label: "int",     v: NumberInt(25) },
  { label: "long",    v: NumberLong("9007199254740993") },
  { label: "double",  v: 25.5 },
  { label: "decimal", v: NumberDecimal("19.99") },
  { label: "plain",   v: 25 }
])

==> NumberInt(25)            Int32
==> NumberLong("...")        Int64 (pass a STRING for big values, see 6)
==> 25.5                     Double (a number with a fraction is a double)
==> NumberDecimal("19.99")   Decimal128 (pass a STRING to avoid float rounding)
==> a plain whole number like 25 depends on the shell version, so don't guess: check it (see 3)

(3) check the type
--------------------
db.nums.aggregate([ { $project: { _id: 0, label: 1, v: 1, type: { $type: "$v" } } } ])
==> expected: int -> "int", long -> "long", double -> "double", decimal -> "decimal"
==> for the "plain" row check your own output: it may show "int" or "double" depending on the mongosh version
==> find by type:
    db.nums.find({ v: { $type: "int" } })
    db.nums.find({ v: { $type: "number" } })               // any numeric type
    db.users.find({ age: { $not: { $type: "number" } } })  // users whose age is not a number (bad data)
==> check your users: db.users.aggregate([ { $group: { _id: { $type: "$age" }, total: { $sum: 1 } } } ])

(4) correction about my earlier note
--------------------------------------
==> earlier I said a plain 20 in mongosh is always stored as a double
==> that was too absolute: newer mongosh versions may store whole numbers as int
==> the safe habit is the same: use bsonType "number" in the validator, and verify with $type

(5) validator ($jsonSchema)
-----------------------------
age: { bsonType: "number", minimum: 0 }       // accepts int, long, double, decimal (recommended)
age: { bsonType: "int" }                      // accepts ONLY Int32: 25.5 or a double 25 can fail
price: { bsonType: "decimal" }                // accepts only NumberDecimal(...)
price: { bsonType: ["int", "double", "decimal"] }   // a list of allowed types
==> this is why your earlier insert with "int" could fail
==> add minimum / maximum for ranges: age: { bsonType: "number", minimum: 0, maximum: 120 }

(6) the 2^53 problem (big integers)
-------------------------------------
==> a Double stores whole numbers exactly only up to 2^53 (9,007,199,254,740,992)
==> JavaScript Number.MAX_SAFE_INTEGER = 9,007,199,254,740,991
==> bigger values lose precision: 9007199254740993 becomes 9007199254740992
==> for big ids, counters or timestamps in microseconds, use Int64 (Long) and pass a STRING: NumberLong("9007199254740993")
==> in Node.js the driver can return Long as a JS number, which can lose precision (check promoteLongs and the BigInt options in your driver version)
==> for big identifiers consider storing them as strings

(7) floating point errors (Double)
------------------------------------
db.nums.aggregate([ { $project: { _id: 0, x: { $add: [0.1, 0.2] } } } ])
==> result: 0.30000000000000004  (binary floating point, the same as in JavaScript)

db.nums.aggregate([ { $project: { _id: 0, x: { $add: [NumberDecimal("0.1"), NumberDecimal("0.2")] } } } ])
==> result: NumberDecimal("0.3")  (exact)
==> never compare doubles for exact equality after calculations
==> use Decimal128 (or integers) when exact decimals matter

(8) which type for what
-------------------------
age, counts, quantity, stock          Int32   (or a plain number with "number" in the validator)
ids, big counters, millisecond times  Int64 (Long)
ratings, averages, coordinates, stats Double   (small rounding errors are fine)
MONEY                                 Decimal128, or integers in the smallest unit
==> money as integer: store 1999 piasters (19.99 EGP) as an int and divide when displaying
==> money as Decimal128: exact, but heavier (16 bytes) and awkward in JavaScript (see 13)
==> NEVER store money as a Double

(9) arithmetic and type promotion (aggregation)
-------------------------------------------------
int + int        -> int (it becomes long automatically if the result overflows)
int + long       -> long
int + double     -> double
anything + decimal -> decimal
$divide          -> always double (or decimal if an input is decimal), even for 4 / 2 = 2 (double)
==> $inc on an int field with an integer keeps it numeric; with a fraction it turns the field into a double
==> $inc past the int range moves the field to long
==> math operators: $add $subtract $multiply $divide $mod $pow $sqrt $abs $ceil $floor $trunc $round

(10) rounding
---------------
{ $round: ["$avgAge", 1] }        // 26.666 -> 26.7
{ $round: ["$price", 0] }         // to a whole number
{ $round: ["$salary", -2] }       // to the nearest hundred
{ $trunc: ["$x", 1] }             // cut without rounding
{ $ceil: "$x" }, { $floor: "$x" }
==> $round rounds a tie to the EVEN neighbour (2.5 -> 2, 3.5 -> 4): check the docs for the exact rule in your version
==> $round, $trunc need 4.2 or later

(11) converting types
-----------------------
{ $toInt: "$v" }  { $toLong: "$v" }  { $toDouble: "$v" }  { $toDecimal: "$v" }
{ $convert: { input: "$v", to: "int", onError: 0, onNull: 0 } }
==> $toInt of 5.9 gives 5 (the fraction is cut, not rounded): round first with $round if you need rounding
==> $toInt of a number outside the int range, or of a bad string like "abc", gives an error
==> $convert with onError avoids the error
==> fix a collection of string numbers with a pipeline update:
    db.products.updateMany({ price: { $type: "string" } }, [ { $set: { price: { $toDecimal: "$price" } } } ])

(12) comparison, sorting, indexes
-----------------------------------
==> different numeric types compare by VALUE: 25 (int) = 25.0 (double) = NumberDecimal("25")
==> db.users.find({ age: 25 }) matches an int 25 and a double 25
==> sort and range queries ($gt, $lt) work across numeric types
==> a unique index treats 1 and 1.0 as the same value
==> numbers vs strings are DIFFERENT types: a string "30" is not matched by { age: 30 }
==> sorting strings gives "10" before "9": store numbers as numbers
==> the exact order across types (numbers, strings, null, ...) is defined by the BSON comparison order, check the docs if you mix types

(13) Mongoose / NestJS
------------------------
==> @Prop({ type: Number, min: 0 }) age: number          // JS number, the driver writes whole numbers as Int32 and fractions as Double
==> money: @Prop({ type: mongoose.Schema.Types.Decimal128 }) price: mongoose.Types.Decimal128
==> Decimal128 comes back as an object: convert it with price.toString() before sending JSON, or use a getter / toJSON transform
==> create one: mongoose.Types.Decimal128.fromString("19.99")
==> in aggregate() Mongoose does NOT cast: convert string numbers yourself (Number(...) or $toDecimal)
==> validate numbers in the DTO: @IsInt(), @IsNumber(), @Min(0)

(14) cost and size
--------------------
==> Int32 4 bytes, Int64 and Double 8 bytes, Decimal128 16 bytes
==> they affect document size and index size, but rarely matter unless you have millions of documents
==> don't use Decimal128 everywhere "just in case": use it where exactness matters (money)

(15) common mistakes
----------------------
==> bsonType "int" in the validator and then inserting 25.5 or a double (the document is rejected)
==> numbers stored as strings ("25"), then range queries and sorting give wrong results
==> using Double for money and getting 0.30000000000000004 style results
==> JS numbers above 9,007,199,254,740,991 losing precision
==> NumberDecimal(19.99) without quotes: the double is converted first, use NumberDecimal("19.99")
==> NumberLong(9007199254740993) without quotes: the JS number is already rounded, use a string
==> expecting $divide to return an integer
==> sending Decimal128 straight to JSON in an API and getting { $numberDecimal: "19.99" }

(16) comparison with SQL
--------------------------
SQL                              Mongo
INT                              Int32
BIGINT                           Int64 (Long)
DOUBLE PRECISION / FLOAT         Double
NUMERIC(p, s) / DECIMAL          Decimal128
==> PostgreSQL NUMERIC is the type used for money, like Decimal128 in Mongo
==> SQL columns have ONE fixed type, a Mongo field can hold different types in different documents, so the validator matters