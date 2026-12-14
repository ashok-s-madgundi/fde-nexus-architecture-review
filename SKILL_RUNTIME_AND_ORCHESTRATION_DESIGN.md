# Skill Runtime and Orchestration Design

## 1. Purpose

This document defines the proposed skill execution lifecycle and the minimum runtime changes required for FDE NEXUS.

It distinguishes:

- Existing capabilities.
- Proposed enhancements.
- Platform assumptions.

## 2. Existing runtime capabilities

The current `scripts/nexus_orchestrator.py` provides:

- Workflow resolution.
- YAML loading.
- Keyword-based agent selection.
- Workflow availability filtering.
- Dependency expansion.
- Plan creation.
- Project-context loading.
- State initialization and persistence.
- Handoff creation.
- Adapter invocation.
- Adapter output validation.
- Retry.
- Thread-pool parallel execution.
- Approval blocking.
- Resume.
- Status reporting.
- Approval recording.
- Execution logging.

The current runner:

- Accepts `agent_id` and handoff JSON in adapters.
- Validates status, deliverables, and acceptance criteria.
- Does not load skills.
- Does not pass skill IDs to adapters.
- Does not track skill execution.
- Does not automatically update project Markdown context.
- Defines `load_registry()` but does not use it in `create_plan()`.

## 3. Agent-first execution lifecycle

The proposed lifecycle is:

1. Workflow resolution.
2. Agent selection.
3. Agent context preparation.
4. Skill resolution.
5. Skill compatibility validation.
6. Dependency resolution.
7. Skill instruction loading.
8. Agent execution.
9. Skill output validation.
10. Agent deliverable validation.
11. Evidence and runtime state recording.
12. Workflow completion evaluation.

Automatic skill discovery occurs only after agent selection and only for ad hoc
tasks or workflow steps without explicit skill references.

## 4. Stage design

| Stage | Responsible component | Inputs | Outputs | Failure conditions | Recovery |
|---|---|---|---|---|---|
| 1. Workflow resolution | Nexus Command / workflow engine | Objective, project context | Applicable workflow or ad hoc task | Workflow unavailable or ambiguous | Request clarification or block |
| 2. Agent selection | Nexus Command / agent registry | Workflow step or task | Responsible selected agent | No compatible agent | Block or request clarification |
| 3. Agent context preparation | Nexus Command / runtime | Selected agent, project context, workflow step, inputs | Prepared agent context | Missing required input or unsafe context | Block or request correction |
| 4. Skill resolution | Nexus Command / skill resolver | Selected agent, workflow skill references or discovery scope | Selected skill IDs and versions | Registry unavailable, ambiguous, or incompatible | Required skill: block and record. Optional skill: skip and record only if workflow continuation is permitted |
| 5. Compatibility validation | Skill resolver / agent registry | Selected agent, skill metadata | Compatibility result | Agent incompatible or prohibited | Required skill: block and record. Optional skill: skip and record only if workflow continuation is permitted |
| 6. Dependency resolution | Skill resolver | Skill metadata, dependency graph | Ordered dependency list | Missing dependency, circular dependency | Required dependency: block and record. Optional dependency: skip and record only if workflow continuation is permitted; otherwise block |
| 7. Instruction loading | Platform adapter | `SKILL.md`, metadata, references, templates | Loaded skill context | Invalid metadata, missing file, unsafe reference | Required skill: block and record. Optional skill not started: skip and record only if workflow continuation is permitted; otherwise block |
| 8. Agent execution | Selected agent / platform adapter | Agent context, loaded skill context, handoff | Skill output and proposed agent deliverable | Adapter failure, platform unavailable, timeout | Required skill: fail/block according to workflow policy. Optional skill: record failure; fallback only when explicitly permitted |
| 9. Skill output validation | Orchestrator / skill contract | Skill output | Accepted or rejected skill output | Invalid contract or missing evidence | Reject output; required skill: fail/block. Optional skill: fallback only when explicitly permitted |
| 10. Agent deliverable validation | Responsible agent / reviewers | Agent deliverable, role/task requirements | Accepted or rejected agent deliverable | Role/task requirements unmet | Reject deliverable; request correction |
| 11. Evidence and runtime state recording | Runtime | Task, skill, handoff, validation, outputs | Runtime state and audit evidence | State write failure | Preserve prior state and report explicit error |
| 12. Workflow completion evaluation | Workflow/orchestration layer | Workflow outputs, dependencies, approvals | Workflow completion or blocked status | Missing dependency or approval | Keep workflow blocked and record evidence |

### Cross-agent skill dependencies

For a skill dependency, Nexus Command determines:

