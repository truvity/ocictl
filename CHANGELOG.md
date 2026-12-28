# Changelog

Release notes for earlier versions are generated from commit history on the
[GitHub releases page](https://github.com/truvity/ocictl/releases).

## v0.13.6

- Dependency updates.

## v0.13.5

- Dependency updates.

## v0.13.4

- Dependency updates.

## v0.13.3

- Dependency updates.

## v0.13.2

- Dependency updates.

## v0.13.1

- Dependency updates.

## v0.13.0

### Added

- **Each binary as a Nix flake release asset.** A release now also carries
  `ocictl_<version>_nix-flake.tar.gz`, and the same for `helmctl`, `crdctl`
  and `smctl`. Another repository's `devbox.json` installs one binary by the
  asset's URL with `#<name>`, and `devbox.lock` pins its hash, so no script
  has to download and verify the archive. The flake fetches this release's
  own archives by sha256: nothing is rebuilt. The four are independent: a
  consumer names only the one it uses. See "Install" in `README.md`.

## v0.12.0

**Breaking change: layer digests change once.** Every layer is now compressed
with a pinned compressor, so the digest of a chart you have already published
changes, and pushing the same chart again to an existing tag is refused as a
"different manifest digest". Publish such content under a new version. See
"Changed" below.

### Added

- **Standard OCI annotations on every push.** `chart push`, `crd publish` and
  `sourcemaps push` take a repeatable `--annotation k=v` (as `static push` did),
  and all of them, with `static push` and `digest`, take `--source`,
  `--revision`, `--licenses`, `--url`, `--documentation` and `--vendor` for the
  matching `org.opencontainers.image.*` keys, and `--annotations-from-git`
  (`source` from the `origin` remote with credentials stripped, `revision` from
  `HEAD`). Nothing is defaulted: without a flag the manifest, and so its digest,
  is unchanged. A URL value carrying credentials is refused. See
  `docs/annotations.md`.
- **Verify the images a chart pins.** `chart package --verify-images
  [--platforms linux/amd64,linux/arm64]` and `ocictl images verify --manifest
  <file> [--platforms ...]` resolve every `images.*` entry in its registry and,
  for each named platform, require an image index that lists it. Failures name
  the image key and reference. Read access only; no platform is assumed.
- **`ocictl attach` and `ocictl referrers`.** Attach files to an existing manifest
  (by digest) as an OCI referrer, and list the referrers of a manifest, on a
  registry with the OCI 1.1 referrers API and on one without it (GHCR) through
  the `sha256-<digest>` tag schema, written with a read-modify-write that is read
  back and retried. `pkg/ocipush` gains `Artifact.Subject`, `Artifact.Blobs`,
  `Attach` and `Referrers`. See `docs/referrers.md`.
- **`ocictl index create`.** Merges single-platform images, built in separate
  jobs, into one OCI image index under a tag, with no Docker daemon: platforms
  read from each image's config (or named), duplicates refused, the index sorted
  by platform, inputs from other repositories copied by digest, and idempotent in
  the manner of `static push`. See `docs/index.md`.
- **`ocictl image file-digest` and `ocictl image extract`.** Print the sha256 of
  a file in a remote image's flattened filesystem, or write it out, without a
  daemon: topmost layer wins, whiteouts and opaque directories are honoured, an
  index needs `--platform`, `--expect` fails on a mismatch, and a path that is
  not in the image exits with status 2. See `docs/image-files.md`.

### Changed

- **Breaking: layers are compressed with a pinned compressor, so digests change
  once.** Every layer is compressed with `github.com/klauspost/compress/gzip` at
  level 9, pinned in `go.mod`, instead of the standard library's `compress/gzip`,
  so a Go toolchain bump can no longer change a layer or manifest digest. Chart
  layers always get a new digest (they were compressed at the standard
  library's default level); static and source-map layers are byte-identical to
  before for the content tested but may differ for other content. Upgrade
  rule: pushing the same content again to a tag published by an older ocictl is
  refused as a "different manifest digest"; publish a new version, or check the
  content and leave the tag. `just golden` (in CI) runs the golden digests under
  two toolchains.

## v0.11.0

### Added

- **Machine-readable results.** `chart push`, `crd publish`, `sourcemaps push`,
  `static push` and `digest` take `--output text|json` and `--digest-file <path>`
  (the bare manifest digest and a newline); the push commands also take
  `--github-output <prefix>`, which appends `<prefix>digest=` and `<prefix>ref=`
  to `$GITHUB_OUTPUT`. The JSON fields are `ref`, `repository`, `tag`, `digest`,
  `status`, `artifactType` and `mediaType`; see AGENTS.md. Without the flags the
  output is unchanged.

### Changed

- **Breaking: `chart push`, `crd publish` and `sourcemaps push` refuse to
  overwrite a tag with different content.** They resolve the tag first, as
  `static push` already did: absent, push; present with the same manifest
  digest, write nothing and exit 0 (`chart push` prints `already present: …`);
  present with another digest, exit 1 naming both digests. Re-running a release
  job that rebuilt its inputs no longer silently replaces a published chart.
  Adoption step: nothing for a pipeline that never re-pushes different content;
  a caller that relies on replacing a tag passes `--allow-overwrite` for the old
  behaviour.

## v0.10.4

- Dependency updates.

## v0.10.3

- Dependency updates.

## v0.10.2

- Dependency updates.

## v0.10.1

- Dependency updates.

## v0.10.0

### Added

- **`org.opencontainers.image.created` from the source date.** `static push`,
  `digest`, `sourcemaps push`, `chart push` and `crd publish` set the manifest
  annotation (and, for `static --shape image`, the config's `created`) from
  `SOURCE_DATE_EPOCH` when set, else from the new `--created <RFC3339>` flag,
  else omit it as before. RFC 3339 in UTC at seconds precision, never the wall
  clock; the same date gives byte-identical digests. Kargo reads this
  annotation for Freight creation time. Digests without a date are unchanged.
  See `docs/static.md`.

## v0.9.0

### Added

- **`ocictl`, one binary.** `ocictl chart` (was `helmctl`), `ocictl crd` (was
  `crdctl`), `ocictl sourcemaps push|serve` (was `smctl`), and two new
  commands below. The binary also answers to the old names: invoked as
  `helmctl`, `crdctl` or `smctl` (argv[0]), it behaves exactly as that tool did.
- **`ocictl static push`.** Packs a directory, with no file filter, into the
  same deterministic tar+gzip layer and pushes it under a version tag, as an
  OCI artifact (`--shape artifact`, the default) or an image (`--shape image`).
  The push is idempotent against immutable registries: a tag that already
  holds the same manifest is "already present", a different one is an error
  naming both digests. See `docs/static.md`.
- **`ocictl digest <dir>`.** Prints the layer, config and manifest digests
  without pushing; the same lines as `static push --dry-run`.
- `ocictl` is a release asset next to the existing ones.

### Deprecated

- `helmctl`, `crdctl` and `smctl` (as separate release assets and as
  `cmd/` packages). They are unchanged and still published, but will stop
  being published after two releases. Use `ocictl chart`, `ocictl crd` and
  `ocictl sourcemaps`; the table is in the README.

## v0.8.3

### Security

- Go toolchain 1.27.2, which fixes the standard-library vulnerabilities
  `govulncheck` reported against 1.27.1. golangci-lint 2.14.0 (needed to read
  Go 1.27.2 export data).

## v0.8.2

- Dependency updates.

## v0.8.1

- **The CRD charts leave this repository.** `barman-cloud-crds` moved to truvity/cnpg, `volume-snapshot-crds` and `cilium-crds` to truvity/k8s, each publishing at the upstream version it mirrors, as before. Nothing is published from here any more (`publish-charts.yaml` and the `crd-*` recipes are gone); the versions already at `ghcr.io/truvity/charts/<name>` are untouched. `crdctl` itself is unchanged and stays: the new homes run it from a pinned release.

## v0.8.0

### Added

- **`helmctl package` resolves chart dependencies that are missing.** A chart
  whose `Chart.yaml` `dependencies:` are not all present in `charts/`
  (`file://` library in the same repository, `oci://` or `https://`) has them
  resolved with `helm dependency build` before packaging, so it no longer needs
  a vendored copy of its library chart. A committed `Chart.lock` is honoured
  and a stale one refused with a clear message. When every dependency is
  already present (committed archives plus `Chart.lock`), nothing changes: no
  helm dependency step, no network, the same bytes. Resolved archives are
  normalised and `Chart.lock`'s timestamp pinned, so output stays reproducible.
  `--require-image-digests` now also checks the dependencies' `images:`.
  See `docs/goreleaser.md`.

## v0.7.1

- **The `smctl` image is published at `ghcr.io/truvity/ocictl/smctl`.** v0.7.0 pushed it to `ghcr.io/truvity/ocictl/smctl/smctl`: `base_import_paths: true` made ko append the binary name to the repository even with `bare: true`. The option is removed; nothing else changes.

## v0.7.0

### Added

- **`smctl`: source maps as OCI artifacts.** `smctl push` packs the `.map` files
  of a frontend build into a deterministic artifact (`artifactType
  application/vnd.ocictl.sourcemaps.v1`, one tar.gz layer) tagged with the
  release version and pushes it to ghcr or ECR after `goreleaser release`;
  `smctl serve` answers Grafana Alloy `faro.receiver` source-map lookups from
  those artifacts, with a size-capped LRU cache, safe unpacking and ECR,
  docker-config or anonymous registry auth. See `docs/sourcemaps.md`.
- The `smctl serve` image is published as `ghcr.io/truvity/ocictl/smctl:<version>`
  (linux/amd64 and linux/arm64, distroless static, nonroot) with each release.
- `pkg/ocipush`: `Artifact.ArtifactType` and `PushWithOptions` (plain HTTP and
  an explicit credential function). `Push` is unchanged.

## v0.6.2

- Leak hygiene: the real ECR host is gone from README, docs and code comments; `hack/leak-canary.sh` runs in `just check`.
- README pins the install example to a tag, follows the component contract's heading order and gains `Consumers` and `Neighbours`; `docs/rfc-fleet.md` tombstone removed.
- `renovate.json` extends the shared preset; ci-workflows pins moved to v3.13.1.

## v0.6.1 — 2026-09-24

### Fixed

- **`helmctl package` no longer injects every declared image into every
  chart** — a chart is now given only the images it actually declares.

## v0.6.0 — 2026-09-20

### Added

- **Strict `values.schema.json` for every CRD chart** — `cilium-crds`,
  `barman-cloud-crds` and `volume-snapshot-crds` now reject an unknown
  value instead of silently accepting it (`just chart-lint` checks this).

### Fixed

- Repaired mangled `runs-on`/`timeout` lines in the workflow files.

### Other

- `cilium-crds` tracks Cilium 1.20.1.
- Renovate and devbox-update now run from the shared `ci-caller` fleet job
  instead of a per-repo workflow.
- Shared CI bumped to `ci-workflows` v3.0.1.

## v0.5.0 — 2026-08-06

### Breaking

- **Retire the fleet toolchain** — superseded by
  [truvity/gemaal](https://github.com/truvity/gemaal), where it was rewritten
  from scratch (design: `docs/design.md` there). Nothing imported ocictl's
  copies. Removed:
  - `cmd/fleetctl` (binary, goreleaser builds/archives, `bin/fleetctl` wrapper)
  - `pkg/fleettest` — tenant resolution + `TestMain` integration-test harness
  - `pkg/fleetcfg` — committed `fleet.yaml` parsing
  - `pkg/kubewho` — `kubectl auth whoami` wrapper
  - `docs/rfc-fleet.md` replaced with a retired stub pointing at gemaal

ocictl is again pure build-time OCI tooling: `crdctl` + `helmctl`.
