# Bank Statement → Audit-Ready Monthly Report

### A durable, documented system — not a one-off script

Raw bank-statement CSVs go in. A formatted, formula-driven monthly management
report comes out — categorised, reconciled against the prior month, with every
duplicate, outlier and unexplained line surfaced in an exceptions log.

It runs on one command:

```bash
python run.py
```

---

## Why this exists

Monthly management reporting is usually rebuilt by hand, every month, by
someone senior enough to know better. The work is mechanical — pull the
statement, bucket the lines, compare to last month, eyeball for errors — but
it's not *simple*, because the judgement calls (is this a duplicate? is ₹38,000
normal for this vendor?) are exactly the parts a naive script gets wrong.

So this isn't a macro that reformats a CSV. It's a small system with four
properties that make it survivable after the person who wrote it has moved on:

| Property | How it's achieved |
|---|---|
| **Configurable without code** | Categories, rules, thresholds, entities and bank formats all live in `config/*.yaml`. Adding a bank or a category is a YAML edit, not a Python edit. |
| **Auditable** | The report contains **no hard-coded totals**. Every figure is a live `SUMIFS` that traces back to transaction rows. Click any number, see its source. |
| **Honest about uncertainty** | Anything the rules can't confidently place goes to an AI fallback; anything *that* can't confidently place is **parked for a human**, not silently guessed at. |
| **Cheap to run** | The AI only sees the ambiguous minority, and its answers are cached by payee. In the sample run: **95 of 105 lines by rules, 7 AI calls, 3 free cache hits.** |

---

## Inputs → Processing → Outputs

### Inputs

Raw bank-statement CSVs in `data/raw/`, one or more per entity. Banks disagree
about everything, so the pipeline is built to expect that. The included sample
covers three genuinely different dialects:

| Entity | Bank format | Date | Amounts |
|---|---|---|---|
| Aurora Foods Pvt Ltd | HDFC-like | `dd/mm/yy` | separate `Withdrawal Amt` / `Deposit Amt` |
| Blue Harbour Trading LLP | ICICI-like | `dd-mm-yyyy` | separate `Debit` / `Credit` |
| Cinder Labs (OPC) | Kotak-like | `yyyy-mm-dd` | **one signed column** (`+in` / `-out`) |

Each is declared in `config/settings.yaml → bank_formats`. A new bank is ~6
lines of YAML. **No new code.**

### Processing

```
                ┌──────────────────────────────────────────┐
  data/raw/*.csv│  1. INGEST            src/ingest.py      │
  (any dialect) │     Map each bank's columns → ONE        │
       ─────────▶     canonical schema. Everything         │
                │     downstream is dialect-blind.         │
                └──────────────────┬───────────────────────┘
                                   ▼
                ┌──────────────────────────────────────────┐
                │  2. CATEGORISE        src/categorize.py  │
                │                                          │
                │   a. RULES ENGINE  (free, deterministic) │
                │      ~18 keyword/regex rules, scored;    │
                │      highest confidence wins.            │
                │                ↓ below threshold?        │
                │   b. AI CACHE      (free, by payee)      │
                │                ↓ miss?                   │
                │   c. AI FALLBACK   (Claude, constrained  │
                │      to the SAME closed category list)   │
                │                ↓ still not confident?    │
                │   d. PARK FOR HUMAN → Exceptions Log     │
                └──────────────────┬───────────────────────┘
                                   ▼
                ┌──────────────────────────────────────────┐
                │  3. DETECT ANOMALIES  src/anomalies.py   │
                │     duplicates · near-duplicates ·       │
                │     IQR outliers · high-value · round    │
                │     numbers · weekend spend · new vendors│
                └──────────────────┬───────────────────────┘
                                   ▼
                ┌──────────────────────────────────────────┐
                │  4. REPORT            src/report.py      │
                │     Formula-driven .xlsx (openpyxl)      │
                └──────────────────────────────────────────┘
```

### Outputs

One workbook per entity, in `output/`, with five tabs:

