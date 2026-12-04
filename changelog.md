# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.3.0] - 2026-12-04

### Changed

- Added support for Python 3.13 and 3.14.

## [3.2.0] - 2026-06-16

### Added

- Models to describe physical mail (Fjernpost).
- Function to send physical mail.

## [3.1.0] - 2025-10-08

### Added

- Added integration to Kombit's BeskedFordeler (message broker).

### Changed

- Added SAML token cache to KombitAccess.

## [3.0.1] - 2025-08-27

### Fixed

- Fixed SSL error when requests 2.35.5 dropped SLL cache support.

## [3.0.0] - 2025-05-27

### Added

- Added option to check registration status of CVR numbers

## [2.1.0] - 2025-05-26

### Changed

- Updated SAML token endpoint to version 2.

## [2.0.0] - 2025-04-29

### Changed

- Updated to MeMo version 1.2

## [1.1.0] - 2024-11-01

### Added

- Complete data class model of MeMo objects.
- Tools to verify and convert MeMo objects to xml.
- Function for sending a MeMo message.
- Helper functions to create simple MeMo messages.

## [1.0.0] - 19-09-2024

### Added

- Module for authenticating towards Kombit's Serviceplatform API.
- Function for checking if someone is registered for Digital Post or NemSMS.

[Unreleased]: https://github.com/itk-dev-rpa/python-serviceplatformen/compare/3.3.0...HEAD
[3.3.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/3.3.0
[3.2.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/3.2.0
[3.1.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/3.1.0
[3.0.1]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/3.0.1
[3.0.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/3.0.0
[2.1.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/2.1.0
[2.0.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/2.0.0
[1.1.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/1.1.0
[1.0.0]: https://github.com/itk-dev-rpa/python-serviceplatformen/releases/tag/1.0.0
