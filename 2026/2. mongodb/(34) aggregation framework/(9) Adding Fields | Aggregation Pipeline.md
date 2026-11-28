# Adding Fields | Aggregation Pipeline | MongoDB

## (1) `$addFields`

==\> adds new fields to documents that reach this stage

==\> keeps ALL existing fields (including `_id`)

==\> can add one field or multiple fields in the same stage

==\> can use:

- fixed values
- existing fields
- calculations
- conditional expressions
- array expressions

==\> syntax:

javascript

```javascript
{
  $addFields: {
    newField: expression
  }
}
```

==\> `$addFields` does NOT permanently update the original collection

==\> it only changes the documents returned by the aggregation pipeline

## (2) first example

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      country: "Egypt"
    }
  }
])
```

==\> result example:

javascript

```javascript
[
  {
    _id: ObjectId("..."),
    name: "Ahmed",
    age: 25,
    country: "Egypt"
  },
  {
    _id: ObjectId("..."),
    name: "Mona",
    age: 30,
    country: "Egypt"
  }
]
```

==\> every document gets a new field called `country`

==\> existing fields remain unchanged

## (3) adding multiple fields

==\> you can add multiple fields inside ONE `$addFields`

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      country: "Egypt",
      isActive: true,
      bonus: 500
    }
  }
])
```

==\> result example:

javascript

```javascript
{
  name: "Ahmed",
  age: 25,
  country: "Egypt",
  isActive: true,
  bonus: 500
}
```

==\> no need to write multiple `$addFields` stages

==\> you can add 2, 3, or more fields in one stage

## (4) using existing fields

==\> use `$` before a field name to get its value from the current document

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      username: "$name",
      userAge: "$age"
    }
  }
])
```

==\> `$name` means the value of the existing `name` field

==\> `$age` means the value of the existing `age` field

==\> result:

javascript

```javascript
{
  name: "Ahmed",
  age: 25,
  username: "Ahmed",
  userAge: 25
}
```

==\> IMPORTANT:

- `"name"` is just a string
- `"$name"` references a document field
- `"$age"` references the age field

## (5) using calculations

==\> you can calculate new fields using existing numeric fields

==\> common arithmetic operators:

| Operator | Meaning |
| --- | --- |
| `$add` | addition |
| `$subtract` | subtraction |
| `$multiply` | multiplication |
| `$divide` | division |
| `$mod` | remainder |

==\> example: calculate annual salary

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      annualSalary: {
        $multiply: ["$salary", 12]
      }
    }
  }
])
```

==\> input:

javascript

```javascript
{
  name: "Ahmed",
  salary: 5000
}
```

==\> result:

javascript

```javascript
{
  name: "Ahmed",
  salary: 5000,
  annualSalary: 60000
}
```

==\> another example: calculate the average of two exam grades

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      average: {
        $divide: [
          { $add: ["$grade1", "$grade2"] },
          2
        ]
      }
    }
  }
])
```

==\> if grade1 = 80 and grade2 = 100

==\> average = 90

## (6) overwriting an existing field (IMPORTANT)

==\> if the new field name already exists, `$addFields` REPLACES its old value

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      age: 100
    }
  }
])
```

==\> before:

javascript

```javascript
{ name: "Ahmed", age: 25 }
```

==\> after:

javascript

```javascript
{ name: "Ahmed", age: 100 }
```

==\> the original `age` value (25) is replaced in the aggregation result

==\> the original collection is NOT modified

==\> you can also overwrite `_id`, but be careful because it changes the document identifier in the pipeline output

## (7) using `$cond` (if / else)

==\> `$cond` allows you to add a field based on a condition

==\> syntax:

javascript

```javascript
{
  $cond: {
    if: condition,
    then: valueIfTrue,
    else: valueIfFalse
  }
}
```

