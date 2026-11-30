## TeslaMate Release Notes

### [`v4.5.0`](https://redirect.github.com/teslamate-org/teslamate/releases/tag/v4.5.0)

[Compare Source](https://redirect.github.com/teslamate-org/teslamate/compare/v4.4.0...v4.5.0)

TeslaMate now publishes the car's VIN over MQTT and shows it as the serial number in the Home Assistant device info, and we use the latest Grafana (13.3.1).

Garbled data from Tesla's stream no longer makes MQTT and Home Assistant show wrong values, and TeslaMate then reconnects to the stream, so correct data arrives again sooner.
Every drive now gets its elevation, ascent and descent, also when the stream stopped sending positions.
Changing the address language with many stored addresses no longer crashes the settings page, and Battery Health averages your last 10 charges instead of jumping with each one.
The Charge Level dashboard draws its moving percentiles several times faster, and looking up addresses or the terrain elevation no longer holds a database connection while waiting.

To make your TeslaMate experience even better, we have made 74 improvements.

Enjoy!

##### New features

- feat(mqtt): publish the vehicle's VIN ([#&#8203;5950](https://redirect.github.com/teslamate-org/teslamate/issues/5950) - [@&#8203;DennisGarvey](https://redirect.github.com/DennisGarvey))

##### Improvements and bug fixes

- fix(vehicle): keep showing the car's name while it is asleep, for cars whose name Tesla only reports while awake ([#&#8203;5917](https://redirect.github.com/teslamate-org/teslamate/issues/5917) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- feat: use Grafana 13.3.0 ([#&#8203;5918](https://redirect.github.com/teslamate-org/teslamate/issues/5918) - [@&#8203;swiffer](https://redirect.github.com/swiffer))
- fix(vehicle): wait as long as Tesla asks after too many requests, also while driving ([#&#8203;5924](https://redirect.github.com/teslamate-org/teslamate/issues/5924) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): no longer crash when changing the address language with many stored addresses ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): show an error if refreshing the addresses fails, instead of crashing the page ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): no longer show an old address refresh error after changing the language again ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): changing the address language in two tabs at once leaves all addresses in the language chosen last ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): show settings changed during an address refresh as saved ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): changing other settings no longer shows the address refresh spinner ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(settings): pause before the first reverse geocoding too, as Nominatim's usage policy asks ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(vehicle): no longer hold a database connection while looking up the address at charging start ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(vehicle): no longer hold a database connection while looking up the addresses at the end of a drive ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(locations): space all requests to Nominatim for the whole app, as its usage policy asks ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(vehicle): record the elevation and the full ascent and descent of drives during which the stream stopped sending positions ([#&#8203;5940](https://redirect.github.com/teslamate-org/teslamate/issues/5940) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(terrain): add the missing elevation to every drive once it has ended, also to a drive closed by hand long after and, once after an import, to the imported drives, and update their ascent and descent ([#&#8203;5940](https://redirect.github.com/teslamate-org/teslamate/issues/5940) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(vehicle): no longer hold a database connection while looking up the terrain elevation, and no longer crash when that lookup is slow or not yet available ([#&#8203;5940](https://redirect.github.com/teslamate-org/teslamate/issues/5940) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(stream): ignore garbled data from Tesla's stream, which made MQTT and Home Assistant show the power as battery level, a coordinate as shift state and a wrong location ([#&#8203;5923](https://redirect.github.com/teslamate-org/teslamate/issues/5923) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- feat(stream): log ignored garbled data from Tesla's stream at debug level ([#&#8203;5923](https://redirect.github.com/teslamate-org/teslamate/issues/5923) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(stream): reconnect to Tesla's stream when it sends garbled data, so that correct data can arrive again sooner ([#&#8203;5961](https://redirect.github.com/teslamate-org/teslamate/issues/5961) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(mqtt): publish whole-number values from 1000 (e.g. an odometer of 13000 km) and very small values as plain numbers instead of exponent notation like "1.3e4" ([#&#8203;5967](https://redirect.github.com/teslamate-org/teslamate/issues/5967) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- feat: use Grafana 13.3.1 ([#&#8203;5968](https://redirect.github.com/teslamate-org/teslamate/issues/5968) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- feat(mqtt): show the VIN as the serial number in the Home Assistant device info ([#&#8203;5966](https://redirect.github.com/teslamate-org/teslamate/issues/5966) - [@&#8203;DennisGarvey](https://redirect.github.com/DennisGarvey))
- fix(locale): pick the language only from those TeslaMate is translated into, so that the locale "und" falls back to the default language ([#&#8203;5973](https://redirect.github.com/teslamate-org/teslamate/issues/5973) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))

##### Build, CI, internal

- sec(deps): add tinypool override to version 2.1.2 in /website ([#&#8203;5896](https://redirect.github.com/teslamate-org/teslamate/issues/5896) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- sec(deps): add postcss-selector-parser override to version 7.1.6 in /website ([#&#8203;5897](https://redirect.github.com/teslamate-org/teslamate/issues/5897) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- sec(deps): update qs to version 6.16.1 in /website ([#&#8203;5899](https://redirect.github.com/teslamate-org/teslamate/issues/5899) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- sec(deps): update rustls to version 0.23.46 in /rust ([#&#8203;5900](https://redirect.github.com/teslamate-org/teslamate/issues/5900) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- sec(deps): update webpack-dev-middleware to version 7.4.6 in /website ([#&#8203;5901](https://redirect.github.com/teslamate-org/teslamate/issues/5901) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(test): group the canonical_call clauses so the characterization harness compiles with warnings as errors ([#&#8203;5898](https://redirect.github.com/teslamate-org/teslamate/issues/5898) - [@&#8203;swiffer](https://redirect.github.com/swiffer))
- ci(elixir): compile the test env with warnings as errors so warnings in test/support fail the Elixir Test job ([#&#8203;5913](https://redirect.github.com/teslamate-org/teslamate/issues/5913) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- build(deps): update flake.lock ([#&#8203;5904](https://redirect.github.com/teslamate-org/teslamate/issues/5904))
- build(deps): bump fast-uri from 3.1.8 to 3.1.9 in /website ([#&#8203;5914](https://redirect.github.com/teslamate-org/teslamate/issues/5914))
- build(deps): bump body-parser from 1.20.8 to 1.20.9 in /website ([#&#8203;5915](https://redirect.github.com/teslamate-org/teslamate/issues/5915))
- test(settings): cover reverse geocoding, mismatches, failures and parallel language changes of the address refresh, without sleeping ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(settings): wait for the update check instead of sleeping a second ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(updater): wait for the update check before asserting its outcome ([#&#8203;5926](https://redirect.github.com/teslamate-org/teslamate/issues/5926) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(locations): fail every test that geocodes while holding a database connection ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(repair): cover the pacing of the address repair, without sleeping ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- build(elixir): run mix ci in the test env with the same checks as CI, warnings as errors and the gettext check included ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(vehicle): pin the elevation, ascent and descent of a drive whose stream stops sending positions in a characterization scenario ([#&#8203;5940](https://redirect.github.com/teslamate-org/teslamate/issues/5940) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(vehicle): hold API events in the vehicle tests through one helper ([#&#8203;5940](https://redirect.github.com/teslamate-org/teslamate/issues/5940) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(characterization): replay the Terrain repair end to end, also for a drive closed by hand long after a crash ([#&#8203;5940](https://redirect.github.com/teslamate-org/teslamate/issues/5940) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- build(deps): bump the actions-deps group across 2 directories with 1 update ([#&#8203;5938](https://redirect.github.com/teslamate-org/teslamate/issues/5938))
- build(deps): bump elixir from 1.20.3-otp-29 to 1.20.4-otp-29 ([#&#8203;5931](https://redirect.github.com/teslamate-org/teslamate/issues/5931))
- build(deps): bump localize from 1.3.0 to 1.6.0 and localize_web from 1.1.0 to 1.3.0 in /elixir ([#&#8203;5933](https://redirect.github.com/teslamate-org/teslamate/issues/5933))
- build(deps): bump [@&#8203;geoman-io/leaflet-geoman-free](https://redirect.github.com/geoman-io/leaflet-geoman-free) from 2.20.2 to 2.20.4 in /elixir/assets ([#&#8203;5935](https://redirect.github.com/teslamate-org/teslamate/issues/5935))
- build(deps): bump tokio from 1.53.3 to 1.54.1 in /rust ([#&#8203;5934](https://redirect.github.com/teslamate-org/teslamate/issues/5934))
- build(deps-dev): bump sass from 1.105.2 to 1.106.1 in /elixir/assets ([#&#8203;5936](https://redirect.github.com/teslamate-org/teslamate/issues/5936))
- build(deps): bump follow-redirects from 1.16.1 to 1.16.2 in /website ([#&#8203;5946](https://redirect.github.com/teslamate-org/teslamate/issues/5946))
- build(deps): bump joi from 17.13.8 to 17.13.9 in /website ([#&#8203;5947](https://redirect.github.com/teslamate-org/teslamate/issues/5947))
- build(deps): update flake.lock ([#&#8203;5925](https://redirect.github.com/teslamate-org/teslamate/issues/5925))
- test(characterization): replay stream frames through the stream client and cover garbled frames ([#&#8203;5923](https://redirect.github.com/teslamate-org/teslamate/issues/5923) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- build(deps): update flake.lock ([#&#8203;5958](https://redirect.github.com/teslamate-org/teslamate/issues/5958))
- test(characterization): compare the numbers in JSON MQTT payloads by their notation, so goldens pin it ([#&#8203;5967](https://redirect.github.com/teslamate-org/teslamate/issues/5967) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- test(characterization): pin plain number notation for coordinates near the prime meridian and a whole-km odometer ([#&#8203;5967](https://redirect.github.com/teslamate-org/teslamate/issues/5967) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- build(deps): bump tesla from 1.22.0 to 1.23.0 in /elixir ([#&#8203;5969](https://redirect.github.com/teslamate-org/teslamate/issues/5969))
- build(deps-dev): bump dialyxir from 1.4.8 to 1.4.9 in /elixir ([#&#8203;5970](https://redirect.github.com/teslamate-org/teslamate/issues/5970))
- build(deps): bump floki from 0.38.4 to 0.38.5 in /elixir ([#&#8203;5971](https://redirect.github.com/teslamate-org/teslamate/issues/5971))
- build(deps-dev): bump sass from 1.106.1 to 1.108.1 in /elixir/assets ([#&#8203;5972](https://redirect.github.com/teslamate-org/teslamate/issues/5972))
- build(deps): bump localize from 1.6.0 to 1.7.1 and localize_web from 1.3.0 to 1.3.1 in /elixir ([#&#8203;5973](https://redirect.github.com/teslamate-org/teslamate/issues/5973))
- build(deps): bump [@&#8203;geoman-io/leaflet-geoman-free](https://redirect.github.com/geoman-io/leaflet-geoman-free) from 2.20.4 to 2.20.6 in /elixir/assets ([#&#8203;5974](https://redirect.github.com/teslamate-org/teslamate/issues/5974))
- build(deps): bump the actions-deps group across 2 directories with 4 updates ([#&#8203;5976](https://redirect.github.com/teslamate-org/teslamate/issues/5976))
- build(deps): bump timex from 3.7.13 to 4.0.0 in /elixir, remove override on gettext ([#&#8203;5977](https://redirect.github.com/teslamate-org/teslamate/issues/5977))
- sec(deps): raise serialize-javascript override to version 7.1.3 in /website ([#&#8203;5978](https://redirect.github.com/teslamate-org/teslamate/issues/5978) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- sec(deps): update ecto to version 3.14.3 in /elixir ([#&#8203;5979](https://redirect.github.com/teslamate-org/teslamate/issues/5979) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))

##### Dashboards

- perf(grafana): draw the Charge Level moving percentiles several times faster ([#&#8203;5930](https://redirect.github.com/teslamate-org/teslamate/issues/5930) - [@&#8203;Dulanic](https://redirect.github.com/Dulanic))
- fix(grafana): the current usable capacity in Battery Health averages your last 10 charges instead of jumping with each one ([#&#8203;5943](https://redirect.github.com/teslamate-org/teslamate/issues/5943) - [@&#8203;Vihvila92](https://redirect.github.com/Vihvila92))
- feat(grafana): show capacity as % of Usable (new) in the Battery Capacity by Mileage tooltip ([#&#8203;5951](https://redirect.github.com/teslamate-org/teslamate/issues/5951) - [@&#8203;gaardiolor](https://redirect.github.com/gaardiolor))
- fix(grafana): keep Battery Health working when a custom capacity or range is empty or uses a decimal comma ([#&#8203;5953](https://redirect.github.com/teslamate-org/teslamate/issues/5953) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- fix(grafana): open in-panel TeslaMate links in a new tab so they work when Grafana and TeslaMate share an origin ([#&#8203;5963](https://redirect.github.com/teslamate-org/teslamate/issues/5963) - [@&#8203;misenhower](https://redirect.github.com/misenhower))

##### Translations

- i18n(zh_Hant): translate new web UI strings ([#&#8203;5932](https://redirect.github.com/teslamate-org/teslamate/issues/5932) - [@&#8203;occultsound](https://redirect.github.com/occultsound))

##### Documentation

- docs(development): list the gettext check and warnings as errors among the checks mix ci runs ([#&#8203;5929](https://redirect.github.com/teslamate-org/teslamate/issues/5929) - [@&#8203;JakobLichterfeld](https://redirect.github.com/JakobLichterfeld))
- docs: add Cybertruck to MQTT model values ([#&#8203;5954](https://redirect.github.com/teslamate-org/teslamate/issues/5954) - [@&#8203;DennisGarvey](https://redirect.github.com/DennisGarvey))

[complete changelog](https://redirect.github.com/teslamate-org/teslamate/compare/v4.4.0...v4.5.0)

---

## Add-on Release Notes




## What's Changed
* Update frenck/action-addon-linter action to v2.21.3 by @renovate[bot] in https://github.com/lildude/ha-addon-teslamate/pull/160
* Update TeslaMate to v4.5.0 by @renovate[bot] in https://github.com/lildude/ha-addon-teslamate/pull/163


**Full Changelog**: https://github.com/lildude/ha-addon-teslamate/compare/v2.9.0...v2.10.0
