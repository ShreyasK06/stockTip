# Wiki index: stockTip

**What this project is.** StockTip is a client-only React 18 market dashboard (Create React App) in `app/`. It shows a live stock list, a per-stock detail page (quotes, price history chart, company news, fundamentals, earnings, insider trades, an OpenAI-written analysis), a crypto page and an economic-indicators page. Every data call goes straight from the browser to Finnhub, Financial Modeling Prep, Alpha Vantage or OpenAI, with localStorage caching and some mock fallbacks. It is deployed to GitHub Pages.

Read this page first, then only the pages you need.

## Start here
- [overview.md](overview.md): purpose, stack, live demo, status.
- [architecture.md](architecture.md): routes, views, data services and caching.
- [how-to-run.md](how-to-run.md): install, env var names, scripts, deploy workflow.

## Components
- [components/views.md](components/views.md): `App.js` routes and the four pages plus their sub-components.
- [components/data-services.md](components/data-services.md): `server.js` (Finnhub, FMP, OpenAI), `services/alphaVantageService.js`, caching, mock data.

## Reference
- [decisions.md](decisions.md): design choices and why, mostly inferred.
- [log.md](log.md): append-only history of wiki operations.
