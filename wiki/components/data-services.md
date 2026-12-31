# Data services (`app/src/server.js`, `app/src/services/`, mocks)

## `server.js` (browser module, despite the name)
Exports `getStocks`, `fetchCompanyNews`, `fetchHistoricalData`, `getAIAnalysis`, `fetchMarketNews`, `searchSymbol`; internal helpers include `fetchStockData` (Finnhub quote per symbol).
- Finnhub through `finnhub.DefaultApi` (key from `config.finnhubApiKey`).
- FMP for historical prices (key from `config.fmpApiKey`).
- OpenAI `gpt-3.5-turbo` for analysis; returns a plain message when the key is missing.
- localStorage cache, 5-minute expiry, keys `stockTip_stockData`, `stockTip_newsData`, `stockTip_marketNews`, `stockTip_historicalData`, `stockTip_lastUpdate`.

## `services/alphaVantageService.js`
`getIntradayData`, `getDailyData`, `getWeeklyData`, `getMonthlyData`, `getCompanyOverview`, `getEarnings`, `getEarningsTranscript`, `getInsiderTransactions`, `getCryptoExchangeRate`, `getRealGDP`, `getRealGDPPerCapita`, `getInflation`, `getUnemploymentRate`. All go through `fetchAlphaVantageData` and cache under `alphavantage_*` keys.

## `config.js`
Reads `REACT_APP_FINNHUB_API_KEY`, `REACT_APP_FMP_API_KEY`, `REACT_APP_OPENAI_API_KEY`, `REACT_APP_ALPHA_VANTAGE_API_KEY`, each defaulting to an empty string. `hasValidConfig` always returns true so the app runs with partial keys.

## Mocks
- `components/CryptoList.js` generates its own mock crypto data (`generateMockCryptoData`) when Alpha Vantage returns nothing or errors.
- `components/EconomicIndicators.js` holds inline mock GDP, inflation and unemployment series used when the API fails.
- `mockData.js` and `mockDataService.js` (`getMockStockData`, `getMockNewsData`, `getMockMarketNews`, `getMockHistoricalData`, `getMockAIAnalysis`, `getMockCryptoData`, `getAllMockCryptoData`) are not imported by any other file in `app/src/` (inferred unused).

## Gotchas
- Every key is shipped in the public JS bundle (README security note). The OpenAI client is created with `dangerouslyAllowBrowser: true`.
- README calls the Alpha Vantage key optional, but company overview, earnings, insiders, crypto rates and economic indicators all depend on it.
- `app/.env.example` lists only three keys; the Alpha Vantage name is missing from it but is read in `config.js` and written by the deploy workflow.
- `utils.js` and `server.js` each define their own `getFromLocalStorage` / `saveToLocalStorage`.
- `webpack.config.js` sets a `querystring: false` fallback; CRA does not read this file without ejecting (inferred).
