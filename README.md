# 💄 BidCheck — Live-Auction Makeup Valuation

An open-source web app that tells you **exactly how much to bid** on prestige makeup in TikTok Live auctions — and when to stop.

Paste a product (Rare Beauty, Charlotte Tilbury, Fenty, Huda, Dior, Patrick Ta, NARS, Kosas, Makeup by Mario, Tower 28, Haus Labs, and more), and BidCheck uses Claude with **live web search** to pull real sold-market data and generate a full valuation report:

- 🏷️ **Retail check** — current price, lowest legitimate price, typical sale price (Sephora, Ulta, brand sites, Amazon, TikTok Shop)
- 📊 **Sold-market comps** — average eBay *sold* and Mercari *sold* prices (not active listings)
- 🪜 **The Bid Ladder** — a visual meter showing Steal → Great → Fair → Max Bid → Overpaying, with your live bid plotted on it
- 🔁 **Resale math** — expected eBay sale price, shipping, fees, net proceeds, profit at your current bid, ROI %
- ⚠️ **Counterfeit risk rating** plus demand and liquidity scores (1–10)
- 🥇 **Multi-product ranking** — paste several items and get them ranked best value to worst
- 🧮 **Offline flip calculator** — eBay fee/break-even/stop-price math that needs no API key at all

Every report ends with a recommendation (BUY IMMEDIATELY → DO NOT BID), a short explanation, and a confidence score. Valuations are deliberately **conservative** and based on sold data, with automatic markdowns for minis, holiday sets, slow shades, discontinued items, and open-box condition.

## 🚀 Quick start

**Option A — just open it.** Download `index.html` and open it in any browser. That's the whole app.

**Option B — free hosting on GitHub Pages.**
1. Fork or clone this repo
2. Repo **Settings → Pages → Source: Deploy from a branch → main / root**
3. Your tool is live at `https://<your-username>.github.io/<repo-name>/`

## 🔑 API key

BidCheck has **no backend**. Your browser calls the Anthropic API directly, so you bring your own key:

1. Create a key at [console.anthropic.com](https://console.anthropic.com/) → API Keys
2. Paste it into Step 1 in the app
3. Optionally check "Remember key" to store it in your own browser's local storage — it is never sent anywhere except `api.anthropic.com`

Typical cost is a few cents per report (the web-search tool bills per search; each report uses up to 8 searches).

## 🖊️ Input format

One product per line. More detail = sharper valuation:

```
Rare Beauty Soft Pinch Liquid Blush — shade Happy — full size — sealed — current bid $9
Charlotte Tilbury Pillow Talk lipstick — full size — open box — current bid $14
Patrick Ta Major Headlines duo — She's That Girl — no bid yet
```

Include the **shade** whenever it's visible (it can swing value 50%+), the **size** (full / mini / set), the **condition**, and the **current bid** if the auction is live — that unlocks the keep-bidding / stop-at analysis.

## ⚠️ Honest limitations

- Estimates are AI-generated from live web searches. The model can misread comps or miss a discontinued reissue. **Always sanity-check sold listings yourself before a big bid.**
- Counterfeits are rampant in live auctions, especially Charlotte Tilbury, Dior, and Huda Beauty. When risk shows **High**, treat the max bid as a hard ceiling.
- eBay fee math assumes the standard ~13.25% + $0.30 final value fee; your category/store level may differ.
- Not financial advice. Bid responsibly.

## 🛠️ Tech

Single `index.html` — no build step, no dependencies, no framework. Vanilla JS calls the [Anthropic Messages API](https://docs.claude.com/en/api/messages) with the `web_search` tool and CORS browser access enabled, asks for structured JSON, and renders the report (with a raw-text fallback if parsing fails).

To customize, edit `SYSTEM_PROMPT` in `index.html` — swap brands, change fee assumptions, or tune how conservative the thresholds are.

## 📄 License

MIT — use it, fork it, resell-flip it.
