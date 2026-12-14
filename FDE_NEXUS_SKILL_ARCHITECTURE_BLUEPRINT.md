# FDE NEXUS Skill Architecture Blueprint

## 1. Purpose

This document defines the target architecture for adding a dedicated Nexus Skills Layer to FDE NEXUS. It consolidates the previous architecture assessments and refines them against the current repository.

This is a documentation and decision blueprint only. It does not create skills, modify agent definitions, modify workflow YAML, or change orchestration code.

## 2. Repository evidence

The following repository components were inspected:

- [Agent registry](../../agents/registry.yaml)
- [Agent specifications](../../agents/)
- [Copilot agent profiles](../../.github/agents/)
- [Copilot prompts](../../.github/prompts/)
- [Copilot instructions](../../.github/copilot-instructions.md)
- [Workflow contracts](../../workflows/)
- [Templates](../../templates/)
- [Governance](../../governance/)
- [Integration configuration](../../integrations/)
- [Orchestrator](../../scripts/nexus_orchestrator.py)
- [Tests](../../tests/)
- [Architecture](../../ARCHITECTURE.md)
- [Orchestration guide](../../ORCHESTRATION.md)
- [Workflow catalog](../../WORKFLOW_CATALOG.md)
- [Project context](../../PROJECT_CONTEXT.md)
- [RAG demonstration](../../projects/rag-knowledge-assistant/)
- Previous assessment reports at repository root

## 3. Confirmed current architecture

### 3.1 Implemented capabilities

The repository currently provides:

- Nexus Command as a Markdown specification and repository-native Copilot profile.
- 24 registered roles: Nexus Command plus 23 specialist agents.
- Independently maintained full agent specifications under `agents/<domain>/`.
- Repository-native Copilot profiles under `.github/agents/`.
- Repository-native prompt entry points under `.github/prompts/`.
- Ten lifecycle workflow contracts under `workflows/`.
- Keyword-based objective-to-agent selection in `integrations/agent-selection.yaml`.
- A deterministic Python orchestrator in `scripts/nexus_orchestrator.py`.
- Adapter-based agent execution.
- Dependency-aware plan expansion.
- Thread-pool parallel execution for ready steps.
- Retry, failure, approval blocking, resume, status, and state persistence.
- Handoff, approval, quality, and security governance.
- Reusable Markdown templates.
- End-to-end RAG demonstration and validation.

### 3.2 Confirmed gaps

The repository does not currently contain:

- A centralized skill catalog.
- `SKILL.md` definitions.
- Skill metadata.
- Skill dependency metadata.
- Agent-to-skill compatibility records.
- Workflow-to-skill references.
- Skill discovery or loading.
- Skill execution tracking.
- Skill-specific validation.
- A centralized `knowledge/` directory.

### 3.3 Agent-definition locations

The repository has two agent-definition locations:

1. `agents/<domain>/<agent-id>.md` — full role specification.
2. `.github/agents/<agent-id>.agent.md` — repository-native Copilot profile.

The profiles are concise entry points that reference the full specification. No generator or generation marker was found. They are independently maintained files, not generated copies of the full specifications.

The profile and specification contain overlapping role identity and description. This is a duplication risk, but it is not a complete duplicate of the full specification.

### 3.4 Evidence-based correction to prior reports

The previous assessment reports are inputs, not authoritative decisions.

- `agents/registry.yaml` is the authoritative catalog count: 24 entries.
- `ARCHITECTURE.md` still describes 22 specialists plus Nexus Command, which is stale relative to the registry.
- The previous proposed `agent-skill-map.yaml`, `workflow-skill-map.yaml`, and `dependencies.yaml` files are not required initially.
- Skill metadata should own skill identity, description, dependencies, primary owner, and compatible agents.
- Existing workflow YAML should remain authoritative for workflow skill references.
- Existing project/runtime state should remain authoritative for execution state.

## 4. Target logical architecture

The target remains a five-level logical architecture:

```mermaid
flowchart TB
    U[User Request] --> NC[Nexus Command]

    NC --> A[Nexus Agents]
    A --> S[Nexus Skills]
    S --> K[Nexus Knowledge]

    NC --> W[Nexus Workflows]
    W --> A
    W --> S
    W --> K

    G[Governance] --> NC
    G --> A
    G --> W
    G --> S

    PC[Project Context] --> NC
    PC --> A
    PC --> S
    PC --> W

    I[Integrations / Platform Adapters] --> NC
    I --> A
    I --> S

    R[Runtime / State / Observability] --> NC
    R --> W
    R --> S

    T[Testing / Validation] --> NC
    T --> A
    T --> S
    T --> W
```

