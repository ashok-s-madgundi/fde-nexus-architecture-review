# Skill Implementation Roadmap

## 1. Purpose

This roadmap implements the skill architecture incrementally and preserves existing functionality.

Implementation begins only after explicit human approval.

## 2. Phase 0 — Architecture refinement and approval

### Objective

Approve the target architecture and proof-skill scope.

### Scope

- Review the ten blueprint documents.
- Resolve unresolved platform and knowledge questions.
- Approve the five proof skills.
- Approve platform-independent architecture and proof-skill dependencies.
- Approve execution responsibility boundaries and fallback strategy.
- Record known platform assumptions.
- Approve migration gates; Phase 6 remains the platform-validation gate.

### Dependencies

- Current repository baseline.
- Human architecture approval.

### Files affected

- No implementation files.
- Documentation only.

### Deliverables

- Approved architecture decisions.
- Approved proof-skill scope.
- Approved migration gates.

### Risks

- Architectural ambiguity.
- Over-scoped skill catalog.

### Test requirements

- Documentation consistency checks.
- Repository path checks.
- No implementation changes.

### Acceptance criteria

- Architecture decisions are approved.
- Proof skills are approved.
- Open risks have owners.
- No implementation files changed.

### Rollback

- No implementation change to roll back.

### Approval gate

- Human approval required before Phase 1.

## 3. Phase 1 — Skill specification, metadata schema, and catalog

### Objective

Add a read-only skill catalog contract.

### Scope

- Skill registry schema.
- Skill metadata schema.
- `SKILL.md` standard.
- Validation rules.

Phase 1 establishes catalog infrastructure only. It does not create any of the
five proof-skill definitions or placeholder packages. No actual `SKILL.md`,
`metadata.yaml`, skill package, registry implementation, or active skill
execution mechanism is included in this phase.

### Dependencies

- Phase 0 approval.

### Files affected later

- New `skills/registry.yaml`.
- New skill metadata files.
- New skill validation tests.

### Deliverables

- Catalog schema.
- Registry.
- Metadata validator.
- Structure validator.

### Risks

- Metadata duplication.
- Schema over-design.

### Test requirements

- Required fields.
- Unique IDs.
- Version validation.
- Dependency resolution.
- Missing/invalid metadata.

### Acceptance criteria

- Catalog validates.
- Registry is lightweight.
- Metadata is the detailed source.
- Existing tests remain green.

### Rollback

- Remove new catalog files; no existing behavior changes.

### Approval gate

- Human approval required before skill definitions.

## 4. Phase 2 — Five proof-skill definitions

### Objective

Create the five proof skill packages.

### Scope

- Requirements Traceability.
- Acceptance Criteria Authoring.
- Source Evidence Evaluation.
- Security Threat Model.
- Release Readiness.

Phase 2 creates each of the five actual proof-skill packages. Each package
contains its own `SKILL.md`, `metadata.yaml`, and only the supporting references
or templates justified by the skill specification.

### Dependencies

- Phase 1 catalog.
- Approved skill metadata.

### Files affected later

- New `skills/<skill-id>/SKILL.md`.
- New `skills/<skill-id>/metadata.yaml`.
- Optional references/templates.

### Deliverables

- Five portable skill packages.
- Proof-skill validation evidence.

### Risks

- Skill instructions duplicate agent responsibilities.
- Metadata drift.
- Latest-source uncertainty.
- Open external-source policy.

### Test requirements

- Skill structure.
- Metadata.
- Reference integrity.
- Input/output validation.
- Safety rules.

### Acceptance criteria

- Five skills validate.
- Primary owner and compatible agents exist.
- No skill bypasses approval.
- No implementation code changed.

### Rollback

- Remove proof skill packages.

### Approval gate

- Human approval before agent compatibility.

## 5. Phase 3 — Agent-skill compatibility

### Objective

Validate many-to-many agent-skill compatibility.

### Scope

- Primary owner.
- Compatible agents.
- Execution boundaries.
- Approval and validation.

### Dependencies

- Phase 2 skills.
- Agent registry.

### Files affected later

- Optional agent profile references.
- Skill metadata.
- Compatibility tests.

### Deliverables

- Compatibility matrix.
- Compatibility validator.
- Agent-skill test evidence.

### Risks

- Agent authority blur.
- Incompatible reuse.

### Test requirements

- Primary owner execution.
- Compatible reuse.
- Prohibited skill rejection.
- Missing input.
- Approval boundary.

### Acceptance criteria

- All proof skills have explicit compatibility.
- No skill grants approval authority.
- Existing agent tests remain green.

### Rollback

- Disable skill references; retain existing agent behavior.

### Approval gate

- Human approval before workflow integration.

## 6. Phase 4 — Workflow integration

### Objective

Add optional workflow skill references.

### Scope

- Optional `skills` field.
- Workflow-skill validation.
- Backward compatibility.

### Dependencies

- Phase 3 compatibility.
- Workflow validator.

### Files affected later

- Selected workflow YAML files.
- Workflow validator.
- Workflow documentation.

### Deliverables

- Workflow schema extension.
- Proof workflow references.
- Workflow-skill tests.

### Risks

- Duplicate workflow metadata.
- Broken existing workflows.
- Approval bypass.

### Test requirements

- Existing workflows without skills.
- Workflow with one skill.
- Workflow with multiple skills.
- Unknown skill.
- Approval-gated skill.

### Acceptance criteria

- Existing workflows pass unchanged.
- Skill references resolve.
- Workflow dependencies and approval gates remain authoritative.
- No existing workflow behavior changes outside proof.

### Rollback

- Remove `skills` fields from proof workflows.

### Approval gate

- Human approval before orchestrator integration.

