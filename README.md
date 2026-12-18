# Website Change Monitor

Website change monitoring for any list of URLs: on each run the Actor downloads every page, compares it with the snapshot saved on the previous run and tells you exactly what changed. Each row carries a `changed` flag, the change percentage, the lines that were added and removed, the page title and the previous title, the HTTP status and the final URL. Run it on a schedule (hourly, daily, weekly) and let a webhook or an integration deliver the changed rows to Slack, email or your own tools.

It is built for watching competitor pricing and feature pages, terms of service and privacy policies, job boards, documentation, product availability and public notices. Snapshots live in a named key-value store that you control, so one watch list keeps comparing against its own history run after run. Every row carries `scrapedAt`.

**Where it runs:** [https://apify.com/graphphd/website-change-monitor](https://apify.com/graphphd/website-change-monitor) on the Apify platform. **Price:** $5 per 1,000 checks, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/website-change-monitor/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/website-change-monitor), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "urls": [
    "https://apify.com/pricing",
    "https://example.com/"
  ],
  "selector": "main",
  "onlyChanged": false,
  "snapshotStoreName": "my-watchlist"
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `urls` (required) | list | prefilled: `["https://apify.com/pricing"]` | Pages to compare with the previous run. Schedule the Actor (hourly, daily) to get alerts. |
| `selector` | string |  | Compare only this part of the page, e.g. main, #pricing, .job-list. |
| `ignoreSelectors` | string | `"script, style, noscript, svg, iframe, nav, footer, [class*=cookie], [id*=cookie], time"` | Comma-separated elements to drop before comparing. |
| `compareMode` | choice | `"text"` | What to compare between runs. |
| `minChangePercent` | integer | `0` | Ignore tiny changes below this share of lines, e.g. 1. |
| `onlyChanged` | boolean | `false` | Off: one row per checked URL every run (useful as a log). On: rows only when something changed. |
| `maxDiffLines` | integer | `50` | Keep at most this many added and removed lines per change row. |
| `snapshotStoreName` | string | `"website-change-monitor"` | Named key-value store that keeps the last snapshot per URL. Use different names for different watch lists. |
| `maxResults` | integer | `10000` | Stop after saving this many rows in total. You pay per row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per check. Fields in the sample: `addedLines`, `changePercent`, `changed`, `checkedAt`, `contentHash`, `contentLength`, `finalUrl`, `firstCheck`, `previousCheckedAt`, `removedLines`, `statusCode`, `title`, `url`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the pages you list, fetched on every run. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
