# vite-plugin-vercel

## 11.3.0

### Minor Changes

- 5af03c1: feat: upgrade `@vercel/build-utils` to v15. Serverless functions now default to the Node.js 26 runtime (`nodejs26.x`), also when `engines.node` in `package.json` is a broad range such as `>=20`. Set `engines.node` to `24.x` to stay on Node.js 24.

## 11.2.0

### Minor Changes

- 86c46ee: feat: routes follow the rou3 v0.12+ (1.x) syntax used by `@universal-deploy/store` 0.3 and `@universal-deploy/vite` 0.2 (convert-route 2). A `*` in a route matches several segments in the generated rewrites (`/foo/*` gives `/foo/:_1*`), like the universal-deploy catch-all router, and an optional catch-all API file (`[[...slug]]`) keeps its param name (`/api/:slug*` instead of `/api/**`)

## 11.1.1

### Patch Changes

- 6e6129f: fix: copy client build for better SPA support

## 11.1.0

### Minor Changes

- 2f9a542: feat: add support for Vercel Queues

## 11.0.4

### Patch Changes

- c8398bc: Preserve the original request query string when reconstructing requests from `x-original-path`.
- 5ffb74d: Support Vercel queue triggers on serverless function entries.
- Updated dependencies [5ffb74d]
  - @vite-plugin-vercel/schemas@1.1.1

## 11.0.3

### Patch Changes

- 41111f7: fix: remove unused dependencies

## 11.0.2

### Patch Changes

- d6239c5: feat: new routes.transforms property
- Updated dependencies [d6239c5]
  - @vite-plugin-vercel/schemas@1.1.0

## 11.0.1

### Patch Changes

- ae7ece7: fix: upgrade dependencies

## 11.0.0

### Major Changes

- 5491975: feat!: support `{ fetch }` server entries

  This version introduces several breaking changes to better align with the latest Vercel and Vite standards. Key changes include:

  - Support for `{ fetch }` server entries, replacing the old handler format.
  - Mandatory explicit entry declaration via `getVercelEntries()` or similar.
  - Plugin options now directly handle `rewrites`, `headers`, `redirects`, and other Vercel configuration.

  Please refer to the [MIGRATION.md](./MIGRATION.md) document for detailed instructions on how to upgrade from v9 to v11.

## 11.0.0-beta.2

### Major Changes

- e64efc0: feat!: support `{ fetch }` server entries

## 11.0.0-beta.1

### Major Changes

- e64efc0: feat!: support `{ fetch }` server entries

## 11.0.0-beta.0

### Major Changes

- e64efc0: feat!: support `{ fetch }` server entries
