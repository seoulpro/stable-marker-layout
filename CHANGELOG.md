# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Include a bounded performance smoke test in the package quality gate.
- Report per-marker cost and collision-check counts from the scaling benchmark.

## [0.1.0] - 2026-07-31

### Added

- Deterministic one-shot and stateful marker layout APIs.
- Relative icon and measured-label placement variants.
- Collision indexing, external obstacles, priority, and pinned markers.
- Progressive pressure-based density limits with cell backfill.
- Projection adapters for arbitrary source coordinates.
- Serializable state, hidden reasons, and layout diagnostics.
- Bounded collision-index traversal for adversarial geometry.
