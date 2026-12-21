# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.3](https://github.com/oxc-project/schemars/compare/oxc-schemars-v0.9.2...oxc-schemars-v0.9.3) - 2026-12-21

### Other

- updated the following local packages: oxc_schemars_derive

## [0.9.2](https://github.com/oxc-project/schemars/compare/oxc-schemars-v0.9.1...oxc-schemars-v0.9.2) - 2026-11-14

### Other

- *(oxc-schemars)* exclude extraneous files from published packages ([#66](https://github.com/oxc-project/schemars/pull/66))
- emit non-generic helper calls from derive and std impls ([#86](https://github.com/oxc-project/schemars/pull/86))
- compile generic SchemaGenerator/derive helpers once instead of per type ([#77](https://github.com/oxc-project/schemars/pull/77))
- *(deps)* upgrade remaining Cargo dependencies ([#85](https://github.com/oxc-project/schemars/pull/85))
- *(deps)* upgrade Cargo dependencies ([#83](https://github.com/oxc-project/schemars/pull/83))
- *(schemars)* replace build.rs target sniffing with target_has_atomic cfgs ([#62](https://github.com/oxc-project/schemars/pull/62))
- update sponsor section
- standardize rustfmt config
- normalize README sponsor section
- configure clippy exported api lint ([#53](https://github.com/oxc-project/schemars/pull/53))

## [0.9.1](https://github.com/oxc-project/schemars/compare/oxc-schemars-v0.9.0...oxc-schemars-v0.9.1) - 2026-06-11

### Fixed

- *(schemars)* preserve flattened map schemas ([#45](https://github.com/oxc-project/schemars/pull/45))

## [0.9.0](https://github.com/oxc-project/schemars/compare/oxc-schemars-v0.8.27...oxc-schemars-v0.9.0) - 2026-05-09

### Other

- trim features and deps to only those required by oxc ([#37](https://github.com/oxc-project/schemars/pull/37))
- *(deps)* update dependency rust to v1.95.0 ([#30](https://github.com/oxc-project/schemars/pull/30))
- *(deps)* update rust crates ([#4](https://github.com/oxc-project/schemars/pull/4))
- add security analysis workflow ([#31](https://github.com/oxc-project/schemars/pull/31))

## [0.8.27](https://github.com/oxc-project/schemars/compare/oxc-schemars-v0.8.26...oxc-schemars-v0.8.27) - 2025-11-23

### Fixed

- Regenerate the test snapshots. ([#11](https://github.com/oxc-project/schemars/pull/11))

### Other

- Add a JSON Schema implementation for the regex crate ([#9](https://github.com/oxc-project/schemars/pull/9))
- Update examples/tests so they pass again. ([#8](https://github.com/oxc-project/schemars/pull/8))
