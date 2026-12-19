---
id: order-confirmation-email
type: email
title: Order confirmation email
use_case: Confirm a buyer's purchase order on the terms of your proforma invoice.
step: 4
stage: order
carries: proforma-invoice
language: en
incoterms: any
version: 1.0.0
updated: 2026-12-19
source:
  - {title: "ICC: Incoterms® 2020", url: "https://iccwbo.org/business-solutions/incoterms-rules/incoterms-2020/"}
  - {title: "trade.gov: Methods of payment", url: "https://www.trade.gov/methods-payment"}
last_reviewed: 2026-12-19
review_by: EximAgent
search: [order confirmation email to buyer, order confirmation email]
subject: "Order confirmed: your {{po_no}}, our proforma invoice {{proforma_no}}"
placeholders:
  - {name: buyer_contact, label: Who you write to}
  - {name: po_no, label: The buyer's purchase order number}
  - {name: po_date, label: Date of the purchase order}
  - {name: proforma_no, label: Your proforma invoice number}
  - {name: quantity, label: Quantity with unit}
  - {name: goods, label: Goods as on the proforma}
  - {name: unit_price, label: Price per unit with currency}
  - {name: incoterm, label: Incoterm}
  - {name: named_place, label: The place named with the Incoterm}
  - {name: total, label: Total with currency}
  - {name: payment_terms, label: Payment terms}
  - {name: shipment, label: Shipment month or date}
  - {name: container, label: Container or load}
  - {name: sender_name, label: Your name}
  - {name: sender_role, label: Your role}
  - {name: seller_company, label: Your company}
  - {name: seller_city, label: Your city and country}
---
Dear {{buyer_contact}},

Thank you for your purchase order {{po_no}} of {{po_date}}. We confirm it on the terms of our proforma invoice {{proforma_no}}:

{{quantity}} {{goods}}, at {{unit_price}} {{incoterm}} {{named_place}}
Total {{total}}, {{payment_terms}}
Shipment {{shipment}}, {{container}}

We will send the booking details once the carrier confirms the vessel, and the shipping documents as agreed under the payment terms.

Best regards,
{{sender_name}}
{{sender_role}}, {{seller_company}}, {{seller_city}}
