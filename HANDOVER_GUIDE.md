# Handover Guide — Running the Monthly Report

**Who this is for:** whoever produces the monthly management pack. You do not
need to know Python. You do not need to understand the code. You need about
ten minutes a month.

---

## 1. What this thing actually does

You give it the bank statements. It gives you back a finished management report
with the errors already circled.

Specifically, it:

1. Reads the raw statement files, whatever format your bank exports.
2. Sorts every transaction into a category (Payroll, Rent, Software…).
3. Compares this month to last month.
4. **Flags anything that looks wrong** — duplicate payments, unusually large
   amounts, weekend transfers, payments to suppliers you've never paid before.
5. Writes it all into a formatted spreadsheet.

It does **not** file your taxes, and it does **not** replace your judgement. It
does the mechanical 90% so you can spend your time on the 10% that's actually a
decision.

---

## 2. The monthly routine

### Step 1 — Drop in the statements

Download each entity's statement from the bank as a **CSV**. Put the files in
the `data/raw` folder.

Name them so the entity code comes first:

```
ENT_A_2026-07.csv
ENT_B_2026-07.csv
ENT_C_2026-07.csv
```

The date part is just for your own sanity — the system reads the actual dates
*inside* the file. What matters is the `ENT_A_` / `ENT_B_` / `ENT_C_` prefix,
because that's how it knows which company (and which bank format) the file
belongs to.

**Leave last month's files where they are.** The system needs them to build the
"vs. last month" comparison. Nothing breaks if the folder accumulates.

### Step 2 — Run it

Open a terminal in the project folder and type:

```
python run.py
```

Press Enter. It takes a few seconds and prints what it did:

```
  Aurora Foods Pvt Ltd            49 txns   months: 2026-05, 2026-06
  ...
  by rules        : 95
  by AI (fresh)   : 7
  needs review    : 2
  ...
  ✓ Aurora Foods Pvt Ltd    2026-06  [29 txns, 8 flagged]  -> Aurora_Foods_..._Report.xlsx
```

That's it. Your reports are in the `output` folder.

> **If it prints an error instead:** the most common cause is a statement file
> whose columns don't match what the system expects (banks change their export
> format occasionally). See *Section 5*.

### Step 3 — Review the exceptions **before** you send anything

This is the part that matters, and it's the part a script can't do for you.

Open the report. Go to the **Exceptions Log** tab. Work down it from the top —
it's already sorted so the most serious items are first.

Every row tells you *why* it was flagged, in plain English:

> *"Exact repeat of a 2026-06-10 entry (same payee & amount)"*
> *"26,500 is well above the usual 'Meals & Entertainment' range (fence ≈ 2,128)"*
> *"First payment to this payee (not seen last period)"*

For each one, you're answering a single question: **is this real, or is it a
mistake?**

| Flag | What it usually means | What to do |
|---|---|---|
| `duplicate` | The same payment appears twice, identically. Often a bank error or a double-click. | Check the bank. If it's real, ignore. If not, chase a refund. |
| `near_duplicate` | Same supplier, same amount, a couple of days apart. | Usually a genuine double charge. Worth a call. |
| `amount_outlier` | This is far bigger than what you normally spend in this category. | Usually legitimate but notable (a big catering order). Make sure you know what it was. |
| `large_txn` | Above the materiality threshold (currently ₹100,000). | Just confirm you recognise it. |
| `round_number` | A large, suspiciously round payment. | Often an estimate someone typed instead of an actual invoice amount. Verify against the invoice. |
| `weekend_large` | Big money moved on a Saturday or Sunday. | Businesses rarely do this. Confirm it was authorised. |
| `new_vendor` | You've never paid this supplier before. | Confirm the supplier is real and the bank details are right. This is the flag that catches invoice fraud. |
| `needs_review` | The system genuinely could not work out what this was. | **You need to categorise this one yourself.** See below. |

### Step 4 — Fix anything that's wrong, in the spreadsheet

Here's the useful part: **you can correct a category directly in the sheet and
the whole report updates itself.**

Go to the **Transactions** tab, find the row, and change its **Category** cell.
The Management Report recalculates automatically, because every figure on it is
a live formula pointing back at these rows — not a number someone pasted in.

So a `needs_review` line becomes: read the description, decide what it is, type
the right category. Done. The totals fix themselves.

> ⚠️ Use the exact category name as it appears elsewhere in the Category column
> (e.g. `Software & Subscriptions`, not `Software`). If you invent a new name,
> the report won't know where to add it up, and the line will quietly vanish
> from the totals.

### Step 5 — Send it

Once the exceptions are cleared, the report is final.

To share it in Google Sheets: **File → Import → Upload** the `.xlsx`. The
formulas survive the trip.

---

## 3. How to read the Management Report

| Column | Meaning |
|---|---|
| **Prior** | Last month's total for that category. |
| **Current** | This month's. |
| **Variance** | The difference, in rupees. |
| **Variance %** | The difference, in percent. |

**Amber cells mean the category moved by 30% or more.** That's the report
raising its hand and saying: *something changed here, and you should be able to
explain it.*

Usually you can — a new hire, an annual bill, a big client invoice. The point
isn't that amber is bad. The point is that you should never be *surprised* by an
amber cell when someone asks about it in a meeting.

---

## 4. Changing how it behaves

You do not need a developer for any of this. Open `config/settings.yaml` in any
text editor. It's plain text, and every setting is commented.

**"It's flagging too many things."**
Raise the thresholds:

```yaml
anomalies:
  large_txn_threshold: 100000     # ← raise this to flag fewer large payments
  weekend_large_threshold: 50000  # ← raise this to flag fewer weekend payments
```

**"It's not flagging enough."** Lower the same numbers.

**"I want a new category."**
Open `config/categories.yaml`. Add the name under `allowed_categories`, then add
a rule so it gets picked up automatically:

```yaml
  - category: "Freight & Logistics"
    type: expense
    direction: out
    confidence: 0.9
    match_any:
      keywords: ["delhivery", "bluedart", "freight", "shipping"]
```

Any transaction whose description contains one of those words now lands in that
category, forever. **This is the highest-value ten minutes you can spend** — every
recurring supplier you add as a keyword is one you never have to categorise
manually again.

**"We've onboarded a new company."**
Add it under `entities` in `settings.yaml`, pointing at whichever `bank_format`
matches its bank. If it's a bank the system hasn't seen, ask a developer — it's
a six-line addition, not a rebuild.

---

## 5. When something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| `KeyError: 'Narration'` or similar | The bank changed its CSV column names. | Open the CSV, look at the header row, update the matching `bank_formats` block in `settings.yaml` to the new names. |
| An entity is missing from the output | No CSV file matched its prefix. | Check the filename starts with the right `ENT_x_` code and ends in `.csv`. |
| Everything landed in "Other Expense" | The statement's description column is being read as the wrong column. | Check `description:` in that entity's `bank_formats` block. |
| Variance column is empty | There's no prior month in `data/raw`. | Expected behaviour for a first-ever report. Add last month's CSV if you have it. |
| Lots of `needs_review` lines | The rules don't know your suppliers yet. | Normal in month one. Add keywords to `categories.yaml` as you go; it gets quieter every month. |

---

## 6. The one thing not to do

**Don't retype numbers into the Management Report tab.**

Every figure there is a formula that traces back to the transaction rows. That's
what makes the report defensible — anyone can click a number and see exactly
which transactions produced it.

If you overwrite a formula with a typed number, you've broken that chain. The
report will still *look* fine, which is precisely the problem.

If a number looks wrong, the fix is always in the **Transactions** tab — correct
the category there, and the report will follow.
