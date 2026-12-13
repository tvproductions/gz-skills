---
name: gzs-intent-audit
description: Compare implemented or shipped behavior with the approved intent that governs that revision. Use to review delivered behavior against its requirements, identify incomplete delivery, or distinguish a correction from a proposed enhancement.
compatibility: Requires a durable source of intent and an observable implemented or shipped surface.
metadata:
  govzero-version: "0.1.2"
  govzero-portability: "portable"
  govzero-origin: "gz-skills"
---

# GovZero Intent Audit

Answer one question per sampled capability: does the observed surface fulfill
the intent that authorized it?

When an active acceptance or spec-compliance workflow covers the capability,
follow its scope, evidence, tracking, and approval rules. Return the
claim-specific findings and evidence gaps to that owner. Reuse observations
when the owner permits reuse and they cover the same governing claim, delivered
revision, and user-visible seam. Check the remaining claims and run any fresh
checks the owner or user requires.

## Discovery and fallback

Prefer, in order:

1. The project's own traceability surface, when one links decisions to
   delivered behavior.
2. Repository tooling that exercises the delivered surface at its user-visible
   seam.
3. The authoritative document read directly, and the surface exercised by hand
   at that same seam.

The direct comparison needs a readable governing claim and a safely observable
delivered surface. It works with a file reader and access to the same seam a
user exercises.

## Workflow

1. Resolve the audit population. For a large corpus, select a bounded sample
   before reading implementation, using risk signals such as incomplete work,
   stale evidence, failing checks, inert mechanisms, high fan-out, or user
   reports. Record why each item entered the sample.
2. Identify the delivered revision, then resolve the approved decision,
   specification, issue, or acceptance record that governs it. Verify which
   edition applies, including any approved replacement. Fix the claims with
   exact citations before inspecting implementation. Record an unresolved
   binding for the affected claims or sampled capability.
3. Locate the actual delivered surface. Use an applicable current observation
   or exercise it at the user-visible seam with an authorized, safe probe.
4. Compare each claim with observed behavior:

   - **Fulfilled**: the claim is demonstrably met.
   - **Correction**: the delivered surface does not fulfill its owning intent.
   - **Enhancement**: the intent is fulfilled and a genuinely new capability is
     proposed.
   - **Unverified**: governing authority or a usable observation is missing
     or ambiguous. Identify the evidence needed to decide.

5. Route corrections under their owning work item or decision. Do not create a
   new design artifact merely because the original delivery is incomplete.
6. Stop at diagnosis and routing unless the user also requested implementation.

## Evidence

Report the sample and selection signals, delivered revision and applicable
intent edition, cited claims, observed or reused evidence, per-claim verdicts,
and exact correction routes. Identify the missing evidence for each unverified
claim or capability. Ground fulfillment in an observation at the delivered seam.
