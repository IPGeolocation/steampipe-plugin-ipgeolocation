## v0.1.8 [2026-12-31]

- Updated Go to 1.26.12, `golang.org/x/net` to 0.64.0, and OpenTelemetry to 1.47.0, which fix known security vulnerabilities (GO-2026-6974, GO-2026-6975, GO-2026-7037, GO-2026-7039, GO-2026-7049, GO-2026-7051, and GO-2026-7052). Release binaries are built with Go 1.26.12, and building from source needs Go 1.26.12 or later.
- `ipgeolocation_ip`: corrected the `connection_type` column description. Its examples are now values the API returns, such as Fiber, DSL, Cable, or Mobile, instead of Corporate, ISP, and Hosting. The tables and SQL queries work the same way.

## v0.1.7 [2026-11-11]

- Release binaries are built with Go 1.26.11, which fixes GO-2026-6859 (an HTTP/1 server crash in `net/http`). Building from source needs Go 1.26.11 or later. The tables and SQL queries work the same way.

## v0.1.6 [2026-11-11]

- Update the compression library to 1.20.4 and go-jose to 4.1.9. The tables and SQL queries work the same way.

## v0.1.5 [2026-10-29]

- Updated Go networking dependencies and the release toolchain. Transport errors retain their underlying cause without including API keys in request URLs.
- `ipgeolocation_ip`: `timezone_offset` and `timezone_offset_with_dst` are now `double` columns documented in hours. The API returns hours (for example `5.5`), so the previous integer columns and "seconds" descriptions dropped fractional offsets.

## v0.1.4 [2026-10-01]

- Updated Go dependencies to fix security vulnerabilities (gRPC, OpenTelemetry, golang.org/x/crypto, x/net, x/text, go-getter and others). No changes to tables, columns or query results.
- Builds now require Go 1.26, and release binaries are built with the latest Go 1.26 patch release.

## v0.1.3 [2026-06-15]

- Added the Steampipe Hub social graphic to the README.
- Changed the Hub display name to "IPGeolocation", because Hub names can't contain dots. No changes to tables, columns or query results.

## v0.1.2 [2026-05-12]

- fix abuse and asn docs description
- fix Makefile issues that was targeting local plugins and added netgo tag for building binaries.

## v0.1.1 [2026-04-24]
_Minor bug fixes + suggestions by Steampipe reviewer_

- Fixed bug in `ipgeolocation_asn` table where `as_number` is being written as `asn_number`
- Fixed return values of `ipgeolocation_ip` where some of fields are pointing to non-existent fields of API
- Removed `raw` field from all tables
- Fixed typos in table documentation
- Made the `ip` field required in all tables 

## v0.1.0 [2026-04-21]

_Initial release_

- New tables added
  - `ipgeolocation_ip`
  - `ipgeolocation_security`
  - `ipgeolocation_abuse`
  - `ipgeolocation_asn`