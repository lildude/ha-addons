## Ghostfolio Release Notes

### [`v3.109.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31090---2026-12-25)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.108.0...3.109.0)

##### Changed

- Harmonized the default expiration date to one month in the create or update access dialog
- Harmonized the default expiration date to one month on the authorization consent screen of OAuth 2.1 for the server of the Model Context Protocol (MCP) (experimental)
- Extended the user detail dialog in the users section of the admin control panel to include the date of the first activity and the number of holdings
- Extended the *Storybook* stories of the portfolio proportion chart component
- Improved the performance of the portfolio snapshot calculation by loading the historical market data per asset profile
- Improved the language localization for Spanish (`es`)
- Improved the language localization for Swedish (`sv`)
- Upgraded `prettier` from version `3.10.1` to `3.10.3`

##### Fixed

- Fixed the portfolio totals and currency conversions if the exchange rate is missing
- Fixed the values in base currency of the activities and the fees if the exchange rate is missing
- Fixed the empty state of the portfolio proportion chart component (with 2 levels) if a value is zero

---

## Add-on Release Notes




## What's Changed
* Update softprops/action-gh-release action to v3.1.1 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/404
* Update Ghostfolio to v3.109.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/405


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.242.0...v1.243.0
