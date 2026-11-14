(1) remove element from array
-------------------------------

    db.students.updateOne({name:"Sara"} , {$pull:{grades:{subject:"geology2"}}})

(2) pop
---------

    db.students.updateOne({name:"Sara"} , {$pop:{grades: -1 }}) // remove from first

    db.students.updateOne({name:"Sara"} , {$pop:{grades: 1 }}) // remove from end
