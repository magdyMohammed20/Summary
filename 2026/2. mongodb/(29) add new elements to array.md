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

(2) add/push element to array
--------------------------
    
    db.students.updateOne(
        {_id: 1} , 
        { 
            $push: { grades: {subject:"science", score: 80} } 
        }
    )

(3) add/push multiple elements to array with sort
--------------------------
    
    db.students.updateOne(
        {_id: 1} , 
        { 
            $push: { grades: {
                    $each : 
                        [
                            {subject:"science", score: 80},
                            {subject:"programming", score: 40},
                            {subject:"geology", score: 30}
                        ],
                    $sort: {score: 1} // sorts the entire array after the new elements are appended.
                } ,
                
                
            } 
        }
    )


(3) add/push multiple elements to array with sort and slice
--------------------------
==> after run the following grades becomes (grades: [ { subject: "geology", score: 30 } ])

    db.students.updateOne(
        {_id: 1} , 
        { 
            $push: { grades: {
                    $each : 
                        [
                            {subject:"science", score: 80},
                            {subject:"programming", score: 40},
                            {subject:"geology", score: 30}
                        ],
                    $sort: {score: 1},
                    $slice: 1 // replaces Sara’s entire grades array with a single element: the lowest-scoring grade in the array after the three new ones are added.

                } 
                
            } 
        }
    )


(4) push to array and ensure there is no duplication
------------------------------------------------------
==> if object {subject:"geology", score: 30} already exist will not push it otherwise will push it

    db.students.updateOne(
        {_id: 1} , 
        { 
            $addToSet: { grades: {subject:"geology", score: 30} } 
        }
    )