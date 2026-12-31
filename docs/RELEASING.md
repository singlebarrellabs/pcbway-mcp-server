# Releasing

Releases are published automatically by CI — no manual npm publish needed.

| Trigger | Channel | Version | Tag | GitHub Release |
| --- | --- | --- | --- | --- |
| Merge to `main` (shipping changes only) | `latest` | next patch after `max(newest v* tag, registry latest)` | `vX.Y.Z` | auto notes |
| Every PR push | `beta` | `<version>-beta.<run_number>` | — | — |
| Push `v*-beta*` tag | `beta` | from `package.json` | the tag | prerelease |
| Manual `workflow_dispatch` on CI | `beta` | next `-beta.N` after last published beta | — | — |

- Every PR push publishes `<version>-beta.<run_number>` to the `beta` dist-tag
  (`npm i pcbway-mcp-server@beta`), so every PR is instantly installable —
  same-repo, non-draft, non-dependabot PRs; re-runs deduped.
- Stable version = the highest of the newest plain `vX.Y.Z` tag and the
  registry's `latest`, plus a patch — so repeated merges never collide. Two
  sources because each covers the other's failure: the registry's CDN read lags
  a minute or two behind a fresh publish (the tag does not), and a publish can
  succeed while its tag push fails (the registry records it). Taking the maximum
  keeps the number monotonic either way, with the cost that a stable tag created
  by mistake raises the baseline permanently — npm never lets a version be
  reused.
- An intentional minor/major bump in `package.json` is published as-is
  (honored).
- Transient publish failures are retried (up to 5 attempts, 3s apart). A version
  conflict is not retried as-is: on `latest` CI bumps a patch and republishes
  (bounded at two bumps), because a conflict means the registry is ahead of the
  baseline it computed. The tag and GitHub release follow the published version,
  not the initially derived one.
- A push to `main` only tags/releases if it actually published (channel check).
- A push to `main` only publishes when it changed something the package ships.
  `package-lock.json`, `.github/**`, and a `package.json` whose only diffs are
  the version and/or the inert devDependencies (`@types/node`, `vitest`,
  `@vitest/coverage-v8`) are non-shipping and cut no release. `typescript` is
  deliberately not inert — it compiles `dist/`.
- The guard diffs from the newest stable `v*` tag, not from the previous commit,
  so a shipping change whose publish failed is retried by the next run instead
  of waiting for the next shipping merge.

Publishing uses npm trusted publishing (OpenID Connect, OIDC) from
`.github/workflows/ci.yml`; that filename must stay because npm allows one
trusted publisher per package.
