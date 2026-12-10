## Ghostfolio Release Notes

### [`v3.104.0`](https://redirect.github.com/ghostfolio/ghostfolio/blob/HEAD/CHANGELOG.md#31040---2026-12-10)

[Compare Source](https://redirect.github.com/ghostfolio/ghostfolio/compare/3.103.0...3.104.0)

##### Added

- Added the authorization preview and consent endpoints of OAuth 2.1 to the server of the Model Context Protocol (MCP) (experimental)

##### Changed

- Extended the benchmark detail dialog to include the minimum and the maximum price (experimental)
- Extended the content of the pricing page
- Changed the serve executor of the client from `@nx/angular:dev-server` to `@angular/build:dev-server`
- Hardened the authentication with *Google*
- Hardened the authentication with *OpenID Connect* (`OIDC`) (experimental)
- Hardened the validation of the request bodies in the authentication endpoints
- Hardened the validation of the request bodies in the subscription endpoints
- Improved the language localization for Korean (`ko`)
- Upgraded the `Node.js` engine from version `>=22.23.5` to `>=22.24.0` (`package.json`)
- Upgraded `ionicons` from version `8.1.0` to `8.1.1`

##### Fixed

- Fixed the validation of the holdings in the asset profile endpoints
- Fixed the allocation of the holdings in imported asset profiles
- Fixed the exposed `X-Powered-By` header in the responses of *Bull Board*

---

## Add-on Release Notes




## What's Changed
* Update Ghostfolio to v3.104.0 by @renovate[bot] in https://github.com/lildude/ha-addon-ghostfolio/pull/398


**Full Changelog**: https://github.com/lildude/ha-addon-ghostfolio/compare/v1.238.0...v1.239.0
