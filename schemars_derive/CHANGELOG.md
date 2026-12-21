# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.28](https://github.com/oxc-project/schemars/compare/oxc_schemars_derive-v0.8.27...oxc_schemars_derive-v0.8.28) - 2026-12-21

### Other

- *(derive)* mark generated `JsonSchema` methods `#[inline]` ([#90](https://github.com/oxc-project/schemars/pull/90))

## [0.8.27](https://github.com/oxc-project/schemars/compare/oxc_schemars_derive-v0.8.26...oxc_schemars_derive-v0.8.27) - 2026-11-14

### Other

- *(oxc-schemars)* exclude extraneous files from published packages ([#66](https://github.com/oxc-project/schemars/pull/66))
- emit non-generic helper calls from derive and std impls ([#86](https://github.com/oxc-project/schemars/pull/86))
- compile generic SchemaGenerator/derive helpers once instead of per type ([#77](https://github.com/oxc-project/schemars/pull/77))
- *(deps)* upgrade remaining Cargo dependencies ([#85](https://github.com/oxc-project/schemars/pull/85))
- *(deps)* upgrade Cargo dependencies ([#83](https://github.com/oxc-project/schemars/pull/83))
- update sponsor section
- standardize rustfmt config
- normalize README sponsor section
- configure clippy exported api lint ([#53](https://github.com/oxc-project/schemars/pull/53))
