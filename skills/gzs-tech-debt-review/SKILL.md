---
name: gzs-tech-debt-review
description: Survey scoped technical debt using the repository's existing analyzers and render a prioritized, evidence-grounded report without implementing fixes. Use for technical-debt reviews of changed files, a component, a work item, or the whole repository.
compatibility: Uses whichever static analysis, test, documentation, dependency, and repository tools the target project already declares.
metadata:
  govzero-version: "0.1.2"
  govzero-portability: "portable"
  govzero-origin: "gz-skills"
---

# GovZero Technical-Debt Review

Survey debt, preserve the evidence, and recommend a concrete fix and route for
each retained finding. Keep repairs with the maintenance owner.

When an active maintenance workflow owns the review, follow its scope, probe,
and evidence rules. Reuse current evidence when the owner permits it and it
covers the requested files and category. Return distinct findings and coverage
gaps to that owner.

## Discovery and fallback

Prefer, in order:

1. The repository's own probe wrappers, which already encode its thresholds.
2. The underlying analyzers the repository configures, invoked directly.
3. Direct reading of the resolved file set, plus repository history for churn
   and staleness signals.

The third rung needs only the source and its history. Report the categories
that direct inspection cannot cover.

## Workflow

1. Resolve a bounded scope from the user's request: changed files, explicit
   paths, a work item, or the whole repository. Save or report the exact file set
   so the audit can be repeated.
2. Discover available canonical probes. Use only evidenced categories, such as
   complexity and size, lint and types, test gaps, dead code, dependency drift,
   documentation drift, stale TODOs, packaging boundaries, portability, or
   generated-surface coherence. Prefer repository wrappers over rebuilding
   their command sequences.
3. Before running a probe, verify its effects and supported scope from the
   project's instructions or the probe itself. Choose an authorized, bounded
   check mode or direct inspection when the default can write files or scan
   beyond the request. Record each selected outcome, including the command,
   exit status, and raw output location, or why the probe could not run
   within scope.
4. Convert probe hits into findings with class, severity, location, verbatim
   evidence, recommended fix shape, and route. Remove verified false positives
   with a recorded reason. Report unavailable coverage separately. Count probe
   failure as debt only when evidence establishes its policy impact or
   maintenance consequence.
5. Grade severity by blast radius and reversibility, not by estimated diff size:

   - Critical: violates a published contract, security boundary, or release gate.
   - High: breaks binding project policy or blocks the next change on the surface.
   - Medium: compounds silently but does not block near-term delivery.
   - Low: local, cosmetic, or safely autotool-fixable drift.

6. Recommend an imperative fix shape, not “review,” “clean up,” or speculative
   new capability. Route through the repository's existing maintenance or issue
   process, but do not create external work items without authorization.
7. Render a severity-sorted summary and cited detail for Critical and High
   findings. End with the smallest useful next action.

## Evidence

Report the scope, probe outcomes, coverage gaps, severity counts, highest-risk
findings, report path when written, and recommended routes. For a durable report,
link to retrievable raw evidence in an authorized location. When raw output
cannot be retained, include the material excerpts in the report and state
what raw evidence remains accessible. For a response-only review, include
the material evidence and probe outcomes in the response.