==\> example: users older than or equal to 25 are adults

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      status: {
        $cond: {
          if: { $gte: ["$age", 25] },
          then: "Adult",
          else: "Young"
        }
      }
    }
  }
])
```

==\> result:

javascript

```javascript
{ name: "Ahmed", age: 25, status: "Adult" }
{ name: "Mona", age: 20, status: "Young" }
```

==\> `$gte` means greater than or equal

==\> `$cond` works like `if / else` in JavaScript

==\> shorthand syntax also exists:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      status: {
        $cond: [
          { $gte: ["$age", 25] },
          "Adult",
          "Young"
        ]
      }
    }
  }
])
```

## (8) using `$ifNull`

==\> `$ifNull` checks whether a field is null or missing

==\> if it is null or missing, it returns a default value

==\> syntax:

javascript

```javascript
{
  $ifNull: ["$fieldName", defaultValue]
}
```

==\> example: users without a phone number get `"No Phone"`

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      phone: {
        $ifNull: ["$phone", "No Phone"]
      }
    }
  }
])
```

==\> before:

javascript

```javascript
{ name: "Ahmed", age: 25 }
{ name: "Mona", age: 20, phone: null }
{ name: "Ali", age: 30, phone: "01012345678" }
```

==\> after:

javascript

```javascript
{ name: "Ahmed", age: 25, phone: "No Phone" }
{ name: "Mona", age: 20, phone: "No Phone" }
{ name: "Ali", age: 30, phone: "01012345678" }
```

==\> existing non-null values remain unchanged

==\> IMPORTANT: `$ifNull` also treats missing fields as null

## (9) adding fields using array expressions

==\> you can create new fields based on arrays

==\> common array operators:

| Operator | Meaning |
| --- | --- |
| `$size` | number of elements |
| `$first` | first element |
| `$last` | last element |
| `$arrayElemAt` | element at a specific index |
| `$concatArrays` | combines arrays |

==\> example training data:

javascript

```javascript
{
  name: "Ahmed",
  skills: ["js", "react", "node"]
}
```

==\> count the number of skills:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      skillsCount: { $size: "$skills" }
    }
  }
])
```

==\> result:

javascript

```javascript
{
  name: "Ahmed",
  skills: ["js", "react", "node"],
  skillsCount: 3
}
```

==\> get the first skill:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      firstSkill: { $arrayElemAt: ["$skills", 0] }
    }
  }
])
```

==\> result:

javascript

```javascript
{
  name: "Ahmed",
  skills: ["js", "react", "node"],
  firstSkill: "js"
}
```

==\> IMPORTANT: `$size` expects an array. If the field is missing or null, it causes an error. Use `$ifNull` to provide an empty array:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      skillsCount: {
        $size: { $ifNull: ["$skills", []] }
      }
    }
  }
])
```

## (10) adding fields using `$concat`

==\> `$concat` joins strings together

==\> example: create a full name

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      fullName: {
        $concat: ["$firstName", " ", "$lastName"]
      }
    }
  }
])
```

==\> input:

javascript

```javascript
{
  firstName: "Ahmed",
  lastName: "Samir"
}
```

==\> result:

javascript

```javascript
{
  firstName: "Ahmed",
  lastName: "Samir",
  fullName: "Ahmed Samir"
}
```

==\> IMPORTANT: `$concat` returns null if an argument is null or missing

==\> use `$ifNull` if you want a default value:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      fullName: {
        $concat: [
          { $ifNull: ["$firstName", ""] },
          " ",
          { $ifNull: ["$lastName", ""] }
        ]
      }
    }
  }
])
```

## (11) adding a field with `$switch`

==\> `$switch` works like `switch / case` in JavaScript

