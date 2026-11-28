(1) text index
----------------
==> an index for searching words inside string fields (full-text search)
==> it breaks the text into words (tokens) and indexes each word
==> used with the $text operator, not with a normal equality match
==> typical use: search in articles, product names, descriptions, comments

(2) syntax
------------
==> db.articles.createIndex({ title: "text" })
==> note: the value is the string "text", not 1 or -1

(3) example
-------------
db.articles.insertMany([
  { title: "Coffee shop in Cairo", body: "Best espresso and cold brew" },
  { title: "Tea house in Giza", body: "Mint tea and coffee drinks" },
  { title: "Learning MongoDB indexes", body: "Single, compound and text indexes" }
])

db.articles.createIndex({ title: "text", body: "text" })
db.articles.find({ $text: { $search: "coffee" } })

==> returns the first 2 documents (coffee is in the title of one and in the body of the other)

(4) how the search works
--------------------------
==> case-insensitive: "Coffee" = "coffee"
==> diacritic-insensitive: "café" = "cafe"
==> stemming: "indexes", "indexing" and "index" match each other (for supported languages)
==> stop words are ignored (the, in, and, ...)
==> the search is on WORDS, not on parts of a word

(5) search syntax
-------------------
==> several words = OR:        { $search: "coffee tea" }               // coffee OR tea
==> exact phrase:              { $search: "\"coffee shop\"" }           // the words together, in order
==> exclude a word:            { $search: "coffee -tea" }               // coffee but not tea
==> combine them:              { $search: "\"coffee shop\" cairo -tea" }
==> specific language:         { $search: "coffee", $language: "english" }
==> case sensitive search:     { $search: "Coffee", $caseSensitive: true }

(6) relevance score
---------------------
==> mongo gives each result a score (how well it matches)
==> db.articles.find(
      { $text: { $search: "coffee" } },
      { score: { $meta: "textScore" } }
    ).sort({ score: { $meta: "textScore" } })
==> the score must be in the projection if you want to sort by it
==> a higher score = a better match

(7) weights (make a field more important)
--------------------------------------------
==> db.articles.createIndex(
      { title: "text", body: "text" },
      { weights: { title: 10, body: 1 }, name: "articles_text" }
    )
==> a match in the title counts 10 times more than a match in the body
==> default weight is 1 for every field

(8) index all string fields
-----------------------------
==> db.articles.createIndex({ "$**": "text" })
==> indexes every string field in every document (the index gets big)
==> prefer listing the fields you really search in

(9) ONLY ONE text index per collection
----------------------------------------
==> a collection can have only one text index
==> but that one index can cover many fields (see 3)
==> to change it: drop it and create it again

(10) compound with other fields
---------------------------------
==> db.articles.createIndex({ category: 1, title: "text" })
==> then the query must include an equality condition on the prefix field:
    db.articles.find({ category: "drinks", $text: { $search: "coffee" } })
==> mongo narrows by category first, then searches the text inside it

(11) language
---------------
==> default language is english
==> db.articles.createIndex({ title: "text" }, { default_language: "spanish" })
==> a document can override it with a field named "language":
    { title: "...", language: "french" }
==> mongo supports stemming for a limited list of languages (english, french, german, spanish, italian, russian, turkish, ...)
==> Arabic is not in that list: for Arabic content use default_language: "none"
    this indexes the words as they are, with no stemming and no stop words
==> for good Arabic search use Atlas Search (it has an Arabic analyzer)

(12) verify
-------------
==> db.articles.explain("executionStats").find({ $text: { $search: "coffee" } })
==> check that the plan uses the text index (a TEXT stage such as TEXT_MATCH), not COLLSCAN
==> db.articles.getIndexes() shows it with the fields, weights and language

(13) limitations
------------------
==> only one text index per collection
==> no partial word search: "cof" does NOT match "coffee"
==> no fuzzy search (typos like "cofee" are not matched)
==> a query can have only one $text operator
==> $text cannot be used with hint() to force another index
==> $or with $text works only if all the other clauses are indexed too
==> you cannot sort by anything other than the score and get an index-based sort at the same time
==> not meant to be a full search engine: no autocomplete, no highlighting

(14) alternatives
-------------------
==> regex: db.articles.find({ title: /cof/i })
    // works for partial words, but only a prefix regex like /^cof/ can use a normal index
    // a regex without ^ is slow on big collections
==> Atlas Search: fuzzy search, autocomplete, highlighting, ranking, Arabic analyzer (needs MongoDB Atlas)
==> a search engine like Elasticsearch / OpenSearch for large and advanced search
==> in PostgreSQL: full-text search with tsvector + a GIN index (to_tsvector and to_tsquery)

(15) cost
-----------
==> text indexes are large: every unique word in every indexed field becomes an entry
==> they make inserts and updates slower (the text is tokenized and indexed again)
==> index only the fields you search

(16) drop it
--------------
==> db.articles.dropIndex("articles_text")
==> a text index must be dropped by NAME, not by key pattern
==> the default name is built from the fields, like title_text_body_text
==> find the name with db.articles.getIndexes()

(17) in Mongoose
------------------
==> articleSchema.index({ title: "text", body: "text" })
==> Article.find({ $text: { $search: "coffee" } })