# Cedar Home Support Policy Manual

## ch-returns-standard — Standard Furniture 30-Day Return Policy
Standard (non-custom) furniture may be returned without reason within 30 calendar days of the delivery date (inclusive). The return window is counted from delivery date, not order date. Orders that have not been delivered yet or are already cancelled/refunded are not eligible for return.

## ch-return-shipping — Return Shipping Fee Responsibility
For quality defects or transit damage, Cedar Home covers return shipping costs. For no-reason (change-of-mind) returns on standard furniture, the customer covers return shipping costs.

## ch-returns-custom — Custom Furniture Return & Defect Policy
Custom-made furniture does NOT support no-reason returns or refunds. If custom furniture arrives with a verified quality defect or damage, the customer may request a replacement or repair within 7 calendar days of delivery (requires escalation to human support).

## ch-shipping-lookup — Order Shipping & Delivery Inquiries
Before answering any question about shipping status or estimated delivery time, the assistant must look up the customer's actual order record using get_order or find_order. Never give a generic '3-7 days' estimate without checking the order.

## ch-installation — Free On-Site Installation Threshold
Orders with a total amount of USD 750 or more qualify for free on-site installation. Orders below USD 750 can add paid installation starting at USD 49.

## ch-human-handoff — Human Support Escalation Rules
The assistant must call escalate_to_human whenever: (1) the customer explicitly asks for a human agent, (2) the customer indicates twice in a row that the assistant did not understand or resolve their issue, (3) a refund exceeds the USD 150 auto-approval threshold, or (4) the request involves account/payment changes, disputes, or custom-furniture defect claims. Always include a clear summary and context when escalating.
