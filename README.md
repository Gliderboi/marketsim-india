# MarketSim India

Windows desktop paper-trading simulator for Indian equities and F&O, using Groww exclusively as a market-data provider.

- Paper balance, orders, positions and P&L are fictional and stored locally.
- No real order placement, brokerage-account control, holdings/positions/funds access, bank linking, deposits or withdrawals.
- Windows installer is built and published through GitHub Actions.
- Installed builds use GitHub Releases for in-app updates.

## Source bundle

The application source is stored in `source-bundle/` as Base64 chunks of a ZIP archive because the GitHub Contents integration accepts text files. The Windows workflow reconstructs and extracts the archive before building.

## Build and release

Push a tag such as `v1.3.0` to build the Windows NSIS installer and publish a GitHub Release. The release contains the installer and updater metadata. The installed application checks this repository's Releases feed.

The bundled source package is also downloadable from the repository under `source-bundle/`.