| Tab | What it's for |
|---|---|
| **Cover** | Title block + KPI cards (income, expenses, net, txn count, exceptions, duplicates, AI-assisted share). Every card is a formula. |
| **Management Report** | Income and expenses by category — **Prior vs Current, Variance, Variance %**. Movements of ≥30% auto-highlight amber. Includes a Prior-vs-Current expense chart. |
| **Transactions** | The full categorised ledger, filterable, with the confidence and method (`rules` / `ai:…` / `ai-cache`) recorded per line. |
| **Exceptions Log** | Every flagged line, severity-ranked, each with a plain-English reason. |
| **Transactions (Prior)** | Hidden helper tab. The prior-month figures resolve against this via `SUMIFS`, so the *comparative* is traceable too — not typed in. |

---

## Quick start

```bash
pip install -r requirements.txt

python generate_dummy_data.py   # writes 5 sample CSVs to data/raw/
python run.py                   # → output/*.xlsx
```

```
python run.py --list            # show which months each entity has
python run.py --entity ENT_A    # one entity only
python run.py --month 2026-06   # force a specific report month
```

By default each entity is reported on its **latest** month, compared against the
month before it.

---

## The design decisions worth defending

**Why the report is formula-driven, not value-driven.**
The easy version writes `732497` into a cell. Then a reviewer asks "what's in
Taxes?" and there's no answer without re-running the script. Here, every figure
on the Management Report is a `SUMIFS` over the `Transactions` tab. Three
consequences: an auditor can trace any number to its source rows; if someone
**re-categorises a line in the sheet, the whole report recomputes**; and the
prior-period column is derived, not asserted.

**Why the AI is a fallback, not the engine.**
Sending all 105 transactions to a language model would be slower, more
expensive, and *less* accurate — "AWS" is not a judgement call, and a rule
should never be outvoted by a probabilistic guess. So rules go first, and the
model only sees what rules genuinely can't place. It's also constrained to the
same closed category list, so it can't invent a bucket that breaks the report.

**Why unresolved lines are parked instead of guessed.**
A wrong category is worse than a flagged one, because a wrong category is
*invisible*. If neither the rules nor the model clears the confidence bar, the
line lands in the Exceptions Log as `needs_review` and stays out of the analyst's
blind spot.

**Why the anomaly thresholds have exemptions.**
The naive version flags every round number — and then flags salaries, rent, and
every loan EMI, because those are *supposed* to be round. A log full of noise
gets ignored, which is the same as having no log. So round-number detection is
**outflow-only** (a round client receipt is normal) and skips inherently-round
recurring categories. Same for "new vendor": it only fires on discretionary
spend, not on the electricity bill whose reference number changes monthly.
These exemptions are config (`settings.yaml`), not code.

**Why `.xlsx` and not Google Sheets by default.**
The `.xlsx` is testable, diffable, and version-controllable, and it imports into
Google Sheets with formulas intact. Sheets support is real but optional — see
below. Building the artifact first and the transport second keeps the core
logic provable.

---

## Getting it into Google Sheets

Three paths, in increasing order of automation:

1. **Upload.** `File → Import → Upload` the generated `.xlsx`. Formulas
   recompute on open. Zero setup. This is the right answer most of the time.

2. **Programmatic push** — `src/sheets_writer.py`. A `gspread` service-account
   writer that streams each tab into a live Sheet with
   `value_input_option="USER_ENTERED"`, so formulas stay formulas. Use this for a
   shared dashboard that must refresh in place. Setup instructions are in the
   module docstring.

   ```python
   from src.sheets_writer import push_workbook
   push_workbook("output/Aurora_Foods_Pvt_Ltd_2026-06_Management_Report.xlsx",
                 spreadsheet_name="Aurora — Management Pack",
                 share_with="finance@yourco.com")
   ```

3. **Scheduled** — run `run.py` + `push_workbook` on a cron / GitHub Action on
   the 1st of each month. `apps_script/Code.gs` contains an optional
   Sheets-side companion (a menu + monthly trigger) for teams who prefer the
   automation to live inside the spreadsheet.

---

## Wiring up the real AI

The pipeline ships with `ai_backend: "heuristic"` — a deterministic offline
categoriser — so it runs end-to-end with no API key, no network, and identical
results every time (which is what you want in CI and in a demo).

To use the real model:

```yaml
# config/settings.yaml
categorisation:
  ai_backend: "anthropic"
  ai_model: "claude-sonnet-4-6"
```

```bash
export ANTHROPIC_API_KEY=sk-ant-...
python run.py
```

