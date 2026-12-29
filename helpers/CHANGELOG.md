# @wbce/orbits-fuel

## 0.3.0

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

### Patch Changes

- Updated dependencies [721dc3a]
    - @orbi-ts/core@0.5.0

## 0.2.4

### Patch Changes

- 33b19a0: Replace the deprecated `@gitbeaker/node` with `@gitbeaker/rest`, which clears
  the `decode-uri-component` advisory (GHSA-vcc3-ghjq-m6fr).

    `AddGitWebHookAction` now actually applies its `events` on GitLab — the array
    was being dropped, so every hook was created with push events only. Event names
    must be GitLab's (`merge_requests_events`), not GitHub's.

## 0.2.3

### Patch Changes

- 17bedda: Update dependencies
- e031659: fix/security-updates
- Updated dependencies [17bedda]
    - @orbi-ts/core@0.4.2
    - @orbi-ts/services@0.2.1

## 0.2.2

### Patch Changes

- e59bb2d: update dependencies

## 0.2.1

### Patch Changes

- Updated dependencies [15474bf]
    - @orbi-ts/core@0.4.0

## 0.2.0

### Minor Changes

- 789b86e: Add ResoleInputsAction; Improve cli run/watch experience

### Patch Changes

- Updated dependencies [789b86e]
- Updated dependencies [b9ea1a4]
    - @orbi-ts/services@0.2.0
    - @orbi-ts/core@0.3.0

## 0.1.3

### Patch Changes

- 85e656c: Update dependencies to fix vulnerabilities
- Updated dependencies [85e656c]
    - @orbi-ts/core@0.2.3

## 0.1.2

### Patch Changes

- 7d13c03: fix dockerdode version
- Updated dependencies [f525444]
    - @orbi-ts/services@0.1.2
    - @orbi-ts/core@0.1.4

## 0.0.57

### Patch Changes

- 26d63d9: update orbits-core dependency

## 0.0.56

### Patch Changes

- 0d7862b: fix build method

## 0.0.54

### Patch Changes

- be62e3d: Update dockerode package

## 0.0.53

### Patch Changes

- b0fc8ce: update packages
- Updated dependencies [b0fc8ce]
    - @wbce/orbits-core@0.0.42
