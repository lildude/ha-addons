## Ghostfolio Release Notes

### [`v3.105.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31050---2026-12-12)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.104.0...3.105.0)

##### Added

- Added the authorization consent screen of OAuth 2.1 for the server of the Model Context Protocol (MCP) (experimental)

##### Changed

- Improved the style of the loading indicators in the tables
- Moved the tags in the overview tab of the account detail dialog from experimental to general availability
- Migrated *Storybook* from `@storybook/angular` to `@storybook/angular-vite` and removed `@angular-devkit/build-angular`
- Deprecated the `api/v1/admin/profile-data` endpoints in favor of the `api/v1/asset-profiles` endpoints
- Extended the endpoint to update the asset profile data (`PATCH api/v1/asset-profiles/:dataSource/:symbol`) in the *Public API* to support all the fields of the asset profile (experimental)
- Hardened the validation of the countries and the sectors in the endpoint to update the asset profile data
- Hardened the validation of the request body in the endpoint to test the scraper configuration
- Improved the language localization for French (`fr`)
- Improved the language localization for German (`de`)
- Upgraded `@trivago/prettier-plugin-sort-imports` from version `6.0.2` to `6.0.3`
- Upgraded `chartjs-chart-treemap` from version `4.2.2` to `5.0.2`

##### Fixed

- Fixed the rendering of the country flags in *Chromium*-based browsers on *Windows*
- Fixed an internal server error in the endpoints with an invalid data source parameter

---

## Add-on Release Notes




## What's Changed
* Update Ghostfolio to v3.105.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/399


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.239.0...v1.240.0
