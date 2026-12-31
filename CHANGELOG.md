# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Preserve leading null characters when reading with comments disabled [#285](https://github.com/nbbrd/picocsv/issues/285)

## [2.6.1] - 2026-11-16

### Changed

- Migrate OSSRH to Central Portal

### Fixed

- Fix invalid compute of buffer length in relocate buffer method [#511](https://github.com/nbbrd/picocsv/issues/511)

## [2.6.0] - 2025-06-11

### Added

- Add `WriterOptions#maxCharsPerField` option

### Changed

- Improve writing speed

## [2.5.1] - 2025-02-03

### Fixed

- Fix buffer relocation length [#302](https://github.com/nbbrd/picocsv/issues/302)

## [2.5.0] - 2025-01-28

### Added

- Add buffer relocation in reader to stabilize performances
- Add full support of quoting [#211](https://github.com/nbbrd/picocsv/issues/211)

### Changed

- Reduced binary size

## [2.4.0] - 2024-03-27

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Changed

- Ludicrous speed: up to 90% improvement in reading speed

### Fixed

- Fix writer flushing [#217](https://github.com/nbbrd/picocsv/issues/217)

## [2.3.0] - 2024-03-12

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add `Format#acceptMissingField` option to follow the RFC4180 spec closely [#208](https://github.com/nbbrd/picocsv/issues/208)

### Changed

- Java 8 minimum requirement

## [2.2.2] - 2023-04-14

This is a bugfix release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Fixed

- Fix potential bugs related to system settings

## [2.2.1] - 2022-12-14

This is a bugfix release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Fixed

- Fix invalid byte code version of `package-info.java`

## [2.2.0] - 2022-12-13

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add `Csv.LineReader` and `Csv.LineWriter` to clarify API
- Add simpler factories to `Csv.Reader` and `Csv.Writer`
- Add `Flushable` interface to `Csv.Writer`

### Changed

- Improve documentation

## [2.1.0] - 2021-10-11

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add native support of comment character [#58](https://github.com/nbbrd/picocsv/issues/58)

## [2.0.0] - 2021-03-16

This is a major release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add support of custom line separator
- Enforce use of charBufferSize
- Improve read performance by 20%

### Changed

- Simplify API (not compatible with v1.x)
- Modify compilation to target JDK7
- Modify Maven groupId
- Deploy to Maven-Central instead of jfrog

### Fixed

- Fix missing empty-last-field

## [1.3.0] - 2020-12-01

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add BlockSize API to deal with system-specific block sizes
- Add Parsing#maxCharsPerField option to prevent out-of-memory crash
- Add some examples

### Changed

- Modify source code to be compatible with JDK7

## [1.2.0] - 2020-04-15

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add lenient parsing of line separator

## [1.1.0] - 2019-11-25

This is a feature release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Add support of null field as empty string
- Add support of quoted single empty field

### Fixed

- Fix implementation of CharSequence in Csv.Reader

## [1.0.1] - 2019-11-19

This is a bugfix release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Fixed

- Fix parsing of first empty field

## [1.0.0] - 2019-11-18

This is the initial release of **picocsv**.   
picocsv follows [semantic versioning](https://semver.org/).

### Added

- Initial release

[Unreleased]: https://github.com/nbbrd/picocsv/compare/v2.6.1...HEAD
[2.6.1]: https://github.com/nbbrd/picocsv/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/nbbrd/picocsv/compare/v2.5.1...v2.6.0
[2.5.1]: https://github.com/nbbrd/picocsv/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/nbbrd/picocsv/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/nbbrd/picocsv/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/nbbrd/picocsv/compare/v2.2.2...v2.3.0
[2.2.2]: https://github.com/nbbrd/picocsv/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/nbbrd/picocsv/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/nbbrd/picocsv/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/nbbrd/picocsv/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/nbbrd/picocsv/compare/v1.3.0...v2.0.0
[1.3.0]: https://github.com/nbbrd/picocsv/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/nbbrd/picocsv/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/nbbrd/picocsv/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/nbbrd/picocsv/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/nbbrd/picocsv/releases/tag/v1.0.0
