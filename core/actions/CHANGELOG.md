# @wbce/orbits-core

## 0.5.0

### Minor Changes

- 721dc3a: Upgrade mongoose to v9 (MongoDB driver v7), which clears the MongoDB driver
  advisories GHSA-qmhq-mh7j-xr7c (SRV validation) and GHSA-c5cf-gf4q-92vj (OIDC).

    Breaking changes for users of `@orbi-ts/core`:

    - Node.js >= 20.19 is required (mongoose 9 / MongoDB driver 7).
    - MongoDB server >= 4.4 is required (MongoDB driver 7).
    - A connection passed through `db.mongo.conn` must come from mongoose 9.
    - Options passed through `db.mongo.opts` must be valid for the MongoDB
      driver 7.

    Filtering behaviour is unchanged: schemas keep `strictQuery: true`, so filter
    paths that are not in the schema are still ignored, as with mongoose 6.

## 0.4.2

### Patch Changes

- 17bedda: Update dependencies
- Updated dependencies [17bedda]
    - @orbi-ts/services@0.2.1

## 0.4.1

### Patch Changes

- 44491f2: don't close successfull once actions in order to keep track of their value

## 0.4.0

### Minor Changes

- 15474bf: rename resource in agent

## 0.3.0

### Minor Changes

- 789b86e: Add ResoleInputsAction; Improve cli run/watch experience

### Patch Changes

- b9ea1a4: Fix Promise.all support in Workflow
- Updated dependencies [789b86e]
    - @orbi-ts/services@0.2.0

## 0.2.3

### Patch Changes

- 85e656c: Update dependencies to fix vulnerabilities

## 0.2.2

### Patch Changes

- 261f3ac: Fix repeat function on workflow

## 0.2.1

### Patch Changes

- 6b56175: Fix cli run

## 0.2.0

### Minor Changes

- 976b9d1: Update cli for new orbits version

## 0.1.4

### Patch Changes

- f525444: fix deepMerge and change default mongo url settings
- Updated dependencies [f525444]
    - @orbi-ts/services@0.1.2

## 0.1.3

### Patch Changes

- 1b29f7f: fix set action unpending after treatment

## 0.0.42

### Patch Changes

- b0fc8ce: update packages
