---
id: sample-request-reply
type: email
title: Reply to a sample request
use_case: Tell a buyer that the sample they asked for is on its way, and tie it to your quotation.
step: 3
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
search: [sample request email, sample follow up email]
subject: "Sample for your {{rfq_no}}: {{goods_short}}"
placeholders:
  - {name: buyer_contact, label: Who you write to}
  - {name: rfq_no, label: The buyer's request number}
  - {name: goods_short, label: Goods in two or three words}
  - {name: sample_size, label: Sample size}
  - {name: courier, label: Courier}
  - {name: tracking_no, label: Tracking number}
  - {name: quotation_no, label: Your quotation number}
  - {name: goods, label: Goods as on the quotation}
  - {name: quantity, label: Quantity with unit}
  - {name: unit_price, label: Price per unit with currency}
  - {name: incoterm, label: Incoterm}
  - {name: named_place, label: The place named with the Incoterm}
  - {name: valid_until, label: Date the price stops being valid}
  - {name: sender_name, label: Your name}
  - {name: sender_role, label: Your role}
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
---
Dear {{buyer_contact}},

Thank you for asking for a sample. We sent {{sample_size}} of the same lot today by {{courier}}, tracking {{tracking_no}}.

It is the product in our quotation {{quotation_no}}: {{goods}}, for {{quantity}} at {{unit_price}} {{incoterm}} {{named_place}}.

Please tell us what you think of it. The quotation stays valid until {{valid_until}}.

Best regards,
{{sender_name}}
{{sender_role}}, {{seller_company}}, {{seller_city}}
