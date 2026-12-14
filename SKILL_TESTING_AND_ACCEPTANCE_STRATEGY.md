# Skill Testing and Acceptance Strategy

## 1. Purpose

This document defines testing and acceptance criteria for the future skill architecture.

It preserves existing tests and adds skill-specific validation.

## 2. Existing test baseline

The repository currently provides:

- [Core Foundation validation](../../tests/core-foundation/validate-foundation.ps1)
- [Specialist validation](../../tests/specialist-agent-catalog/validate-agents.ps1)
- [Workflow validation](../../tests/lifecycle-workflow-implementation/validate-workflows.py)
- [Orchestrator tests](../../tests/orchestration-automation/test-orchestrator.py)
- [End-to-end RAG validation](../../tests/end-to-end-validation/validate-demo.py)
- [Documentation/release validation](../../tests/documentation-release/validate-release.py)

These tests remain regression baselines.

## 3. Skill-level tests

### Metadata validation

Test:

- Required fields.
- Unique skill ID.
- Semantic version.
- Valid status.
- Primary owner exists.
- Compatible agents exist.
- Dependencies exist.
- Inputs and outputs are valid.
- Required controls exist.
- Platform declarations are valid.

Negative cases:

- Missing required field.
- Duplicate ID.
- Unknown owner.
- Unknown agent.
- Circular dependency.
- Unknown required control.

### `SKILL.md` structure

Test:

- Purpose.
- When to use.
- When not to use.
- Inputs.
- Outputs.
- Procedure.
- Quality criteria.
- Approval/escalation.
- Error handling.
- Example invocation.

Negative cases:

- Missing `SKILL.md`.
- Missing quality criteria.
- Platform-specific instruction embedded.
- Secret or customer-sensitive example.

### Input validation

Test:

- Required input present.
- Invalid input type.
- Missing required artifact.
- Context not available.
- Untrusted reference.

### Output validation

Test:

- Required output present.
- Output type valid.
- Acceptance criteria met.
- Missing evidence.
- Invalid or success-shaped fallback.

### Dependency validation

Test:

- Dependency order.
- Missing dependency.
- Circular dependency.
- Optional dependency unavailable.
- Required dependency unavailable.
- Same-agent versus cross-agent dependency.
- Missing compatible agent.
- Missing handoff or task association.

### Retry, resume and idempotency tests

- Reuse `applied_and_validated` evidence when inputs, skill version, and execution
  conditions are unchanged.
- Re-execute when inputs change.
- Re-execute when skill version changes.
- Revalidate downstream dependent outputs.
- Preserve prior evidence in retry history.
- Detect or prevent duplicate execution.
- Preserve concurrent attempt evidence without silent overwrite.
- Restore state after approval or validation blocks.

### Reference integrity

Test:

- Local reference exists.
- Template exists.
- Path stays within repository.
- No absolute path.
- No path traversal.
- External-source policy is explicit.

## 4. Integration tests

### Skill discovery

Test:

- Objective maps to intended skill.
- Workflow context narrows candidates.
- No all-skill activation.
- Ambiguous objective produces clarification or fallback.

### Skill selection

Test:

- Agent-first selection.
- Compatible skill resolution.
- Required and optional skills.
- Version constraint.
- Platform availability.

### Agent-skill compatibility

Test:

- Primary owner.
- Compatible agent.
- Incompatible agent.
- Prohibited skill.
- Missing input.
- Approval boundary.

### Skill loading

Test:

- Registry resolves skill.
- Metadata and `SKILL.md` load.
- Dependencies load.
- References/templates load.
- Invalid metadata blocks.

### Workflow-skill integration

Test:

- Existing workflow without skills.
- Workflow with one skill.
- Workflow with multiple skills.
- Unknown skill ID.
- Incompatible agent.
- Approval-gated skill.
- Missing output.
- Required/optional unavailable behavior.
- Execution failure and invalid output behavior.
- Permitted fallback and omitted optional skill behavior.
- Skill success with workflow task blocked.
- Independent workflow, skill, and approval statuses.

