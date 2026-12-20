## Ghostfolio Release Notes

### [`v3.107.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31070---2026-12-19)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.106.0...3.107.0)

##### Added

- Added the note to the overview tab of the account detail dialog
- Added a scratchpad to the user account page (experimental)

##### Changed

- Localized the number formatting of the proportion of net worth and the markets on the allocations page
- Localized the number formatting of the safe withdrawal rate selector on the *FIRE* page (experimental)
- Localized the number formatting of the y-axis labels in the benchmark comparator
- Localized the number formatting of the percentage in the tooltip of the portfolio proportion chart component
- Localized the number formatting in the tooltip of the world map chart component
- Improved the usability of the dialogs by setting the initial focus to the dialog instead of the close button
- Extended the *Storybook* stories of the line chart component
- Improved the language localization for Chinese (`zh`)
- Improved the language localization for German (`de`)
- Improved the language localization for Portuguese (`pt`)
- Improved the language localization for Ukrainian (`uk`)
- Upgraded `@internationalized/number` from version `3.6.9` to `3.6.10`
- Upgraded `chart.js` from version `4.6.2` to `4.6.3`

##### Fixed

- Fixed the gradient of the line chart component for negative values
- Fixed the deletion of the market data of a currency in the historical market data table of the admin control panel
- Fixed the investment of a holding which is bought and sold on the same day in the portfolio calculation

### [`v3.106.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31060---2026-12-16)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.105.0...3.106.0)

##### Changed

- Localized the number formatting of the y-axis labels in the investment chart component
- Localized the number formatting of the y-axis labels in the *FIRE* calculator
- Skipped the data providers that cannot handle a symbol in the get quotes functionality of the data provider service
- Removed the deprecated `api/v1/admin/user`, `api/v1/user/:id` and `api/v1/user/:id/access-token` endpoints in favor of the `api/v1/users` endpoints
- Improved the language localization for Japanese (`ja`)
- Improved the language localization for Portuguese (`pt`)
- Upgraded `stripe` from version `23.1.0` to `23.3.0`
- Upgraded `undici` from version `8.12.4` to `8.14.1`

##### Fixed

- Fixed an issue with the empty holdings section of a portfolio without holdings in the *Copy AI prompt to clipboard* actions on the analysis page and in the tool to get the portfolio of the server of the Model Context Protocol (MCP) (experimental)
- Fixed an issue with the algebraic sign of a percentage rounded to zero in the *Copy AI prompt to clipboard* actions on the analysis page and in the tools of the server of the Model Context Protocol (MCP) (experimental)
- Fixed the status code of the endpoint to add an asset profile if the asset profile already exists

---

## Add-on Release Notes




## What's Changed
* Update softprops/action-gh-release action to v3.0.6 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/400
* Update softprops/action-gh-release action to v3.1.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/402
* Update Ghostfolio to v3.107.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/401


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.240.0...v1.241.0
