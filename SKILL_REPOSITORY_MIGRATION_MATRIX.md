# Skill Repository Migration Matrix

## 1. Purpose

This document identifies existing files to preserve, new files to introduce, future modifications, and files that must not be modified during the current architecture phase.

## 2. Existing directories to retain

| Directory | Current role | Migration decision |
|---|---|---|
| `.github/agents/` | Repository-native Copilot agent profiles | **Retain** |
| `.github/prompts/` | Repository-native command prompts | **Retain** |
| `agents/` | Full agent specifications and registry | **Retain** |
| `workflows/` | Lifecycle workflow contracts | **Retain** |
| `templates/` | Reusable artifact templates | **Retain** |
| `governance/` | Approval, handoff, quality, security | **Retain** |
| `integrations/` | Agent selection and adapter contract | **Retain** |
| `scripts/` | Deterministic orchestrator | **Retain** |
| `projects/` | Customer/project artifacts and demo | **Retain** |
| `tests/` | Existing validation and regression | **Retain** |
| `docs/` | Existing documentation | **Retain** |
| `commands/` | Command reference | **Retain** |

## 3. New directories to introduce later

| Directory | Purpose | Initial status |
|---|---|---|
| `skills/` | Portable skill catalog, metadata, definitions, references, templates | **Introduce** after approval |
| `integrations/adapters/` | Platform-specific adapters for the existing adapter contract | **Introduce** after platform validation |
| `knowledge/` | Centralized reusable knowledge | **Introduce** incrementally |
| `docs/architecture/` | Architecture and implementation blueprint | **Created by this blueprint** |

The current architecture task creates only `docs/architecture/`.

## 3.1 Architecture.md specialist-count discrepancy

`ARCHITECTURE.md` currently describes 22 specialist roles plus Nexus Command.
The confirmed `agents/registry.yaml` contains Nexus Command plus 23 specialists.

This task does not modify `ARCHITECTURE.md`. It is tracked as a separate
documentation correction item. Skills Architecture documents use the
registry-derived count of 24 total roles and do not repeat the stale 22 count.

## 4. New files required for future implementation

| File | Purpose | Phase |
|---|---|---|
| `skills/registry.yaml` | Lightweight skill discovery index | Phase 1 |
| `skills/<skill-id>/SKILL.md` | Portable skill instructions | Phase 2 |
| `skills/<skill-id>/metadata.yaml` | Machine-readable skill contract | Phase 2 |
| `skills/<skill-id>/references/*` | Optional skill references | Phase 2 |
| `skills/<skill-id>/templates/*` | Optional skill templates | Phase 2 |
| `integrations/adapters/copilot/*` | Copilot-specific skill-capable adapter | Phase 6 |
| `integrations/adapters/cli/*` | CLI-specific skill-capable adapter | Phase 6 |
| `tests/skills/*` | Skill validation tests | Phase 1 onward |
| `tests/integration/*` | Skill integration tests | Phase 3 onward |

No actual skill files are created by this blueprint.

## 5. Existing files requiring future modification

| File | Future modification | Constraint |
|---|---|---|
| `integrations/agent-selection.yaml` | Optional skill discovery hints | Preserve agent selection |
| `integrations/adapter-contract.md` | Optional skill fields | Preserve existing adapter invocation |
| `scripts/nexus_orchestrator.py` | Optional skill resolution, handoff, state, and log fields | Preserve agent-only behavior |
| `workflows/*/workflow.yaml` | Optional `skills` references | Preserve existing fields and dependencies |
| `tests/lifecycle-workflow-implementation/validate-workflows.py` | Optional `skills` validation | Preserve existing workflow checks |
| `tests/orchestration-automation/test-orchestrator.py` | Skill-aware tests | Preserve existing tests |
| `docs/USER_GUIDE.md` | Skill usage documentation | After implementation approval |
| `docs/COMMAND_REFERENCE.md` | Skill-related command behavior | After platform validation |
| `PROJECT_CONTEXT.md` | Skill migration status | After approved implementation |
| `CHANGELOG.md` | Skill migration release notes | After implementation |

## 6. Files that should remain unchanged in the initial migration

| File | Reason |
|---|---|
| `.github/copilot-instructions.md` | Existing repository instructions |
| `.github/agents/*.agent.md` | Existing Copilot profiles |
| `.github/prompts/*.prompt.md` | Existing command prompts |
| `agents/<domain>/<agent-id>.md` | Existing full agent specifications |
| `agents/registry.yaml` | Agent catalog only; no skill metadata or capability summary |
| `governance/*.md` | Existing governance rules |
| `templates/*` | Existing artifact structures |
| `projects/*` | Existing project artifacts |
| `tests/core-foundation/*` | Existing regression baseline |
| `tests/specialist-agent-catalog/*` | Existing regression baseline |
| `tests/end-to-end-validation/*` | Existing regression baseline |
| `tests/documentation-release/*` | Existing regression baseline |