1. Dependency owner.
2. Requesting-agent compatibility.
3. Handoff/task association.
4. Required input context.
5. Responsible executing agent.
6. Validation and evidence.
7. Return status and provenance.

**Same-agent dependency**

- The requesting agent is compatible.
- The requesting agent executes the dependency.
- Dependency evidence is associated with the same task or handoff.

**Cross-agent dependency**

- The requesting agent is not compatible.
- Nexus Command creates or associates a handoff with the dependency owner or
  another compatible agent.
- The dependency agent receives required context and executes under that agent.
- The dependency output is validated and returned to the requesting agent.
- The handoff/associated task preserves task ID, requesting agent, receiving
  agent, dependency skill ID and exact version, task context, required inputs,
  expected outputs, acceptance criteria, evidence/provenance, execution status,
  and return result.
- The requesting agent cannot mark the dependency accepted without traceable
  handoff and validation evidence.

If no compatible agent exists:

- Required dependency: block the requesting workflow task.
- Optional dependency: apply explicit optional-dependency policy and record.

Skills remain bounded capabilities and do not autonomously create authority or
bypass handoffs.

## 5. Discovery and selection

Discovery should use:

- Workflow step context.
- Objective keywords or semantic intent.
- Agent-skill compatibility.
- Skill metadata and description.
- Skill dependencies.
- Platform availability.

The existing `integrations/agent-selection.yaml` remains for agent selection. A future skill catalog should not replace it.

Discovery must not activate all skills. The default is the smallest relevant set.

Dependency resolution is separated by type:

- `dependencies.skills` resolves executable skill packages.
- `dependencies.runtime` validates runtime prerequisites.
- `dependencies.governance` validates governance requirements.

Runtime prerequisites and governance requirements are not skill packages.

## 5.1 Skill selection precedence

Nexus Command must apply this precedence:

1. Explicit workflow skill references are authoritative.
2. Declared skill dependencies are resolved according to their contracts.
3. Automatic discovery may be used only for ad hoc tasks or workflow steps
   that do not explicitly define a skill set.
4. Automatic discovery must not add skills to a workflow step that explicitly
   defines its skill set.

Nexus Command behavior:

- No explicit skills: use existing agent behavior or permitted discovery.
- Explicit skills: execute only the explicit set subject to dependency and
  compatibility resolution.
- Skill unavailable: block required skills and record the reason; skip optional skills and record only when workflow continuation is permitted; otherwise block the relevant step and record the reason.
- Agent incompatible: block required skills; skip optional skills and record only when workflow continuation is permitted.
- Discovery ambiguity or low confidence: use no skill or request clarification.

Discovery never overrides workflow authority.

## 6. Skill registry access

The skill resolver invoked by Nexus Command should load `skills/registry.yaml`.
The runtime validates the resolved registry entry and metadata.

Registry entries should contain only:

- `skill_id`.
- Metadata path.
- `SKILL.md` path.

The runtime should not duplicate full skill metadata from the registry.

## 7. Workflow task and skill lifecycle statuses

Workflow task, skill execution, and approval states are independent.

Permitted workflow task statuses:

- `pending`
- `running`
- `blocked`
- `succeeded`
- `failed`
- `cancelled`

Permitted skill execution statuses:

- `not_selected`
- `selected`
- `loaded`
- `executing`
- `applied_and_validated`
- `skipped`
- `blocked`
- `failed`

`applied_and_validated` means that the selected skill was loaded and executed,
its skill output was produced, and that output passed the skill-specific contract
and validation requirements. It does not mean that the agent deliverable was
accepted, the workflow task succeeded, or any approval was satisfied.

Permitted approval statuses:

- `not_required`
- `pending`
- `approved`
- `rejected`

Example with multiple skills:

```json
{
  "workflow_task_status": "running",
  "approval_status_by_gate": {
    "requirements-approval": "pending"
  },
  "skill_executions": {
    "requirements-traceability": {
      "version": "1.0.0",
      "status": "applied_and_validated",
      "attempts": 1,
      "input_refs": ["requirements-001"],
      "output_refs": ["traceability-matrix-001"],
      "validation": "accepted",
      "evidence_ref": "handoff-workflow-requirements-traceability"
    },
    "acceptance-criteria-authoring": {
      "version": "1.0.0",
      "status": "executing",
      "attempts": 1,
      "input_refs": ["requirements-001"],
      "output_refs": [],
      "validation": "pending",
      "evidence_ref": "handoff-workflow-acceptance"
    }
  }
}
```

A successful skill does not complete a workflow task. The workflow task remains
blocked when another skill, task condition, or approval gate is unresolved.

