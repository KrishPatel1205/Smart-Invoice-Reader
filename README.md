# Smart Invoice Reader

Upload an invoice and get clean, **verified** data back. An n8n workflow sends the file to Gemini for structured extraction, a validation layer re-checks the arithmetic, results are stored in PostgreSQL (Supabase), and anything that doesn't add up is flagged for human review.

Built as a prototype for the invoicing use case: AI reads the document, but code decides whether to trust it.

**Live demo (sample data, no servers needed):** https://YOUR-USERNAME.github.io/smart-invoice-reader/  
**Jump to:** [the n8n workflow](#the-n8n-workflow) · [run it yourself](#run-it-yourself) · [evaluation](#evaluation)

## The n8n workflow
<img width="1496" height="447" alt="image" src="https://github.com/user-attachments/assets/f291dcf1-ab5e-4063-9b49-1c9305ec3abc" />


**[Download the workflow JSON](n8n/invoice_reader_workflow.json)**, then in n8n choose *Workflows > Import from file*. Nothing else to rebuild: the prompt, JSON schema and validation code are inside the nodes (the code is also readable in [`n8n/code/`](n8n/code)).

```mermaid
flowchart LR
  A[Invoice Webhook] --> B[Prepare Request]
  B --> C[Gemini Extract]
  C --> D[Validate Output]
  D --> E[Store in Postgres]
  E --> F{Needs review?}
  F -- yes --> G[Notify reviewer]
  F -- no --> H[Respond]
  G --> H
```

| Node | What it does |
|---|---|
| **Invoice Webhook** | Receives the uploaded file (`multipart/form-data`, field `file`) and an optional `?prompt=v1\|v2` |
| **Prepare Request** | Builds the Gemini call: versioned prompt, JSON schema, file as base64. Rejects missing, oversized or unsupported files |
| **Gemini Extract** | Calls Gemini with schema-constrained JSON output. Retries 3 times with backoff and continues on error so failures are recorded, not lost |
| **Validate Output** | Treats the model as untrusted. Checks required fields, date and currency format, line math, subtotal and total reconciliation, and model confidence. Sets `ok` or `needs_review`, and records latency, tokens and estimated cost |
| **Store in Postgres** | Inserts the row with a unique index on (vendor, invoice number) so duplicates are ignored |
| **Needs review?** | Routes flagged invoices to the optional notification step |
| **Notify reviewer** | Optional Slack or Discord message (disabled by default; add your own incoming-webhook URL) |
| **Respond** | Returns the result, database id and duplicate flag to the caller |

## The interface

Static page on GitHub Pages (`docs/index.html`). Upload invoices, see each result as a verified or flagged sheet, and browse stored invoices from Supabase.

<!-- Add after you take them:
![Upload result](docs/screenshots/upload.png)
![Invoices dashboard](docs/screenshots/dashboard.png)
-->

## How the data flows

1. The page posts the file to your n8n webhook, and n8n runs the workflow above.
2. The validated result is stored in Supabase (PostgreSQL).
3. The Invoices page reads the table directly over Supabase's REST API with a public key that has read-only access (row-level security).

## Repository layout

```
docs/index.html            Static UI (GitHub Pages serves this folder)
docs/screenshots/          Workflow and UI screenshots
n8n/invoice_reader_workflow.json   Import into n8n
n8n/code/                  Source of the two Code nodes
n8n/test_validate.js       Unit tests for the validator (10 cases)
sql/schema.sql             Table, indexes, monthly_spend view
samples/                   8 synthetic invoices (incl. a tampered total and a missing invoice number)
eval/                      Ground truth, sample generator, eval runner
```

## Run it yourself

**Requirements:** n8n (`npx n8n`), a free Supabase project, a free Gemini API key from Google AI Studio.

1. **Database:** run `sql/schema.sql` in the Supabase SQL editor. Then allow read-only access for the public key:
   ```sql
   alter table invoices enable row level security;
   create policy "public read" on invoices for select to anon using (true);
   ```
2. **n8n:** import `n8n/invoice_reader_workflow.json`. Attach two credentials: Gemini (Header Auth, name `x-goog-api-key`, or n8n's Google Gemini credential) and your Supabase Postgres connection (session pooler).
3. **Model name:** set `MODEL` on line 4 of the *Prepare Request* node to a Gemini model your key can use.
4. **Publish** the workflow and copy the Production webhook URL (it contains `/webhook/`, not `/webhook-test/`).
5. **CORS:** in the Webhook node, Options > Allowed Origins, enter `https://YOUR-USERNAME.github.io`, then publish again.
6. Open the live page, go to **Connections**, and enter your webhook URL, Supabase project URL, and Supabase publishable (anon) key. Then upload `samples/inv06_wrong_total.pdf` and watch it get flagged.

Nothing is stored in this repo: the UI keeps your URLs and keys only in your browser's localStorage.

## Evaluation

```
pip install requests reportlab
python eval/make_samples.py
node n8n/test_validate.js
python eval/run_eval.py --url <PRODUCTION_WEBHOOK_URL> --prompt v1
python eval/run_eval.py --url <PRODUCTION_WEBHOOK_URL> --prompt v2
```

The 8 samples include a DD/MM date ambiguity, INR with GST, a discount line, a **tampered total** (must be flagged) and a **missing invoice number** (must be `null` and flagged).

| Prompt | Field accuracy | Review-flag accuracy | Avg latency | Est. cost per invoice |
|---|---|---|---|---|
| v1 (minimal) | _fill in_ | _fill in_ | _fill in_ | _fill in_ |
| v2 (explicit rules) | _fill in_ | _fill in_ | _fill in_ | _fill in_ |

_What failed and what changed between v1 and v2: write 2 to 3 lines from your real run._

## Security notes

- The n8n webhook is not exposed publicly. Run it locally and use demo mode for anything shared.
- The UI only ever uses a public (anon/publishable) Supabase key, protected by row-level security with a read-only policy. Never use the `service_role` key.
- No API keys, passwords or connection strings are committed. Keep it that way.

## Limitations and next steps

- Tested on clean synthetic PDFs. Real scans (skew, blur, handwriting) need a harder test set.
- For production: a human review queue, rate limiting and cost caps, monitoring of the review rate, and authentication on the webhook.
- Vendor-aware extraction using RAG over past invoices, and scheduled LLM summaries of the `monthly_spend` view.

## Tech

n8n, Gemini API (structured output), PostgreSQL / Supabase, vanilla HTML/CSS/JS on GitHub Pages, Python for the eval.

## License

MIT
