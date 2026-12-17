# Changelog

All notable changes to `santosdave/jambojet-laravel` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.2] - 2026-10-06

### Fixed
- Query options are sent in the query string, not as headers.

## [3.0.1] - 2026-10-05

### Fixed
- A write that failed or timed out (trip sell, booking payment, commit) is no longer sent again automatically, so a payment can never be taken twice. Only reads and calls refused with 429 are retried; other 4xx responses fail at once.

## [3.0.0] - 2026-10-05

### Added
- Laravel 11 and 12 support alongside Laravel 10 (Carbon 3 compatible).
- Several JamboJet accounts in one application: tokens are kept per account.
- First automated test suite (Orchestra Testbench): token lifecycle, multiple accounts, response cache, retry policy, error handling, query parameters, service provider.

### Fixed
- Config publish path.

## [2.0.1] - 2026-10-05

### Fixed
- Tokens are cached and reused correctly on Carbon 3.
- Cached responses are never shared between sessions.
- The token record is kept when response caching is off.
- A 401 is retried once with a freshly obtained token.

## [2.0.0] - 2026-07-20

### Changed
- Get-booking functionality reworked.

## [1.8.0] - 2026-02-05

### Fixed
- Same-day bookings.

## [1.7.0] - 2026-02-05

### Fixed
- Token management.

## [1.4.0] to [1.6.0] - 2025-12-15 to 2026-01-29

### Added
- Laravel 11 support (1.4.0).

### Changed
- Incremental fixes. Detailed notes were not kept for these releases.

## [1.1.0] to [1.3.0] - 2025-11-27 to 2025-12-15

### Changed
- Endpoint coverage and service updates. Detailed notes were not kept for these releases.

## [1.0.1] - 2025-10-06

### Fixed
- Config file publishing.

## [1.0.0] - 2025-10-06

### Added
- Initial release: Navitaire NSK (New Skies) API wrapper for JamboJet covering booking, passengers, payments, trips, resources, organizations, manifests, vouchers, settings and messages, with validation, caching, retries and logging.

[3.0.2]: https://github.com/santosdave/Jambojet-Wrapper/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/santosdave/Jambojet-Wrapper/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/santosdave/Jambojet-Wrapper/compare/v2.0.1...v3.0.0
[2.0.1]: https://github.com/santosdave/Jambojet-Wrapper/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/santosdave/Jambojet-Wrapper/compare/v1.8.0...v2.0.0
[1.0.0]: https://github.com/santosdave/Jambojet-Wrapper/releases/tag/v1.0.0
