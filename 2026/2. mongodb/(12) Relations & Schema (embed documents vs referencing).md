(1) Data Modeling
-------------------
==> designing structure of the data to efficiently store and retrieve information
    which mongodb uses flexible schema , allowing to adapt to changing data requirements

(2) ways of implement relations
--------------------------------
==> embeded documents
==> referencing

(3) embeded documents
-----------------------
==> Sample: customer document can contains nested documents for orders and each order have it's own products

    {
        name: "customer_name",
        orders:[
            {
                order_id: 1,
                products:[
                    {id: 1 , name: "product1"},
                    {id: 2 , name: "product2"}
                ]
            },
            {
                order_id: 2,
                products:[
                    {id: 3 , name: "product3"},
                    {id: 4 , name: "product4"}
                ]
            }
        ]
    }

(4) advantages and disadvantages for (embeded documents)
---------------

==> Advantage:

    • All the information is present in the same document of a collection. 
    So here, we do not have to query multiple tables to fetch all the related data. 
    This makes the query faster and improves the performance.

==> Disadvantage:

    • This can lead to redundant or duplicate data in the collection. (as product can be duplicated for each order in each user)
    • Since we are requesting a document, which stores all the information related to a given entity, it might also require higher network bandwidth.
    • The maximum size of a document cannot exceed 16MB. 
    In this approach, since all the information is stored in the same document, it might lead to increase in document size, and it is possible that the document size might exceed 16 MB limit.

(5) referencing
-----------------
==> we store data in different collections and we reference the related data from one collection to another collection using it's object id
==> Sample: in customer collection can include the array of orders which contains 'id' for each order
            in orders collection can include the array of products which contains 'id' for each product
            in products collections will contains the normal products data


(6) advantages and disadvantages for (referencing)
---------------
==> Advantage:

    • We have less or no redundant data at all.
    • The documents are leaner and most of the time it will fit the 16 MB size limit of a document.

==> Disadvantage:

    • To fetch all the related data, we will have to query multiple collections. 
    And this can effect the performance of the application.

(7) criteria that must consider for choose between embeded documents and referencing
----------------------
==> Related Data Size : For embeded documents ensure that data must not exceed the limit for each document
==> Data Redundancy : the related data in embeded documents shouldn't create too many duplicate records
==> Data Growth Frequency (embeded documents): number of related data stored as embeded document shouldn't grow idefinitely over a period
==> closeness of relations (embeded documents) : is it always required to fetch the related data with the parent data
==> Frequency of Read/Write : is the related data stored as embeded documents is read or updated more frequently, use reference approach

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(8) Relationship Cardinalities
------------------------------
| Relationship | Description | Example | Recommended Approach |
|---|---|---|---|
| One-to-One | One document relates to one document | User <-> Profile | Embed if always accessed together, else reference |
| One-to-Many | One document has many related documents | User <-> Posts/Orders | Embed if small/few & always needed. Reference if many/growing |
| Many-to-Many | Many docs relate to many docs | Students <-> Courses | Usually reference with arrays of ObjectIds |

(9) $lookup - SQL-like Joins in MongoDB
----------------------------------------
==> $lookup performs left outer join between collections
==> Available in Aggregation Pipeline

==> Example: Get users with their orders
    db.users.aggregate([
      {
        $lookup: {
          from: "orders",        // collection to join
          localField: "_id",     // field from users
          foreignField: "userId",// field from orders
          as: "orders"           // output array field
        }
      }
    ])

==> Result: Each user document gets an "orders" array with matching order documents

(10) Normalization vs Denormalization
--------------------------------------
| Concept | Definition | Pros | Cons |
|---|---|---|---|
| Normalization | Split data into multiple collections (like SQL) | Less duplication, easier updates | More queries, needs $lookup/joins |
| Denormalization | Duplicate/embed related data together | Faster reads, single query | Data duplication, harder to keep in sync |

==> MongoDB favors denormalization for read performance, but don't overdo it

(11) Referencing with ObjectId
------------------------------
==> Store references as ObjectIds

==> Example:
    // users collection
    { _id: ObjectId("..."), name: "Magdy" }
    
    // orders collection
    { _id: ObjectId("..."), userId: ObjectId("..."), total: 500, items: [...] }

==> Benefits: lean documents, no duplication, easier to update shared data
==> In Mongoose, you can use .populate() to mimic joins

(12) Hybrid Approach (Recommended in Practice)
----------------------------------------------
==> Best solution is often a mix

==> Examples:
    • Embed: User's address, profile settings (always needed with user)
    • Reference: Orders, reviews, posts (can grow large, accessed separately)
    • Embed summary, reference details: Store product name/price in order items (snapshot) to avoid breaking history if product changes

==> Rule of thumb: If related data is small, stable, and always fetched together -> Embed. If large, changes often, or queried independently -> Reference.
