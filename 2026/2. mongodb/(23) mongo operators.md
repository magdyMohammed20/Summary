(1) reading data from mongo collection
------------------
==> db.users.findOne() / db.users.findOne({username: 'magdy'}) : returns the first document from the collection if no filter criteria is provided , 
otherwise if the filter criteria is provided will return the first matching the document

==> db.users.find() / db.users.find({username: 'mohammed'}) : returns all documents from collection if no filter criteria provided, 
otherwise if filter criteria provided will returns all the matching documents


(2) more filters what is i need to get users which id is greater than 5 so will uses the mongo operators
----------------------
==> db.users.find({id: {$gt: 100}}) // find users which id greater than 100
==> db.users.find({id: {$gte: 100}}) // find users which ud greater than or equal to 100
==> Multiple conditions in one filter = AND
    db.users.find({ gender: 'male', 'address.city': 'cairo' })

==> Nested fields use dot notation, inside quotes
    db.users.find({ 'address.country': 'Egypt' })

(3) operators classifications
-------------------------------
==> Query selector
        - comparison
        - logical
        - element
        - evaluation
        - array
        - comments
        - Geospatial

==> projection
        - $
        - $elemMatch
        - $meta
        - $slice


(4) query selectors: comparison
-----------------------------------
==> I need users with id greater than 5, so use a comparison operator

==> $gt   greater than             db.users.find({ id: { $gt: 5 } })
==> $gte  greater than or equal    db.users.find({ id: { $gte: 5 } })
==> $lt   less than                db.users.find({ id: { $lt: 5 } })
==> $lte  less than or equal       db.users.find({ id: { $lte: 5 } })
==> $eq   equal                    db.users.find({ id: { $eq: 5 } })   // same as { id: 5 }
==> $ne   not equal                db.users.find({ id: { $ne: 5 } })
==> $in   matches any in a list    db.users.find({ id: { $in: [1, 2, 3] } })
==> $nin  matches none in a list   db.users.find({ id: { $nin: [1, 2, 3] } })

==> Range (two operators on the same field)
    db.users.find({ id: { $gt: 5, $lt: 20 } })    // 5 < id < 20


(5) query selectors: logical
-----------------------------------
==> $and  db.users.find({ $and: [{ gender: 'male' }, { id: { $gt: 5 } }] })
          db.users.find({gender: "male" , id :{$gt: 5}})
          db.users.find({ $and: 
                                [
                                    { gender: 'male' }, 
                                    { $or: [ { id: { $gt: 5 } } , {id: {$lt: 10} } ] } 
                                ] 
                        })

==> $or   db.users.find({ $or: [{ 'address.city': 'cairo' }, { 'address.city': 'giza' }] })
==> $nor  none of the conditions match
          db.users.find({ $nor: [{ gender: 'male' }, { id: { $gt: 5 } }] })
==> $not  db.users.find({ id: { $not: { $gt: 5 } } })


(6) query selectors: element and evaluation
-----------------------------------
--- element ---
==> $exists  field is present
    db.users.find({ gender: { $exists: true } })

==> $type    field has a BSON type
    db.users.find({ id: { $type: 'number' } })

--- evaluation ---
Evaluation operators check a value (or the whole document) using a pattern,
an expression, a search, or a schema, instead of a simple comparison.

Sample data used below:
  { name: 'Magdy',  email: 'magdy@gmail.com', salary: 5000, bonus: 800,  id: 1 }
  { name: 'Mariam', email: 'mariam@test.com', salary: 3000, bonus: 3500, id: 2 }
  { name: 'Ali',    email: 'ali@test.com',    salary: 4000, bonus: 4000, id: 3 }


