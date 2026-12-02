# ZillAPI n8n templates

Ready-to-import [n8n](https://n8n.io) workflows that use [ZillAPI](https://zillapi.com) for U.S. property data: listings, sold comps, price history and Zestimates. Each workflow uses n8n's built-in nodes only (ZillAPI over the HTTP Request node), so it runs on n8n Cloud and self-hosted.

| Workflow | What it does |
|---|---|
| [Deal finder](deal-finder/) | Every weekday morning, finds new for-sale listings in your areas, underwrites the best ones against recent sales, and tells you which are worth a call. |

## Deal finder

![The deal finder workflow in n8n](deal-finder/deal-finder-canvas.png)

Every weekday morning, this workflow finds new for-sale listings in the areas you invest in, checks the best few against recently sold homes and their price history, and tells you which ones are worth a call. It suits investors, flippers and wholesalers who watch a few areas and want the numbers before anyone else calls the listing agent.

### How it works

1. Reads your buy boxes (areas, price and bed limits, flip or rental) from Google Sheets and checks your ZillAPI credit balance first. If a run could cost more than you allow, it stops and tells you in Slack.
2. Finds homes listed since yesterday in each area and skips any it checked on an earlier day.
3. Scores each home from listing facts at no extra cost and keeps the best few per area.
4. For each of those, one at a time, it pulls price history and similar homes sold nearby in the last 6 months. If there are too few sales, it uses nearby sold homes as a backup.
5. Works out value from comps, the most to offer (70% rule minus rehab), rent cash flow with your loan terms, price cuts, and a score.
6. Strong deals get an AI memo: verdict, reasons, risks, a suggested offer and questions for the agent.
7. Saves every deal to your sheet, posts deals to pursue in Slack (and HubSpot, optional), and emails you one ranked table.

Every ZillAPI call tries 3 times. A failed area or home is logged and posted while the rest of the run carries on, and a crash alert covers anything else.

### Accounts you need

- A ZillAPI account ([zillapi.com](https://zillapi.com); new accounts get 100 free credits once at sign-up)
- Google Sheets, OpenAI, Slack and Gmail
- HubSpot (optional)

### Setup (about 20 minutes)

1. In n8n, import [`deal-finder/deal-finder.json`](deal-finder/deal-finder.json) (Workflows > Import from file).
2. Connect your ZillAPI credential in the five ZillAPI nodes.
3. Create a Google Sheet with three tabs: **Buy boxes** (area, west, south, east, north, max_price, min_beds, home_types, strategy, active), **Deals** and **Problems**. The red note in the workflow shows how to get an area's bounds.
4. Connect your Google Sheets, OpenAI, Slack and Gmail credentials (and HubSpot if you use it).
5. Edit **Set Deal Parameters**. Each area can cost up to 40 credits per run with the defaults; the 60-credit cap fits one area, so raise it for more.
6. In Workflow settings, set the error workflow to this workflow.

### Limits

- ZillAPI is a paid API; each call uses credits. See [pricing](https://zillapi.com/pricing/).
- The numbers are estimates from listing data and recent sales. Where sale prices are not public (for example Texas), the sold homes' Zestimates stand in and each deal says so. The AI memo is a starting point, not investment advice. Always inspect a home before you offer.

Tested with n8n 2.49.8, ZillAPI REST API v1, Basic LLM Chain 1.7, Structured Output Parser 1.3 and OpenAI Chat Model 1.2.

## Links

- ZillAPI: https://zillapi.com
- Quickstart: https://zillapi.com/quickstart/
- n8n guide: https://zillapi.com/integrations/n8n/
- n8n: https://n8n.io

"Zillow" and "Zestimate" are registered trademarks of Zillow Group, Inc. ZillAPI is an independent service and is not affiliated with, endorsed by, or sponsored by Zillow Group, Inc.

## License

MIT-0. Free to use, copy and modify, no attribution needed. See [LICENSE](LICENSE).
