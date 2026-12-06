## Ghostfolio Release Notes

### [`v3.103.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31030---2026-12-05)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.102.0...3.103.0)

##### Added

- Added an empty state to the benchmark detail dialog
- Added `oauthRefreshTokenHash` to the `Access` database schema

##### Changed

- Moved the refresh tokens of OAuth 2.1 in the server of the Model Context Protocol (MCP) from *Redis* to the database (experimental)
- Improved the language localization for French (`fr`)
- Upgraded the *Docker* actions in the *Docker image CD* *GitHub Action*
- Upgraded `bootstrap` from version `5.3.8` to `5.3.9`
- Upgraded `bull-board` from version `9.10.4` to `9.14.0`
- Upgraded `chart.js` from version `4.6.1` to `4.6.2`

##### Fixed

- Fixed the missing error state in the benchmark detail dialog
- Fixed the keyboard selection of the *Manage Benchmarks* option in the benchmark comparator on the analysis page
- Fixed the swapped percentages in the static portfolio analysis rule: *Fees* (Fee Ratio)
- Fixed the missing historical market data of watchlist items before the date of the first activity
- Fixed the missing mapping for Congo in the country weightings of the *Financial Modeling Prep* service
- Fixed an internal server error in the authentication with *OpenID Connect* (`OIDC`) if it is disabled (experimental)

---

## Add-on Release Notes




## What's Changed
* Update Ghostfolio to v3.103.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/397


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.237.0...v1.238.0
