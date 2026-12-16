# tradelantern for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for tradelantern 1.1.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/itsmebhavin/TradeLantern
Help / documentation: https://github.com/itsmebhavin/TradeLantern/blob/main/README.md
Source repository: https://github.com/fe2131-art/tos-tradelantern
Publisher: fe2131-art

## Package contents

The submitted package (`tradelantern-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `tradelantern-fe2131art.lang`, `tradelantern-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-tradelantern#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-tradelantern (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package fetches market data from Yahoo Finance (prices, history, dividends, exchange rates and news; no API key needed), from Finnhub (live prices; an optional free API key you may set) and from CNBC (pre- and post-market prices; optional). It works without any API key. Only the ticker symbols you enter are sent to these providers; your holdings, balances and account names are never sent. There is no tracking and no advertising. Portfolios, transactions and account data stay in the app data folder on this NAS (the built-in data folder); nothing else leaves the NAS. The Finnhub key, if you set one, is your own optional setting and is not bundled in this package. This package is not affiliated with or endorsed by the TradeLantern project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package fetches market data from Yahoo Finance (prices, history, dividends, exchange rates and news; no API key needed), from Finnhub (live prices; an optional free API key you may set) and from CNBC (pre- and post-market prices; optional). It works without any API key. Only the ticker symbols you enter are sent to these providers; your holdings, balances and account names are never sent. There is no tracking and no advertising. Portfolios, transactions and account data stay in the app data folder on this NAS (the built-in data folder); nothing else leaves the NAS. The Finnhub key, if you set one, is your own optional setting and is not bundled in this package. This package is not affiliated with or endorsed by the TradeLantern project.
