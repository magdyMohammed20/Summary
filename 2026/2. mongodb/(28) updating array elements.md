(1) insert data for training
------------------------------

    db.students.insertMany([
        {
            _id: 1,
            name: "Sara",
            grades: [
                { subject: "math", score: 55 },
                { subject: "art", score: 90 },
                { subject: "math", score: 70 }
            ]
        },
        { _id: 2, name: "Omar", scores: [80, 90, 80] }
    ])

(2) update first array element that matched the condition ($)
------------------------

    db.students.updateOne(
        { _id: 1, "grades.subject": "math" },
        { $set: { "grades.$.score": 100 } }
    )

(3) update all array elements that matched the condition
----------------

    // Add 5 to every score in Sara's grades ($[])
    db.students.updateOne(
        { _id: 1 },
        { $inc: { "grades.$[].score": 5 } }
    )


    // for premitive arrays (scores: [60, 90, 75])
    db.students.updateOne(
        { _id: 1 },
        { $inc: { "scores.$[]": 10 } } 
    )
    

(4) This sets exper: 3 on every grade element with score > 60, in every student that has at least one such grade.
-----------------------------------------

    db.students.updateMany(
        { "grades.score": { $gt: 60 } },
        { $set: { "grades.$[el].exper": 3 } },
        { arrayFilters: [{ "el.score": { $gt: 60 } }] }
    )