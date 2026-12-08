# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-08

### Added

- Add `virtualNetworkLink.externalName` to observe an existing Virtual Network Link whose Azure name isn't a valid Kubernetes resource name.

## [0.1.1] - 2026-02-23

### Fixed

- Fix Crossplane resource tags as special characters (- and /) are not supported

## [0.1.0] - 2026-02-17

### Added

- Initial release with PrivateDNSZone and PrivateDNSZoneVirtualNetworkLink Crossplane resources.

[Unreleased]: https://github.com/giantswarm/azure-private-dns-crossplane-resources/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/giantswarm/azure-private-dns-crossplane-resources/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/azure-private-dns-crossplane-resources/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/azure-private-dns-crossplane-resources/releases/tag/v0.1.0
