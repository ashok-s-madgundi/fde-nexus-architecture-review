# Skill Architecture Decisions

## Purpose

This document records architecture decisions for the proposed Nexus Skills Layer. It compares alternatives and records consequences.

## ADR-001 — Preserve agent-first orchestration

**Status:** Proposed

**Decision:** Nexus Command selects the workflow and specialist agent first, then resolves compatible skill IDs. The platform adapter loads the instructions into the selected agent context, and the selected agent performs the work.

Execution sequence:

1. Resolve workflow or ad hoc task.
2. Select responsible agent.
3. Prepare agent context.
4. Resolve compatible skills.
5. Validate dependencies and controls.
6. Load skill instructions.
7. Execute through the selected agent.
8. Validate skill output, agent deliverable, and workflow completion separately.

**Evidence**

- `scripts/nexus_orchestrator.py` selects agents from workflow steps and `integrations/agent-selection.yaml`.
- Workflow steps have an `agent` field.
- Adapter invocation receives `agent_id`.
- Agent specifications retain professional accountability.

**Alternatives**

- Skill-first selection.
- Combined agent-skill selection.

**Consequences**

- Existing workflows and adapters remain compatible.
- Skill selection is constrained by agent and workflow context.
- Direct skill-only execution requires a separate future interface.

**Classification:** **Retain** agent-first orchestration; **Extend** with skill resolution.

## ADR-002 — Keep runtime and governance operations outside skills

**Status:** Proposed

**Decision:** Agent selection, workflow planning, handoff creation, approval enforcement, context persistence, execution-state management, generic validation, and workflow completion tracking remain runtime or governance responsibilities.

**Evidence**

- `scripts/nexus_orchestrator.py` implements selection, scheduling, retry, state, approval blocking, and adapter invocation.
- `governance/approval-gates.md` defines approval policy.
- `governance/handoff-protocol.md` defines handoff behavior.

**Alternatives**

- Convert runtime operations into skills.
- Create a skill for each operation.

**Consequences**

- Skills remain bounded capabilities.
- Governance cannot be bypassed by skill instructions.
- Runtime behavior remains testable and centralized.

**Classification:** **Retain** runtime/governance; **Introduce** only capability skills.

## ADR-003 — Use skill metadata as the source of truth

**Status:** Proposed

**Decision:** Skill metadata owns:

- identity and description
- version and status
- primary owner
- compatible agents
- dependencies
- inputs and outputs
- required governance controls
- platform availability

`SKILL.md` owns portable instructions.

**Evidence**

- Existing agent registry duplicates identity and profile references.
- Previous assessment proposed separate mapping and dependency files.
- Repository currently has no skill metadata.

**Alternatives**

- Put all metadata in `SKILL.md`.
- Maintain separate agent-skill and dependency files.
- Duplicate metadata in registry and `SKILL.md`.

**Consequences**

- Metadata can be validated by machine-readable tests.
- `SKILL.md` remains readable and portable.
- Registry remains lightweight.
- Metadata drift must be tested.

**Classification:** **Introduce** metadata; **Refactor** away from duplicate maps.

## ADR-004 — Keep the skill registry lightweight

**Status:** Proposed

**Decision:** `skills/registry.yaml` is a lightweight discovery index containing only:

- `skill_id`
- metadata path
- `SKILL.md` path

Name, version, status, execution level, compatible agents, and platform support are read from metadata.

**Evidence**

- `agents/registry.yaml` is already a lightweight agent index.
- The previous assessment proposed a skill registry.

**Alternatives**

- Duplicate full metadata in registry.
- Use only filesystem discovery.
- Use a database-backed catalog.

**Consequences**

- Catalog discovery remains simple and Git-tracked.
- Metadata remains the detailed source.
- Registry and metadata must be validated together.

**Classification:** **Introduce** registry index; **Retain** file-based configuration.

## ADR-005 — Do not create separate agent-skill and dependency maps initially

**Status:** Proposed

**Decision:** Do not introduce `agent-skill-map.yaml`, `workflow-skill-map.yaml`, or `dependencies.yaml` in the first migration.

**Evidence**

- Skill metadata can define primary owner, compatible agents, and dependencies.
- Workflow YAML can define workflow skill references.
- Existing workflow YAML is already authoritative for workflow dependencies.

**Alternatives**

- Separate mapping files.
- Generated mapping indexes.

**Consequences**

