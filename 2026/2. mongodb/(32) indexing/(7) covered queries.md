(1) the problem
-----------------
==> a query can often use more than one index
==> example indexes: { country: 1 } and { age: 1 }
==> query: db.users.find({ country: "UK", age: { $gt: 25 } })
==> both indexes can serve it, so mongo must choose one
==> the plans that lose are the "rejected plans"

(2) how mongo chooses (query planner)
---------------------------------------
==> step 1: find all indexes that can serve the query = candidate plans
==> step 2: run the candidates in a trial period, in parallel (a race)
==> step 3: stop when one plan finishes or returns the first batch of results (about 101 documents)
    or when the trial reaches its work limit
==> step 4: score the plans, the best one becomes the winning plan
==> step 5: the other plans are rejected, and mongo continues the query with the winner
==> the exact limits depend on the mongo version, so don't memorize the numbers

(3) why a plan loses
----------------------
==> the scoring is based on how productive the plan was during the trial
    (how many results it returned compared with how much work it did)
==> a plan that scans many index keys or documents to return few results loses
==> a plan that avoids an in-memory sort gets a bonus
==> a plan that avoids the FETCH stage (covered query) gets a bonus
==> example: { country: 1 } scans all UK users, then filters age
              { age: 1 } scans all users over 25, then filters country
              the one that scans fewer entries for the same results wins

(4) see the rejected plans
----------------------------
==> db.users.explain().find({ country: "UK", age: { $gt: 25 } })
==> winningPlan   = the chosen plan
==> rejectedPlans = the plans that lost
==> to see the trial numbers of ALL plans:
    db.users.explain("allPlansExecution").find({ country: "UK", age: { $gt: 25 } })
==> compare for each plan: nReturned, totalKeysExamined, totalDocsExamined

(5) plan cache
----------------
==> the winning plan is cached in memory, so mongo doesn't race the plans on every query
==> the cache key is the query shape (the structure of filter + sort + projection), not the values
==> find({ country: "UK" }) and find({ country: "EG" }) share the same shape, so they use the same cached plan
==> when there is only one possible plan, there is no race and no cache entry
==> view the cache:
    db.users.aggregate([{ $planCacheStats: {} }])
==> clear the cache:
    db.users.getPlanCache().clear()

(6) when the cache is invalidated (replanning)
------------------------------------------------
==> an index is created or dropped on the collection
==> the collection is dropped or the server restarts (the cache is in memory)
==> the cached plan starts performing much worse than it did in the trial
    (mongo evicts it and races the plans again)
==> manual clear with planCache.clear()
==> the cache has a size limit, and old entries are evicted

(7) why this matters
----------------------
==> a cached plan can be good for some values and bad for others
    ("UK" matches 1 million users, "Malta" matches 50)
==> slow queries that seem random may come from a plan that was good for the first values
==> a wrong plan choice is a common reason why a query is slower than you expect

(8) force a plan (hint)
-------------------------
==> db.users.find({ country: "UK", age: { $gt: 25 } }).hint({ country: 1, age: 1 })
==> tells mongo to use that index and skip the race
==> use it for testing and debugging with explain
==> avoid it in production code unless you have to, because it ignores future better indexes
==> a hint on an index that doesn't exist gives an error

(9) how to avoid bad plan choices
-----------------------------------
==> create a compound index that matches the query (ESR rule), so one plan is clearly the best
    db.users.createIndex({ country: 1, age: 1 })
==> drop unused and overlapping indexes (fewer candidates, less planning work)
    { country: 1 } is redundant when { country: 1, age: 1 } exists
==> always check with explain("executionStats") or explain("allPlansExecution")

(10) rules of thumb
---------------------
==> winningPlan = the plan that was the most productive in the trial
==> rejectedPlans = the plans that did more work for the same results
==> too many similar indexes = more candidate plans and more risk of a bad choice
==> a good compound index makes the choice obvious
==> if a query is slow, check: the winning plan, totalKeysExamined vs nReturned, and rejectedPlans