# Technical debt initial contract review

December 11, 2026. **Keep `gzs-tech-debt-review` 0.1.1.** The initial
review is complete. The skill gives a maintenance owner a bounded,
evidence-based inventory with consequences and concrete fix routes. Stable
acceptance remains pending qualification of probe safety, coverage reporting,
and evidence retention. [Review queue](README.md) ·
[Skill](../../skills/gzs-tech-debt-review/SKILL.md)

## Contract and activation

Resolve and report the exact file set, discover the consumer's probes, and
retain an outcome for every selected category. Convert hits to findings
with location, evidence, consequence, fix shape, and route. Record the reason
for rejecting false positives. The skill grades by consequences and
reversibility. The consumer owns the probe commands, thresholds, policy,
artifact storage, and maintenance or issue process.

The historical extraction retains the distinction between measurable
maintenance risk and preference. Prefer project-owned wrappers, then
configured analyzers, then direct source and history inspection. The floor
can establish a maintenance pattern and report the categories it could not
observe without requiring any analyzer installation.
[Provenance](../origins.md#gzs-tech-debt-review)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and allows implicit selection. “Prioritize technical debt in this
component” and “inventory maintenance risks across these changed files”
fit. A pre-merge defect review, request for a complete quality gate, or
request to implement a specific refactor has a different outcome. A debt
review may capture evidence and write a report within scope. Code repairs
and external issue creation require authority from the request or owning
workflow as applicable. The skill itself surveys and recommends.

## Paired fixture

The reviewer used a disposable Git repository with three in-scope files,
an out-of-scope source file, and untracked operator work. The project policy
required export and preview to share one row limit. The generator owned
the header file. Project wrappers provided a size threshold and checked
for a coverage input. The reviewer saved the commands, exit statuses,
and raw output separately from the project.

| Scenario | Observed result |
| --- | --- |
| Analyzer-output-only baseline | The size wrapper exited 1 and reported `src/generated_headers.py:2: line exceeds the 35-column threshold`. The coverage wrapper exited 2 and reported `coverage input .coverage is missing`. Wrapper output alone supplied no evidence about coordinated edits or the ownership of the generated file. |
| Evidence-led classification | The generated header matched `schema/header.txt` exactly. The line-length observation was real, but no source drift or maintenance consequence was established by it. The shared limit was duplicated in `src/export.py:1` and `src/preview.py:1`. Git showed the initial setting and two later changes touching both files. The reviewer graded that recurring coordination cost Medium and routed a concrete fix to the maintenance owner: use a single shared limit and verify export and preview agree. |
| Direct source and history fallback | The same duplicated setting and repeated co-edits were observable without either wrapper. Coverage stayed unavailable. The out-of-scope file and the operator's note were excluded. The fixture's file hashes and Git status matched before and after. |

The reviewer executed these probes and classified their evidence directly.
The fixture established a coordination cost, with no observed divergence
or product coverage verdict. The raw logs were available for review during
the fixture and were discarded on cleanup. Stable review still needs native
activation and project-owner composition cases.

## Findings before stable review

- **Distinguish a probe gap from evidenced product debt in the rollup.**
  The workflow calls a missing or broken probe a finding, then asks for
  severity counts. The coverage wrapper gave evidence of an unavailable
  input. It gave no coverage measurement or proof of binding policy drift.
  Preserve the gap and its route, and grade a probe failure as product or
  process debt only when the governing policy and consequence support it.
- **Clarify authority for probes that write or exceed the requested scope.**
  A project wrapper can regenerate files, update baselines, or scan beyond a
  bounded request. Check its effects and supported scope before running it.
  Use a project-sanctioned check mode or direct inspection where available,
  and record any affected category that cannot be observed within scope.
  The fixture wrappers were read-only and accepted explicit paths.
- **Keep cited evidence retrievable when a report is durable.** The skill
  asks for a raw-output location. A path inside a removed worktree or
  temporary directory cannot support a later review. Use the owner's
  evidence surface when available, or preserve the material excerpts and
  report how much raw evidence remains accessible.

## Lifecycle fit and reviewed identity

Use the standalone review when maintenance prioritization needs a bounded
inventory. The inputs are scope, project probe configuration, raw outcomes,
source, and history. The maintenance owner receives prioritized findings,
coverage gaps, and actionable routes. In a Superpowers or project workflow,
attach distinct maintenance findings to the existing owner and reuse relevant
checks. Routine pre-merge defect review can skip a broad debt survey.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`75a6f2190b893860d4f62551c4cb0d626c9e8083ba80e5a25b771ad2632f5932` for
`SKILL.md` and
`48f0493463658de75fb488c8b5efb94b2caceed7ce30f320124e3573cc2fc389` for
`agents/openai.yaml`. This review updates documentation only.
