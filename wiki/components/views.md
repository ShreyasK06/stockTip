# Views (`app/src/`)

| Route (`App.js`) | File | What it shows | Data |
|---|---|---|---|
| `/` | `StockList.js` (317 lines) | Searchable list/grid of stocks, market open/closed status, theme toggle | `getStocks` from `server.js`; names from `constants.js` |
| `/stock/:symbol` | `StockDetail.js` (634 lines) | Quote, Recharts price history by range, company news, AI analysis, plus `CompanyOverview`, `EarningsData`, `InsiderTransactions` | `server.js` (`getStocks`, `fetchCompanyNews`, `fetchHistoricalData`, `getAIAnalysis`); sub-components use Alpha Vantage |
| `/economic-data` | `EconomicData.js` | Market news and `EconomicIndicators` (real GDP, GDP per capita, inflation, unemployment charts) | `fetchMarketNews` (`server.js`); Alpha Vantage, inline mock series on failure |
| `/crypto-data` | `CryptoData.js` | `CryptoList` with exchange rates | Alpha Vantage `getCryptoExchangeRate`; mock data on failure |

## Other files
- `constants.js`: `stockNames` (40 symbols) and `DEFAULT_SYMBOLS` (AAPL, MSFT, GOOGL, AMZN, META, TSLA).
- `components/CryptoExchangeRates.js`: exchange-rate widget using Alpha Vantage (not imported by any other file in `app/src/`, inferred unused).
- `styles/`: one CSS file per view or widget, plus `colors.css`.

## Gotchas
- The header title in `StockList.js` links to an external personal site URL.
- `CryptoList.js` fills `change24h` with a random number, so the 24h change shown for crypto is not real data.
- Routing uses `BrowserRouter` with `basename={process.env.PUBLIC_URL}`; deep links to `/stock/:symbol` on GitHub Pages may 404 on refresh, since no `404.html` redirect was found in `app/public/` (inferred).
