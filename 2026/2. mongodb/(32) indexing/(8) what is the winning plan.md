(1) what is the winning plan
------------------------------
==> the query plan that mongo selects to execute the query
==> it is chosen by the query planner, based on a short trial, not on guessing
==> shown in explain() under winningPlan, and the losers under rejectedPlans

(2) the full flow
-------------------
query arrives
   -> parse the query and compute its "query shape"
   -> look in the plan cache for this shape
        - found (active entry)  -> use the cached plan directly (no race)
        - not found             -> go to the planning steps
   -> generate candidate plans (one per usable index + COLLSCAN if needed)
   -> only 1 candidate?   -> use it, no race
   -> more than 1?        -> run the trial (the race)
   -> score the candidates, pick the winner
   -> store the winner in the plan cache
   -> continue the query with the winner

(3) step 1: generate candidate plans
--------------------------------------
==> mongo checks which indexes are relevant to the query filter, sort and projection
==> db.users.createIndex({ country: 1 })
==> db.users.createIndex({ age: 1 })
==> db.users.createIndex({ country: 1, age: 1 })
==> query: db.users.find({ country: "UK", age: { $gt: 25 } })
==> candidates: the 3 indexes above (each one is a possible plan)
==> if no index fits, the only plan is COLLSCAN (no race)

(4) step 2: the trial period (the race)
-----------------------------------------
==> the candidate plans run in parallel, in round-robin, step by step (each step is called "work")
==> the results from the trial are not wasted: they are returned to the client if the plan wins
==> the trial stops when ONE of these happens:
    - a plan finishes the whole query (reaches the end, EOF)
    - a plan returns the first batch of results (about 101 documents)
    - the plans reach the maximum number of works (a limit based on collection size)
==> the exact limits are server parameters and differ between versions, so don't memorize the numbers

(5) step 3: scoring
---------------------
==> main factor: productivity = results returned / work done
==> plan A did 100 works and returned 90 docs  -> productive
==> plan B did 100 works and returned 5 docs   -> not productive (it scanned a lot and filtered most of it out)
==> small bonuses are added to a plan that:
    - has no FETCH stage (covered query)
    - has no blocking in-memory SORT (it reads results already sorted from the index)
    - does not use index intersection
==> the plan with the highest score = winningPlan
==> the others = rejectedPlans

(6) example
-------------
db.users.createIndex({ country: 1 })
db.users.createIndex({ country: 1, age: 1 })

db.users.find({ country: "UK", age: { $gt: 25 } })

==> plan { country: 1 }          : scans all UK keys, fetches each doc, then filters by age
==> plan { country: 1, age: 1 }  : scans only the UK keys where age > 25 (the filter is inside the index)
==> second plan returns more results for the same work, so it wins
==> check: totalKeysExamined and totalDocsExamined are close to nReturned for the winner

(7) step 4: the plan cache
----------------------------
==> the winner is saved in memory so the race does not run on every query
==> the key is the query shape (filter structure + sort + projection), not the values
==> find({ country: "UK" }) and find({ country: "EG" }) share the same cached plan
==> entries start as inactive: mongo stores the plan with the amount of work it needed
==> on later runs, if the plan performs at least as well, the entry becomes active and is used directly
==> if it performs worse, the entry is evicted and mongo races the plans again
==> view: db.users.aggregate([{ $planCacheStats: {} }])
==> clear: db.users.getPlanCache().clear()

(8) replanning (when the winner is dropped)
---------------------------------------------
==> a cached plan that now does much more work than in its trial (roughly 10x) is evicted, and the plans race again
==> the cache is cleared when an index is created or dropped, or the collection is dropped
==> the cache is in memory, so a server restart clears it
==> the cache has a size limit, and old entries are evicted

(9) cases with NO race
------------------------
==> only one candidate plan exists
==> a hint is used: db.users.find({ country: "UK" }).hint({ country: 1 })
==> equality query on _id
==> a valid active entry exists in the plan cache

(10) see how it was chosen
----------------------------
==> db.users.explain().find({ country: "UK", age: { $gt: 25 } })                      // winningPlan + rejectedPlans
==> db.users.explain("executionStats").find({ country: "UK", age: { $gt: 25 } })      // numbers of the winner only
==> db.users.explain("allPlansExecution").find({ country: "UK", age: { $gt: 25 } })   // numbers of all plans in the trial
==> compare for each plan: nReturned, totalKeysExamined, totalDocsExamined, executionTimeMillis

(11) how to help the planner
------------------------------
==> create a compound index that matches the query using the ESR rule, so one plan is clearly the best
==> drop redundant indexes ({ country: 1 } is covered by { country: 1, age: 1 }), fewer candidates = less risk
==> use projection so the query can become a covered query (extra bonus)
==> test with values from both ends (a very common value and a very rare value), because the cached plan is shared

(12) notes
------------
==> the planner uses a real trial run, while SQL databases like PostgreSQL depend mainly on table statistics to estimate costs
==> newer mongo versions have a different execution engine and plan cache internals, but the idea is the same: candidates, trial, score, cache
==> the winner is the best plan for the sampled results, not a guarantee for every value
==> the safest solution for a slow query is a better index, and hint() is only for testing