- Fewer sources of truth.
- Agent-skill compatibility may be derived from metadata.
- A generated index can be added later if discovery performance requires it.

**Classification:** **Refactor** prior mapping proposal; **Introduce** derived discovery only when justified.

## ADR-006 — Use portable `SKILL.md` with platform adapters

**Status:** Proposed

**Decision:** `SKILL.md` is platform-neutral. Platform-specific loading and execution are handled by adapters.

**Evidence**

- Repository uses both Copilot instructions and Python orchestration.
- Copilot skill discovery is not tested.
- Adapter contract currently accepts agent ID and handoff JSON.

**Alternatives**

- Copilot-specific `SKILL.md`.
- A separate runtime engine for each platform.
- A generic skill interpreter.

**Consequences**

- Skills can be reused across platforms.
- Platform behavior remains explicit.
- A Copilot adapter is required before claiming Copilot skill execution.

**Classification:** **Introduce** portable skill package; **Extend** platform adapters.

## ADR-007 — Add optional workflow skill references

**Status:** Proposed

**Decision:** Workflow steps may include an optional `skills` list using one object format:

```yaml
skills:
  - skill_id: requirements-traceability
    required: true
    version: "1.0.0"
```

Existing workflow fields remain authoritative.

**Evidence**

- Workflow YAML already has agent, action, dependencies, output, template, and approval gate.
- Existing workflows do not reference skills.

**Alternatives**

- Replace workflow steps with skill steps.
- Create a separate workflow-skill map.
- Add a full skill contract to every workflow step.

**Consequences**

- Existing workflows remain backward compatible.
- Workflow skill references are explicit and reviewable.
- Skill metadata supplies detailed inputs and outputs.

**Classification:** **Extend** workflow schema; **Retain** workflow authority.

## ADR-008 — Preserve templates and governance

**Status:** Proposed

**Decision:** `templates/` and `governance/` remain separate from the skill layer.

**Evidence**

- Templates define artifact shape.
- Governance defines policy and approval.
- Existing workflow YAML references templates.

**Alternatives**

- Move templates into skill packages.
- Move governance into skills.
- Create a new knowledge directory immediately.

**Consequences**

- Existing project artifacts remain compatible.
- Skills reference templates and governance without owning them.
- A future `knowledge/` layer may be introduced only for genuine reuse.

**Classification:** **Retain** templates/governance; **Introduce** knowledge incrementally.

## ADR-009 — Preserve existing Copilot integration

**Status:** Proposed

**Decision:** Existing `.github/agents/`, `.github/prompts/`, and `.github/copilot-instructions.md` remain unchanged during the initial migration.

**Evidence**

- These files are current repository-native integration surfaces.
- Copilot skill discovery is untested.

**Alternatives**

- Replace agent profiles with skills.
- Rebuild prompts around skill-only execution.
- Create a new Copilot plugin.

**Consequences**

- Existing command behavior remains.
- Skill support can be tested separately.
- A platform adapter is needed before Copilot skill execution is claimed.

**Classification:** **Retain** existing Copilot integration; **Extend** after platform validation.

## ADR-010 — Start with five proof skills

**Status:** Proposed

**Decision:** The proof-of-concept catalog contains:

1. Requirements Traceability
2. Acceptance Criteria Authoring
3. Source Evidence Evaluation
4. Security Threat Model
5. Release Readiness

**Evidence**

- The five skills cover discovery, requirements, assurance, delivery, and cross-agent reuse.
- They expose metadata, dependencies, source evidence, security, approval, and release behavior.

**Alternatives**

- Implement the full catalog.
- Start with only one skill.
- Start with implementation-only skills.

**Consequences**

- Architectural coverage is broad without excessive scope.
- The proof skills can validate agent compatibility and workflow integration.
- Implementation remains incremental.

**Classification:** **Introduce** proof skills; **Retain** existing catalog.

## Decision summary

| Decision | Classification |
|---|---|
| Agent-first orchestration | **Retain** / **Extend** |
| Runtime/governance outside skills | **Retain** |
| Metadata source of truth | **Introduce** |
| Lightweight registry | **Introduce** |
| No separate mapping/dependency files initially | **Refactor** |
| Portable skill + platform adapter | **Introduce** / **Extend** |
| Optional workflow skill references | **Extend** |
| Templates/governance preserved | **Retain** |
| Existing Copilot integration preserved | **Retain** |
| Five proof skills | **Introduce** |