Approval status should be keyed by approval-gate ID. A workflow with one gate
may use one entry; it must not collapse separate gates into an ambiguous
workflow-wide approval status.

Resume/retry must preserve completed skill evidence. Retrying a workflow task
must not re-run `applied_and_validated` skills unless their relevant inputs,
skill version, or execution conditions changed.

Changed inputs or skill versions invalidate prior result reuse and require new
traceable execution evidence. Downstream dependent skill outputs require
revalidation. Duplicate execution must be detected by task, skill, version,
input references, and execution attempt; concurrent state conflicts must leave
both attempts auditable and must not silently overwrite prior evidence.

The repository does not yet define a final implementation mechanism for
idempotency and concurrent-state conflict handling. These remain implementation
design items for the runtime integration phase.

The runtime may prevent duplicate execution through task, skill, version, input
references, and attempt identity, but no implementation mechanism is assumed.
Concurrent attempts must remain auditable and must not silently overwrite prior
evidence.

## 8. Handoff extension

The existing handoff packet should be extended with optional per-skill execution
records:

```json
{
  "workflow_task_status": "running",
  "approval_status_by_gate": {
    "requirements-approval": "not_required"
  },
  "skill_executions": {
    "requirements-traceability": {
      "version": "1.0.0",
      "status": "selected",
      "attempts": 0,
      "input_refs": [],
      "output_refs": [],
      "validation": "pending",
      "error": null,
      "evidence_ref": null
    }
  }
}
```

Existing agent-only handoffs remain valid.

## 9. Adapter contract extension

The existing adapter invocation remains:

```text
<adapter> <agent-id> <handoff-json>
```

The handoff may contain optional skill fields. Existing adapters can ignore unknown fields.

Existing agent execution adapters remain valid. A future skill-capable adapter
extends the same adapter contract; it is not a separate adapter framework.

For skill-capable adapters, the adapter should:

- Read skill IDs and versions.
- Load portable skill instructions.
- Apply platform-specific tool permissions.
- Return accepted deliverables and acceptance evidence.

The adapter contract should not require a new execution engine.

## 10. State and evidence

Existing state files remain:

- `.nexus/orchestration-state.json`
- `.nexus/handoffs/<task-id>.json`
- `.nexus/approvals.json`
- `.nexus/approval-requests/<gate-id>.json`
- `.nexus/execution-log.jsonl`

Optional skill evidence is stored per skill in a `skill_executions` map. Each
entry should contain:

- `version`
- `status`
- `attempts`
- `input_refs`
- `output_refs`
- `validation`
- `error`
- `evidence_ref`

Existing state files without these fields remain valid.

## 11. Minimum runtime changes

| Proposed change | Classification | Existing component | Minimum change |
|---|---|---|---|
| Skill registry access | Configuration enhancement | `scripts/nexus_orchestrator.py` | Optional YAML load |
| Skill metadata validation | Existing module modification | `scripts/nexus_orchestrator.py` | Validate required fields |
| Agent-skill compatibility | Existing module modification | `scripts/nexus_orchestrator.py` | Filter skill IDs by agent |
| Workflow skill references | Configuration enhancement | Workflow YAML | Optional `skills` field |
| Skill discovery | Existing module modification | `scripts/nexus_orchestrator.py` | Resolve candidates after agent selection |
| Skill loading | Platform adapter enhancement | Adapter contract | Load metadata and `SKILL.md` paths into agent context |
| Dependency resolution | Existing module modification | `scripts/nexus_orchestrator.py` | Resolve skill dependency graph |
| Plan skill IDs | Existing module modification | `create_plan()` | Add optional `skill_ids` |
| Handoff skill fields | Existing module modification | `make_handoff()` | Add optional fields |
| Adapter skill context | Platform adapter enhancement | Adapter contract | Pass optional skill fields |
| Skill state tracking | Existing module modification | State functions | Add optional skill evidence |
| Skill output validation | Existing module modification | `validate_adapter_output()` | Validate optional skill contract |
| Skill execution log | Existing module modification | `append_log()` | Add optional skill fields |
| Copilot skill execution | Platform adapter enhancement | Future skill-capable adapter | Test actual platform behavior |
| New runtime engine | Not required | None | Avoid for proof-of-concept |

## 12. Existing capabilities that require no change

- Agent-first selection.
- Workflow dependency scheduling.
- Thread-pool parallel execution.
- Retry policy.
- Resume behavior.
- Approval gate enforcement.
- Existing adapter invocation.
- Existing project context loading.
- Existing handoff protocol.
- Existing project/runtime state structure.

