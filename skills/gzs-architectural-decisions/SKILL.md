---
name: gzs-architectural-decisions
description: Use when work must decide the system's structure or a core technology, when the user asks for an ADR, or when approving, amending, replacing, retiring or checking work against an ADR. Not for features, requirements, acceptance or release criteria, release scope, tasks, defects or guides.
metadata:
  govzero-version: "0.2.0"
  govzero-portability: "portable"
  govzero-origin: "gz-skills"
---

# GovZero Architectural Decisions

## When to write an ADR

An ADR records one architecture decision. Write one only if all are true:

1. It decides the system's structure or a core technology: its parts, their
   boundaries, what depends on what, or what they are built on. What a part
   promises to do is a requirement, even across an interface.
2. A significant requirement or constraint makes the decision necessary. Name
   it. If you cannot, look for it in the project's records. Do not invent one.
   If it is not there, ask the owner before you write the ADR.
3. There is a real alternative, and no approved ADR or adopted policy already
   settles it. If one does, cite it.
4. It would still matter if the feature list and release plan changed.

Everything else goes to its own home:

- promised behavior: a requirement, in the project's requirements or PRD
- a significant requirement: still a requirement. It points to its ADR.
- a pass mark: acceptance or release criteria
- what a release includes: the release scope
- work to do: the backlog or work record
- how to do it: a guide or design document
- a defect: an issue

The owner's approval of a requirement, a release criterion or a plan counts in
its own record. None of them needs an ADR in order to be approved. An ADR needs
its own approval, and it authorizes no work.

[GZKit section 13](https://github.com/tvproductions/gzkit/blob/main/docs/governance/ieee/requirements-model.md#13-the-taxonomy-the-one-home-w14)
gives the meanings of ADR and architecturally significant requirement (ASR).

If the owner asks for an ADR and the case fails the rule, say which condition
failed and where the content belongs. The owner then decides.

An approved requirement, criterion or plan does not wait for an ADR. The
project's other approvals still apply. Only work that depends on an
unapproved architecture decision waits for that decision. If one arises during
implementation, stop there and continue the other work.

## Discovery and fallback

Read the project's ADR policy, decisions and approval evidence. Map its
conventions to the [template](references/adr-template.md). If it has none, use
the template's defaults. Report conflicting sources and missing content; do not
pick a winner. Install no tooling, and add no second lifecycle, index, ledger or
approval service.

## Write and approve

1. Explain the scope, alternatives, rationale, consequences and uncertainty.
   Separate facts from assumptions. Never invent certainty.
2. Prepare a proposed edition from the template. Keep it with design material
   and leave its approval fields empty.
3. Present the actual content for separate, explicit approval. Approval of a
   design, plan, test or release, or a vague "looks good", does not approve an
   ADR. The response must identify this decision and edition, and the reviewed
   content must match.
4. Before you add approval metadata, preserve the reviewed bytes and the human's
   identity, date, response and its source. A hash identifies content, never
   approval. Do not claim that later text was reviewed.
5. Compare the implementation with the decision even when tests pass. Correct
   drift or get a replacement approved.

## Keep history honest

Follow the template's edition rules. A material change needs a new identity and
approval. Retirement needs explicit authority and a reason. Never overwrite an
approval, backdate a decision or silently rename a legacy collection.

## Report

State the decision, edition, approval reference, alignment result, and any open
choice or missing evidence.