==> $regex   pattern match on strings
    syntax: { field: { $regex: 'pattern', $options: 'flags' } }
            { field: /pattern/flags }                          // shorthand

    db.users.find({ name: { $regex: '^ma', $options: 'i' } })  // starts with "ma", case-insensitive
    db.users.find({ name: /^ma/i })                            // same, shorthand
    db.users.find({ name: /li$/ })                             // ends with "li"
    db.users.find({ name: /ar/ })                              // contains "ar"
    db.users.find({ email: /@gmail\.com$/ })                   // gmail addresses (escape the dot)
    db.users.find({ name: /^(magdy|ali)$/i })                  // exactly magdy or ali

    options:
        i   ignore case
        m   multiline (^ and $ match each line)
        x   extended (ignore whitespace in the pattern)
        s   dot (.) also matches newline

    notes:
        - case-sensitive by default
        - only works on string fields
        - a pattern anchored at the start (^abc) can use an index
        - unanchored or case-insensitive patterns scan more (slower on big collections)
        - do not mix the two forms: { $regex: /abc/, $options: 'i' } is valid only in some drivers,
          so use either the shorthand /abc/i or the string form with $options


==> $expr    compare fields of the same document / use aggregation expressions
    syntax: { $expr: { <operator>: [ '$field1', '$field2' ] } }

    db.users.find({ $expr: { $gt: ['$salary', '$bonus'] } })   // salary greater than bonus
    db.users.find({ $expr: { $eq: ['$salary', '$bonus'] } })   // salary equals bonus
    db.users.find({ $expr: { $gt: [{ $add: ['$salary', '$bonus'] }, 6000] } })   // salary + bonus > 6000
    db.users.find({ $expr: { $gt: [{ $subtract: ['$salary', '$bonus'] }, 3000] } })   // salary - bonus > 6000

    result with the sample data:
        $gt  -> Magdy (5000 > 800)
        $eq  -> Ali   (4000 = 4000)
        sum  -> Magdy (5800 no), Mariam (6500 yes), Ali (8000 yes)
        sub  -> Magdy (4200 yes), Mariam (-500 no), Ali (0 no)

    notes:
        - field names inside $expr start with $ ('$salary')
        - use it when the value to compare against is ANOTHER FIELD, not a constant
        - can combine with other conditions:
          db.users.find({ id: { $gt: 1 }, $expr: { $gt: ['$salary', '$bonus'] } })
        - supports math, string, date, and condition operators ($add, $multiply, $concat, $cond ...)
        - modern, safe replacement for $where


==> $text    full-text search on words (needs a text index)
    step 1: create the index (one text index per collection)
        db.users.createIndex({ name: 'text' })
        db.articles.createIndex({ title: 'text', body: 'text' })   // several fields in one index

    step 2: search
        db.users.find({ $text: { $search: 'ali' } })
        db.articles.find({ $text: { $search: 'mongodb tutorial' } })   // any word (OR)
        db.articles.find({ $text: { $search: '"mongodb tutorial"' } }) // exact phrase
        db.articles.find({ $text: { $search: 'mongodb -sql' } })       // contains mongodb, not sql

    sort by relevance (uses the $meta projection operator):
        db.articles.find(
          { $text: { $search: 'mongodb' } },
          { title: 1, score: { $meta: 'textScore' } }
        ).sort({ score: { $meta: 'textScore' } })

    other options:
        { $text: { $search: 'ali', $caseSensitive: true } }
        { $text: { $search: 'cafe', $diacriticSensitive: true } }
        { $text: { $search: 'ali', $language: 'english' } }

    notes:
        - only ONE text index per collection
        - searches whole words (with stemming: "running" matches "run"), not substrings
          so { $search: 'al' } will NOT find "ali"; use $regex for partial matches
        - ignores common stop words (the, a, is ...)
        - $text must be in the top-level query (not inside $nor, and it is restricted inside $or)
        - without a text index you get the error: "text index required for $text query"


==> $mod     remainder after division
    syntax: { field: { $mod: [divisor, remainder] } }
    db.users.find({ id: { $mod: [2, 0] } })      // find documents which when the id divided on 2 the remainder becomes 0 (even id's)
    db.users.find({ id: { $mod: [2, 1] } })      // find documents which when the id divided on 2 the remainder becomes 1 (odd id's)
    - array must contain exactly 2 numbers; divisor  cannot be 0; numeric fields only


