# Skill Specification Standard

## 1. Purpose

This document defines the portable skill package and metadata standard for FDE NEXUS.

The standard supports:

- Portable skill instructions.
- Machine-readable metadata.
- Agent compatibility.
- Workflow references.
- Dependency resolution.
- Platform-specific adapters.
- Validation and evidence.

## 2. Proposed package structure

```text
skills/<skill-id>/
├── SKILL.md
├── metadata.yaml
├── references/
├── templates/
└── scripts/
```

Only `SKILL.md` and `metadata.yaml` are mandatory. `references/`, `templates/`, and `scripts/` are optional.

The proposed directory is not created by this blueprint.

## 3. Naming conventions

- Skill IDs use lowercase kebab-case.
- Skill IDs are stable and must not change between versions.
- Skill names are human-readable.
- Skill versions use semantic versioning.
- Folder name equals `skill_id`.
- Metadata file name is `metadata.yaml`.
- Portable instructions file name is `SKILL.md`.
- Reference paths are repository-relative.
- No absolute paths or environment-specific paths are allowed.

Examples:

- `requirements-traceability`
- `acceptance-criteria-authoring`
- `source-evidence-evaluation`
- `security-threat-model`
- `release-readiness`

## 4. Mandatory metadata fields

| Field | Type | Description |
|---|---|---|
| `schema_version` | integer | Metadata schema version |
| `skill_id` | string | Stable lowercase kebab-case identifier |
| `name` | string | Human-readable name |
| `version` | string | Semantic version |
| `status` | enum | `draft`, `validated`, `active`, `deprecated` |
| `description` | string | Bounded purpose and expected value |
| `category` | string | Discovery, requirements, architecture, engineering, assurance, delivery, success, management |
| `primary_owner_agent` | string | Agent ID with primary professional authority |
| `compatible_agents` | array | Agent IDs that may reuse the skill |
| `inputs` | array | Required input names and types |
| `outputs` | array | Expected output names and types |
| `dependencies` | object | Skill dependencies, runtime prerequisites, and governance requirements |
| `required_controls` | array | Additional mandatory governance controls enforced by the governance layer |
| `execution_constraints` | array | Safety, authority, and platform constraints |
| `validation` | object | Quality and acceptance criteria |

## 5. Optional metadata fields

| Field | Type | Description |
|---|---|---|
| `aliases` | array | Alternative discovery names |
| `knowledge_refs` | array | Reusable knowledge references |
| `templates` | array | Existing template paths |
| `references` | array | Local reference paths |
| `platforms` | array | Actual supported platform IDs, such as `cli` or `copilot` |
| `execution_level` | enum | `portable`, `adapter-required`, `runtime-required` |
| `external_source_policy` | object | Latest-source access, authority, freshness, and citation rules |
| `estimated_context` | string | Expected context footprint |
| `tags` | array | Discovery tags |
| `deprecated_by` | string | Replacement skill ID |
| `changelog` | array | Version history |

### External-source policy

Skills that use external sources must not assume a finalized policy. Before
implementation, FDE NEXUS must resolve permitted source types, authority,
freshness, provenance/citation requirements, access-date recording,
unavailable sources, conflicting evidence, unverified claims, and
regulated/domain-sensitive escalation.

## 6. `SKILL.md` standard

Every `SKILL.md` should contain:

1. Skill identity.
2. Purpose and when to use.
3. When not to use.
4. Required inputs.
5. Expected outputs.
6. Execution procedure.
7. Quality criteria.
8. Approval and escalation.
9. Error and exception handling.
10. Reference/template usage.
11. Example invocation.

`SKILL.md` must remain platform-neutral. It must not contain:

- Copilot-specific tool names.
- CLI-specific command syntax.
- Runtime implementation details.
- Paid service assumptions.
- Secret values.
- Customer-sensitive examples.

`SKILL.md` may include human-readable identity and purpose, but it must not duplicate
machine-readable metadata fields. Metadata is authoritative for skill ID, version,
status, primary owner, compatible agents, dependencies, inputs, outputs, and controls.

## 7. Input and output contract

Inputs and outputs should use stable names and types.

Example:

```yaml
inputs:
  - name: requirements
    type: artifact
    required: true
  - name: source_evidence
    type: artifact
    required: true
  - name: acceptance_context
    type: project_context
    required: false

outputs:
  - name: traceability_matrix
    type: artifact
    required: true
  - name: gaps_and_questions
    type: artifact
    required: true
```

The exact input/output schema should be validated by a future skill validator.

## 8. Dependency rules

Dependencies are separated by type:

```yaml
dependencies:
  skills:
    - skill_id: source-evidence-evaluation
      required: false
  runtime:
    - id: project-context
      required: true
  governance:
    - id: handoff-protocol
      required: true
```

- `skills` contains executable skill package dependencies.
- `runtime` contains runtime prerequisites such as project context or adapter capability.
- `governance` contains policy requirements such as handoff or approval enforcement.

The skill resolver must validate each type differently:

- Skill dependencies resolve through `skills/registry.yaml`.
- Runtime prerequisites are checked by the runtime.
- Governance requirements are checked by the governance layer.

Runtime and governance prerequisites are not executable skill packages.

Circular dependencies are invalid.

### Requirements normalization classification

The existing requirements workflow implements evidence normalization in the
`normalize-evidence` step of `workflows/requirements/workflow.yaml`.
It is a workflow activity and runtime/workflow prerequisite, not a proof-skill
dependency. It must not expand the five-skill proof scope.

If requirements normalization is proposed as a future reusable skill, it requires
separate approval and a complete dependency/compatibility analysis.

### Governance dependencies and required controls