The layers are logical boundaries, not independent execution engines.

The five levels are an architectural grouping, not an execution sequence.
The actual execution sequence remains agent-first and workflow-governed:
workflow activity selects the responsible agent, Nexus Command coordinates
resolution and handoffs, and the adapter loads skill instructions only after
compatibility and dependency checks.

## 5. Layer responsibilities and interfaces

### 5.1 Nexus Command — orchestration

**Responsibilities**

- Interpret user requests.
- Identify project, lifecycle phase, workflow, and execution mode.
- Select the appropriate specialist agent.
- Determine required skills for that agent and task.
- Resolve skill metadata and dependencies.
- Coordinate workflow activity, handoffs, approvals, and context updates.
- Validate outputs and record evidence.

**Interfaces**

- Reads `PROJECT_CONTEXT.md`, agent registry, workflow YAML, governance, and skill registry.
- Writes execution plans, handoffs, approval requests, and context/state updates.
- Does not become a skill owner.

### 5.2 Nexus Agents — professional roles

**Responsibilities**

- Preserve professional identity, authority, judgment, accountability, and escalation.
- Use skills as reusable capabilities.
- Validate skill outputs within professional context.
- Produce role-owned deliverables.

**Interfaces**

- Agent specifications remain in `agents/<domain>/`.
- Repository-native profiles remain in `.github/agents/`.
- Agent registry remains in `agents/registry.yaml`.
- Agent-skill compatibility is resolved from skill metadata.

### 5.3 Nexus Skills — reusable capabilities

**Responsibilities**

- Provide bounded, reusable instructions and procedures.
- Define inputs, outputs, dependencies, quality criteria, and safety constraints.
- Reuse references and templates.
- Produce evidence that an agent can validate.

**Interfaces**

- Portable `SKILL.md` and metadata.
- Lightweight skill registry index.
- Platform adapter for loading skill instructions and executing through the selected agent.
- No independent professional authority.
- No direct approval bypass.

### 5.4 Nexus Workflows — lifecycle processes

**Responsibilities**

- Define activity sequencing.
- Define dependencies and parallel/sequential execution.
- Define approval gates.
- Define handoffs and completion conditions.
- Reference optional skills at activity level.

**Interfaces**

- Existing workflow YAML remains authoritative.
- Workflow step retains `agent`, `depends_on`, `output`, `template`, and `approval_gate`.
- Optional `skills` references use one object format with `skill_id`, `required`,
  and an optional exact `version` pin.

### 5.5 Nexus Knowledge — references and domain knowledge

**Responsibilities**

- Provide reusable facts, standards, references, domain rules, and patterns.
- Supply skill and agent context.
- Preserve template separation.

**Interfaces**

- Existing `templates/` remains for artifact shape.
- Existing `governance/` remains for policy.
- Existing agent specifications remain for role knowledge.
- A future `knowledge/` directory is introduced only for genuine reusable knowledge.

## 6. Cross-cutting capabilities

### Governance

Governance remains outside the skill layer:

- Approval gates.
- Handoff rules.
- Security rules.
- Quality standards.
- Human authority.

Skills may declare `required_controls`, but governance performs enforcement.
Workflow `approval_gate` declarations remain authoritative.

Governance dependencies identify prerequisites such as the handoff protocol or
applicable governance procedure. Required controls identify mandatory controls
that must be enforced, such as evidence validation, security review, mandatory
handoffs, or approval. The two fields may refer to overlapping governance
mechanisms, but required controls are operational obligations and governance
dependencies are availability/resolution prerequisites. The governance/runtime
layer owns enforcement and may block execution when either prerequisite or control
is missing. A skill cannot waive or approve a control.

### Project context

Project context remains:

- Git-tracked Markdown for durable project information.
- `.nexus/` runtime state for orchestration evidence.
- Handoff packets for task context.

Skills receive context but do not own project state.

Context ownership is explicit:

- Nexus Command coordinates and authorizes context updates under workflow rules.
- The specialist agent produces or recommends context changes.
- The runtime records execution state, handoffs, and evidence.
- The context-update operation applies accepted artifacts to durable project Markdown.
- Governance enforces required approval before governed updates.

