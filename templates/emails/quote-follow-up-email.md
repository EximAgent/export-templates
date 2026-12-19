---
id: quote-follow-up-email
type: email
title: Quote follow-up email
use_case: Follow up on a quotation before its price stops being valid.
step: 2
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
search: [quote follow up email, follow up email after quotation, how to follow up on a quote]
subject: "Re: Quotation {{quotation_no}}, valid until {{valid_until}}"
placeholders:
  - {name: buyer_contact, label: Who you write to}
  - {name: quotation_no, label: Your quotation number}
  - {name: quantity, label: Quantity with unit}
  - {name: goods_short, label: Goods in two or three words}
  - {name: unit_price, label: Price per unit with currency}
  - {name: incoterm, label: Incoterm}
  - {name: named_place, label: The place named with the Incoterm}
  - {name: valid_until, label: Date the price stops being valid}
  - {name: shipment, label: Shipment month or date}
  - {name: sender_name, label: Your name}
  - {name: sender_role, label: Your role}
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
---
Dear {{buyer_contact}},

I am following up on our quotation {{quotation_no}} for {{quantity}} of {{goods_short}}, {{unit_price}} {{incoterm}} {{named_place}}.

The price holds until {{valid_until}}, and we can still ship in {{shipment}}. Is there anything you would like changed: quantity, quality or payment terms?

I attach the quotation again for your file.

Best regards,
{{sender_name}}
{{sender_role}}, {{seller_company}}, {{seller_city}}
