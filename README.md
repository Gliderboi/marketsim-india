# MarketSim India

A standalone Windows desktop paper-trading simulator for Indian equities and F&O, using Groww only as a market-data provider.

- All balances, orders, positions and P&L are fictional and stored locally.
- No real order placement or brokerage-account control.
- No Groww holdings, positions, profile, funds, margin, bank, UPI or withdrawal access.
- Windows installer builds and publishes through GitHub Actions.
- Installed builds use this repository's GitHub Releases feed for in-app updates.

## First Windows build

1. Download `MarketSim-India-Source-v1.3.0.zip` from the project handoff.
2. In this repository, open **Add file → Upload files**.
3. Upload the ZIP to `source-bundle/MarketSim-India-Source-v1.3.0.zip`. (The `source-bundle` folder is already present.)
4. Open **Actions → Build and publish Windows installer → Run workflow**.
5. When the run completes successfully, open **Releases** and download `MarketSim-India-Setup-1.3.0.exe`.

The build runs on GitHub's Windows runner. You do not need to install Node.js, Electron, or Visual Studio Code to build the Windows installer on your PC.

## Future updates

When application source changes, replace the ZIP in `source-bundle/` with the updated source package. Publish a matching tag such as `v1.3.1`; the workflow will set the package version from the tag, build the Windows installer, and publish a new GitHub Release. Existing installed copies can then detect the new version under **Settings → App updates**.

## Important requirements

The app uses Groww's Python SDK for its market-data feed. Python 3.9+ and the `growwapi` package must be installed on the Windows PC. They are not bundled into the installer. Groww API access and a valid token are required for live market data.

The application is a paper-trading simulator, not a brokerage client.