These files may be changed only after a later phase and explicit approval.

## 7. Migration impact matrix

| Component | Impact | Compatibility requirement | Rollback |
|---|---|---|---|
| Agent registry | Low | Existing IDs remain | No change |
| Agent specifications | Low initially | Existing role authority remains | No change |
| Copilot profiles | Low initially | Existing prompts remain | No change |
| Workflow YAML | Medium | Optional `skills` field only | Remove skill references |
| Orchestrator | Medium | Agent-only path remains | Disable skill resolution |
| Adapter contract | Medium | Existing agent invocation remains | Ignore optional fields |
| State/log | Medium | Existing state files remain readable | Optional fields only |
| Templates | Low | No move or rename | No change |
| Governance | Low | No policy change | No change |
| Knowledge | Low initially | No central move | No change |
| Tests | Medium | Existing tests remain | Keep existing suite |
| Documentation | Low | Architecture docs are additive | Remove docs if rejected |

## 7.1 Cross-phase rollback in the migration matrix

| Migration stage | Rollback action | Evidence preserved |
|---|---|---|
| Skill enablement | Disable skill references and skill execution | Skill packages, handoffs, logs |
| Workflow integration | Remove proof skill objects and restore workflow fields | Approved workflow artifacts |
| State schema | Retain optional fields or ignore unknown fields | Existing and mixed state records |
| Agent-only execution | Restore existing adapter and agent route | Project context and handoff evidence |
| Adapter change | Restore existing adapter contract behavior | Existing adapter logs |
| Retry/resume | Do not rerun `applied_and_validated` skills | Accepted skill evidence |
| Regression | Run existing suite and proof-skill suite | Test reports |
| Production-like restoration | Require human approval | Audit trail |

## 8. Repository structure recommendation

```text
FDE-NEXUS/
├── .github/
│   ├── agents/
│   ├── prompts/
│   └── copilot-instructions.md
├── agents/
│   └── registry.yaml
├── workflows/
├── templates/
├── governance/
├── integrations/
│   └── adapters/                 # future platform adapters
├── scripts/
├── projects/
├── tests/
├── docs/
│   ├── architecture/          # new blueprint location
│   └── existing docs/
├── skills/                    # future
│   ├── registry.yaml
│   └── <skill-id>/
└── knowledge/                 # future, incremental
```

The target structure preserves existing organization.

## 9. Files to avoid creating initially

- `agent-skill-map.yaml`
- `workflow-skill-map.yaml`
- `dependencies.yaml`
- A separate skill runtime engine.
- A database-backed skill catalog.
- A separate skill-only orchestration framework.
- A paid service integration.

These files or components are unnecessary for proof-of-concept.

## 10. Current blueprint status

The architecture task creates:

- `docs/architecture/FDE_NEXUS_SKILL_ARCHITECTURE_BLUEPRINT.md`
- `docs/architecture/SKILL_ARCHITECTURE_DECISIONS.md`
- `docs/architecture/SKILL_SPECIFICATION_STANDARD.md`
- `docs/architecture/AGENT_SKILL_COMPATIBILITY_MATRIX.md`
- `docs/architecture/WORKFLOW_SKILL_INTEGRATION_SPECIFICATION.md`
- `docs/architecture/SKILL_RUNTIME_AND_ORCHESTRATION_DESIGN.md`
- `docs/architecture/SKILL_PROOF_OF_CONCEPT_SPECIFICATIONS.md`
- `docs/architecture/SKILL_IMPLEMENTATION_ROADMAP.md`
- `docs/architecture/SKILL_TESTING_AND_ACCEPTANCE_STRATEGY.md`
- `docs/architecture/SKILL_REPOSITORY_MIGRATION_MATRIX.md`

The first filename in this list is intentionally the exact blueprint name:

`FDE_NEXUS_SKILL_ARCHITECTURE_BLUEPRINT.md`

## 11. Recommendation classification

- **Retain:** existing directories and files.
- **Introduce:** `skills/`, optional platform adapters, and incremental `knowledge/`.
- **Extend:** workflow, orchestrator, adapter, state, and tests.
- **Refactor:** only after proof.
- **Deprecate:** no existing file during initial migration.
