---
name: ledger-release
description: >-
  Release The Ledger by bumping APP_VERSION in index.html and version in
  version.json together, and by bumping the analyse() cache key when that
  output shape changes. Skip the bump for docs-only or .cursor/-only changes.
---

# Ledger release

Use this when shipping a user-facing app change, or when deciding whether a
change needs a version bump. Ground truth: `index.html`, `version.json`,
`HANDOFF.md`.

Read the current version from `APP_VERSION` and `version.json` on `main`.
Analysed matches are cached as `ledger.m5.<match_id>`. The purge regex in
`init()` is `/^ledger\.m[34]?\./`.

## When to bump

Bump the app version when the change is user-facing: `index.html`,
`version.json`, `manifest.webmanifest`, icons, or other hosted app files.

**Do not bump** when the diff is only docs (`README.md`, `HANDOFF.md`,
`LICENSE`) and/or files under `.cursor/`. Those land on `main` at the
current version.

## Version lockstep

A release sets both of these to the **same** new value:

1. `const APP_VERSION = "…"` in `index.html`
2. `"version"` in `version.json`

Then the change lands on `main`. Open pages poll `version.json` every 30
minutes and show **Update now** when `v.version !== APP_VERSION`. If the
two values differ, the banner loops forever or never appears.

`checkForUpdate()` only runs when the page is served over `http`/`https`.
Point people at https://gutter-runer.github.io/the-ledger/.

Pick the next version the way past releases did (patch for a small fix,
minor/major for larger user-facing work). Confirm both files match before
pushing.

## Cache key, if `analyse()` output changed

`analyse(meta)` returns the compact object stored in `localStorage`. If you
add, remove, or rename fields on that cached shape:

1. Bump the prefix in `cacheKey` (and the matching `startsWith` used when
   storage is full). Next after `ledger.m5.` is `ledger.m6.`
2. Update the purge regex in `init()` so it also deletes the previous
   generation. Today `/^ledger\.m[34]?\./` removes `ledger.m.*`,
   `ledger.m3.*` and `ledger.m4.*`. After a bump to `ledger.m6.`, it must
   also remove `ledger.m5.*`.

Leave the cache key alone when `analyse()` output is unchanged. Role label
changes also leave it alone: `assignRoles()` relabels cached matches as
`getCached()` reads them, as long as it only uses cached fields.

## After the bump

If the change affects behaviour, run the `ledger-browser-check` skill
against live API data before calling the release done.
