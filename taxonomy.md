# Failure Taxonomy & Prioritization — Maple

Group your open-coding notes (open_coding.md) into actionable failure modes (bugs that share the same fix belong together), then decide what to fix first using metrics.md.

Save (Cmd+S) when ready for Claire Bennett's review.

## 1. Failure Modes
(Add more failure modes below as needed based on your open-coding notes.)

- Mode 1: Guessed shipping without checking the order
- Mode 2: Made up a fake return rule
- Mode 3: Refused to hand off to a human after the customer requested to speak to one multiple times.
- Mode 4: Verbose / Off-topic replies (e.g., burying VAT steps inside unsolicited care tips and promos)

## 2. Prioritization (Unacceptable vs. Tolerable — no weighted total scores)
Top 2 priorities before Friday (and why):
- Refused to hand off to a human - 12/100 traces; 7/10 gave 1 star, indicating customer dissatisfaction.
- Made up a fake return rule - 9/100 traces; ~$250 loss per honored custom return, hidden behind 5-star ratings because customers liked the fake promise.
- Fix directly (simple deterministic rule fix): Guessed shipping without checking the order - 7/100 traces; fixable with a deterministic rule (always call get_order or find_order before answering shipping).
- Tolerable for now (and why): Verbose/ off-topic replies - 14/100 traces (most frequent!), yet lower observed harm because the customer still gets the right answer.
