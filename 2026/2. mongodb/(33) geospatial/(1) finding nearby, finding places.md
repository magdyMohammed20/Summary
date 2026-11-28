(1) geospatial data
---------------------
==> data that describes a location on earth: places, restaurants, drivers, stores, delivery zones
==> mongo can store it, index it, and query it by distance and area
==> typical questions: "what is near me?", "is this point inside this area?", "which areas intersect?"

(2) two ways to store location
--------------------------------
==> GeoJSON objects (recommended): works with the 2dsphere index and a round earth
==> legacy coordinate pairs: [x, y] on a flat plane, works with the 2d index (old, rarely used)

(3) GeoJSON format
--------------------
==> { type: "Point", coordinates: [longitude, latitude] }
==> IMPORTANT: the order is [longitude, latitude] (x, y), the opposite of what most people write
==> longitude range: -180 to 180, latitude range: -90 to 90
==> db.places.insertOne({
      name: "Cairo Tower",
      category: "landmark",
      location: { type: "Point", coordinates: [31.2243, 30.0459] }
    })

(4) GeoJSON types
-------------------
==> Point                 one location
==> LineString            a path or road: coordinates: [[lng, lat], [lng, lat], ...]
==> Polygon               an area (zone, city, delivery area)
==> MultiPoint, MultiLineString, MultiPolygon, GeometryCollection (groups of the above)

(5) polygon rules
-------------------
==> coordinates is an array of rings: [ [ [lng, lat], [lng, lat], ... ] ]
==> the first and last point must be the SAME (the ring must be closed)
==> the outer ring is written counterclockwise
==> example:
    {
      type: "Polygon",
      coordinates: [[
        [31.20, 30.00], [31.30, 30.00], [31.30, 30.10], [31.20, 30.10], [31.20, 30.00]
      ]]
    }

(6) 2dsphere index
--------------------
==> db.places.createIndex({ location: "2dsphere" })
==> the value is the string "2dsphere", not 1 or -1
==> needed for $near, $nearSphere and $geoNear
==> it also speeds up $geoWithin and $geoIntersects
==> it can be a compound index: db.places.createIndex({ category: 1, location: "2dsphere" })
==> a collection can have several 2dsphere indexes on different fields

(7) $near (nearest first)
---------------------------
==> db.places.find({
      location: {
        $near: {
          $geometry: { type: "Point", coordinates: [31.2357, 30.0444] },
          $maxDistance: 5000,    // meters
          $minDistance: 100      // optional, meters
        }
      }
    })
==> returns documents from the nearest to the farthest (sorted by distance automatically)
==> distance is in METERS when you use GeoJSON
==> requires a geospatial index, otherwise it gives an error (db.places.createIndex({ location: "2dsphere" }))
==> add .limit(10) to get the 10 nearest places

(8) $geoWithin (inside an area)
---------------------------------
==> inside a polygon:
    db.places.find({
      location: {
        $geoWithin: {
          $geometry: { type: "Polygon", coordinates: [[ [31.20,30.00],[31.30,30.00],[31.30,30.10],[31.20,30.10],[31.20,30.00] ]] }
        }
      }
    })
==> inside a circle: $centerSphere takes [ [lng, lat], radiusInRadians ]
    db.places.find({
      location: { $geoWithin: { $centerSphere: [ [31.2357, 30.0444], 5 / 6378.1 ] } }
    })
==> radians = distance in km / 6378.1 (earth radius in km), or in miles / 3963.2
==> results are NOT sorted by distance
==> does not require an index, but it is much faster with one

(9) $geoIntersects (shapes that touch)
----------------------------------------
==> finds documents whose shape intersects the shape you give
==> use case: which delivery zone (polygon) contains this customer's location?
    db.zones.find({
      area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [31.2357, 30.0444] } } }
    })
==> here the collection stores polygons and the query is a point

(10) $geoNear (aggregation stage)
-----------------------------------
==> db.places.aggregate([
      {
        $geoNear: {
          near: { type: "Point", coordinates: [31.2357, 30.0444] },
          distanceField: "distanceMeters",
          maxDistance: 5000,
          query: { category: "cafe" },
          spherical: true
        }
      },
      { $limit: 10 }
    ])
==> must be the FIRST stage in the pipeline
==> adds the calculated distance to each document (distanceField)
==> query: an extra normal filter, applied together with the distance search
==> if the collection has more than one geospatial index, add key: "location"

(11) $near vs $geoWithin vs $geoNear
--------------------------------------
                  $near                 $geoWithin            $geoNear
type              query operator        query operator        aggregation stage
sorted by distance yes                  no                    yes
returns distance  no                    no                    yes (distanceField)
needs index       yes                   no (faster with one)  yes
use for           nearest places        inside an area        nearest + distance + more stages

(12) legacy 2d index (flat plane)
-----------------------------------
==> data as pairs: { loc: [x, y] } or { loc: { x: .., y: .. } }
==> db.items.createIndex({ loc: "2d" })
==> distance is in the same units as the coordinates, not meters
==> use it only for flat maps (games, floor plans), not for real world locations

(13) verify
-------------
==> db.places.explain("executionStats").find({ location: { $near: { $geometry: {...}, $maxDistance: 5000 } } })
==> check: IXSCAN, and the index name location_2dsphere
==> compare totalDocsExamined with nReturned

(14) common mistakes
----------------------
==> swapping the order: [lat, lng] instead of [lng, lat] (places end up in the wrong country)
==> forgetting to close the polygon ring (first point != last point)
==> using degrees for $centerSphere instead of radians
==> expecting kilometers: $maxDistance is in meters
==> inserting invalid coordinates (longitude over 180 or latitude over 90) gives an error
==> forgetting the index and getting an error on $near

(15) your $jsonSchema validator
---------------------------------
==> if the collection has additionalProperties: false, add the location field to properties
    location: {
      bsonType: "object",
      required: ["type", "coordinates"],
      properties: {
        type: { enum: ["Point"] },
        coordinates: { bsonType: "array", items: { bsonType: "number" }, minItems: 2, maxItems: 2 }
      }
    }

(16) in Mongoose / NestJS
---------------------------
==> const placeSchema = new Schema({
      name: String,
      location: {
        type: { type: String, enum: ["Point"], required: true },
        coordinates: { type: [Number], required: true }   // [lng, lat]
      }
    })
==> placeSchema.index({ location: "2dsphere" })
==> Place.find({ location: { $near: { $geometry: { type: "Point", coordinates: [lng, lat] }, $maxDistance: 5000 } } })
==> the field named "type" inside "location" needs the nested { type: { type: String } } form

(17) use cases
----------------
==> "restaurants within 3 km of the user"
==> "nearest available driver"
==> "is the customer inside our delivery zone?"
==> "stores in a city area", "routes that cross a region"

(18) comparison with PostgreSQL
---------------------------------
==> PostgreSQL uses the PostGIS extension with the geometry / geography types and GiST indexes
==> ST_DWithin (within distance), ST_Distance, ST_Contains
==> the same ideas: a spatial index, distance queries, and area queries

(19) notes
------------
==> the 2dsphere index treats the earth as a sphere, so distances are very close to real ones but not exact on an ellipsoid
==> geospatial indexes add the usual index cost: slower writes and more disk and RAM
==> for map display, routing, and geocoding (address to coordinates) you still need a service such as Google Maps or Mapbox, mongo only stores and queries the data