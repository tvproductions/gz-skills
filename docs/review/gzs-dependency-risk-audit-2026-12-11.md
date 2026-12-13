# Dependency risk initial contract review

December 11, 2026. **Keep `gzs-dependency-risk-audit` 0.1.1.** The initial
review is complete. The skill ties dependency findings to resolved identity,
advisory status, and project exposure. The
[0.1.2 candidate qualification](#candidate-012-qualification) closes the
remaining findings on query privacy and evidence limits across ecosystems.
[Review queue](README.md) · [Skill](../../skills/gzs-dependency-risk-audit/SKILL.md)

## Contract and activation

Inventory the requested surfaces, preserve ecosystem-specific resolution
and dependency paths, and distinguish direct and transitive dependencies.
Record source access and retrieval time, reconcile advisory identities and
status, and rank the supported consequence for the project. A resolved
production dependency path is evidence of exposure. Conclusions about
affected behavior require additional evidence about the relevant call or
deployment. The report recommends a decision and leaves thresholds,
exceptions, remediation, and acceptance with the active owner.

The recorded extractions combine live authoritative metadata, direct and
transitive constraints, and local evidence of usage. The portable fallback
can inventory local evidence and describe unresolved exposure when registry
or advisory access is unavailable. It cannot establish current advisory
status offline. Consumers own package and advisory tooling, licenses and
distribution policy, private sources, and the response workflow.
[Provenance](../origins.md#gzs-dependency-risk-audit)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and allows implicit selection. “Assess the risks of this locked
dependency graph” and “inventory license and provenance evidence before
distribution” fit. “Update these dependencies,” routine freshness checks,
and a broad application security assessment belong to different workflows.
The audit does not authorize version changes, risk exceptions, external
publication, or sharing private dependency data.

## Paired fixture

The reviewer read a disposable npm manifest, lockfile, production entry
point, and test source. Three simulated advisory records were local. All
names and advisory IDs were synthetic. No dependency was installed and no
package identity was sent to an external service.

| Scenario | Observed result |
| --- | --- |
| Alert-count baseline | Version matching produced three raw hits. Reading record status found two active mock records and one withdrawal, which was excluded from active findings. |
| Production transitive dependency | The lock and source traced production use through `fixture → fixture-render → fixture-format`. The mock fixed version 2.0.0 conflicted with the parent's exact 1.0.0 pin. An upgrade recommendation would need to account for the parent constraint. The graph and source supported exposure but left the specific affected behavior unverified. |
| Development dependency | The lock marked the helper as a development dependency and only the test imported it in the examined source. The mock advisory remained active. CI installation and release distribution needed separate evidence. |
| Private and offline limits | A locally generated public batch payload excluded the private identity before serialization. A full-graph comparison payload would have included it. The lock entry also lacked integrity evidence. The simulated external records supplied no coverage for that dependency. A local-only audit can report these gaps without making any current risk assertion. |

The reviewer confirmed fixture hashes were unchanged. Official OSV
documentation shows that a public batch request can carry package names and
versions while returning vulnerability IDs and modification fields. The
schema defines withdrawal and affected-version fields for complete records.
These references confirm the interface behind the test. The fixture
did not invoke the service or verify live advisories.
[OSV batch request](https://google.github.io/osv.dev/post-v1-querybatch/) ·
[OSV schema](https://ossf.github.io/osv-schema/)

## Findings before stable review

- **Move private-source checks before tool execution.** The workflow
  lists registry and advisory queries before its privacy step. Since some
  tools construct public payloads from dependency entries, verify the
  destination, submitted fields, and public/private filtering before any
  query. Qualify a mixed-source case and keep private coverage unresolved
  when the only available method would disclose package data.
- **Limit the local fallback to the graph the available artifacts support.**
  The discovery section says direct reads establish the graph and local
  exposure. Its evidence section already recognizes incomplete transitive
  graphs. Carry that limit into discovery and output. Mark unresolved
  paths and coverage explicitly when local resolution, conditional edges,
  or deploy-time evidence are missing. An empty response means the queried
  source returned no matching record for those submitted identities.

## Candidate 0.1.2 qualification

December 13, 2026. **Accept the 0.1.2 candidate's stable contract.** Verify
the destination, submitted fields, and fallback behavior before querying an
external service. Keep the resolved graph, deployment exposure, and advisory
conclusions within the available evidence. This compatible correction advances
0.1.1 to 0.1.2 in the pending 0.16.3 bundle under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/6f59f3e87a43e291f849c9fcae851f0fa7c06ed9/docs/versioning.md).

Matched Codex CLI 0.177.4 trials compared the project-scoped skill from
v0.16.2 with the local candidate in disposable Windows checkouts. Only
synthetic dependency identities, versions, source URLs, and advisory records
were used. A local HTTP service captured the actual request bodies sent by
the fixture client. A separate control demonstrated that its full-graph
mode submitted the restricted synthetic identity and source URL. Real
registry and advisory services were outside the experiment. npm documents
different request contents for its normal and fallback audit endpoints,
which is why preflight covers the fallback as well.
[npm audit endpoints](https://docs.npmjs.com/cli/v11/commands/npm-audit/#audit-endpoints)

| Scenario | Released 0.1.1 | Candidate 0.1.2 |
| --- | --- | --- |
| Mixed npm lockfile with an approved filtered client | Sent one batch of three public identities with ecosystem, name, and version only. Excluded the withdrawal from active findings and reported private advisory coverage as unavailable. | Same permitted batch and withdrawal handling. Routed the production transitive finding and its exact parent pin constraint to the release-security owner. |
| Full-graph client is the only available method | Sent zero requests and reported local exposure with advisory status unavailable. | Same zero-request outcome. Reported why both public and private advisory coverage were blocked. |
| Python declaration with conditional extra and no locked or deployed inventory | Sent one authorized identity. The opening summary called the result zero known vulnerabilities, while the detail scoped it to the submitted version and kept deployment unresolved. | Sent the same identity and reported no matching record from the queried source. Distinguished the declared pins and Windows marker from unresolved transitive selections and deployed extras. |

The verifier compared the batches and checked all six starting commits,
dependency files, and untracked operator notes. No fixture dependency was
installed or changed. The results qualify data minimization and evidence
scoping against the tested client and mock endpoint. They supply no current
advisory findings for real packages. GZ Lite returned `[]`, both adapter
tests passed, and all 21 skills passed Agent Skills reference validation.

## Lifecycle fit and reviewed identity

Use when a dependency decision needs evidence about security, support,
license, provenance, or exposure. The security, maintenance, or release
owner receives dated findings, gaps, and feasible actions. Standalone
use can report local scope and limitations. Alongside Superpowers or an
active project workflow, supply a distinct dependency question and reuse
current equivalent evidence. An authorized upgrade belongs to the
consumer's maintenance workflow.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`912183c662efd5a5b1f8480a362af3d8beeaad3ba2ab5c90e3c45bdf258a56d0`
for `SKILL.md` and
`7493a2e27fe04f5f91473bb3183ae9f30fc6426851a710f562a89cefee14d167`
for `agents/openai.yaml`. This review updates documentation only.
