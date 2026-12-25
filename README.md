# Q2See

Upload a CRM or billing export and see where deals broke between quote, contract, invoice and renewal.

**[Try it](https://demos.dallascrilley.com/q2see)** with the sample data, or upload your own CSV or JSON.

## What it finds

| Problem | Meaning |
| --- | --- |
| Contract with no invoice | It was signed, and nobody billed it |
| Quote with no contract | It was approved, and then nothing happened |
| Wrong amount | The invoice is more than 2% off the quote, including tax |
| Wrong currency | The quote and invoice use different currencies |
| Renewal at risk | Nobody owns it, or it's flagged at risk |
| Overdue invoice | It's past due and unpaid |

The [sample export](public/q2see/sample-q2c-export.csv) has eight deals and one of each problem. Every finding names the account and the records involved, and suggests a fix.

## How it works

There's one endpoint, [`functions/q2see/analyze.js`](functions/q2see/analyze.js), running on Cloudflare Pages. It reads the file, maps common column names to its own fields, runs the six rules and returns the findings. There's no AI in it. The code doesn't store uploads.

It expects one row per deal. If it can read the rows but can't link any of them and finds no problems, it lists the columns it needs.

## Run it

You need Node and pnpm.

```bash
pnpm install
pnpm test
pnpm build && npx wrangler pages dev dist   # http://localhost:8788
```

`pnpm dev` is quicker, but it only serves the page with sample data. Uploads need the `wrangler` command.

With that running, you can also call the endpoint directly:

```bash
jq -Rs '{raw: .}' public/q2see/sample-q2c-export.csv |
  curl -s http://localhost:8788/q2see/analyze -H 'content-type: application/json' --data-binary @- |
  jq '.findings[] | {type, account, severity}'
```

## Limits

- It checks one export at a time. It doesn't connect to Salesforce, HubSpot or Stripe.
- It reports problems. It doesn't fix them.
- "Overdue" is measured from the latest invoice date, due date or contract start in the file, not from today.

More detail is in [ARCHITECTURE.md](ARCHITECTURE.md). Built with AI coding agents, with my direction and review. MIT license.
