# ReceiptSnap 🧾

**Receipt photos → clean, editable expense table → CSV/JSON.**

ReceiptSnap is a tiny open-source AI app for freelancers, small-business owners and anyone who has to file expenses. Drop photos or screenshots of receipts; it reads each one with a vision model and fills an editable expense table: vendor, date, category, total, tax, currency, payment method, receipt number and confidence. Then export CSV, paste into Google Sheets or download JSON.

- **Hosted app (use it now):** https://aiapi-pro.com/apps/receiptsnap/
- **All NovAI apps:** https://aiapi-pro.com/apps/
- **License:** MIT · **BYOK** (bring your own API key) · **single HTML file**, no build step, no ReceiptSnap server.

![ReceiptSnap extracting receipts into an editable expense table](docs/screenshot-table.png)

## Why

Month-end expense reports are hours of typing: date, vendor, amount, tax, category — again and again, from crumpled receipts and phone photos. Vision models can read them in seconds. ReceiptSnap gives that a clean, boring, trustworthy UI: a table you can edit before you trust it, with a confidence hint per row and a one-line cost for the whole batch.

## Features

- **Batch**: paste (`Ctrl+V`), drag & drop, or pick up to **20** receipt images; they are auto-resized (≤1400px) to keep vision tokens low.
- **Structured extraction** per receipt: vendor, date (`YYYY-MM-DD`), category, subtotal, tax, total, currency, payment method, receipt number, line items, confidence, notes.
- **Editable table**: fix any cell inline before exporting; totals by currency (and tax) update live.
- **Exports**: Copy CSV · Download CSV (UTF-8 BOM, opens directly in Excel) · Copy TSV (paste into Google Sheets) · Download JSON.
- **Per-receipt status and retry** — a failed image doesn't block the batch.
- **Model choice**: `qwen4-max` (default, strongest), `glm-5.4`, `deepseek-v4-flash-vision` (cheapest), or any OpenAI-compatible vision model via a custom URL. Free NovAI vision models (`glm-4.6v-flash`, `glm-4.1v-thinking-flash`) also work.
- **Privacy**: API key and receipt images stay in your browser. Requests go directly from the browser to the API base URL you configure — there is no ReceiptSnap backend.

## Quick start

1. Open the hosted app: **https://aiapi-pro.com/apps/receiptsnap/**
2. In **API settings**, paste your API key. A free NovAI key with $2 credit is at https://aiapi-pro.com/register (no card required). Any OpenAI-compatible key/URL works.
3. Add receipt photos (`Ctrl+V`, drag & drop, or click), click **Extract all receipts →**.
4. Review/edit the table, then **Download CSV** or **Copy TSV**.

A typical receipt photo is a few hundred to ~1,500 input tokens on a vision model; a batch of 10 receipts usually costs well under $0.10 on NovAI prices.

### Model notes

| Model | Input / 1M | Output / 1M | Notes |
|---|---|---|---|
| `qwen4-max` (default) | $1.425 | $4.275 | Most accurate on handwriting / crumpled receipts |
| `glm-5.4` | $1.25 | $4.00 | Strong vision + reasoning |
| `deepseek-v4-flash-vision` | $0.308 | $1.231 | Cheapest vision option |

Prices are NovAI list prices (0% platform markup) — see https://aiapi-pro.com/pricing.

## What it will not do

- It does **not** convert currencies. Totals are grouped by the currency printed on each receipt; do FX in your spreadsheet if you need one number.
- It does **not** submit expenses or connect to accounting software — export the CSV/JSON into whatever you already use.
- Numbers are extracted from the image; **always check the table** before filing (that's why it's editable and shows a confidence per row).
- It reads photos/screenshots. For text-only PDFs, export the relevant page or screenshot the invoice first.

## Self-host

ReceiptSnap is a single static HTML file (`index.html`):

```bash
git clone https://github.com/vvvvking/receiptsnap.git
cd receiptsnap
python -m http.server 8080
# open http://localhost:8080
```

Or drop `index.html` on any static host / your own domain. The app calls the API from the browser, so the API must allow cross-origin requests (NovAI's `/v1` does, and most OpenAI-compatible gateways do).

## Pricing

| Plan | Price | What you get |
|---|---|---|
| **Open source** | **$0** forever | Full app, BYOK, self-host; you only pay your API provider for tokens |
| **Pro** | **$9 / month** | Managed mode (we host and configure the API — no key setup), batch up to 200 + Excel export, custom categories and saved merchant rules, priority email support (24h) |
| **Self-host** | $0 + your infra | Clone, fork, embed under MIT |

To subscribe to Pro or ask a question: **support@aiapi-pro.com** (online subscription checkout is being finalized).

## How it works

1. Receipt images are resized in the browser to ≤1400px and sent as `image_url` data URLs.
2. For each image the app asks the model for a strict-JSON row (system prompt in `index.html`).
3. Results are validated/normalised in JS (dates, numbers, category whitelist) and rendered into an editable table.
4. Exports (CSV/TSV/JSON) are generated locally in the browser. Nothing except the API call leaves your machine.

## Roadmap

- PDF invoice support (client-side rasterisation)
- Saved merchant → category rules
- Excel (.xlsx) export
- Optional hosted mode with a NovAI-managed key

## Contributing

Issues and PRs welcome. Keep it a single HTML file unless there is a strong reason not to.

## License

MIT — see [LICENSE](LICENSE). Built by [NovAI](https://aiapi-pro.com).
