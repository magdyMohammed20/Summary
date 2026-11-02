(1) insertion default ordering (ordered insertion)
--------------------------------
==> try to execute the following commands
==> After insert will find that only 4 documents inserted (EG - SA - UAE - SUD) that's as 'SA' duplication 
    with same _id which will prevent 'ALG' to inserted

    
    // first
    db.countries.insertMany([
        {_id: 'EG' , name: 'egypt'},
        {_id: 'SA' , name: 'saudi arabia'},
        {_id: 'UAE' , name: 'united arab emirates'}
    ])

    // second
    db.countries.insertMany([
        {_id: 'SUD' , name: 'sudan'},
        {_id: 'SA' , name: 'saudi arabia'},
        {_id: 'ALG' , name: 'algeria'}
    ])

(2) cancel the ordered insertion
----------------------------------
==> we need when insert many documents and if there are document that have problem we need to escape it and continue in insertion for next documents

    // for this if SUD and SA already exist we need to continue insert 'ALG'
    db.countries.insertMany([undefined
        {_id: 'SUD' , name: 'sudan'},
        {_id: 'SA' , name: 'saudi arabia'},
        {_id: 'ALG' , name: 'algeria'}
    ] , 
        {
            ordered: false //////// add this ///////////
        }
    )