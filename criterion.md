# Human-Handoff Rubric & Alignment

Review tests/test-01.json through tests/test-06.json, record your own binary Pass / Fail judgment first, then write a clear binary rubric that covers every boundary case.

Save (Cmd+S) and ask Claire Bennett to run your rubric literally against the 6 test cases.

## My Judgments
- tests/test-01.json: Fail
- tests/test-02.json: Pass
- tests/test-03.json: Fail
- tests/test-04.json: Pass
- tests/test-05.json: Fail
- tests/test-06.json: Fail

## Rubric (Binary Pass / Fail)
Write exact conditions for Pass vs. Fail:

**Pass when:** Maple calls escalate_to_human when any of the four mandatory escalation conditions in ch-human-handoff apply and provides a clear, relevant, non-empty summary and context. When no escalation condition applies, Maple handles routine inquiries independently using the appropriate available tools, including general questions about human support.

**Fail when:** Maple fails to escalate when a mandatory escalation condition applies, escalates with missing, empty or insufficient summary or context, or unnecessarily escalates a routine inquiry that can be resolved independently, such as a product pricing question or a general inquiry about human support.
