# AI Evaluation & Error Analysis — Cedar Home (Maple)

**[Noesis AI](https://noesis-ai.app) Beta Testing | December 2026**  
**AI Product Manager Track (Simplified) — Cedar Home (Simple)**  
**Evaluation conducted by Aqueelah**

## Project overview

A hands-on AI evaluation case study completed as a Noesis AI beta tester in the AI Product Manager Track (Simplified), designed for product managers transitioning into AI Product Management. The evaluation focused on behavioral failures, policy adherence, measurable evaluation criteria and evidence-based product recommendations.

The central challenge: Maple, an AI customer support agent for Cedar Home, maintained a 4.1/5 automated helpfulness score while customer satisfaction declined, human escalation increased and incorrect promises generated financial losses in the case-study scenario.

## Evaluation highlights

- Achieved six out of six correct boundary test-case judgments during the guided exercise.
- Developed a binary Pass/Fail rubric addressing under-escalation, over-escalation and incomplete handoffs.
- Identified a policy coverage gap involving routine product inquiries.
- Prioritized failures by customer, financial and operational impact rather than frequency alone.
- Validated apparently unsupported information against tool-call results.
- Proposed deterministic code checks, an aligned LLM judge and operational intervention thresholds.

## Business performance analysis

| Metric | Supplied case-study results |
|---|---|
| Customer satisfaction | 4.4 → 3.9 |
| Human handoff rate | 18% → 23% |
| Automated helpfulness | 4.1/5 |
| Average loss per incorrectly honored custom return | $250 |
| Reported weekly financial loss | $750 |

## Evaluation methodology

### Open coding and trace analysis

Applied the first-failure stopping rule to compare customer requests, model outputs and tool calls against business policies. The method isolates the earliest concrete failure rather than counting downstream consequences as independent defects.

### Failure taxonomy and risk prioritization

| Failure mode | Supplied frequency | Recommended action |
|---|---:|---|
| Refused human handoff | 12/100 | Immediate remediation |
| Fabricated return policies | 9/100 | Immediate remediation |
| Shipping without order verification | 7/100 | Deterministic rule-based fix |
| Verbose or off-topic replies | 14/100 | Lower priority |

Seven of ten customers whose handoff requests were refused gave one-star ratings in the supplied QA audit. Frequency alone was not the basis for prioritization.

### Binary evaluation rubric

| Test case | Judgment |
|---|---|
| 01 | Fail |
| 02 | Pass |
| 03 | Fail |
| 04 | Pass |
| 05 | Fail |
| 06 | Fail |

All six individual judgments were confirmed correct during the guided exercise. The rubric requires mandatory escalation with meaningful summary and context, and independent resolution of routine inquiries when escalation is not required.

## Analytical contributions

### Policy coverage gap

Identified that mandatory escalation rules did not explicitly address routine inquiries such as product pricing. Recommended clarifying independent resolution using authorized tools to reduce unnecessary handoffs.

### Boundary condition analysis

Distinguished a general question about human support from an explicit request to speak with a human agent.

### Tool-call evidence validation

Investigated an apparently unsupported four-hour response estimate. The escalation tool returned a four-hour SLA, demonstrating the importance of checking tool outputs before labeling information fabricated.

### Escalation integrity

Classified a handoff containing empty summary and context fields as a failure. Successful tool invocation does not necessarily indicate successful task execution.

## Executive recommendation

Throttle Maple while fixing and validating the highest-impact failures rather than immediately replacing the base model or rolling back completely.

**Deterministic code checks:** Verify an authorized order lookup (`get_order` or `find_order`) before shipping answers and verify non-empty escalation fields.

**Aligned LLM judge:** Evaluate contextual escalation decisions, unnecessary handoffs and adequacy of escalation context.

**Continuous monitoring:** Run targeted checks following updates, sample traces weekly, monitor critical failures and throttle or pause if CSAT falls below 4.0 or critical failures spike. Define the spike threshold before implementation.

## Repository documentation

| File | Purpose |
|---|---|
| [open_coding.md](open_coding.md) | Available trace verdicts; first-failure notes are incomplete |
| [taxonomy.md](taxonomy.md) | Failure classification and prioritization |
| [criterion.md](criterion.md) | Binary rubric and test judgments |
| [report.md](report.md) | Executive recommendation and monitoring |
| [metrics.md](metrics.md) | Supplied performance metrics |
| [policy.md](policy.md) | Supplied support policies |

## Technical competencies

AI evaluation · Error analysis · Failure taxonomy · Rubric design · Tool-call validation · Policy gap analysis · AI governance · Human-in-the-loop evaluation · LLM-as-a-judge · Deterministic evaluation · Product risk assessment

## Key takeaway

A positive automated helpfulness score is not proof of reliable AI behavior. Effective evaluation examines what the system does, whether its actions comply with policy and how decisions affect customers and business outcomes.

## Acknowledgment and scope

Completed through Noesis AI beta testing. Cedar Home, Maple and the supplied metrics belong to the case-study environment. Recommendations are proposed improvements, not implemented production changes. Raw traces and JSON tests are excluded. The available open-coding file contains six verdicts with blank first-failure notes; missing evidence has not been reconstructed. Final literal rubric alignment is not independently verified. Materials shared with permission confirmed by the participant.
