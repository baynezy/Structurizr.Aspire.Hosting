# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Upgraded the unit test project to xUnit v3 and updated Cake test execution for Microsoft Testing Platform reporting (#122)
- Upgraded Stryker.NET to version 5.2.0 for mutation testing (#171)
- Dropped .NET 8 support, added .NET 11 support, and updated all pipeline operations to use .NET 11 (#173)

## [1.0.0.9] - 2026-09-10

### Changed

- Upgraded Docker image from `structurizr/lite` to `structurizr/structurizr` (now run with the `local` argument), following the retirement of Structurizr Lite (#147)

## [0.2.0.8] - 2026-07-29

### Added

- Multi-targeting support for .NET 9 and .NET 10 in addition to .NET 8 (#121)

## [0.1.5.7] - 2026-03-04

## [0.1.4.6] - 2026-02-14

### Changed

- Updated workflow emails from `no-reply@after-life.co` to `baynezy@gmail.com` (#72)

### Added

- NuGet version badge to README (#60)

## [0.1.3.5] - 2025-12-01

### Fixed

- Issue where FsCheck was creating invalid resource names (#56)

## [0.1.2.4] - 2025-08-20

## [0.1.1.3] - 2025-08-04

## [0.1.0.2] - 2025-07-22

### Added

- GitHub action to manage labels for issue (#1)
- Add project skeleton (#3)
- Add extension method (#5)
- Add docs to README (#13)

### Fixed

- Fixed bug where Bogus was generating invalid Docker image tags (#11)
- Bug with pushing package to NuGet (#16)

[unreleased]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/1.0.0.9...HEAD
[1.0.0.9]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.2.0.8...1.0.0.9
[0.2.0.8]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.1.5.7...0.2.0.8
[0.1.5.7]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.1.4.6...0.1.5.7
[0.1.4.6]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.1.3.5...0.1.4.6
[0.1.3.5]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.1.2.4...0.1.3.5
[0.1.2.4]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.1.1.3...0.1.2.4
[0.1.1.3]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/0.1.0.2...0.1.1.3
[0.1.0.2]: https://github.com/baynezy/Structurizr.Aspire.Hosting/compare/fb1556f740cf972adcd137eb004add18fcf4db86...0.1.0.2
