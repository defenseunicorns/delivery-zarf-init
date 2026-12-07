# 4. Use peer init packages with two coordinated flavors

Date: 2026-12-07

## Status

Accepted; supersedes [ADR 0003](./0003-peer-init-packages.md)

## Context

This repository releases three Zarf init packages for the upstream and Defense Unicorns
Chainguard FIPS image sources. They bootstrap Zarf before UDS Core exists and must remain aligned
with upstream Zarf.

## Decision

- Store the packages under `packages/init/`, `packages/init-agent-only/`, and
  `packages/init-gitea/`; keep shared definitions under `components/` and image inputs under
  `flavors/`.
- Build every package for the `upstream` and `unicorn` flavors on amd64 and arm64.
- Vendor upstream package definitions at one `ZARF_SOURCE_VERSION`. Require every agent flavor and
  package release version to match it.
- Keep values passthrough, health checks, and chart overrides in shared imports without forking
  upstream components.
- Release each package and flavor through its own `releaser.yaml` entry and package-scoped `uds-pk`
  check. Install-test registry-bearing packages before publishing.
- Group Renovate updates into package dependency and CI dependency PRs. Package dependencies cover
  the charts, images, and release versions shipped in the Zarf packages. Zarf updates advance every
  release entry; Registry, Socat, and Gitea updates ship with the next Zarf release unless an
  affected package receives a package-only `-uds.N` revision.
- Omit the UDS bundle and `Package` CR because these packages run before UDS Core.

## Consequences

- Package names, directories, OCI repositories, and release entries remain aligned.
- A delayed Chainguard FIPS image blocks the package dependency PR until both flavor pins for the
  affected component can move together.
- Failed publication remains retryable until its package-specific GitHub release tag exists.
- Repository-level validation and release wrappers support three peer package roots and two image
  flavors.
