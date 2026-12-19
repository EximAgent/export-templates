---
id: price-change-notice
type: email
title: Price change notice
use_case: Tell a buyer about a new price, from which shipment it applies, and that open orders keep their price.
step: 5
stage: after-order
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
search: [price increase letter, price increase email to customers]
subject: "New {{goods_short}} price from {{change_from}}"
placeholders:
  - {name: buyer_contact, label: Who you write to}
  - {name: change_from, label: From which shipments the new price applies}
  - {name: goods, label: Goods}
  - {name: goods_short, label: Goods in two or three words}
  - {name: new_price, label: New price per unit with currency}
  - {name: incoterm, label: Incoterm}
  - {name: named_place, label: The place named with the Incoterm}
  - {name: change_reason, label: The reason, in one line}
  - {name: po_no, label: An open order that keeps its price}
  - {name: unit_price, label: The price that order keeps}
  - {name: new_quotation_no, label: Your new quotation number}
  - {name: quantity, label: Quantity with unit}
  - {name: new_total, label: New total for that quantity}
  - {name: sender_name, label: Your name}
  - {name: sender_role, label: Your role}
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
---
Dear {{buyer_contact}},

From {{change_from}}, our price for {{goods}} will be {{new_price}} {{incoterm}} {{named_place}}, because {{change_reason}}.

Your order {{po_no}} keeps its price of {{unit_price}}. Nothing changes on it.

The new quotation {{new_quotation_no}} is attached. For {{quantity}} it comes to {{new_total}}.

Best regards,
{{sender_name}}
{{sender_role}}, {{seller_company}}, {{seller_city}}
