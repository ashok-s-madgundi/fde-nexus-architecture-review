# Workflow-Skill Integration Specification

## 1. Purpose

This document specifies the minimum backward-compatible workflow schema extension for skill references.

Existing workflow authority remains unchanged:

- Agent ownership.
- Activity sequencing.
- Dependencies.
- Approval gates.
- Handoff protocol.
- Completion criteria.

## 2. Current workflow contract

Existing workflow steps contain:

- `id`
- `agent`
- `action`
- `depends_on`
- `execution`
- `output`
- `template`
- `approval_gate`
- `required_when`

The workflow validator currently checks:

- Agent IDs exist.
- Step dependencies exist.
- Approval gates exist.
- Template paths exist.
- Workflow outputs and completion criteria are valid.

Evidence:

- [Workflow validator](../../tests/lifecycle-workflow-implementation/validate-workflows.py)
- [Workflow development guide](../WORKFLOW_DEVELOPMENT.md)
- [Workflow README](../../workflows/README.md)

## 3. Minimum schema extension

Add an optional `skills` field to a workflow step. The object format is the
single supported format:

```yaml
steps:
  - id: validate-traceability
    agent: business-analyst
    action: Validate requirement traceability.
    depends_on:
      - normalize-evidence
    output: traceability-matrix
    skills:
      - skill_id: requirements-traceability
        required: true
        version: "1.0.0"
```

The field is optional. Existing workflow steps without `skills` remain valid.

## 4. Required semantics

Each `skills` entry is an object with:

- `skill_id` — stable skill identifier.
- `required` — whether the step is blocked when the skill cannot load.
- `version` — exact active skill version pin. The pin is optional.

The orchestrator:

1. Resolves the skill from `skills/registry.yaml`.
2. Validates skill metadata and `SKILL.md`.
3. Checks compatible agents.
4. Resolves dependencies.
5. Adds skill IDs and versions to the handoff.
6. Executes through the selected agent and platform adapter.
7. Validates skill output.
8. Records skill evidence.

The workflow step remains the authority for:

- Responsible agent.
- Dependencies.
- Activity order.
- Expected workflow output.
- Approval gate.
- Completion criteria.

## 5. Workflow skill reference fields

The workflow should not duplicate:

- Skill description.
- Skill inputs.
- Skill outputs.
- Skill dependencies.
- Compatible agents.
- Primary owner.

Those fields remain in skill metadata.

## 6. Workflow skill reference validation

Future workflow validation should check:

- `skills` is an array.
- Skill IDs exist in the skill registry.
- Skill status permits execution.
- Skill primary owner or compatible agents include the step agent.
- Exact skill version pin is valid.
- Required skill dependencies exist.
- Workflow output remains compatible with skill output.
- Approval gates remain valid.
- Existing workflow steps remain valid without `skills`.

## 7. Agent-first execution contract

The workflow step selects the agent. Skill resolution does not replace the agent.

```text
Workflow step
  -> Responsible agent
  -> Compatible skill IDs
  -> Skill metadata
  -> Skill instructions
  -> Agent execution
  -> Validation
  -> Evidence
```

If a skill is incompatible with the step agent:

- Do not execute it.
- Report compatibility failure.
- Preserve the workflow step.
- Escalate or use the agent's existing instructions.

## 8. Workflow behavior when skills are unavailable

The workflow has two valid modes:

### Agent-only mode

- No `skills` field.
- Existing behavior remains unchanged.
- Existing adapter remains valid.

### Skill-enabled mode

- The workflow references skill IDs.
- Skill metadata and instructions are loaded.
- If a required skill cannot load:
  - block the step
  - record the failure
  - do not silently fall back to success
- If a skill is optional:
  - continue with existing agent instructions
  - record that the optional skill was unavailable

### Required and optional failure semantics

| Condition | Required skill | Optional skill |
|---|---|---|
| Skill unavailable before execution | Block step and record | Skip and record |
| Agent incompatible | Block step and record | Skip and record |
| Required dependency unavailable | Block step and record | Apply explicit dependency policy; never silently succeed |
| Optional dependency unavailable | Block if the skill contract requires it | Skip optional contribution and record only if fallback is explicitly permitted |
| Skill execution fails | Fail or block; do not apply output | Record explicit failure; use agent-instruction fallback only if permitted |
| Skill output invalid | Reject output; fail or block | Reject output; fallback only if explicitly permitted |
| Approval required | Block until approval | Block until approval |

An optional skill may be omitted before execution. Once execution begins,
failure or invalid output must not be converted into successful application.

Agent-instruction fallback is permitted only if it is explicitly allowed by the
workflow or skill contract, preserves governance and approvals, and is recorded.

Instruction-file missing behavior is defined as follows:

- A required skill with a missing instruction file blocks the step.
- An optional skill with a missing instruction file and no execution started
  may be skipped and recorded.
- An optional skill that started execution and loses instruction access after
  loading must be recorded as failed or blocked; it must not silently become
  successfully applied.

Fallback must not bypass:

- Workflow approval gates.
- `required_controls`.
- Governance prerequisites.
- Agent compatibility.
- Workflow dependencies.

## 9. Approval behavior

Skills do not bypass workflow approval gates.

The workflow step's `approval_gate` remains authoritative. Skill metadata may
declare additional mandatory governance requirements using `required_controls`,
but the governance layer performs enforcement.

The skill must not remove, override, or approve a workflow gate.

For release-readiness skills, `approval_state` is read-only assessment context.
The workflow may use the skill to assess evidence and produce an approval
request, but it must not treat the request or recommendation as deployment
authorization. Production deployment remains blocked until the authoritative
workflow approval gate is satisfied.

The orchestrator must:

- Create approval requests.
- Block governed steps.
- Preserve approval evidence.
- Resume only after approval.

## 10. Backward compatibility

The integration is backward compatible when:

- Existing workflows without `skills` load.
- Existing agent-only adapters receive the existing `agent_id` and handoff JSON.
- Existing state files load.
- Existing workflow dependencies remain unchanged.
- Existing outputs and templates remain valid.
- Existing tests remain green.

## 11. Example skill-enabled workflow step

The following is illustrative only:

```yaml
  - id: validate-requirements-traceability
    agent: business-analyst
    action: Validate requirements traceability.
    depends_on:
      - normalize-evidence
    execution: parallel
    output: traceability-matrix
    template: templates/business/traceability-matrix.md
    skills:
      - skill_id: requirements-traceability
        required: true
        version: "1.0.0"
    approval_gate: requirements-approval
```

The example does not imply that `templates/business/traceability-matrix.md` currently exists.

## 12. Recommendation classification

- **Retain:** workflow step identity, agent, dependencies, approval gates, templates, outputs.
- **Extend:** optional `skills` field.
- **Introduce:** skill registry resolution and compatibility validation.
- **Refactor:** no existing workflow file during the documentation phase.
- **Deprecate:** no existing workflow field.
