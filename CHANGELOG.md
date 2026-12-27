# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Changed

- Build with Go 1.27.5 and move the golang and distroless base images and
  the Action pins together, so Dependabot updates no longer fail `make check`
  one pin at a time.
- Update the security tooling: Trivy 0.77.0, Syft 1.57.2, Cosign 3.1.6,
  Docker Buildx 0.39.1 and BuildKit 0.35.2, pinned by digest. The Trivy and
  Syft checksum file hashes in `build/versions.env` follow the new releases.

### Fixed

- `make check` runs `bash -n` on every script instead of only the first one.
- `verify-image.sh` and `install-ci-tools.sh` stop on INT and TERM instead of
  going on after the cleanup.

## [0.1.0]

### Added

- Minimal Go release workload.
- Digest-pinned multi-stage container build.
- Non-root distroless runtime.
- Read-only and capability-free runtime verification.
- Pull request quality and container security CI.
- Full-SHA GitHub Action pinning.
- Exact Trivy and Syft installation verification.
- CRITICAL vulnerability release gate.
- SPDX 2.3 SBOM generation.
- Build-once release semantics.
- GHCR publication using GITHUB_TOKEN.
- Immutable registry digest verification.
- GitHub build provenance attestation.
- GitHub SPDX SBOM attestation.
- Sigstore keyless image signing.
- Strict Cosign workflow identity verification.
- GitHub attestation source verification.
- Release manifest and checksums.
- Verified v0.1.0 GitHub Release.