Runtime state, handoff evidence, and durable project context are separate
records. Durable project context is not modified automatically merely because
a skill or agent generated an output.

### Integrations

Existing adapters remain:

- Platform-specific Copilot adapter future work.
- A future skill-capable adapter extends the existing adapter contract.
- Existing agent-only adapters remain valid.

### Runtime

The existing orchestrator remains the execution authority:

- Workflow plan.
- Dependency scheduling.
- Thread-pool parallel execution.
- Retry and resume.
- Approval blocking.
- State and log persistence.

### Security

Security remains a cross-cutting policy:

- Secret and customer-data handling.
- Tool permission boundaries.
- Reference path validation.
- External-source freshness and authority.
- Approval for high-risk actions.

### Testing

Testing remains:

- Existing regression tests.
- New skill catalog tests.
- Agent-skill compatibility tests.
- Workflow-skill integration tests.
- Platform validation tests.

## 7. Agent-first execution model

The default execution model remains:

1. Understand the request.
2. Identify the lifecycle workflow or task.
3. Select the appropriate specialist agent.
4. Determine the skills required by that agent and task.
5. Resolve relevant skill metadata and dependencies.
6. The platform adapter loads instructions and references into the selected agent context.
7. Execute the task through the selected agent.
8. Validate outputs.
9. Record execution evidence.
10. Update project context through an explicit controlled operation.
11. Coordinate handoffs and approvals.

Skill-first execution is not recommended for the existing architecture.

### Multi-skill execution state

A workflow step may reference more than one skill. State is represented per skill
and remains independent from workflow-task and approval state.

Each skill execution record should identify:

- Skill ID and exact version.
- Selection, loading, execution, and validation status.
- Attempt count.
- Input and output references.
- Validation result.
- Error/failure details.
- Execution evidence and provenance.

Multiple approval gates should use approval state keyed by gate ID. Skill success
does not complete a workflow task or authorize approval. A pending approval does
not make a skill failed, and a failed workflow task does not erase successful
skill evidence.

## 8. Capability classification

| Capability | Classification | Rationale | Responsible component |
|---|---|---|---|
| Agent selection | Runtime operation | Cross-cutting routing concern | Nexus Command / orchestrator |
| Workflow planning | Runtime operation | Sequence and dependency concern | Nexus Command / orchestrator |
| Handoff creation | Runtime operation | Task-contract and evidence concern | Nexus Command / orchestrator |
| Approval request and enforcement | Governance control | Human authority and policy | Governance / Nexus Command |
| Context persistence | Runtime operation | State and project-context concern | Runtime / context manager |
| Execution-state management | Runtime operation | Retry, resume, status, and evidence | Orchestrator |
| Generic output validation | Runtime operation | Common acceptance and schema validation | Orchestrator / validation module |
| Workflow completion criteria | Workflow authority | Lifecycle deliverables and acceptance conditions | Workflow YAML |
| Workflow completion tracking | Runtime operation | Records and evaluates completion against workflow criteria | Orchestrator / runtime |
| Requirements traceability | Skill | Bounded, reusable capability | Business Analyst primary owner |
| Acceptance criteria authoring | Skill | Bounded, reusable capability | Business Analyst primary owner |
| Source evidence evaluation | Skill | Bounded, reusable capability | Scope/Requirements Brainstorming primary owner |
| Security threat modelling | Skill | Bounded, reusable capability | Security Engineer primary owner |
| Technical design review | Skill | Bounded, reusable capability | Solution Architect primary owner; Technical Lead is compatible reviewer |
| Test case generation | Skill | Bounded, reusable capability | QA Engineer primary owner |
| API contract analysis | Skill | Bounded, reusable capability | Integration Engineer primary owner |
| Release readiness assessment | Skill | Bounded, reusable capability | Release Manager primary owner |
| Architecture judgment | Agent responsibility | Professional accountability | Solution Architect / Technical Lead |
| Security exception recommendation | Agent responsibility | Professional security authority | Security Engineer |
| Release decision recommendation | Agent responsibility | Professional release authority | Release Manager |
| Domain/legal judgment | Agent responsibility | Professional domain authority | Domain Expert / human reviewer |
| Artifact shape | Template/output artifact | Structure only | Templates |
| Standards and domain facts | Knowledge/reference | Reusable information | Knowledge layer |