## 7. Phase 5 — Orchestrator integration

### Objective

Add optional skill resolution and evidence tracking.

### Scope

- Platform-neutral skill registry access.
- Platform-neutral metadata resolution.
- Agent-skill compatibility validation.
- Dependency planning for skill, runtime, and governance dependencies.
- Skill instruction resolution/loading contract.
- Handoff/state/log extensions.
- Adapter interface extension.
- Backward-compatible agent-only execution.

Phase 5 does not claim Copilot or other platform behavior. It implements and
tests only platform-neutral contracts and the existing local/runtime adapter
surface.

### Dependencies

- Phase 4 workflow references.
- Valid skill metadata.

### Files affected later

- `scripts/nexus_orchestrator.py`.
- `integrations/adapter-contract.md`.
- Orchestrator tests.

### Deliverables

- Skill-enabled plan.
- Skill-aware handoff.
- Skill state/log evidence.
- Backward-compatible adapter behavior.

### Risks

- State schema incompatibility.
- Adapter contract drift.
- Retry/resume regression.

### Test requirements

- Existing orchestrator tests.
- Skill discovery/loading.
- Dependency failure.
- Invalid output.
- Approval block.
- Resume.
- Agent-only adapter compatibility.

### Acceptance criteria

- Existing tests remain green.
- Agent-only workflows remain valid.
- Skill-enabled workflows produce evidence.
- State and log remain backward compatible.
- Platform-neutral registry, metadata, compatibility, dependency, adapter, and
  evidence contracts pass tests.

### Rollback

- Disable skill resolution; retain existing agent-only code path.

### Approval gate

- Human approval before platform validation.

## 8. Phase 6 — Platform validation

### Objective

Validate actual platform skill behavior.

### Scope

- Actual Copilot and adapter skill discovery.
- Actual instruction loading.
- Agent compatibility behavior.
- Tool permissions.
- Session isolation.
- Parallel execution.
- State persistence.
- Retry/failure behavior.

Phase 6 is separate from Phase 5. Successful platform-neutral implementation
does not prove that Copilot or an external adapter supports the behavior.

### Dependencies

- Phase 5 runtime support.
- Supported Copilot or platform adapter.

### Files affected later

- Platform adapter.
- Platform limitation documentation.
- Platform tests.

### Deliverables

- Platform evidence.
- Adapter behavior.
- Limitation record.

### Risks

- Platform capability unavailable.
- Copilot skill discovery unsupported.
- Tool permission mismatch.

### Test requirements

- Actual platform invocation.
- Positive and negative cases.
- Context persistence.
- Failure and resume.

### Acceptance criteria

- Platform behavior is evidenced.
- No capability is claimed without test evidence.
- Unsupported behavior is documented.
- Unsupported behavior has a documented fallback.
- Agent-only execution remains available.

### Rollback

- Disable platform adapter; use handoff plan or agent-only mode.

### Approval gate

- Human approval before controlled rollout.

## 9. Phase 7 — Controlled rollout and regression

### Objective

Enable proof skills in selected workflows with regression protection.

### Scope

- One workflow at a time.
- Agent-only versus skill-enabled comparison.
- Context, approval, handoff, and evidence review.

### Dependencies

- Phase 6 platform evidence.
- Existing tests.

### Files affected later

- Selected workflow YAML.
- Selected agent profiles only if approved.
- Tests and documentation.

### Deliverables

- Proof workflow evidence.
- Rollback record.
- Regression report.

### Risks

- Output differences.
- Context bloat.
- Approval bypass.

### Test requirements

- Existing regression suite.
- Skill-specific tests.
- End-to-end lifecycle.
- Failure and approval scenarios.

### Acceptance criteria

- Skill-enabled output is accepted.
- Existing behavior remains compatible.
- Governance is enforced.
- Rollback is tested.

### Rollback

- Remove skill references and disable skill execution.

### Approval gate

- Human approval before catalog expansion.

## 10. Phase 8 — Catalog expansion

### Objective

Expand beyond the five proof skills.

### Scope

- Additional reusable skills.
- Knowledge references.
- Discovery improvements.
- Agent/workflow compatibility.

### Dependencies

- Phase 7 evidence.
- Human approval.

### Files affected later

- New skill packages.
- Registry.
- Selected workflow references.
- Tests.

### Deliverables

- Expanded catalog.
- Knowledge references.
- Updated validation.

### Risks

- Catalog bloat.
- Duplicate skills.
- Context overload.

### Test requirements

- Per-skill validation.
- Compatibility.
- Regression.
- Platform evidence.

### Acceptance criteria

- Each new skill has clear reuse evidence.
- No duplicate capability.
- Existing tests remain green.
- Human approval recorded.

### Rollback

- Disable individual skill or remove catalog entry.

### Approval gate

- Human approval for each major catalog expansion.

## 11. Cross-phase acceptance

Each phase is complete only when:

- Acceptance criteria are satisfied.
- Tests produce evidence.
- Risks are documented.
- Rollback is available.
- Human approval is recorded.
- Existing functionality remains intact.

## 12. Cross-phase rollback contract

Rollback is additive and evidence-preserving:

1. Skill execution enablement can be disabled without removing skill packages.
2. Proof-workflow skill references can be removed and workflow YAML restored.
3. State-schema additions must remain optional and backward compatible.
4. Preserve accepted project artifacts, handoff records, execution evidence,
   and audit records.
5. Restore agent-only execution through existing adapters.
6. Restore existing adapter invocation and ignore skill-only fields.
7. Resume retries safely without rerunning `applied_and_validated` skills.
8. Run existing regression tests and proof-skill tests after rollback.
9. Human approval is required to restore production-like execution.

Rollback must not delete project context or execution evidence.
