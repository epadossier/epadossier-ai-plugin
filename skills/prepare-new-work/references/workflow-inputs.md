# Workflow inputs

`prepareEPAdossierWorkflow` takes `{ "workflowId": "...", "input": { ... } }`. The workflows below are the ones that can be performed through this connection. Ids come from earlier results; never guess one.

## relation.create_or_match

Finds an existing relation or prepares a new one.

```json
{
  "workflowId": "relation.create_or_match",
  "input": {
    "relation": {
      "type": "company",
      "name": "Bakkerij De Vries",
      "emails": ["info@bakkerijdevries.nl"],
      "phones": ["0612345678"],
      "address": { "street": "Dorpsstraat", "houseNumber": "4", "postalCode": "5211AB", "city": "'s-Hertogenbosch" },
      "kvkNumber": "12345678"
    }
  }
}
```

- `type: "private"` needs `firstName`, `lastName`, `emails` (1 to 5) and `address`.
- `type: "company"` needs `name`, `emails` (at most 5, may be empty) and `address`. Optional: `contactPersonFirstName`, `contactPersonLastName`, `kvkNumber`, `vatNumber`, `iban`, `website`, `invoiceEmail`, `quotesEmail`, `notes`.
- Both: optional `phones` (at most 5) and `language` (`Dutch`, the default, or `English`).
- `address` has `street`, `houseNumber`, `postalCode` and `city`.
- Optional `resolution`: `{ "mode": "use_existing", "relationId": "..." }` or `{ "mode": "create_new" }`. Without it, a preparation that finds candidates returns `needs_input` with `candidates`.
- Performed as `relation.create`.

The example values are placeholders; use only what the user gave.

## project.create_with_products

```json
{
  "workflowId": "project.create_with_products",
  "input": {
    "customerId": "<relation id>",
    "addresses": [
      { "postalCode": "5211AB", "houseNumber": "4" },
      { "postalCode": "5211AB", "houseNumber": "6", "addition": "A" }
    ],
    "agreedPrice": { "unitPrice": 395, "vatIncluded": false }
  }
}
```

- Required: `customerId` and `addresses` (1 to 100). An address is either a full address or `{ postalCode, houseNumber, addition? }`, which is looked up in the BAG.
- Optional: `type` (default `individual`; also `complex`, `permit_application`, `energy_label`, `consultation`), `source` (default `direct`), `remarks`, `buildingType`, `advisorId`, `deadline`.
- `price`: leave at 0.
- `agreedPrice` (`{ unitPrice, vatIncluded, description? }`): only when the user named a price. `unitPrice` is per address, excluding VAT unless `vatIncluded` is true. A matched product keeps its product and gets this price.
- `products`: only when the user named what to order, as product names or article numbers from the organisation's catalogue (for example `["plattegrond"]`, `["NEN 2580 meting"]`). Every address then gets exactly these products and no energy label unless one is named. Without `products`, EPAdossier picks the energy label per address itself.
- Leave out `customerName`, `customerEmail` and `customerPhone`: they come from the relation.
- Leave out `appointmentDate`, `appointmentTime`, `appointmentAdvisorId` and any address's `dossierVisit`: planning is done in EPAdossier.
- Performed as `project.create`.

## project.add_addresses_with_products

`projectId`, `addresses` as above, optional `agreedPrice` and `products`. Performed as `project.add_addresses`.

## dossier.create_from_project

- Required: `projectId`, `name` (1 to 200 characters) and `selectedAddresses` (1 to 500 address ids from `getEPAdossierReferenceData` with `kind: "project_addresses"`).
- Optional: `dossierType` (`individual` or `complex`), `addressAssignments` (`{ addressId, visitingAdvisorId, registrationAdvisorId }`; advisors from `kind: "qualified_advisors"`), `permitOnly` (a permit calculation without an energy label).
- Performed as `dossier.create`.

## quotation.create

- Required: `customerId` and `items` (1 to 200). An item has `description`, `quantity`, `unitPrice`, `vatRate` (percentage, for example 21), optional `vatIncluded` and `productId`.
- Optional: `type` (`quotation`, the default, or `order_confirmation`), `projectId`, `dossierId`, `discountPercentage`, `notes`, `quotationDate` (default today), `validUntil` (default 14 days later).
- Performed as `quotation.create`. Creating does not send it; the user sends it from EPAdossier.

## invoice.create

- The same fields as a quotation (`customerId`, `items`, `projectId`, `dossierId`, `discountPercentage`, `notes`), plus optional `quotationId`, `orderConfirmationId`, `invoiceDate` (default today), `dueDate` and `internalNotes`.
- Performed as `invoice.create`. Creating does not send it.

## quotation.convert

- `quotationId` and `target`. Only `target: "invoice"` can be performed here, as `quotation.convert_to_invoice`. Turning a quotation into an order confirmation is done in EPAdossier.

## Not performed here

`dossier.validate_and_register` can be prepared to see whether a dossier is ready, but completing and registering it is done in EPAdossier itself. For a completeness check, the check-dossier skill is the better route.

## What a preparation returns

`workflowId`, `status` (`ready`, `needs_input` or `blocked`), `label`, `summary`, `steps`, `decisions`, `warnings` (each with `severity` `warning` or `blocking` and a `message`), `output`, and when it can be performed: `continuation` (with `actionId`) and `continuationId`. Labels and messages come in English and Dutch (`{ en, nl }`); show the one in the user's language.
