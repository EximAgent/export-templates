---
id: proforma-invoice
type: invoice
title: Proforma invoice
use_case: Set out the agreed deal as an invoice before shipment, for the buyer to order, pay in advance or open a letter of credit.
step: 4
stage: order
language: en
incoterms: any
version: 1.0.0
updated: 2026-12-19
source:
  - {title: "trade.gov: Pro forma invoice", url: "https://www.trade.gov/pro-forma-invoice"}
  - {title: "trade.gov: Common export documents", url: "https://www.trade.gov/common-export-documents"}
  - {title: "ICC: Incoterms® 2020", url: "https://iccwbo.org/business-solutions/incoterms-rules/incoterms-2020/"}
last_reviewed: 2026-12-14
review_by: EximAgent
search: [proforma invoice format, proforma invoice template]
page: https://eximagent.ai/academy/templates/proforma-invoice
files: [https://eximagent.ai/academy/assets/templates/proforma-invoice-template.docx, https://eximagent.ai/academy/assets/templates/proforma-invoice-template.xlsx, https://eximagent.ai/academy/assets/templates/proforma-invoice-template.pdf]
placeholders:
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
  - {name: proforma_no, label: Proforma invoice number}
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
---
# PROFORMA INVOICE

{{seller_company}}, {{seller_city}}

| | |
|---|---|
| Proforma invoice no. | {{proforma_no}} |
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
