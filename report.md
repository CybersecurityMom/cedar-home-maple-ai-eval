# Friday Product Review — Maple Recommendation

Lead with the decision, back it with numbers, and state the fix, evaluation method, and ongoing monitoring plan.

## 1. Decision (Keep Full Rollout / Throttle / Roll Back)
We recommend throttling Maple (reducing traffic from 60%) until we fix and verify the top two failures, do not swap the base model tonight.

## 2. Key Findings & Priorities
- Why 4.1 auto-score misled us (ignores store rules & 5-star traps)
- Priority 1 (Refused human handoff - 12/100, 7/10 gave 1 star)
- Priority 2 (Fake return rules - 9/100, -$250 loss each)
- Quick rule fix (Shipping lookup 7/100) & Tolerable for now (Verbose 14/100), plus updating policy.md so Maple doesn't escalate routine questions

## 3. Fix & Evaluation Plan (Code Check vs. Aligned LLM Judge)
- Code check: Checks exact rules automatically (did Maple call get_order or find_order for shipping? Are summary and context non-empty?).
- Aligned LLM judge: Runs our Pass/Fail rubric on judgement calls (missed 2x misunderstandings or over escalating routine questions).

## 4. Ongoing Monitoring & Kill Switch
- Monitoring: Run these Pass/Fail checks on every update + spot-check real traces weekly (drop the generic 4.1 score).
- Kill switch: Automatically throttle or pause Maple if CSAT drops below 4.0 or custom-return/handoff failures spike.
