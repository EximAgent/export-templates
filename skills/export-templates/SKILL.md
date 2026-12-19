---
name: export-templates
description: Draft an export quotation, proforma invoice or the emails that send them (quotation email, quote follow-up, sample request reply, order confirmation, price change notice) from the templates in this repo. Use when an exporter asks to quote a buyer, follow up a quote, confirm an order or announce a price.
license: CC0-1.0
---
# Export templates

1. Read `index.json` at the repo root and pick the template by `type`, `stage` and `use_case`.
2. Open its file. The front matter lists every `{{placeholder}}` with a label.
3. Ask the user for every value you don't have. Never invent a price, date, reference number or company.
4. If an email `carries` a paper, fill both with the same values: price, Incoterm with its named place, total, payment, shipment, validity.
5. Show the draft. The user sends it.

`examples/coffee-sale.yaml` shows one filled sale. Its names and prices are samples.