`AnthropicBackend` prompts the model with the narration, direction and amount,
constrains it to the closed category list, and demands a JSON-only response. If
the model answers off-menu or with low confidence, the transaction is parked for
review rather than trusted. Answers are cached to
`data/cache/ai_categorisation_cache.json` by normalised payee — so the 200th
`SWIGGY*ORDER` costs nothing.

> Note: the pipeline degrades gracefully. Request `anthropic` without a key set
> and it falls back to the heuristic backend rather than crashing the month-end
> run.

---

## Extending it

**Add a bank.** `config/settings.yaml → bank_formats`:

```yaml
  yourbank:
    date: "Txn Date"
    date_formats: ["%d-%b-%Y"]
    description: "Particulars"
    debit: "Dr"
    credit: "Cr"
    balance: "Running Balance"
```

**Add a category or rule.** `config/categories.yaml`. Add the category to
`allowed_categories` (this also constrains the AI) and add a rule:

```yaml
  - category: "Freight & Logistics"
    type: expense
    direction: out
    confidence: 0.9
    match_any:
      keywords: ["delhivery", "bluedart", "freight", "shipping"]
```

**Retune anomaly sensitivity.** `config/settings.yaml → anomalies`. Every
threshold is named and commented.

---

## Project structure

```
bank-report-pipeline/
├── run.py                     # orchestrator + CLI
├── generate_dummy_data.py     # deterministic sample statements
├── requirements.txt
├── config/
│   ├── settings.yaml          # entities, bank formats, thresholds, currency
│   └── categories.yaml        # the rules engine + closed category vocabulary
├── src/
│   ├── ingest.py              # heterogeneous CSVs → canonical schema
│   ├── categorize.py          # rules engine → AI cache → AI fallback → park
│   ├── anomalies.py           # duplicates, outliers, rule-based flags
│   ├── report.py              # formula-driven .xlsx builder
│   ├── sheets_writer.py       # optional: push to a live Google Sheet
│   └── utils.py               # config loading, payee normalisation, hashing
├── data/
│   ├── raw/                   # input CSVs
│   └── cache/                 # AI categorisation cache (persistent)
├── apps_script/Code.gs        # optional Sheets-side monthly trigger
├── docs/HANDOVER_GUIDE.md     # non-technical operator guide
└── output/                    # generated reports
```

---

## What the sample run proves

Running against the bundled dummy data (3 entities, 105 transactions, 3 bank
formats), the pipeline finds every planted defect:

| Detector | Caught |
|---|---|
| `duplicate` | Same Uber trip booked twice on 10 Jun (identical date, amount, payee) |
| `near_duplicate` | AWS charged twice in 3 days; ₹240,000 paid to the same supplier twice |
| `amount_outlier` | ₹26,500 catering bill against a ~₹1,300 meals norm; ₹38,000 hosting invoice against a ~₹4,000 norm (IQR fence, per entity **per category**) |
| `large_txn` | 9 items over the ₹100,000 materiality threshold |
| `round_number` | ₹300,000 GST payment — but **not** the round ₹500,000 client receipt, and **not** salaries or rent |
| `weekend_large` | ₹90,000 and ₹75,000 moved on Saturdays |
| `new_vendor` | First-ever payments to QUANTUM SOLUTIONS and KRISHNA LOGISTICS |
| `needs_review` | Two lines no rule and no model could confidently place — parked, not guessed |

Cinder Labs has **June only**, deliberately: it demonstrates that the report
degrades gracefully with no prior period (blank variance rather than `#DIV/0!`,
and no spurious "new vendor" flags when there's no baseline to be new against).

All 95 formulas in each workbook evaluate without error.

---

## Known limits

* **Transfers between own accounts** are categorised and shown as a memo, but
  the pipeline doesn't yet *match* the two legs across entities. With more than
  one account per entity, that matching is the next thing to build.
* **The IQR outlier test needs history.** It needs ≥5 transactions in a category
  before it will fire, so a brand-new category is invisible to it for a month or
  two. That's the correct trade-off (no history, no opinion) but it is a limit.
* **Categorisation is per-line, not per-invoice.** A payment covering three
  invoices lands in one bucket.
* **The heuristic AI backend is a stand-in**, not a model. It exists so the
  pipeline is runnable and deterministic without credentials. Production runs
  should set `ai_backend: "anthropic"`.
