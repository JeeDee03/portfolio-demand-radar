# Portfolio Demand Radar

An [n8n](https://n8n.io) workflow that turns public job ads into ranked B2B sales leads, scored by Claude.

Every Monday the radar reads new Dutch and German job ads, finds companies whose hiring shows they need a given software product, and emails a ranked list of leads, each with a reason and a suggested opening line. A Google Sheet keeps every scored company, and the team's 👍 / 👎 feedback in that sheet shapes the next run.

The example configuration targets installers of solar panels, heat pumps and EV chargers as prospects for **OpusFlow**, an ERP for sustainable-energy installers.

**The idea:** hiring is a buying signal. When an installer adds fitters, site leads or planners, it is about to have more jobs to plan, quote and invoice, which is exactly what installer software handles.

> Independent project. Not affiliated with or endorsed by OpusFlow, Adzuna or any company mentioned.

## How it works

```mermaid
flowchart LR
    A[Adzuna job ads<br/>NL + DE] --> B[Clean + group<br/>drop agencies & job boards]
    B --> C[One item per company]
    F[Google Sheet<br/>👍 / 👎 feedback] --> D
    C --> D[Claude scores fit 1–5<br/>reason + opener]
    D --> E[Parse + rank]
    E --> G[Google Sheet<br/>all scored leads]
    E --> H[Gmail digest<br/>top 10 leads]
```

- **Search:** configurable queries per country (e.g. `zonnepanelen`, `warmtepomp`, `laadpaal`, `Photovoltaik`, `Wärmepumpe`) via the Adzuna API.
- **Cleaning:** staffing agencies, job platforms, large players and off-target ads are removed before scoring. Depending on the day they made up 20–39% of all ads.
- **Scoring:** each company goes to Claude with a scoring rubric and comes back with a fit score, a size estimate, a "why now" reason and an opening line in English and the local language.
- **Learning loop:** a 👎 in the sheet locks that company out and pushes down companies with similar weak signals; a 👍 becomes a positive example. Every effect is written back to the sheet.
- **Human in the loop:** nothing is ever sent to companies automatically. A person decides who to contact.

## Results

From a live run in November 2026:

| Step | Count |
|---|---|
| Job ads fetched (NL + DE) | 123 |
| After agency / platform filter | 99 |
| Companies scored | 47 |
| Leads in the weekly email | 10 |

- **Blind check of 28 leads**, labelled without seeing the scores: all 11 low-scored leads were confirmed as poor fits, and 3 of the 5 top-scored leads were confirmed as good ones.
- **Feedback test:** two companies marked 👎 were locked at fit 1 on the next run and dropped from the email; three companies with similar signals were capped at fit 2.
- **Known weak spot:** judging company size from a short ad. A quick website lookup before scoring would fix most misses.

## Try it in 5 minutes

You need an n8n account (a free n8n Cloud trial works) and an Anthropic API key. Test mode runs on a saved sample of job ads, so no Adzuna, Google or Gmail setup is needed.

1. In n8n, create an empty workflow and import [`workflow/portfolio-demand-radar.json`](workflow/portfolio-demand-radar.json) (⋯ menu → *Import from File*).
2. Open the **Claude (score)** node and add a *Header Auth* credential: name `x-api-key`, value your Anthropic API key.
3. Click **Execute workflow**. Claude scores about 35 sample companies one by one (a few minutes, well under €1).
4. Open **Preview email** to see the digest, and **Parse + rank** for the full scored list.

Nothing is written or sent in test mode. Warning icons on the Adzuna, Google Sheets and Gmail nodes only mean those accounts are not connected yet.

## Live setup

**1. Google Sheet.** Create a sheet with one tab named exactly `Leads` and this header row (order doesn't matter, names do):

```
lead_id,week,priority,fit,company,country,ads,size,tags,why_now,opener,opener_local,overlap,confidence,titles,locations,ad_link,employer_type,large_player,first_seen_week,feedback,feedback_note,feedback_effect,error
```

**2. Credentials.** None are stored in the workflow file.

| Node | Credential | What to enter |
|---|---|---|
| Claude (score) | Header Auth | `x-api-key` = your Anthropic API key |
| Adzuna (LIVE) | Query Auth | `app_key` = your Adzuna key; paste your `app_id` into the node |
| Read feedback, Write to Google Sheet | Google Sheets OAuth2 | Sign in with Google |
| Send digest (Gmail) | Gmail OAuth2 | Sign in with Google |

**3. Config node.** Fill in `sheet_url` and `digest_to`. Everything else has working defaults (countries, search terms, model, top 10 leads, minimum fit 3).

**4. Test, then go live.** Run once with `test_mode: true` and `write_outputs_in_test_mode: true` to check that rows appear and the email arrives. Then set `test_mode: false`, `write_outputs_in_test_mode: false`, and replace the manual **Run** trigger with a Schedule Trigger (e.g. Monday 07:00). A live run reads about 7 days of ads and takes 15–30 minutes.

**Notes**
- Adzuna's free key has a small quota and its terms limit commercial use; check them before running it weekly.
- Don't add a `temperature` setting to the Claude request; the model rejects it.
- Renaming sheet columns breaks the mapping. Add new columns instead.

## Reusing it

The pipeline isn't tied to one product. To point it at another B2B tool, change two things: the searches in **Config**, and the product description and scoring rules in **Build Claude request**. Cleaning, the sheet, the email and the feedback loop stay the same.

## Built with

n8n · Claude API (Anthropic) · Adzuna API · Google Sheets · Gmail

## Authors

- **Güney Doğrul** ([GitHub](https://github.com/JeeDee03))
- **Ali Emre Keser** ([GitHub](https://github.com/AliEmreKeser) · [LinkedIn](https://www.linkedin.com/in/ali-emre-keser/))
