# Datasets, dimensions and examples

Which datasets a member can query depends on their rights and on the kind of organisation: an advisor office (AO) or a certificate holder (CH). The description of `queryEPAdossierData` lists the ones available to this member. Date dimensions are marked with *.

| Dataset | Who | Dimensions | Measures |
| --- | --- | --- | --- |
| `dossiers` | AO; CH with the right to see all dossiers | `product`, `status`, `priority`, `dossierType`, `assignedTo`, `organization`, `archived`, `createdAt`*, `registeredAt`*, `completedAt`*, `dueDate`* | `count`, `registeredCount`, `overdueCount`, `avgDaysToRegister`, `totalAddresses` |
| `registrations` | AO and CH | `product`, `epOnlineStatus`, `mwaStatus`, `registered`, `addressStatus`, `dossierStatus`, `organization`, `advisor`, `place`, `postalCode`, `registeredAt`*, `createdAt`* | `count`, `registeredCount`, `auditedCount`, `auditRate` |
| `projects` | AO only | `status`, `type`, `source`, `buildingType`, `advisor`, `customerName`, `place`, `archived`, `createdAt`* | `count`, `sumPrice`, `avgPrice` |
| `invoices` | with invoice rights | `status`, `type`, `customerType`, `customerName`, `invoiceDate`*, `dueDate`*, `paidAt`*, `sentAt`* | `count`, `sumTotal`, `sumSubtotal`, `outstandingTotal`, `paidTotal`, `avgDaysToPay` |
| `quotations` | with quotation rights | `status`, `type`, `customerType`, `customerName`, `advisor`, `quotationDate`*, `validUntil`*, `sentAt`* | `count`, `sumTotal`, `acceptedCount`, `acceptanceRate` |
| `relations` | with relation rights | `type`, `archived`, `language`, `collaborationPartner`, `createdAt`* | `count`, `activeCount` |
| `time_entries` | with dossier, project or audit rights | `user`, `targetType`, `target`, `workMode`, `running`, `startedAt`* | `count`, `totalHours`, `avgHours`, `targetCount` |
| `audits` | with audit rights | `status`, `outcome`, `auditType`, `auditKind`, `auditPeriodYear`, `epaCertificateType`, `aoOrganization`, `auditor`, `overdue`, `createdAt`*, `startedAt`*, `completedAt`*, `deadline`*, `latestStartDate`* | `count`, `completedCount`, `openCount`, `overdueCount`, `ktCount`, `nktCount`, `cleanRate`, `avgDaysToComplete` |
| `audit_checklist_results` | with audit rights | `checkKey`, `checkLabel`, `section`, `result` (`ok`, `nok`, `nvt`, `question`), `ep2Impact`, `attribution`, `epaCertificateType`, `auditStatus`, `auditOutcome`, `auditKind`, `auditPeriodYear`, `aoOrganization`, `auditor`, `assessedAt`*, `auditCompletedAt`* | `count`, `assessedCount`, `failCount`, `passCount`, `ep2ImpactCount`, `failRate`, `auditCount` |
| `complaints` | CH only | `type`, `status`, `advisor`, `city`, `customerSatisfied`, `complaintDate`*, `resolvedAt`* | `count`, `openCount`, `resolvedCount`, `avgDaysToResolve`, `satisfiedRate` |
| `steekproef` | CH only | `periodYear`, `advisor`, `epaCertificateType`, `suggestedAuditType`, `selectionMethod`, `status`, `createdAt`* | `count`, `acceptedCount`, `auditedCount`, `rejectedCount`, `auditedRate` |

## Products

Energy-label products are stored as `ep-w-b`, `ep-w-d`, `mwa-w`, `ep-u-b`, `ep-u-d` and `mwa-u`, and shown as EP-W/B, EP-W/D, MWA-W, EP-U/B, EP-U/D and MWA-U. Filters accept both forms.

- W is a dwelling (woning), U is a non-residential building (utiliteit).
- B is the basic method (basisopname), D the detailed method (detailopname).
- MWA is the maatwerkadvies.

## Audit words

- Outcome `clean`: no findings. `nkt`: niet-kritieke tekortkoming. `kt`: kritieke tekortkoming.
- `cleanRate` is the share of completed audits without findings.

## Examples

Labels registered per month this year, by product:

```json
{
  "dataset": "registrations",
  "measures": ["registeredCount"],
  "groupBy": [
    { "dimension": "registeredAt", "granularity": "month" },
    { "dimension": "product" }
  ],
  "filters": [
    { "dimension": "registeredAt", "operator": "between", "value": ["2026-01-01", "2026-12-08"] }
  ],
  "limit": 200
}
```

Turnover per quarter, excluding VAT:

```json
{
  "dataset": "invoices",
  "measures": ["sumSubtotal"],
  "groupBy": [{ "dimension": "invoiceDate", "granularity": "quarter" }],
  "filters": [
    { "dimension": "invoiceDate", "operator": "between", "value": ["2026-01-01", "2026-12-31"] },
    { "dimension": "status", "operator": "not_in", "value": ["draft", "cancelled"] }
  ]
}
```

Outstanding amount per customer, highest first:

```json
{
  "dataset": "invoices",
  "measures": ["outstandingTotal"],
  "groupBy": [{ "dimension": "customerName" }],
  "filters": [{ "dimension": "status", "operator": "in", "value": ["open", "sent", "overdue"] }],
  "sort": { "by": "outstandingTotal", "direction": "desc" },
  "limit": 10
}
```

Dossiers registered per advisor last quarter, with the average lead time:

```json
{
  "dataset": "dossiers",
  "measures": ["registeredCount", "avgDaysToRegister"],
  "groupBy": [{ "dimension": "assignedTo" }],
  "filters": [
    { "dimension": "registeredAt", "operator": "between", "value": ["2026-07-01", "2026-09-30"] }
  ],
  "sort": { "by": "registeredCount", "direction": "desc" }
}
```

Quotation acceptance per month:

```json
{
  "dataset": "quotations",
  "measures": ["count", "acceptanceRate"],
  "groupBy": [{ "dimension": "quotationDate", "granularity": "month" }],
  "filters": [
    { "dimension": "quotationDate", "operator": "between", "value": ["2026-01-01", "2026-12-08"] },
    { "dimension": "type", "operator": "eq", "value": "quotation" }
  ]
}
```

Hours per person this month:

```json
{
  "dataset": "time_entries",
  "measures": ["totalHours"],
  "groupBy": [{ "dimension": "user" }],
  "filters": [
    { "dimension": "startedAt", "operator": "between", "value": ["2026-12-01", "2026-12-08"] }
  ],
  "sort": { "by": "totalHours", "direction": "desc" }
}
```

The audit checks that fail most often (certificate holders):

```json
{
  "dataset": "audit_checklist_results",
  "measures": ["failCount", "failRate"],
  "groupBy": [{ "dimension": "checkLabel" }],
  "filters": [{ "dimension": "auditPeriodYear", "operator": "eq", "value": 2026 }],
  "sort": { "by": "failCount", "direction": "desc" },
  "limit": 10
}
```

Replace the dates with the period the user asks about; the examples use 2026 and "today" as 8 December.
