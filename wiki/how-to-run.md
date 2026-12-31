# How to run

All commands run in `app/` (README, `app/package.json`).

```bash
cd app
npm install
cp .env.example .env     # add your API keys
npm start                # http://localhost:3000
npm test                 # CRA test runner (only App.test.js, template test)
npm run build            # production build into app/build
npm run deploy           # predeploy builds, then gh-pages -d build
```

## Env vars (names only)
| Variable | Used for |
|---|---|
| `REACT_APP_FINNHUB_API_KEY` | Quotes, company and market news (`server.js`) |
| `REACT_APP_FMP_API_KEY` | Historical prices (`server.js`) |
| `REACT_APP_OPENAI_API_KEY` | AI analysis (`server.js`) |
| `REACT_APP_ALPHA_VANTAGE_API_KEY` | Fundamentals, earnings, insiders, crypto, macro (`services/alphaVantageService.js`); not in `.env.example` |
| `PUBLIC_URL` | Router basename and asset path; the workflow sets `/stockTip` |

## Deploy (`.github/workflows/deploy.yml`)
- Trigger: **every push to `main`**, no path filter. Any commit, including docs-only ones, rebuilds and republishes the site.
- Steps: Node 16, `npm install` in `app/`, write `.env` from repository secrets, `npm run build` with `CI: false` (so lint warnings don't fail the build), then `JamesIves/github-pages-deploy-action@4.1.5` publishes `app/build` to the `gh-pages` branch.
- The build reads only `app/`, so files under `wiki/` or `CLAUDE.md` can't change or break the output.
- Uses `actions/checkout@v2` and `actions/setup-node@v2` with Node 16, which GitHub has deprecated; if the workflow starts failing, that is the likely cause (inferred).
