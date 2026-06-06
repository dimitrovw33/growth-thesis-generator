# 📈 Growth Thesis Generator

AI-powered, browser-based equity research tool. Enter a stock ticker → get an institutional-grade research report with real financial data, interactive charts, Wall St. analyst sentiment, editable analyst notes, and one-click PDF export.

**Zero backend.** The entire app ships as a single `index.html` — no build step, no `node_modules`, no server.

---

## Features

- **6 report types** — Editorial, Fundamental, Technical, SWOT, Deep Dive, News Digest
- **Real financials** via Financial Modeling Prep (price, market cap, revenue, margins, P/E)
- **Interactive charts** (Chart.js) — revenue (5y), gross/net margins, 1-year price
- **Wall St. consensus** bar + price-target grid (low / mean / upside %)
- **Analyst notes** — name, rating, price target, free-text thesis
- **PDF export** (jsPDF) — clean minimal A4, multi-page, footer + page numbers
- **Graceful fallback** to AI estimates when no FMP key is provided

## Stack

| Layer | Tech |
|-------|------|
| App | Vanilla HTML/CSS/JS, single file |
| AI | Claude API (`claude-sonnet-4-20250514`), called direct from browser |
| Financial data | Financial Modeling Prep API |
| Charts | Chart.js v4.4.0 (jsdelivr CDN) |
| PDF | jsPDF v2.5.1 (cdnjs CDN) |
| CORS | allorigins public proxy (FMP only) |

## Run locally

Just open `index.html` in a browser. (Or serve it: `npx serve .`)

## API keys

| Key | Where | Notes |
|-----|-------|-------|
| **Anthropic** (required) | platform.anthropic.com → API Keys | $5 free credit on signup. ~$0.002–0.005 / report. |
| **FMP** (optional) | financialmodelingprep.com → free signup | 250 requests/day free. Without it, reports use AI estimates. |

Keys are entered in the UI and kept in browser memory only — never stored or sent anywhere except the respective API.

## Deploy to Vercel

**Drag & drop (2 min):**
1. vercel.com → **Add New Project** → *Deploy without Git repository*
2. Drag the project folder (or just `index.html`)
3. Vercel assigns `your-project.vercel.app`

**GitHub (recommended):**
1. Push this folder to a GitHub repo
2. Vercel → **Import Git Repository** → select repo → **Deploy** (auto-detects static site)
3. Every `git push` redeploys automatically

```bash
# or via CLI
npm i -g vercel
vercel --prod
```

## Security note

This is a client-side app — API keys live in the browser. Fine for personal/local use. For a public/shared deployment, add a small server-side proxy to keep keys secret (see the blueprint's "SaaS Path" roadmap).

---

Built by Nikola · v1.0 · *Not investment advice.*