==\> useful when you have multiple conditions

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      level: {
        $switch: {
          branches: [
            {
              case: { $gte: ["$age", 40] },
              then: "Senior"
            },
            {
              case: { $gte: ["$age", 25] },
              then: "Adult"
            },
            {
              case: { $gte: ["$age", 18] },
              then: "Young Adult"
            }
          ],
          default: "Minor"
        }
      }
    }
  }
])
```

==\> example results:

javascript

```javascript
{ name: "Ahmed", age: 45, level: "Senior" }
{ name: "Mona", age: 30, level: "Adult" }
{ name: "Ali", age: 20, level: "Young Adult" }
{ name: "Sara", age: 15, level: "Minor" }
```

==\> MongoDB checks branches in order

==\> the first matching condition wins

==\> if no condition matches, it uses `default`

## (12) using `$addFields` with other stages

==\> aggregation stages execute in order

==\> example: filter users first, then add a field

javascript

```javascript
db.users.aggregate([
  {
    $match: {
      age: { $gte: 25 }
    }
  },
  {
    $addFields: {
      status: "Eligible"
    }
  }
])
```

==\> `$match` filters users

==\> `$addFields` adds the new field to the remaining users

==\> example: add a field, then filter using it

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      annualSalary: {
        $multiply: ["$salary", 12]
      }
    }
  },
  {
    $match: {
      annualSalary: { $gte: 60000 }
    }
  }
])
```

==\> IMPORTANT: a field created in `$addFields` can be used in the NEXT stage

==\> you cannot normally use a field created in the same `$addFields` stage as another sibling expression and expect it to be calculated first

## (13) `$addFields` vs `$project` vs `$set`

==\> all three can create new fields

`$addFields`

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      country: "Egypt"
    }
  }
])
```

==\> keeps all existing fields and adds the new field

`$project`

javascript

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      age: 1,
      country: "Egypt"
    }
  }
])
```

==\> controls which fields appear in the output

==\> fields not included are normally excluded

`$set`

javascript

```javascript
db.users.aggregate([
  {
    $set: {
      country: "Egypt"
    }
  }
])
```

==\> `$set` is an alias for `$addFields` in aggregation pipelines

| Feature | `$addFields` | `$project` | `$set` |
| --- | --- | --- | --- |
| Add fields | yes | yes | yes |
| Keep existing fields by default | yes | no | yes |
| Select/remove fields | no | yes | no |
| Alias of another stage | no | no | `$addFields` |

==\> use `$addFields` or `$set` when you want to add fields without removing existing ones

==\> use `$project` when you want to control the output structure

## (14) adding fields inside nested documents

==\> you can add fields inside an embedded document using dot notation

==\> example:

javascript

```javascript
{
  name: "Ahmed",
  address: {
    city: "Cairo",
    street: "Nasr City"
  }
}
```

==\> add a new field inside `address`:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      "address.country": "Egypt"
    }
  }
])
```

==\> result:

javascript

```javascript
{
  name: "Ahmed",
  address: {
    city: "Cairo",
    street: "Nasr City",
    country: "Egypt"
  }
}
```

==\> IMPORTANT: dot notation targets a nested field

==\> if the parent object is missing or null, don't assume dot notation will create the whole nested structure; use `$mergeObjects` when you need to handle that case safely

## (15) using `$mergeObjects` for nested fields

==\> `$mergeObjects` combines multiple documents into one document

==\> useful for adding or updating fields inside nested objects

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      address: {
        $mergeObjects: [
          { $ifNull: ["$address", {}] },
          { country: "Egypt" }
        ]
      }
    }
  }
])
```

==\> if `address` exists, its fields are preserved

==\> if `address` is missing or null, it starts with an empty object

==\> the new `country` field is added

==\> if the same field exists in both objects, the later object wins

## (16) `$addFields` with `$unwind`

==\> `$unwind` creates one output document per array element

==\> then `$addFields` can add information to each resulting document

==\> example:

javascript

```javascript
db.users.aggregate([
  { $unwind: "$skills" },
  {
    $addFields: {
      skillLength: { $strLenCP: "$skills" }
    }
  }
])
```

==\> input:

javascript

```javascript
{
  name: "Ahmed",
  skills: ["js", "react", "node"]
}
```

==\> result:

javascript

```javascript
{ name: "Ahmed", skills: "js", skillLength: 2 }
{ name: "Ahmed", skills: "react", skillLength: 5 }
{ name: "Ahmed", skills: "node", skillLength: 4 }
```

==\> each skill becomes a separate document