- Agent selection occurs before skill resolution.
- Required skill fallback is never silent.
- Optional skill skip/failure behavior is explicit.
- Skill success does not imply agent deliverable or workflow success.

### Required/optional fallback acceptance scenarios

Test every fallback-policy row:

| Situation | Required skill test | Optional skill test |
|---|---|---|
| Unavailable before execution | Block and record; no agent-only fallback | Skip and record only if continuation is permitted |
| Incompatible with selected agent | Block and record | Skip and record only if continuation is permitted |
| Instructions missing before execution | Block and record | Skip and record only if continuation is permitted |
| Execution fails after starting | Fail/block by workflow policy; no silent agent-only fallback | Record failure; fallback only when explicit permission exists |
| Output violates contract | Reject and fail/block or required-workflow path | Reject and record; fallback only when explicit permission exists |
| Approval pending | Block at the authoritative approval gate | Block at the authoritative approval gate |

Additional negative tests:

- A required skill is unavailable but agent-only execution is attempted.
- An optional skill fails after starting and is incorrectly converted to success.
- An optional skill fails but fallback is used without explicit permission.
- Invalid optional-skill output is recorded as `applied_and_validated`.
- An optional skill is skipped while workflow continuation is not permitted.
- Fallback evidence omits the reason or authorization.
- Agent-only execution is blocked by a required skill reference or allowed without
  any explicit skill requirement.

### Additional fallback acceptance scenarios

1. **Required skill unavailable**
   - A required skill is declared in workflow YAML.
   - The skill registry entry is unavailable.
   - The relevant step blocks and records the reason.
   - Agent-only execution is not used.

2. **Optional skill unavailable with continuation permitted**
   - An optional skill is unavailable.
   - Workflow continuation is permitted.
   - The skill is skipped and the skip reason is recorded.

3. **Optional skill unavailable with continuation prohibited**
   - An optional skill is unavailable.
   - Workflow continuation is prohibited.
   - The relevant step blocks.

4. **Required skill incompatible**
   - The selected agent is incompatible with a required skill.
   - The step blocks or follows an explicitly supported reassignment process.
   - Agent-only fallback is not used.

5. **Optional skill incompatible**
   - Test continuation permitted: skip and record.
   - Test continuation prohibited: block and record.

6. **Missing required instructions**
   - Required `SKILL.md` or metadata cannot load.
   - The relevant step blocks and records the reason.

7. **Missing optional instructions**
   - Test continuation permitted: skip and record.
   - Test continuation prohibited: block and record.

8. **Optional skill execution failure**
   - Execution starts and fails.
   - The failure is recorded.
   - The result is not converted into a successful skip.

9. **Explicit fallback authorization**
   - Optional execution fails.
   - With explicit fallback permission: record failure and permitted fallback.
   - Without explicit fallback permission: fallback is rejected or the step follows
     the workflow failure policy.

10. **Invalid optional skill output**
   - Output violates the skill contract.
   - Output is rejected.
   - Validation failure is recorded.
   - Output is never counted as `applied_and_validated`.

11. **Agent-only execution**
   - Workflow step has no explicit skill reference or requirement.
   - Existing agent-only execution succeeds normally.

12. **Evidence traceability**
   - Skip, block, reassignment, failure and fallback decisions preserve reason,
   skill ID/version, agent, task/step ID and relevant evidence.

### Execution evidence

Test:

- Skill ID and version recorded.
- Agent ID recorded.
- Workflow and step IDs recorded.
- Status and attempts recorded.
- Output and acceptance recorded.
- Error recorded.

State evidence must be tested as three independent state machines:

- Workflow task status.
- Skill execution status per skill ID/version.
- Approval status keyed by approval-gate ID.

Per-skill records must include attempt count, input/output references,
validation result, error/failure details, and evidence reference.

## 4.1 Context update tests

- Runtime state changes do not alter durable project Markdown.
- Handoff evidence is recorded independently.
- Durable project context updates require explicit operation and traceability.
- Governed context updates remain blocked until approval.
- Context conflicts do not overwrite accepted evidence.

