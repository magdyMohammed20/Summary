(1) the idea
--------------
==> the reverse of $geoWithin
==> $geoWithin: given an area, find the places inside it
==> $geoIntersects: given a location, find ALL the areas that contain it
==> examples: "which districts is this customer in?", "which delivery zones cover this address?"
==> one point can be inside several areas at the same time (they can overlap or be nested)

(2) sample data (areas)
-------------------------
db.zones.insertMany([
  { name: "Greater Cairo", type: "region",
    area: { type: "Polygon", coordinates: [[ [31.00,29.90], [31.50,29.90], [31.50,30.20], [31.00,30.20], [31.00,29.90] ]] } },

  { name: "Downtown Cairo", type: "district",
    area: { type: "Polygon", coordinates: [[ [31.20,30.00], [31.30,30.00], [31.30,30.08], [31.20,30.08], [31.20,30.00] ]] } },

  { name: "Tahrir Area", type: "delivery",
    area: { type: "Polygon", coordinates: [[ [31.225,30.035], [31.245,30.035], [31.245,30.055], [31.225,30.055], [31.225,30.035] ]] } },

  { name: "East Cairo", type: "delivery",
    area: { type: "Polygon", coordinates: [[ [31.25,30.02], [31.30,30.02], [31.30,30.06], [31.25,30.06], [31.25,30.02] ]] } },

  { name: "Giza", type: "district",
    area: { type: "Polygon", coordinates: [[ [31.10,29.95], [31.22,29.95], [31.22,30.05], [31.10,30.05], [31.10,29.95] ]] } }
])

db.zones.createIndex({ area: "2dsphere" })

==> every point is [longitude, latitude], every ring is closed, written counterclockwise
==> Tahrir Area is inside Downtown Cairo, and both are inside Greater Cairo (nested areas)

(3) syntax (get areas that the given location inside it)
------------
db.zones.find({
  area: {
    $geoIntersects: {
      $geometry: { type: "Point", coordinates: [31.2357, 30.0444] }
    }
  }
})

==> the point is Tahrir Square
==> returns every zone whose polygon contains (or touches) that point
==> expected: Greater Cairo, Downtown Cairo, Tahrir Area
==> not returned: East Cairo (lng 31.25-31.30), Giza (lng 31.10-31.22)

(4) more examples
-------------------
// Khan el-Khalili [31.2625, 30.0477]
db.zones.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [31.2625, 30.0477] } } } })
==> expected: Greater Cairo, Downtown Cairo, East Cairo

// Giza Pyramids [31.1342, 29.9792]
db.zones.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [31.1342, 29.9792] } } } })
==> expected: Greater Cairo, Giza

// Cairo Airport [31.4056, 30.1219]
db.zones.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [31.4056, 30.1219] } } } })
==> expected: Greater Cairo only

// Alexandria [29.9092, 31.2089]
db.zones.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [29.9092, 31.2089] } } } })
==> expected: nothing (empty result)

(5) filter + project
----------------------
==> only delivery zones that cover the point:
    db.zones.find(
      { type: "delivery", area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [31.2357, 30.0444] } } } },
      { _id: 0, name: 1, type: 1 }
    )
==> expected: Tahrir Area
==> a compound index helps: db.zones.createIndex({ type: 1, area: "2dsphere" })

(6) check if a point is covered (yes / no)
--------------------------------------------
==> db.zones.countDocuments({ type: "delivery", area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [lng, lat] } } } }) > 0
==> or: db.zones.findOne({ ... }) and test if the result is null
==> use case: "do we deliver to this address?"

(7) the query shape can be more than a point
----------------------------------------------
==> a LineString (a route): which areas does this route pass through?
    db.zones.find({
      area: { $geoIntersects: { $geometry: { type: "LineString", coordinates: [ [31.13,29.98], [31.24,30.04], [31.28,30.05] ] } } }
    })
==> a Polygon: which areas overlap with this drawn shape?
==> "intersects" means the shapes share any point: containing, touching, or overlapping

(8) $geoIntersects vs $geoWithin
----------------------------------
                       $geoWithin                       $geoIntersects
collection stores      points (places)                  areas (polygons)
query shape            polygon / circle                 point / line / polygon
question               what is inside this area?        which areas contain / touch this shape?
shape match            must be fully inside             any overlap is enough
index                  2dsphere (not required)          2dsphere (not required, but recommended)

(9) verify
------------
==> db.zones.explain("executionStats").find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [31.2357, 30.0444] } } } })
==> with the index: IXSCAN (area_2dsphere)
==> without it: COLLSCAN (works, but checks every polygon)

(10) common mistakes
----------------------
==> [lat, lng] instead of [lng, lat]
==> polygon not closed (first point != last point)
==> wrong ring direction or a polygon that crosses itself (error: invalid polygon)
==> expecting one result: nested or overlapping areas return several documents
==> points exactly on a border count as intersecting

(11) validator (your collection rules)
----------------------------------------
==> if zones has additionalProperties: false, add name, type and area to properties:
    area: {
      bsonType: "object",
      required: ["type", "coordinates"],
      properties: {
        type: { enum: ["Polygon", "MultiPolygon"] },
        coordinates: { bsonType: "array" }
      }
    }

(12) in Mongoose / NestJS
---------------------------
==> const zoneSchema = new Schema({
      name: String,
      type: String,
      area: {
        type: { type: String, enum: ["Polygon", "MultiPolygon"], required: true },
        coordinates: { type: [[[Number]]], required: true }
      }
    })
==> zoneSchema.index({ area: "2dsphere" })
==> Zone.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [lng, lat] } } } })

(13) use cases
----------------
==> which delivery zones cover the customer address
==> which district / region a user is in
==> which coverage areas (network, service, tax region) include a location
==> which areas a driver route crosses