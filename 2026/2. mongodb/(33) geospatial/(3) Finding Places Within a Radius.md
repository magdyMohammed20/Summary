(1) the idea
--------------
==> find the places within a given distance (radius) of a center point
==> examples: "cafes within 2 km of the user", "drivers within 5 km", "stores within 500 m"
==> three ways: $geoWithin + $centerSphere, $near / $nearSphere, and $geoNear (aggregation)
==> the center point is always [longitude, latitude]

(2) approximate distances from Tahrir Square [31.2357, 30.0444]
-----------------------------------------------------------------
==> Egyptian Museum        0.4 km
==> Cairo Tower            1.1 km
==> Khan el-Khalili        2.6 km
==> Citadel of Saladin     3.0 km
==> Cairo University       3.3 km
==> Al-Azhar Park          3.7 km
==> Giza Pyramids          12 km
==> Cairo Airport          18.5 km
==> Bibliotheca Alexandrina  about 180 km

(3) way 1: $geoWithin + $centerSphere (radians)
-------------------------------------------------
db.places.find({
  location: { $geoWithin: { $centerSphere: [ [31.2357, 30.0444], 5 / 6378.1 ] } }
})

==> format: [ [lng, lat], radiusInRadians ]
==> radians = distance / earth radius
==> km to radians:      km / 6378.1
==> meters to radians:  meters / 6378100
==> miles to radians:   miles / 3963.2
==> results are NOT sorted by distance
==> does not require an index (faster with one)
==> works with countDocuments

(4) examples with different radii
-----------------------------------
// 1.5 km
db.places.find({ location: { $geoWithin: { $centerSphere: [ [31.2357, 30.0444], 1.5 / 6378.1 ] } } })
==> expected: Tahrir Square, Egyptian Museum, Cairo Tower

// 3.5 km
db.places.find({ location: { $geoWithin: { $centerSphere: [ [31.2357, 30.0444], 3.5 / 6378.1 ] } } })
==> expected: the 3 above + Khan el-Khalili, Citadel of Saladin, Cairo University (6 places)

// 5 km
==> expected: the 6 above + Al-Azhar Park (7 places)

// 15 km
==> expected: the 7 above + Giza Pyramids (8 places)

// 20 km
==> expected: the 8 above + Cairo Airport (9 places)

// Alexandria is only returned with a radius above about 185 km

(5) way 2: $near (nearest first, meters)
------------------------------------------
db.places.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [31.2357, 30.0444] },
      $maxDistance: 5000    // meters
    }
  }
}).limit(5)

==> sorted from the nearest to the farthest automatically
==> distance is in METERS (not radians)
==> requires a 2dsphere index: db.places.createIndex({ location: "2dsphere" })
==> expected for 5000: Tahrir Square, Egyptian Museum, Cairo Tower, Khan el-Khalili, Citadel of Saladin, Cairo University, Al-Azhar Park

(6) ring / donut: minDistance + maxDistance
---------------------------------------------
db.places.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [31.2357, 30.0444] },
      $minDistance: 1000,
      $maxDistance: 3500
    }
  }
})

==> only places between 1 km and 3.5 km from the center
==> expected: Cairo Tower, Khan el-Khalili, Citadel of Saladin, Cairo University
==> Tahrir Square and Egyptian Museum are excluded (closer than 1 km)
==> use case: "places that are not too close and not too far"

(7) way 3: $geoNear (distance in the result)
----------------------------------------------
db.places.aggregate([
  {
    $geoNear: {
      near: { type: "Point", coordinates: [31.2357, 30.0444] },
      distanceField: "distanceMeters",
      maxDistance: 5000,
      spherical: true
    }
  },
  { $project: { _id: 0, name: 1, distanceMeters: { $round: ["$distanceMeters", 0] } } }
])

==> must be the first stage of the pipeline
==> returns the distance of each place from the center in meters
==> to get kilometers directly: add distanceMultiplier: 0.001
==> to filter more: add query: { category: "landmark" }
==> $limit after it gives the nearest N

(8) landmarks within 15 km, nearest first
-------------------------------------------
db.places.find({
  category: "landmark",
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [31.2357, 30.0444] },
      $maxDistance: 15000
    }
  }
})
==> expected order: Cairo Tower, Citadel of Saladin, Giza Pyramids
==> compound index helps: db.places.createIndex({ category: 1, location: "2dsphere" })

(9) $nearSphere
-----------------
==> same idea as $near with GeoJSON on a 2dsphere index
==> the difference matters for legacy [x, y] pairs: $nearSphere calculates on a sphere, $near on a flat plane
==> for GeoJSON data, $near is enough

(10) comparison
-----------------
                      $geoWithin + $centerSphere     $near                 $geoNear
unit of the radius    radians                        meters                meters (distanceMultiplier to change)
sorted by distance    no                             yes                   yes
returns distance      no                             no                    yes
needs index           no                             yes                   yes
works with count      yes (countDocuments)           no                    yes (with $count stage)
use for               how many / which inside        nearest N             nearest N + show distance

(11) helper to avoid radians mistakes
---------------------------------------
const kmToRadians = km => km / 6378.1
db.places.find({ location: { $geoWithin: { $centerSphere: [ [31.2357, 30.0444], kmToRadians(5) ] } } })

(12) legacy flat circle ($center)
-----------------------------------
==> for legacy [x, y] data with a 2d index: { loc: { $geoWithin: { $center: [ [x, y], radius ] } } }
==> the radius uses the same units as the coordinates (flat plane)
==> not for real-world locations stored as GeoJSON

(13) verify
-------------
==> db.places.explain("executionStats").find({ location: { $near: { $geometry: { type: "Point", coordinates: [31.2357, 30.0444] }, $maxDistance: 5000 } } })
==> check: IXSCAN (index location_2dsphere), and totalDocsExamined close to nReturned

(14) in Mongoose / NestJS
---------------------------
==> Place.find({
      location: { $near: { $geometry: { type: "Point", coordinates: [lng, lat] }, $maxDistance: radiusKm * 1000 } }
    })
==> Place.find({
      location: { $geoWithin: { $centerSphere: [[lng, lat], radiusKm / 6378.1] } }
    })
==> return distances to the frontend with an aggregation using $geoNear

(15) common mistakes
----------------------
==> using km or meters directly in $centerSphere (it must be radians)
==> using radians or km in $maxDistance (it must be meters)
==> [lat, lng] instead of [lng, lat]
==> forgetting the 2dsphere index with $near / $geoNear (error: unable to find index)
==> expecting sorted results from $geoWithin
==> using $near inside countDocuments (not allowed, use $geoWithin + $centerSphere)

(16) use cases
----------------
==> "cafes within 2 km of me"
==> "available drivers within 5 km of the pickup point"
==> "stores around the user, nearest first, with the distance shown"
==> "how many properties within 10 km of this address"