==\> `$addFields` calculates the length of each skill

## (17) does `$addFields` permanently update documents?

==\> NO

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      country: "Egypt"
    }
  }
])
```

==\> the new field appears in the aggregation result only

==\> if you run:

javascript

```javascript
db.users.find()
```

==\> you will NOT find the new `country` field in the original collection unless it already existed

==\> to permanently save aggregation results, use `$merge` or `$out` at the end of a pipeline

==\> example with `$merge`:

javascript

```javascript
db.users.aggregate([
  {
    $addFields: {
      country: "Egypt"
    }
  },
  {
    $merge: "users"
  }
])
```

==\> this writes the aggregation results back into the `users` collection

==\> BE CAREFUL: `$merge` has write effects, unlike `$addFields`

## (18) common mistakes

==\> forgetting `$` before an existing field name

javascript

```javascript
// wrong: adds the literal string "age"
{ $addFields: { userAge: "age" } }

// correct: copies the age value
{ $addFields: { userAge: "$age" } }
```

==\> thinking `$addFields` removes existing fields (it doesn't)

==\> thinking `$addFields` permanently changes the collection (it doesn't)

==\> overwriting an existing field without noticing

==\> using `$size` on a missing or null field

==\> using `$concat` with null or missing values

==\> expecting a field created in the same stage to be available to another expression in that stage

==\> confusing `$addFields` with `$project`

==\> forgetting that pipeline stages execute in order

## (19) in Mongoose / NestJS

==\> Mongoose example:

javascript

```javascript
const users = await User.aggregate([
  {
    $addFields: {
      annualSalary: {
        $multiply: ["$salary", 12]
      }
    }
  }
]);
```

==\> access the calculated field:

javascript

```javascript
console.log(users[0].annualSalary);
```

==\> filter using a calculated field:

javascript

```javascript
const users = await User.aggregate([
  {
    $addFields: {
      annualSalary: {
        $multiply: ["$salary", 12]
      }
    }
  },
  {
    $match: {
      annualSalary: { $gte: 60000 }
    }
  }
]);
```

==\> IMPORTANT: Mongoose does NOT automatically cast values inside aggregation pipelines like it does in many normal query operations

==\> convert strings to numbers, dates, and ObjectIds yourself when needed

==\> aggregation results are plain JavaScript objects by default, not normal hydrated Mongoose documents

## (20) comparison with SQL

| SQL | MongoDB |
| --- | --- |
| `SELECT *, 'Egypt' AS country FROM users` | `{ $addFields: { country: "Egypt" } }` |
| `SELECT salary * 12 AS annualSalary FROM users` | `{ $addFields: { annualSalary: { $multiply: ["$salary", 12] } } }` |
| `SELECT name AS username FROM users` | `{ $addFields: { username: "$name" } }` |
| `CASE WHEN age >= 18 THEN ...` | `$addFields` with `$cond` |

==\> `$addFields` is similar to adding calculated columns in SQL SELECT

## (21) performance

==\> `$addFields` itself does not normally reduce the number of documents

==\> it processes each document reaching the stage

==\> avoid creating unnecessary large fields

==\> put `$match` early when possible to reduce the number of documents processed

==\> indexes generally help `$match` when it can use an index, not calculations performed by `$addFields`

==\> if you calculate a field and then filter using that calculated value, MongoDB may need to calculate it before applying that filter

==\> use `explain("executionStats")` to inspect pipeline performance

## (22) rules of thumb

==\> need to add a new field and keep existing fields: `$addFields`

==\> need to rename/copy an existing field: use `$addFields` with `"$fieldName"`

==\> need to calculate values: `$addFields` + arithmetic operators

==\> need if/else: `$addFields` + `$cond`

==\> need multiple conditions: `$addFields` + `$switch`

==\> need a default for null/missing fields: `$ifNull`

==\> need to add a field inside an object: dot notation or `$mergeObjects`

==\> need to add a field permanently: `$merge` or `$out`

==\> remember: `$set` is an alias for `$addFields`