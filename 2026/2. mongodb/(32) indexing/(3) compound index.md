(1) compound index
---------------------
==> an index on more than one field in the same index
==> db.users.createIndex({ country: 1, age: -1 })
==> the index is sorted by country first, then by age inside each country
==> default name is country_1_age_-1

(2) when use compound index
-----------------------------
==> when queries filter or sort on multiple fields together
==> db.users.find({ country: "UK", age: { $gt: 25 } })
==> one compound index is faster than two single indexes for this query

(3) field order matters (prefix rule)
---------------------------------------
==> index { country: 1, age: -1 } supports:
    - find({ country: "UK" })                    // first field only (prefix)
    - find({ country: "UK", age: 30 })           // both fields
==> it does NOT efficiently support:
    - find({ age: 30 })                          // age alone is not a prefix
==> so a compound index on { country, age } makes a separate single index on { country } redundant

(4) compound index with sort
------------------------------
==> sort direction must match the index or be its exact reverse
==> index { country: 1, age: -1 } supports:
    - sort({ country: 1, age: -1 })              // same as index
    - sort({ country: -1, age: 1 })              // exact reverse
==> it does NOT support:
    - sort({ country: 1, age: 1 })               // mixed direction (needs another index)


(5) ESR rule (how to order the fields)
-----------------------------------------
==> E = Equality fields first   (country: "UK")
==> S = Sort fields second      (sort by name)
==> R = Range fields last       (age > 25)
==> example query:
    db.users.find({ country: "UK", age: { $gt: 25 } }).sort({ name: 1 })
==> best index: db.users.createIndex({ country: 1, name: 1, age: 1 })


(6) drop it
--------------
==> db.users.dropIndex({ country: 1, age: -1 })
==> or by name: db.users.dropIndex("country_1_age_-1")

notes:
==> max 32 fields in one compound index
==> same cost as any index: slower writes, more disk and RAM
==> design the index from your real queries, not from the field list