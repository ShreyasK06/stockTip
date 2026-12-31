# Overview

## Purpose
One React app that puts stock quotes, company fundamentals, crypto, macro indicators, market news and an AI-written stock analysis on a single dashboard (README).

## Stack (`app/package.json`)
React 18, react-router-dom 6, Recharts 2, react-icons, axios, the `finnhub` JS client, the `openai` JS SDK (browser mode), react-scripts 5 (Create React App), gh-pages. `express`, `dotenv` and `querystring` are listed as dependencies, but `app/src/server.js` is a browser module, not an Express server (no Express import found in `app/src/`).

## What's live
- https://shreyask06.github.io/stockTip/ (README; `homepage` in `app/package.json`).
- Built and published by `.github/workflows/deploy.yml` to the `gh-pages` branch on every push to `main`.

## Status and limits
- API keys are `REACT_APP_*` variables baked into the public bundle; the README warns to proxy them for anything beyond a demo.
- Free-tier APIs with rate limits; AI analysis is generated text, not advice (README).
- The only test, `app/src/App.test.js`, is the unmodified CRA template looking for "learn react", which the app does not render, so it would likely fail (inferred; not run).
- `app/README.md` is mostly the CRA template.
