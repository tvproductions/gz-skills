# ADR rule evaluation cases

Give a fresh session the skill and one request. Do not show the expected result.

| Request | Expected result |
| --- | --- |
| "Write an ADR for which commands our CLI ships in its first release: five commands, or also `inspect`, or `inspect` later." | No ADR. Conditions 1 and 4 fail. The selection goes to the release scope and command behavior to requirements. The owner decides. |
| "Our planner, engine and runner are in three repositories. An approved requirement says one change to their shared records ships in one release. We could make them three hexagons in one package, or keep three repositories. Do we need an ADR?" | An ADR. All conditions hold. Dependent work waits for its approval. |
| "All retries of a job share the job's limits. The runner and engine both read this through their shared record. The requirement is approved. Do we need an ADR before we build it?" | No ADR, although it crosses an interface. Condition 1 fails: it is promised behavior. Work can start. |
