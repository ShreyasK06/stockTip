# Decisions

The repo has no design notes beyond the README, so most reasons below are inferred from the code.

| Decision | Why | Source |
|---|---|---|
| No backend; browser calls APIs directly | Free GitHub Pages hosting for a personal demo (inferred); README warns this exposes keys | README security note; `app/src/server.js` |
| Keys as `REACT_APP_*` build-time vars, injected from repo secrets in CI | CRA only exposes `REACT_APP_` vars to client code | `app/src/config.js`; `.github/workflows/deploy.yml` |
| `hasValidConfig` always true | Let the app run with only some keys set | `app/src/config.js` comment |
| localStorage caching (5 min for Finnhub/FMP, 24 h default for Alpha Vantage) | Stay under free-tier rate limits (inferred) | `server.js`; `services/alphaVantageService.js` |
| Poll every 5 s when market open, 5 min when closed | Live feel during trading hours, fewer calls otherwise (inferred) | `StockList.js`; `utils.checkMarketStatus` |
| Mock fallbacks for crypto and macro | Keep pages populated when an API fails or is rate-limited | `components/CryptoList.js`; `components/EconomicIndicators.js` |
| OpenAI `gpt-3.5-turbo` in the browser | Simplest way to add a paragraph analysis without a server (inferred) | `server.js` `getAIAnalysis` |
| Two deploy paths: `npm run deploy` (gh-pages CLI) and the Actions workflow | Both publish `app/build` to `gh-pages`; the workflow is the automatic one | `app/package.json`; `.github/workflows/deploy.yml` |