## 5. Regression tests

The existing suite must remain green:

- Existing agents.
- Existing workflows.
- Existing prompts.
- Existing orchestrator.
- Existing project initialization.
- Existing handoff and approval mechanisms.
- Existing RAG demonstration.
- Existing documentation validation.

## 5.1 Cross-phase rollback tests

- Disable skill execution enablement.
- Remove skill references from proof workflows.
- Restore agent-only execution.
- Load state records without skill fields.
- Load mixed state records from partially migrated phases.
- Resume without rerunning `applied_and_validated` skills.
- Preserve accepted project artifacts and audit evidence.
- Restore existing adapters and verify agent-only invocation.
- Run the existing regression suite after rollback.

Regression acceptance:

- No existing test command is removed.
- No existing test path is renamed without a compatibility plan.
- Existing agent-only workflows remain valid.
- Existing adapters remain valid.

## 6. Platform validation

Platform tests must verify:

- Actual GitHub Copilot skill discovery.
- Instruction loading.
- Agent compatibility.
- Tool permissions.
- Session isolation.
- Sub-agent invocation.
- Parallel execution.
- State persistence.
- Retry behavior.
- Failure handling.

No test should claim success without platform evidence.

The repository currently documents Copilot CLI and sub-agent invocation as untested.

## 7. Acceptance tests

### Proof skill acceptance

Each proof skill must pass:

- Metadata validation.
- Structure validation.
- Input/output validation.
- Dependency validation.
- Reference integrity.
- Agent compatibility.
- Workflow integration.
- Safety and approval.

### End-to-end lifecycle acceptance

One proof workflow must demonstrate:

- Agent-first selection.
- Skill resolution.
- Skill loading.
- Agent execution.
- Output validation.
- Evidence recording.
- Context/state update.
- Durable context update is tested separately from runtime state recording.
- Approval enforcement.
- Resume after failure or approval block.

Add explicit test cases:

- Skill output validation succeeds but agent deliverable validation fails.
- Skill output validation succeeds while approval remains pending.
- Skill output validation succeeds but another workflow dependency is incomplete.
- Workflow completion is not declared merely because all skills succeeded.
- Each validation level records and returns its own result.

### Backward compatibility acceptance

- Existing agent-only workflow runs.
- Existing adapter runs.
- Existing state file loads.
- Existing project artifacts remain readable.
- Existing commands/prompts remain available.

### Governance acceptance

- Approval gate is enforced.
- Security policy is enforced.
- No secret/customer-sensitive data is exposed.
- No destructive or production action bypasses approval.
- No external communication bypasses authorization.

## 8. Measurable acceptance criteria by phase

| Phase | Measurable acceptance criteria |
|---|---|
| 0 | Ten blueprint documents exist; no implementation file changed; contradictions resolved |
| 1 | Skill registry and metadata schema validate; 100% required fields present |
| 2 | Five proof skills validate; zero unresolved references |
| 3 | All proof agent-skill mappings validate; zero incompatible execution paths |
| 4 | Existing workflows pass; proof workflow skill references resolve |
| 5 | Existing orchestrator tests pass; skill state/log fields are optional and backward compatible |
| 6 | Actual platform behavior documented; no untested capability claimed |
| 7 | Proof workflow passes end-to-end; existing regression suite remains green |
| 8 | New skill has reuse evidence and passes all skill tests |

## 9. Test evidence format

Every test run should record:

- Test command.
- Date/time.
- Environment.
- Result.
- Artifacts.
- Failure details.
- Approval evidence.
- Platform limitations.

Evidence should be stored in project context or test report, not in secrets or customer-sensitive data.

## 10. Recommendation classification

- **Retain:** existing test suites.
- **Extend:** existing tests with skill-specific fields and evidence.
- **Introduce:** skill metadata, structure, discovery, loading, compatibility, platform, and end-to-end tests.
- **Refactor:** test harnesses only to support optional skill fields.
- **Deprecate:** no existing test during initial migration.
