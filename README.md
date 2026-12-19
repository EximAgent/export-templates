# Export templates

Quotation and export email templates for exporters and the AI agents that work for them. Each template is one Markdown file with YAML front matter, and every email matches the quotation or proforma it carries.

Every template is listed on [eximagent.ai/academy/templates](https://eximagent.ai/academy/templates), and the quotation email, quotation and proforma invoice have their own pages with a filled example. The quotation and proforma invoice pages add Word, Excel and PDF files and a form you fill in online and print.

## What is here

| Path | What it is |
|---|---|
| `index.json` | Every template: id, type, title, use case, stage of the sale, placeholders, path |
| `llms.txt` | The same index as a short Markdown file for language models |
| `templates/quotations/`, `templates/invoices/` | The papers: export quotation, proforma invoice |
| `templates/emails/` | The emails that send the papers: quotation, follow-up, sample reply, order confirmation, price change |
| `examples/coffee-sale.yaml` | One example sale. Every filled example takes its values from it, so the emails and the papers agree. Sample names and prices |
| `schema/template.schema.json` | The front matter fields, as JSON Schema |
| `skills/export-templates/SKILL.md`, `.claude-plugin/marketplace.json` | The same library as an Agent Skill and a Claude Code plugin marketplace |

## For agents

1. Read `index.json`. Pick the template by `type`, `stage` and `use_case`. Ids are stable; a changed template gets a new `version`, never a new id.
2. Open the file at `path`. The front matter lists every `{{placeholder}}` with a plain label.
3. Ask the user for the values you don't have. Never invent a price, a date, a reference number or a company.
4. Fill the `subject` and the body. Where an email `carries` a paper (`carries: export-quotation`), use the same values in both: price, Incoterm with its named place, total, payment, shipment and validity.
5. Show the user the draft. The user sends it.

Placeholders use `{{name}}`, lower case with underscores.

## For people

Copy a template, replace the `{{placeholders}}`, and send it from your own mailbox. Or open the page for it on eximagent.ai and use the copy button there.

## Versions

The library has a version in `index.json` and each template has its own `version` and `updated` date. Changes are listed in `CHANGELOG.md`.

## Suggest a template

Open an issue with the situation, who sends it to whom, and an example you have sent (remove names and prices you can't share). We review each one before it's added.

## Licence

CC0 1.0 Universal, see `LICENSE`. In the words of the CC0 deed: "You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission." A credit line is welcome but not required.

Incoterms® is a trademark of the International Chamber of Commerce. These templates name Incoterms rules; they don't reproduce the rules.