For proposed future skills, exactly one primary owner must be identified.
Compatible agents may reuse the skill but do not become additional primary owners.
The approved proof-skills and future candidates must not be intermixed.

## 9. Single source of truth

| Information | Authoritative location |
|---|---|
| Skill identity and description | Skill metadata |
| Skill instructions | `SKILL.md` |
| Skill dependencies | Skill metadata (`dependencies.skills`) |
| Runtime prerequisites | Skill metadata (`dependencies.runtime`) |
| Governance requirements | Skill metadata (`dependencies.governance`) |
| Primary owner | Skill metadata |
| Compatible agents | Skill metadata |
| Workflow skill references | Existing workflow YAML |
| Workflow approval gate | Existing workflow YAML |
| Skill required controls | Skill metadata (`required_controls`) |
| Skill catalog/discovery index | `skills/registry.yaml` (skill ID and paths only) |
| Execution state | Existing project/runtime state |
| Agent responsibilities | Existing agent definitions |
| Governance rules | Existing `governance/` files |
| Artifact shape | Existing `templates/` |
| Domain/engineering knowledge | Existing agent/spec/references initially; future `knowledge/` |

The three dependency types have different resolvers:

- `dependencies.skills` resolves executable skill packages.
- `dependencies.runtime` validates runtime prerequisites.
- `dependencies.governance` validates policy requirements.

Runtime and governance prerequisites are not executable skills.

The following separate files are not recommended initially:

- `agent-skill-map.yaml`
- `workflow-skill-map.yaml`
- `dependencies.yaml`

They would duplicate metadata and workflow references. A derived index may be generated later if discovery performance or platform constraints require it.

## 10. Portable skills and platform execution

A skill package is portable when:

- `SKILL.md` contains platform-neutral instructions.
- Metadata contains machine-readable contract fields.
- References and templates are repository-relative.
- Platform-specific behavior is isolated in adapters.

The repository does not currently prove GitHub Copilot skill discovery or execution. Therefore:

- `SKILL.md` creation alone does not imply Copilot discovery.
- Copilot platform behavior must be tested.
- Platform limitations must be documented.
- Agent-first execution remains the compatibility baseline.

## 11. Incremental knowledge migration

The target should not move existing templates or governance files immediately.

Initially:

- Preserve `templates/`.
- Preserve `governance/`.
- Preserve existing agent references.
- Allow skills to reference existing assets.
- Introduce `knowledge/` only for genuinely reusable facts, standards, and domain references.

The future knowledge layer should not duplicate templates or governance.

## 12. Architectural decisions

The following decisions are recommended:

1. **Retain** existing agent-first orchestration.
2. **Retain** existing workflow authority.
3. **Retain** existing agent specifications and profiles.
4. **Introduce** portable skill specifications and metadata.
5. **Extend** workflow YAML with optional skill references.
6. **Extend** handoff/state/log with optional skill evidence.
7. **Refactor** agent instructions only after skill proof.
8. **Extend** the existing adapter contract with skill-loading capability only when tested.
9. **Retain** existing templates and governance.
10. **Introduce** centralized knowledge only incrementally.

## 13. Risks and unresolved questions

### Risks

- Skill overuse may add context without architectural value.
- Metadata duplication may create drift.
- Platform-specific behavior may differ.
- Agent authority may be blurred by skill instructions.
- Skill references may duplicate workflow dependencies.
- External latest-source access may be unavailable.
- Context/state schema changes may break compatibility.

### Unresolved questions

- Which Copilot runtime supports skill discovery and loading?
- Does the active platform support session-level skill context?
- Is a derived skill index required for discovery performance?
- Which proof skill should be enabled first in a real workflow?
- Cross-agent dependency behavior must be tested before catalog expansion.
- Should skill execution evidence be stored in `.nexus/`, Git-tracked project artifacts, or both?
- Which external-source policy applies to source-evidence evaluation?

## 14. Completion criteria for blueprint approval

The architecture is ready for human review when:

- The target architecture is consistent with current repository evidence.
- Agent-first orchestration remains intact.
- Runtime and governance operations are not misclassified as skills.
- The skill specification is portable and platform-neutral.
- Workflow integration remains backward compatible.
- The five proof skills provide sufficient architectural coverage.
- Migration phases have measurable acceptance criteria.
- No implementation files are modified.
