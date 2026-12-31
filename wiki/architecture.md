# Architecture

Client only. No backend; the browser calls third-party APIs directly.

```mermaid
flowchart LR
    IDX[index.js<br/>BrowserRouter basename=PUBLIC_URL] --> APP[App.js<br/>ThemeContext + Routes]
    APP --> SL["/ StockList.js"]
    APP --> SD["/stock/:symbol StockDetail.js"]
    APP --> ED["/economic-data EconomicData.js"]
    APP --> CD["/crypto-data CryptoData.js"]
    SL --> SRV[server.js]
    SD --> SRV
    ED --> SRV
    SD --> COMP[components/ CompanyOverview, EarningsData, InsiderTransactions]
    ED --> EI[components/EconomicIndicators]
    CD --> CL[components/CryptoList]
    COMP --> AV[services/alphaVantageService.js]
    EI --> AV
    CL --> AV
    SRV --> FH[(Finnhub)]
    SRV --> FMP[(Financial Modeling Prep)]
    SRV --> OAI[(OpenAI gpt-3.5-turbo)]
    AV --> AVA[(Alpha Vantage)]
    SRV -.-> LS[(localStorage cache)]
    AV -.-> LS
```

## Data flow
- **Quotes and news** (`server.js`): Finnhub `quote`, company news and market news through the `finnhub` client; results cached in localStorage under `stockTip_*` keys for 5 minutes.
- **Price history** (`server.js` `fetchHistoricalData`): FMP `historical-price-full` endpoint for a date range.
- **AI analysis** (`server.js` `getAIAnalysis`): OpenAI chat completion, model `gpt-3.5-turbo`, `dangerouslyAllowBrowser: true`.
- **Fundamentals, earnings, insiders, crypto rates, GDP, inflation, unemployment** (`services/alphaVantageService.js`): Alpha Vantage `query` endpoint, cached in localStorage (24-hour default in `isCacheValid`).
- **Refresh**: `StockList.js` polls every 5 s while the market is open and every 5 min otherwise, using `utils.checkMarketStatus` (US Eastern hours). `CryptoList.js` polls every 5 s.
- **Theme**: `App.js` keeps colour and dark mode in localStorage; `utils/themeManager.js` applies it.

Details: [components/views.md](components/views.md), [components/data-services.md](components/data-services.md).
