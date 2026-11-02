(1) write concern
-------------------
==> defines the level of acknowledgment required from database for a write operation to be considered successful

(2) when build small app and installs mongo server on the local machine 1 server is enough to handle operations (primary server)
    which opeartions occurs from the client (mongo shell - backend , ....)
    but for large and interprise apps must have (secondary servers) at this case whole server called (Replica set)
    and storing on secondary servers will be through the primary server and can't be access directly 

(3) why secondary servers
--------------------------
==> if the primary server is down we still have backup on the secondary servers
==> for data protection which data stored in multiple places
==> distribute the reading data load on different servers
==> generates reports , analytics and backups on secondary servers so the primary server will not be busy
==> secondary servers can be distributed geographically (Egypt - Europe) for enable data recovery and fast reading for area of users 

(4) write concern
-------------------
==> {w: "majority"} : will get acknowledgment from the server after insert the data and data stored in majority of the servers (3 of 4 from servers stores and backups the data)
==> {w: 1} : will get acknowledgment from the server after insert the data and data stored on the primary server only
==> {w: 4} : if we have primary server + 3 secondary servers will get acknowledgment from the server after insert the data and data stored in all 4 servers
==> {w: 0 } : will not wait any acknowledgment from server and there is no inserted id from the server the driver will generate the id 

(5) samples
--------------

    db.products.insertOne(
        {name:'iphone' , price: 100},
        {
            writeConcern: {w : "majority"}
        }
    )


    db.products.insertMany(
        [
            {name:'iphone20' , price: 100},
            {name: 'TV' , price: 200}
        ],
        {
            ordered: false,
            writeConcern: {w : "majority"}
        }
    )