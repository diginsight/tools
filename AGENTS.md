# Diginsight Tools repository instructions

Identity: `diginsight/tools`. Use this checkout only. Do not stage, commit or push without explicit approval.
Use root `metadata.yml` for classification when present; absent visibility requires public handling, not permission to publish.
Never infer authorization for live systems, publication, credentials or external writes.

## Repository roles

| Role | Local value |
|---|---|
| Source root | `src/` |
| Documentation root | `src/docs/` |
| Work-item root | `src/docs/90. Issues/` |
| Pipelines | `.github/workflows/` |
| Guidance registers | `.copilot/config/guidance/` |
| PE history root | `none` until an owner binds a local history |
| PE review log | `none` |
| PE effectiveness log | `none` |
| Binding root | `none` |
| Documentation configuration | `none` |
| Validation root | `none` |
| Validation catalogue | `none` |
| Published site | `none` authorized by these instructions |

## Guidance and checks

Load every matching instruction. Use the [structure contract](.copilot/context/STRUCTURE-README.md),
[capability map](.copilot/context/00.00-core/10.10-capability-map.md) and
[artifact index](.copilot/context/09.00-artifact-engineering/00.10-context-structure-index.md)
for current commands. Use `authoring-config.yml` for local exclusions. Missing role values
block dependent actions; never import another repository's settings.

From the root, with dependencies already available, check guidance with
`python scripts/pe/guidance_checks.py check-categories`,
`pwsh -NoProfile -File .github/hooks/scripts/pe-check-repo-agnostic.ps1 -Summary -FailOnViolation`
and `python -m unittest discover -s scripts/pe/fixtures/align`. These do not authorize application tests.

For a legacy-only command, read its original file under `.copilot/legacy/` at the former
relative path and use it on request. Resolve old dependencies there first, then in the
current tree. Legacy material is not auto-loaded and cannot override current owner rules.
Previous health and staleness checks remain available on demand in `.github/hooks/scripts/`.

## Local conventions

These conventions are **specific to this repository** and not covered by general instruction/context files:

1. **Language**: Write in English (international audience)
2. **Images**: Store in `images/` subfolder within the article's folder
3. **Series articles**: Include prev/next navigation links in conclusions

### Instruction File Loading (CRITICAL)

ALWAYS — make sure that ALL instruction files whose `applyTo` pattern matches any file relevant to the current task are loaded into the system prompt so that rules from all matching files are applied simultaneously.
