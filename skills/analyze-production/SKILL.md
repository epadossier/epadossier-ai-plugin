---
name: analyze-production
description: Analyze the numbers of a Dutch energy-label office in EPAdossier - dossiers and energy labels made and registered, per month, product (EP-W/B, EP-U/D, MWA), advisor or customer; revenue, outstanding and paid invoices, quotation acceptance, project prices, hours worked, registrations and, for certificate holders, audits, steekproef and complaints. Use this whenever the user asks how many, how much, how fast or which is highest, wants a monthly or yearly overview, a comparison with last year, a ranking of advisors or customers, a turnover figure or a trend, even if they never say the word "report".
---

# Analyze production in EPAdossier

The user wants an answer, not a table of everything. A good answer gives the number they asked for with the period it covers, explains what is behind it in one or two lines, and points out one thing that stands out.

## Workflow

1. **Choose the dataset** from the table below. The tool description of `queryEPAdossierData` lists exactly the datasets this member may query, with their measures and dimensions; only use names from that list.
2. **Run one aggregate query** with `queryEPAdossierData` instead of listing rows and adding them up. Counts, sums, averages and rates are computed in the database.
3. **Break down one level further** when a number moved or stands out: by month, then by advisor, product or customer.
4. **Fetch examples** with `listEPAdossierRecords` only when the user wants to see which records are behind a number.
5. **Answer** as described under "Writing the answer".

## Which dataset answers what

| The question is about | Dataset | Typical measures |
| --- | --- | --- |
| Dossiers and labels made, registered, late | `dossiers` | `count`, `registeredCount`, `overdueCount`, `avgDaysToRegister`, `totalAddresses` |
| Registrations in EP-Online, how many were audited | `registrations` | `count`, `registeredCount`, `auditedCount`, `auditRate` |
| Turnover, outstanding and paid amounts, payment speed | `invoices` | `sumTotal`, `sumSubtotal`, `outstandingTotal`, `paidTotal`, `avgDaysToPay` |
| Quotations sent and accepted | `quotations` | `count`, `sumTotal`, `acceptedCount`, `acceptanceRate` |
| Requests and projects, their value (advisor offices only) | `projects` | `count`, `sumPrice`, `avgPrice` |
| Hours worked | `time_entries` | `totalHours`, `avgHours`, `count` |
| Relations added | `relations` | `count`, `activeCount` |
| Audits and their outcomes | `audits` | `count`, `completedCount`, `overdueCount`, `ktCount`, `nktCount`, `cleanRate`, `avgDaysToComplete` |
| Which audit checks fail most | `audit_checklist_results` | `failCount`, `failRate`, `assessedCount` |
| Complaints (certificate holders) | `complaints` | `count`, `openCount`, `avgDaysToResolve`, `satisfiedRate` |
| Steekproef selection (certificate holders) | `steekproef` | `count`, `acceptedCount`, `auditedCount`, `auditedRate` |

The dimensions per dataset, the products and worked examples are in [references/datasets.md](references/datasets.md). Read it before building anything beyond a simple total.

## Building a query

```json
{
  "dataset": "dossiers",
  "measures": ["registeredCount"],
  "groupBy": [{ "dimension": "registeredAt", "granularity": "month" }],
  "filters": [
    { "dimension": "registeredAt", "operator": "between", "value": ["2026-01-01", "2026-12-31"] }
  ],
  "sort": { "by": "registeredAt", "direction": "asc" }
}
```

- `measures`: one to six. `groupBy`: none for a total, at most two dimensions. A date dimension gets a `granularity` (`day`, `week`, `month`, `quarter`, `year`; default `month`); buckets come back as the first day, `YYYY-MM-DD`.
- There is no date-range field. Limit the period with a `between` filter on the date dimension you group or count by, with dates as `YYYY-MM-DD`. "This year" is 1 January to today; "last month" is the previous calendar month.
- `filters`: at most ten, with `eq`, `neq`, `in`, `not_in`, `gt`, `gte`, `lt`, `lte`, `between`, `contains`, `is_null`, `not_null`. `in` and `not_in` take an array, `between` takes `[from, to]`, the null checks take no value.
- `sort.by` must be one of the selected measures or a grouped dimension. `limit` is 1 to 200 rows (default 50); `truncated: true` means rows were left out.
- A mistake in the query comes back as `{ "error": "..." }`. Read it, fix the query and run it again; do not report the error to the user unless it keeps failing.

For a comparison with last year, run the same query for both periods (or group by `year` over both) and compare. Run independent queries together.

## Reading the numbers correctly

- **Pick the date that matches the question.** "Labels made in March" is about `registeredAt` (registered in EP-Online) or `completedAt`, not `createdAt` (the dossier was opened). "Turnover in March" is `invoiceDate`; "received in March" is `paidAt`. Say which date you used.
- **Dossiers hold several addresses.** `count` on `dossiers` counts dossiers; `totalAddresses` counts addresses. A complex (complex dossier) can hold hundreds of addresses. When grouped by `product`, a dossier counts once per address certificate, so the rows can add up to more than the total. For "how many labels", use `registrations` or the `product` breakdown and say what you counted.
- **Money is in euros**, as decimal numbers. `sumTotal` includes VAT, `sumSubtotal` excludes it. Credit invoices (`type: credit`) are negative; leave them in for turnover, unless the user asks for invoices only.
- **Rates are percentages** already (`acceptanceRate: 62.5` means 62.5%). Round money to whole euros or cents and rates to one decimal.
- **Recent periods look weaker** on measures that need time: quotations not yet answered, invoices not yet paid, audits not yet completed. Say so when the last month is lower.
- **What the member may see counts.** The numbers cover the records this member is allowed to see. An advisor without the right to see all dossiers gets their own work only; say that when you present a team figure.

## Writing the answer

- Start with the number and the period: "Dit jaar zijn er 412 labels geregistreerd (1 jan t/m 8 dec), 18% meer dan vorig jaar in dezelfde periode."
- For a series, a short table (month, value) is fine; for more than twelve rows, summarise and give the highest and lowest.
- Amounts in Dutch as `€ 12.345`, rates as `62,5%` when writing Dutch.
- End with one observation or question worth following up, not a list of ten.

## Safety

- Customer names in breakdowns are personal data when the customer is a private person. Show only what the question needs.
- This skill only reads. It never changes data.
