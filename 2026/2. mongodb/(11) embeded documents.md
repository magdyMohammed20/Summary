(1) embeded document
----------------------
==> is a document assigned to a field of another document (nested document)

EX
---

    db.candidates.insertMany([
    {
        name: "Ahmed Ali",
        title: "Senior Frontend Engineer",
        address: { city: "Riyadh", country: "KSA" },
        skills: ["React", "TypeScript", "Next.js"],
        experience: [
            { company: "Salla", role: "Frontend Lead", from: 2021, to: 2024 },
            { company: "Careem", role: "Frontend Engineer", from: 2018, to: 2021 }
        ]
    },
    {
        name: "Sara Hassan",
        title: "Frontend Engineer",
        address: { city: "Dubai", country: "UAE" },
        skills: ["Vue", "JavaScript", "Tailwind"],
        experience: [
            { company: "Noon", role: "Frontend Engineer", from: 2022, to: 2025 },
            { company: "Talabat", role: "Junior Frontend Developer", from: 2020, to: 2022 }
        ]
    },
    {
        name: "Omar Khaled",
        title: "Staff Frontend Engineer",
        address: { city: "Cairo", country: "Egypt" },
        skills: ["React", "Redux", "GraphQL", "Jest"],
        experience: [
            { company: "Tabby", role: "Staff Engineer", from: 2023, to: 2025 },
            { company: "Foodics", role: "Senior Frontend Engineer", from: 2019, to: 2023 },
            { company: "Vezeeta", role: "Frontend Engineer", from: 2016, to: 2019 }
        ]
    },
    {
        name: "Layla Nasser",
        title: "UI Engineer",
        address: { city: "Doha", country: "Qatar" },
        skills: ["Angular", "RxJS", "TypeScript"],
        experience: [
            { company: "Elm", role: "UI Engineer", from: 2021, to: 2025 }
        ]
    },
    {
        name: "John Smith",
        title: "Frontend Architect",
        address: { city: "London", country: "UK" },
        skills: ["React", "Next.js", "Micro-frontends", "Node.js"],
        experience: [
            { company: "Property Finder", role: "Frontend Architect", from: 2020, to: 2025 },
            { company: "Careem", role: "Senior Frontend Engineer", from: 2016, to: 2020 }
        ]
    }
    ])

(2) when uses embeded documents we must consider that the outer document (parent document) size don't exceeds 16MB 

(3) query the embeded documents
----------------------
==> db.candidates.find({"experience.company" : "Careem"}) // find candidates that works/d on Careem company

(4) Access Nested documents
-----------------------------
==> db.candidates.findOne({name: "Omar Khaled"}).experience

------------------------------------------------- Gaps ---------------------------------------------------------

--- GAP FILL: Full Picture ---

(5) Updating Embedded Documents
-------------------------------
==> Update nested field using dot notation
    db.candidates.updateOne(
      { name: "Ahmed Ali" },
      { $set: { "address.city": "Jeddah" } }
    )

==> Add field to embedded object
    db.candidates.updateOne(
      { name: "Sara Hassan" },
      { $set: { "address.zip": "12345" } }
    )

==> Remove nested field
    db.candidates.updateOne(
      { name: "Ahmed Ali" },
      { $unset: { "address.zip": "" } }
    )

(6) Querying Arrays of Embedded Documents with $elemMatch
----------------------------------------------------------
==> Find candidates who worked at Careem AS Frontend Lead (same experience entry)
    db.candidates.find({
      experience: {
        $elemMatch: { company: "Careem", role: "Frontend Lead" }
      }
    })

==> Without $elemMatch, this would match if company matches in one entry and role in another (wrong!)

(7) Document Size Awareness
----------------------------
==> Always consider 16MB limit
==> Watch for: unbounded arrays, storing large binary/text, deeply nested growing structures
==> Tips:
    • Avoid growing arrays indefinitely (use referencing for logs/comments)
    • Don't embed large files - use GridFS or external storage
    • Periodically estimate document size in testing
    • If data is accessed independently, consider referencing

(8) Accessing in Application Code
---------------------------------
==> Unlike SQL JOINs, MongoDB returns nested objects as-is
==> No automatic joins - you get exactly what's stored
==> In Node.js/Mongoose, embedded docs become nested JS objects
==> If you need related data from other collections, you must query separately or use $lookup
