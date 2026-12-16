---
'@orbi-ts/core': minor
'@orbi-ts/fuel': minor
'@orbi-ts/cli': minor
---

Upgrade mongoose to v9 (MongoDB driver v7), which clears the MongoDB driver
advisories GHSA-qmhq-mh7j-xr7c (SRV validation) and GHSA-c5cf-gf4q-92vj (OIDC).

Breaking changes for users of `@orbi-ts/core`:

- Node.js >= 20.19 is required (mongoose 9 / MongoDB driver 7).
- MongoDB server >= 4.4 is required (MongoDB driver 7).
- A connection passed through `db.mongo.conn` must come from mongoose 9.
- Options passed through `db.mongo.opts` must be valid for the MongoDB
  driver 7.

Filtering behaviour is unchanged: schemas keep `strictQuery: true`, so filter
paths that are not in the schema are still ignored, as with mongoose 6.
