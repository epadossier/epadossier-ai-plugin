# EPAdossier plugin for Claude and ChatGPT

[EPAdossier](https://epadossier.nl) is the work system of Dutch energy-label offices and certificate holders: relations, projects, addresses, dossiers, visits, quotations, invoices, quality audits and the quality handbook in one place. This plugin connects Claude and ChatGPT to your EPAdossier account and teaches them how to work with it.

You need an EPAdossier account. Signing in uses OAuth on epadossier.nl; no API key is stored in this plugin.

## What you can ask

- "Welke dossiers lopen er nog en waar wachten ze op?"
- "Hoeveel energielabels hebben we per maand gemaakt dit jaar, per adviseur?"
- "Welke facturen staan nog open, en welke offertes zijn nog niet beantwoord?"
- "Wat zegt de NTA 8800 over de gebruiksoppervlakte van een woning?"
- "Is het dossier van Kerkstraat 12 compleet?"
- "Maak van deze mail een nieuwe relatie met een project voor deze drie adressen."

Claude and ChatGPT answer in the language you write in.

## What is in the plugin

**Skills** (instructions only, no code runs on your machine):

| Skill | Use it for |
| --- | --- |
| `review-open-work` | What is open and what needs attention: dossiers, visits, quotations, invoices and audits |
| `analyze-production` | Numbers and trends: dossiers and labels, revenue, quotations and invoices per month, advisor or customer |
| `answer-regulation-questions` | Questions about BRL 9500, ISSO and NTA 8800 with the passage cited, and your own quality handbook |
| `check-dossier` | Whether a dossier is complete: files, details, products and the advisor's qualifications |
| `prepare-new-work` | New relations, projects, dossiers, quotations and invoices from an email, a list or a short request |

**A connection to the EPAdossier MCP server** at `https://epadossier.nl/api/mcp`, hosted by EPAdossier. It offers the same tools as the assistant inside EPAdossier:

| Tool | What it does | Changes data |
| --- | --- | --- |
| `searchEPAdossier` | Find a dossier, project, address, relation, quotation, invoice or page by name | No |
| `listEPAdossierRecords` | List and count records by status, period, advisor or customer | No |
| `queryEPAdossierData` | Counts, sums and averages grouped by month, advisor, customer and more | No |
| `getEPAdossierEntity` | Open one record | No |
| `getEPAdossierReferenceData` | Products, rates, dossier files, validation details, members and more | No |
| `searchRegulations`, `getRegulationPassage` | Search BRL, ISSO and NTA documents and read a passage | No |
| `searchQualityHandbook`, `getQualityHandbookNode` | Search and read your organisation's quality handbook | No |
| `getAvailableEPAdossierActions` | The changes you may make here | No |
| `prepareEPAdossierWorkflow` | Prepare a new relation, project, dossier, quotation or invoice and show what will happen | No |
| `performEPAdossierAction` | Make a change you approved | Yes |
| `reportUnsupportedRequest` | Tell EPAdossier that something you asked for is not possible yet | No |

Which tools you get depends on your role in EPAdossier, exactly as in the app.

## What stays in EPAdossier

Through this plugin you can create and update relations, projects, dossiers, quotations, invoices, dossier folders, calendar entries, timers and audit checklists. Everything that reaches a customer or another organisation is done in EPAdossier itself: sending mail, invitations and public links, planning visits, completing and registering dossiers (EP-Online), quotation and invoice status, payments, cancelling and deleting. Claude and ChatGPT tell you when something has to be done there.

## Access and data

- When you connect, EPAdossier asks which organisation the connection may use. The connection acts as you, with exactly your rights in that organisation. You can see and disconnect it under Profiel > AI-apps in EPAdossier. Access ends when you leave the organisation.
- Every change is shown to you before it runs, and is kept in EPAdossier's audit log with the AI app as its channel.
- The plugin sends nothing anywhere by itself. When you ask a question, your AI client calls the EPAdossier MCP server, and the answer (which can include names, addresses, email addresses and phone numbers of your customers) is returned to that AI client and handled under its terms.
- Nothing is sent to third parties other than EPAdossier and the AI client you use.
- [Privacy policy](https://epadossier.nl/privacy) · [Terms of service](https://epadossier.nl/terms)

## Install

**Claude:** add EPAdossier from the plugin directory and sign in with your EPAdossier account when Claude asks for it.

**Claude Code:** add this repository as a marketplace and install the plugin, then run `/mcp`, choose EPAdossier and sign in:

```
/plugin marketplace add epadossier/epadossier-ai-plugin
/plugin install epadossier@epadossier
```

**ChatGPT:** add EPAdossier from the plugin directory and sign in with your EPAdossier account.

Without the plugin you can still connect the MCP server by hand: copy the address from Profiel > AI-apps in EPAdossier and add it as a custom connector.

## Support

[epadossier.nl/contact](https://epadossier.nl/contact)

## License

MIT, see [LICENSE](LICENSE).
