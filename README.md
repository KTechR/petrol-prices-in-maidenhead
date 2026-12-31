# Petrol Prices in Maidenhead

A daily dashboard of **petrol & diesel prices in Maidenhead (UK)**, plus
**Brent and WTI crude oil** prices — updated automatically every morning.

## Live view

On the home LAN:

**http://192.168.86.53:8080**

The site is a single self-contained HTML page (`www/index.html`) with the
latest data embedded — no build step, no dependencies.

## How it works

A cron job runs daily at **05:00 UTC** on the Hermes host:

1. **Local prices** are fetched from [PumpIndex](https://pumpindex.co.uk)
   (Maidenhead petrol/diesel averages and cheapest forecourts).
2. **Brent** is fetched from [FT.com](https://markets.ft.com/data/commodities/brent-crude-oil)
   and **WTI** from [Investing.com](https://www.investing.com/commodities/crude-oil).
3. The day's record is appended to the history log (`prices.jsonl` — never
   overwritten, one record per day).
4. A history graph is regenerated, and a short natural-language digest is
   written by a **local LLM** (muse-glimmer via Ollama), falling back to
   OpenRouter if the local model is unavailable.
5. The digest is delivered to Telegram and embedded into the dashboard page.

## Repository layout

| Path | Contents |
|------|----------|
| `www/index.html` | The dashboard page (self-contained; data + digest embedded) |
| `www/data.jsonl` | Full price history, one JSON record per day |
| `README.md` | This file |

The live source of truth is `~/fuel-dashboard` on the Hermes host; `www/`
here is a snapshot pushed from there.

## Data format (`data.jsonl`)

One JSON object per line, e.g.:

```json
{"date": "2026-12-24", "petrol_avg_p": 146.0, "diesel_avg_p": 180.3,
 "petrol_cheapest_p": 144.9, "petrol_cheapest_forecourt": "Asda Braywick Express Petrol",
 "diesel_cheapest_p": 176.9, "brent_usd_bbl": 90.6, "wti_usd_bbl": 84.2, ...}
```

Prices are in **pence per litre**; crude is **USD per barrel**.