==> $jsonSchema   match documents by a JSON schema
    db.users.find({ $jsonSchema: { required: ['email'], properties: { salary: { bsonType: 'int' } } } })
    - the same operator used in the collection validator (createCollection)


==> $where   run JavaScript on each document
    db.users.find({ $where: 'this.salary > this.bonus' })
    - slow, cannot use indexes, unsafe with user input
    - prefer $expr


--- which one to use ---
    partial or pattern match on text   -> $regex
    compare two fields                 -> $expr
    search words with ranking          -> $text
    even/odd, every Nth record         -> $mod
    validate document structure        -> $jsonSchema
    custom JavaScript                  -> avoid $where, use $expr


(7) query selectors: array
-----------------------------------
Given: { name: 'Ali', skills: ['js', 'node', 'mongo'] }

==> db.users.find({ skills: 'node' })                     // array contains 'node'
==> db.users.find({ skills: { $all: ['js', 'node'] } })   // contains all of these
==> db.users.find({ skills: { $size: 3 } })               // array length is 3
==> db.users.find({ skills: { $in: ['js', 'python'] } })  // contains any of these
==> $elemMatch  several conditions on the SAME array element
    db.orders.find({ items: { $elemMatch: { name: 'pen', qty: { $gt: 3 } } } })
    db.candidates.find({experience: {$elemMatch: {$or:[{company: "Noon"} , {company:"Salla"}]} }}) // select all candidates which worked in Noon or Salla


(8) query selectors: comment and geospatial
-----------------------------------
==> $comment  adds a label to the query (shows in logs/profiler, no effect on results)
    db.users.find({ id: { $gt: 5 }, $comment: 'report: new users' })

==> geospatial: $near, $nearSphere, $geoWithin, $geoIntersects
    - needs a 2dsphere index
    - coordinates are [longitude, latitude]
    db.places.createIndex({ location: '2dsphere' })
    db.places.find({
      location: { $near: { $geometry: { type: 'Point', coordinates: [31.2, 30.0] },
                           $maxDistance: 5000 } }       // meters
    })


(9) projection (choose which fields to return)
-----------------------------------
==> 2nd argument of find / findOne
    db.users.find({}, { name: 1, email: 1 })           // only name, email (+ _id)
    db.users.find({}, { name: 1, email: 1, _id: 0 })   // hide _id
    db.users.find({}, { address: 0 })                  // all fields except address
    db.users.find({}, { "address.street": 0 })         // all fields of user with address except street

==> Rule: do not mix 1 and 0 in the same projection (the only exception is _id)

==> projection operators
    $          first array element matched by the query
               db.users.find({ skills: 'js' }, { 'skills.$': 1 })

    $elemMatch first array element that matches a condition
               db.orders.find({}, { items: { $elemMatch: { qty: { $gt: 3 } } } })

    $meta      query metadata (for example text search score)
               db.users.find({ $text: { $search: 'ali' } },
                             { name: 1, score: { $meta: 'textScore' } })

    $slice     part of an array
               { skills: { $slice: 2 } }        // first 2
               { skills: { $slice: -2 } }       // last 2
               { skills: { $slice: [1, 2] } }   // skip 1, take 2


(10) sort, limit, skip, count
-----------------------------------
==> sort     db.users.find().sort({ name: 1 })      // 1 = ascending, -1 = descending
==> limit    db.users.find().limit(5)               // first 5 only
==> skip     db.users.find().skip(10)               // skip the first 10
==> pagination (page 3, 10 per page)
             db.users.find().sort({ _id: 1 }).skip(20).limit(10)
==> count    db.users.countDocuments({ gender: 'male' })
             db.users.estimatedDocumentCount()      // fast, no filter
==> distinct db.users.distinct('address.city')


(11) important notes
-----------------------------------
==> Queries are case-sensitive: 'Cairo' does not match 'cairo'
==> Queries are type-sensitive: { id: 5 } does not match { id: '5' }
==> Without sort(), the order is not guaranteed
==> Large skip() values are slow; for big data paginate with { _id: { $gt: lastId } }
==> In mongosh, .pretty() is not needed