## Ghostfolio Release Notes

### [`v3.108.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31080---2026-12-21)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.107.0...3.108.0)

##### Added

- Set up the language localization for Swedish (`sv`)
- Added a confirmation message to the authorization consent screen of OAuth 2.1 for the server of the Model Context Protocol (MCP) (experimental)
- Added a tool to get the scratchpad to the server of the Model Context Protocol (MCP) (experimental)

##### Changed

- Improved the usability of the splits table in the asset profile dialog of the admin control panel by adding an actions menu and a confirmation dialog for the deletion (experimental)
- Skipped the *EOD Historical Data* and *Financial Modeling Prep* services without an API key in the get quotes and get historical functionality of the data provider service
- Improved the language localization for German (`de`)
- Upgraded `@rekog/mcp-nest` from version `2.0.9` to `2.3.0`
- Upgraded `Nx` from version `23.3.1` to `24.1.1`

##### Fixed

- Fixed the values in base currency in the holding detail dialog if the exchange rate is missing
- Fixed the missing localization of the portfolio proportion charts in the asset profile details dialog of the admin control panel
- Fixed the cash balance update in the transfer between accounts and in the creation of an activity if the exchange rate is missing

---

## Add-on Release Notes




## What's Changed
* Update Ghostfolio to v3.108.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/403


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.241.0...v1.242.0
