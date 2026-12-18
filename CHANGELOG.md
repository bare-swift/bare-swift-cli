# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-18

First tagged release. The CLI has been used to scaffold and publish all 49 bare-swift packages since May 2026.

### Added
- `bare-swift new <name>` — scaffold a package from the bare-swift skeleton (Package.swift with swift-docc-plugin, CI, docs and release workflows, DocC catalog).
- `bare-swift extract-vectors --crate <path> --manifest <file>` — copy a Rust crate's test vectors into `Tests/Vectors/` (RFC-0002).
- `bare-swift gen-site` — regenerate the umbrella site `index.html` from `packages/index.json`, grouped by tier.
- Release workflow: pushing a `v*.*.*` tag cuts a GitHub Release from this CHANGELOG.
