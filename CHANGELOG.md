# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.1] - 2026-12-23

### Changed

- CI now pins the 0.35.2 sdlc-bootstrap image, which carries the Hummingbird mirror-lag fix.

## [1.2.0] - 2026-12-09

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).

### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).
- `sdlc release` can cut a release again: a pyproject.toml now states the version (1.1.0) the release commit moves, and holds the sdlc settings sdlc.toml did, and ci.yml takes the work-item and includes inputs current sdlc sends when it dispatches a release (a2494).

## [1.1.0] - 2026-11-25

### Changed
- CI is the fleet ci.yml (sdlc 0.15): one image build per release, signed with
  the fleet key and annotated with this repo, so children can verify their parent.
- `factory` is no longer in the `parent-image-updated` dispatch list:
  factory.crunchtools.com is decommissioned.
- Gatehouse triage now receives `review_result`, so a PR whose review job died before posting is held instead of passing.
- Constitution is now a v1.18.0 manifest: fleet and profile rules apply by
  reference, and only this repo's specifics are kept.
- Constitution validation is pinned via `constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo.

## [1.0.0] - 2026-09-20

First tagged release. This image has been running in production since before
it had version control; this release marks the current state as the baseline
going forward.
