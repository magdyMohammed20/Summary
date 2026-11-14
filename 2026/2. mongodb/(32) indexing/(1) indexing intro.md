(1) normal flow without indexing when execute find operations
------------------------
==> when try to find specific documents using specific condition (db.users.find({country: "UK"}))
==> mongo makes (collection scan) on all documents to find the documents that matched the condition
==> so if we have 1m documents the find operation will be much slow

(2) indexing
--------------
==> An index is a separate, sorted data structure (B-tree) that stores the values of one or more fields, and each value points to the document(s) that contain it.
==> is ordered list of elements in memory which points to a document in the collection 
==> when create an index on a field of a document it basically creates pointers in the memory which is stored and points to a document in a collection
==> so mongo instead of makes collection scan will make (index scan) for find the matched documents directly without scaning all documents
==> we perform the indexing on the documents fields (country - age - ...etc)
==> but there are a cost when create the index when update the fields must updates the indexes too

