---
id: export-quotation
type: quotation
title: Export quotation
use_case: Offer a price to a foreign buyer, with the Incoterm, payment, shipment and the date the price holds.
step: 1
stage: quote
language: en
incoterms: any
version: 1.0.0
updated: 2026-12-19
source:
  - {title: "trade.gov: Pro forma invoice", url: "https://www.trade.gov/pro-forma-invoice"}
  - {title: "ICC: Incoterms® 2020", url: "https://iccwbo.org/business-solutions/incoterms-rules/incoterms-2020/"}
  - {title: "trade.gov: Methods of payment", url: "https://www.trade.gov/methods-payment"}
last_reviewed: 2026-12-14
review_by: EximAgent
search: [quotation format, quote template, quotation template]
page: https://eximagent.ai/academy/templates/export-quotation
files: [https://eximagent.ai/academy/assets/templates/export-quotation-template.docx, https://eximagent.ai/academy/assets/templates/export-quotation-template.xlsx, https://eximagent.ai/academy/assets/templates/export-quotation-template.pdf]
placeholders:
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
  - {name: quotation_no, label: Quotation number}
  - {name: quotation_date, label: Date}
  - {name: rfq_no, label: The buyer's request number}
  - {name: buyer_company, label: Buyer}
  - {name: buyer_city, label: Buyer's city and country}
  - {name: goods, label: Goods}
  - {name: hs_code, label: HS code}
  - {name: quantity, label: Quantity with unit}
  - {name: unit_price, label: Price per unit with currency}
  - {name: total, label: Total with currency}
  - {name: incoterm, label: Incoterm}
  - {name: named_place, label: The place named with the Incoterm}
  - {name: incoterms_version, label: Incoterms edition}
  - {name: payment_terms, label: Payment terms}
  - {name: shipment, label: Shipment month or date}
  - {name: valid_until, label: Date the price stops being valid}
---
# QUOTATION

{{seller_company}}, {{seller_city}}

| | |
|---|---|
| Quotation no. | {{quotation_no}} |
| Date | {{quotation_date}} |
| Your request | {{rfq_no}} |
| To | {{buyer_company}}, {{buyer_city}} |

| Goods | HS code | Quantity | Unit price | Total |
|---|---|---|---|---|
| {{goods}} | {{hs_code}} | {{quantity}} | {{unit_price}} | {{total}} |

| Term | |
|---|---|
| Incoterm | {{incoterm}} {{named_place}}, {{incoterms_version}} |
| Payment | {{payment_terms}} |
| Shipment | {{shipment}} |
| Valid until | {{valid_until}} |