## 13. Failure and recovery behavior

### Missing skill registry

- If no skill is requested, existing agent-only execution may continue.
- If a required skill is requested, block the relevant step and record the missing registry.
- If an optional skill is requested and cannot be resolved because the registry is
  unavailable, skip and record only when workflow continuation is permitted.
- A missing registry must never silently convert a required skill into agent-only execution.

### Missing skill metadata or `SKILL.md`

- A required skill with missing metadata or instructions blocks and records an
  explicit error.
- An optional skill that has not started execution may be skipped and recorded
  only when the workflow or skill contract permits continuation.
- An optional skill that started execution and later loses instruction access
  must be `failed` or `blocked`; it must not silently become successful.
- Any fallback must be explicit, permitted, governable, and evidence-bearing.

### Incompatible agent

- Reject the skill.
- A required skill: block the relevant step and record the incompatibility.
- An optional skill: skip and record only when workflow continuation is permitted.
- No silent agent-only bypass of an explicit required skill.

### Required skill instruction missing

- Block execution and record the missing or unloadable instruction.
- Do not allow agent-only execution as an implicit fallback.

### Optional skill instruction missing before execution

- Skip and record only when workflow continuation is permitted.
- If continuation is not permitted, block the workflow step.

### Invalid output

- Reject the output and do not mark the skill as successfully applied.
- Required skill: fail or block according to workflow policy.
- Optional skill: record explicit failure; fallback only if explicitly permitted.
- Preserve state and evidence.

### Execution failure after execution starts

- Record the failure and preserve attempt evidence.
- Required skill: fail or block according to workflow policy. Do not silently
  switch to agent-only execution.
- Optional skill: record the failure and use fallback only when an explicit
  workflow or skill contract permits it. The fallback decision and resulting
  evidence must be recorded.
- An execution failure must never be rewritten as a skip or as
  `applied_and_validated`.

### Approval required

- Create approval request.
- Block the step.
- Resume after approval.

### Context or state write failure

- Preserve prior state.
- Return explicit error.
- Do not claim completion.

## 14. Platform assumptions

The repository does not prove:

- GitHub Copilot skill discovery.
- Copilot skill loading.
- Copilot sub-agent invocation.
- Copilot parallel execution.
- Copilot session state persistence.
- Copilot retry behavior.

The target architecture must therefore:

- Keep portable skill instructions.
- Use platform adapters.
- Test actual platform behavior.
- Document limitations.
- Never claim capability without evidence.

## 15. Skill output, agent deliverable, and workflow output

The three output levels are distinct:

- **Skill output** — the result defined by the skill contract, such as a
  traceability matrix, gap list, threat model, or readiness report.
- **Agent deliverable** — the role-owned artifact produced by the selected
  agent using the skill, such as a requirements package or security assessment.
- **Workflow output** — the workflow step or workflow-level artifact that
  satisfies the workflow contract and completion criteria.

The runtime validates the skill output against the skill contract. The selected
agent validates whether the skill output is appropriate for its professional
deliverable. The workflow validator validates the workflow output and completion
criteria.

## 16. Durable project context ownership

The existing orchestrator does not automatically update durable project Markdown.

The proposed ownership is:

- Nexus Command selects and resolves the skill.
- The platform adapter loads instructions into the selected agent context.
- The selected agent produces project artifacts.
- The runtime records state, handoffs, evidence, and acceptance.
- A separate, explicit context-update operation applies accepted artifacts to
  durable project Markdown.

The context-update operation must require:

- Accepted agent deliverable.
- Workflow/task traceability.
- Required approval state.
- Conflict and write validation.

## 17. Recommendation classification

- **Retain:** existing agent-first selection, workflow scheduling, retry, resume, approval, state, and adapter contract.
- **Extend:** optional skill registry, workflow references, handoff fields, state, and logs.
- **Introduce:** skill resolver and platform adapter only when proof requires them.
- **Refactor:** existing orchestrator functions without replacing the runtime.
- **Deprecate:** no existing runtime capability.

## 18. Cross-phase rollback

Rollback must preserve:

- Existing project context and accepted artifacts.
- Handoff and audit evidence.
- State records that predate skill fields.
- Existing agent-only adapter invocation.

Rollback behavior:

1. Disable skill execution enablement.
2. Remove workflow skill references.
3. Restore existing agent-only workflow execution.
4. Treat optional skill fields as unknown or ignorable in old records.
5. Preserve `applied_and_validated` skill evidence without rerunning the skill.
6. Restore existing adapters and retries.
7. Run existing regressions and proof-skill regressions.
8. Require human approval before restoring production-like execution.
