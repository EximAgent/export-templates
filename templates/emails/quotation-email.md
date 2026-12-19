---
id: quotation-email
type: email
title: Quotation email
use_case: Send your price to a buyer who asked for a quotation, with the quotation attached.
step: 1
stage: quote
carries: export-quotation
language: en
incoterms: any
version: 1.0.0
updated: 2026-12-19
source:
  - {title: "ICC: Incoterms® 2020", url: "https://iccwbo.org/business-solutions/incoterms-rules/incoterms-2020/"}
  - {title: "trade.gov: Methods of payment", url: "https://www.trade.gov/methods-payment"}
last_reviewed: 2026-12-19
review_by: EximAgent
search: [quotation mail, quotation mail format, quotation email]
subject: "Quotation {{quotation_no}} for your {{rfq_no}}: {{goods_short}}, {{incoterm}} {{named_place}}"
placeholders:
  - {name: buyer_contact, label: Who you write to}
  - {name: rfq_no, label: The buyer's request number}
  - {name: rfq_date, label: Date of the buyer's request}
  - {name: quotation_no, label: Your quotation number}
  - {name: goods, label: Goods as on the quotation}
  - {name: goods_short, label: Goods in two or three words}
  - {name: quantity, label: Quantity with unit}
  - {name: packing, label: Packing}
  - {name: unit_price, label: Price per unit with currency}
  - {name: incoterm, label: Incoterm, such as FOB or CIF}
  - {name: named_place, label: The place named with the Incoterm}
  - {name: incoterms_version, label: Incoterms edition}
  - {name: total, label: Total with currency}
  - {name: payment_terms, label: Payment terms}
  - {name: shipment, label: Shipment month or date}
  - {name: container, label: Container or load}
  - {name: valid_until, label: Date the price stops being valid}
  - {name: sender_name, label: Your name}
  - {name: sender_role, label: Your role}
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
---
Dear {{buyer_contact}},

Thank you for your {{rfq_no}} of {{rfq_date}}. Please find our quotation attached.

{{goods}}, {{quantity}} in {{packing}}
Price: {{unit_price}}, {{incoterm}} {{named_place}}, {{incoterms_version}}
Total: {{total}}
Payment: {{payment_terms}}
Shipment: {{shipment}}, {{container}}
Valid until: {{valid_until}}

If the terms suit you, send us your purchase order and we will issue the proforma invoice the same day. We can courier a type sample first if you would like to check the quality.

Best regards,
{{sender_name}}
{{sender_role}}, {{seller_company}}, {{seller_city}}