`dependencies.governance` identifies governance mechanisms or policy
prerequisites that must be available for the skill to operate. Examples include
the handoff protocol or an applicable governance policy. These entries are
prerequisites, not executable skills.

`required_controls` identifies specific controls that governance/runtime must
enforce when the skill executes. Examples include required approval,
evidence-validation, security-review, and mandatory-handoff controls.

The governance layer resolves governance prerequisites and enforces required
controls. It may reference a control already identified by a governance
dependency, but it must not create two conflicting enforcement meanings.

Missing governance prerequisites or controls block the skill according to
workflow/skill policy. A skill cannot approve, waive, or override a required
control.

Workflow `approval_gate` declarations remain authoritative for workflow approval.

Approval state may be read-only context for assessment skills such as Release
Readiness. It does not grant the skill approval authority. The skill may assess
readiness and produce an approval request or recommendation, while the workflow
and governance layer remain responsible for the approval decision and production
authorization.

## 9. Versioning and compatibility

- A skill may add optional inputs without a major version change.
- A skill may add outputs without a major version change.
- Changing required inputs or output semantics requires a major version.
- A deprecated skill must identify a replacement.
- Agent-skill compatibility uses the skill's active version.
- Initial workflow references use an exact version pin or omit the pin to resolve the active version.
- Semantic version ranges are not supported in the initial implementation.
- Multiple retained skill versions are introduced only when a genuine need is demonstrated.

## 10. Validation rules

A skill is valid when:

- Metadata parses.
- Required fields are present.
- `skill_id` is unique.
- `SKILL.md` exists.
- Primary owner exists in the agent registry.
- Compatible agents exist.
- Dependencies resolve.
- References and templates resolve.
- Required controls exist and resolve through governance.
- Inputs and outputs are explicit.
- Quality and acceptance criteria are explicit.
- No secret or customer-sensitive data is present.
- No platform-specific instruction is embedded in `SKILL.md`.

## 11. Error and exception handling

The skill contract must define:

- Missing required input.
- Invalid input.
- Missing dependency.
- Reference unavailable.
- External-source unavailable.
- Conflicting evidence.
- Validation failure.
- Approval required.
- Human escalation.

The skill must return an explicit failure or blocked status. It must not silently default to success.

## 12. Complete example: `SKILL.md`

The following is an illustrative example only. It is not a skill file.

```markdown
# Requirements Traceability

## Purpose

Trace approved requirements to discovery evidence, architecture decisions,
implementation tasks, tests, and delivered outcomes.

## When to use

- A requirements set needs traceability.
- A test strategy must map to requirements.
- A delivery plan must prove requirement coverage.

## When not to use

- To approve requirements.
- To replace the Business Analyst's professional judgment.
- To invent missing evidence.

## Required inputs

- Requirements artifact
- Discovery evidence
- Architecture or implementation references
- Test evidence

## Expected outputs

- Traceability matrix
- Coverage gaps
- Validation questions
- Escalation list

## Procedure

1. Read requirements and source evidence.
2. Create stable requirement IDs.
3. Map evidence, decisions, tasks, tests, and outcomes.
4. Mark missing or conflicting links.
5. Produce gaps and validation questions.
6. Return the matrix for agent review.

## Quality criteria

- Every requirement has a source or an explicit gap.
- Every test link is evidence-based.
- Missing links are explicit.
- Assumptions are distinguishable from facts.

## Approval and escalation

The skill does not approve requirements. Escalate contradictions,
missing authority, or material scope changes to the responsible agent
and human approval gate.

## Error handling

- Missing requirement ID: return blocked.
- Missing source evidence: record gap.
- Conflicting evidence: preserve both and escalate.
- Invalid output: return failed validation.

## Example invocation

"Build a traceability matrix from the approved requirements,
architecture decisions, implementation tasks, and test evidence."
```

## 13. Complete example: `metadata.yaml`

The following is an illustrative example only. It is not a skill file.

```yaml
schema_version: 1
skill_id: requirements-traceability
name: Requirements Traceability
version: 1.0.0
status: draft
description: Trace requirements to evidence, decisions, tasks, tests, and outcomes.
category: requirements
primary_owner_agent: business-analyst
compatible_agents:
  - qa-engineer
  - project-manager-delivery-manager
  - solution-architect
inputs:
  - name: requirements
    type: artifact
    required: true
  - name: source_evidence
    type: artifact
    required: true
  - name: decisions_tasks_tests
    type: artifact
    required: false
outputs:
  - name: traceability_matrix
    type: artifact
    required: true
  - name: gaps_and_questions
    type: artifact
    required: true
dependencies:
  skills:
    - skill_id: source-evidence-evaluation
      required: false
  runtime:
    - id: project-context
      required: true
  governance:
    - id: handoff-protocol
      required: true
required_controls:
  - requirements-approval
execution_constraints:
  - Do not approve requirements.
  - Do not invent missing evidence.
  - Preserve conflicts and assumptions.
validation:
  required:
    - every_requirement_has_source_or_explicit_gap
    - every_test_link_has_evidence
    - missing_links_are_explicit
execution_level: adapter-required
platforms:
  - cli
```

## 14. Registry entry example

```yaml
skills:
  - skill_id: requirements-traceability
    metadata: skills/requirements-traceability/metadata.yaml
    skill: skills/requirements-traceability/SKILL.md
```

The registry contains only the skill ID and paths. It does not duplicate metadata details.

## 15. Recommendation classification

- **Retain:** existing templates and governance.
- **Introduce:** portable skill package and metadata.
- **Extend:** agent and workflow compatibility.
- **Refactor:** remove duplicate capability instructions after proof.
- **Deprecate:** no existing file during initial migration.
