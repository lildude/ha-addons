## Ghostfolio Release Notes

### [`v3.102.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31020---2026-12-02)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.101.0...3.102.0)

##### Added

- Added a *Manage Asset Profile* button for administrators to the benchmark detail dialog
- Added a *Manage Currencies* option for administrators to the base currency selector in the user settings of the user account page
- Added the token endpoint of OAuth 2.1 to the server of the Model Context Protocol (MCP) (experimental)

##### Changed

- Extended the coupon system to support the duration extension of the current subscription offer
- Pinned the *Node.js* version in `.nvmrc` and reused it in the *Build code* *GitHub Action*
- Improved the language localization for German (`de`)
- Improved the language localization for Spanish (`es`)
- Upgraded `@ionic/angular` from version `8.8.12` to `8.8.19`
- Upgraded `ionicons` from version `8.0.13` to `8.1.0`

##### Fixed

- Fixed the date shift of the market data in the portfolio calculation in time zones behind UTC
- Fixed the date shift of the historical market data in the asset profile dialog and the holding detail dialog for users in a time zone behind UTC
- Fixed the dates of manually entered historical market data in time zones other than UTC
- Fixed the missing labels of the docker image

---

## Add-on Release Notes




## What's Changed
* Update softprops/action-gh-release action to v3.0.5 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/395
* Update Ghostfolio to v3.102.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/396


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.236.0...v1.237.0
