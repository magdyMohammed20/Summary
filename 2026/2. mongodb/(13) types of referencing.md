(1) types of referencing
--------------------------
==> child referencing
==> parent referencing
==> two-way referencing

(2) child referencing
------------------------
==> the parent document contains refrences of child documents
==> EX: product document can contains array of id's for the reviews
==> so the reviews array will become too large over period of time
==> parent & child documents are tightly coupled to each other
==> when request product details it will also fetch the id of the review documents

When to use:
- one-to-few relationships where the number of children is small and limited
- the children are usually needed together with the parent

Advantages:
- the parent already knows its children, so finding them is easy
- the children are stored in their own collection and can be queried alone

Disadvantages:
- the array of ids keeps growing, which risks the 16MB document limit
- the parent and child are tightly coupled
- every new child means updating the parent document too
- getting the full children data needs a second query or $lookup

(3) parent referencing
-----------------------
==> the child document is storing a single refrence of it's parent document
==> EX: a review document contains the product id (the product doesn't know its reviews)
==> parent & child documents are very loosely coupled to each other
==> when request product details it will only fetch the product document so product is independent of reviews

When to use:
- one-to-many where "many" is very large (reviews, logs, comments)
- the children grow without limit

Advantages:
- no unbounded arrays, so the parent document stays small
- adding or deleting a child never touches the parent

Disadvantages:
- the parent can't see its children directly
- getting a parent together with its children needs a second query or $lookup
- deleting a parent leaves orphan children unless you delete them too


(4) two-way referencing
------------------------
==> for many to many relationship 
==> EX: the movie document contains array of actors id's and each actor document contains array of movies id's


When to use:
- many to many relationships (movies and actors, students and courses)
- you need to go from either side, and the arrays stay limited in size

Advantages:
- fast queries from both sides, with no join collection needed

Disadvantages:
- the relationship is stored twice (duplicated data)
- both documents must be updated together (use a transaction to keep them consistent)
- the arrays can grow too big if one side has too many relations