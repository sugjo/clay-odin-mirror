# clay-odin mirror

A narrow mirror of the `bindings/odin/clay-odin` directory from
[nicbarker/clay](https://github.com/nicbarker/clay).

## Contents

- `clay.odin` and platform libraries `linux/`, `windows/`, `macos/`,
  `macos-arm64/`, `wasm/`, copied from `bindings/odin/clay-odin`.
- `README.md`, copied from `bindings/odin/README.md` with a link to this file
  prepended.
- `LICENSE.md`, copied from the root of the upstream repository (zlib/libpng).
- `UPSTREAM_COMMIT`, the upstream commit SHA the snapshot was taken from.

## Tags

- `vX.Y` marks a snapshot synced from an official `nicbarker/clay` tag.
- `odin-YYYY.MM.DD-<shortsha>` marks a snapshot synced from `main`, for
  example `odin-2026.05.20-e6cc369`. Upstream tags are rare and may lack recent
  `bindings/odin` changes, so snapshots from `main` get date-based tags.

Tags are only added and never overwritten. A snapshot is tagged after the
bindings check passes and the synced state is pushed.

## Sync

`Sync clay-odin` runs weekly on Monday at 06:00 UTC and can also be started
manually from the Actions tab. The `ref` input selects a branch or tag of
`nicbarker/clay` (default `main`), and `dry_run` verifies the sync without
committing or tagging.

The workflow copies the directory and license, adds the link to this file at
the top of `README.md`, verifies Linux linking and Windows type-checking, then
commits and tags the result if anything changed.

The repository starts with only `.github/` and this file. The first sync adds
the mirrored files. Broken upstream bindings fail the sync before anything is
committed or tagged.

Odin is pinned to `dev-2026-12` in the sync workflow. Update it manually when
needed.

## Using the mirror

The repository root is the `clay` Odin package. Put it into an Odin collection
and import it using the collection path:

```odin
// -collection:deps=third_party
import clay "deps:clay-odin"
```

A git submodule is one way to provide the directory:

```bash
git submodule add https://github.com/sugjo/clay-odin-mirror third_party/clay-odin
```

A plain clone, a vendored copy, or a dependency tool that exposes source
directories work the same way. The only requirement is that the path used in
the import matches the collection flags passed to `odin`.
