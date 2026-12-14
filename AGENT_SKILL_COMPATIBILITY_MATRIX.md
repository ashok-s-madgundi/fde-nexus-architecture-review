# Agent-Skill Compatibility Matrix

## 1. Purpose

This document defines the many-to-many relationship between agents and skills. It preserves agent authority and defines where skills may be reused.

## 2. Relationship rules

- One skill has one primary owning agent.
- A skill may be compatible with multiple agents.
- Compatible agents may execute the skill only within their role authority.
- A skill does not grant approval authority.
- Agent-specific judgment remains with the agent.
- Workflow and governance rules still apply.

## 3. Approved proof-skill compatibility

This table is the authoritative compatibility scope for the five proof skills.

| Skill | Primary owner | Compatible agents | Required inputs | Expected outputs | Execution boundary | Approval/validation |
|---|---|---|---|---|---|---|
| Requirements Traceability | Business Analyst | QA Engineer, Project Manager / Delivery Manager, Solution Architect | Requirements, source evidence, decisions/tasks/tests | Traceability matrix, gaps, questions | Trace links; do not approve requirements or invent evidence | Requirements approval; Business Analyst validates interpretation |
| Acceptance Criteria Authoring | Business Analyst | QA Engineer | Requirements, user stories, constraints, test context | Acceptance criteria, testability questions | Author criteria; do not approve acceptance | Human/QA approval; QA validates testability |
| Source Evidence Evaluation | Scope & Requirements Brainstorming | Domain Expert, Business Value Analyst | Claim, source candidates, context, freshness requirement | Source register, authority/freshness/confidence, gaps | Evaluate source quality; do not provide legal/regulatory advice | Domain or human review for regulated claims |
| Security Threat Model | Security Engineer | Solution Architect, Integration Engineer | Architecture, data flow, assets, trust boundaries, identity model | Threat model, abuse cases, controls, residual risks | Model threats; do not approve security exceptions | Security Engineer review; human approval for exception |
| Release Readiness | Release Manager | QA Engineer, Security Engineer, DevOps / Platform Engineer | Release scope, test/security evidence, deployment/rollback, operational readiness | Readiness report, gaps, approval request | Assess readiness; do not approve production deployment | Human production deployment approval |

## 4. Future candidate inventory — not approved compatibility

The following inventory is a proposed catalog only. It does not approve skill
implementation or compatibility. Compatibility for the five proof skills is
defined only in the table above.

The inventory may mention `requirements-normalization` only as an unapproved
future candidate. The existing `normalize-evidence` requirements workflow step
is not a proof skill and is not authorized for extraction or replacement.

| Agent | Primary skill ownership | Compatible skills | Execution boundaries |
|---|---|---|---|
| Nexus Command | No skill ownership | No approved skill compatibility; routing, planning, handoff, approval, validation, context, and state remain runtime operations | Control-plane authority; no professional domain judgment |
| Customer Discovery | `stakeholder-analysis`, `process-mapping`, `evidence-capture` | `scenario-brainstorming` | Discovery and evidence; no scope approval |
| Scope & Requirements Brainstorming | `scenario-brainstorming`, `scope-alternative-analysis`, `source-evidence-evaluation` | `requirements-normalization`, `requirements-traceability` | Divergent exploration; no final requirement approval |
| Business Analyst | `requirements-normalization`, `requirements-traceability`, `functional-requirement-authoring`, `nfr-authoring`, `acceptance-criteria-authoring` | `domain-terminology-validation` | Requirements authoring and traceability; human approval remains separate |
| Domain Expert | `domain-terminology-validation`, `domain-rule-validation` | `source-evidence-evaluation`, `requirements-traceability` | Domain validation; no legal advice |
| Solution Architect | `architecture-principles`, `component-interface-design`, `tradeoff-analysis`, `architecture-decision-record` | `requirements-traceability`, `security-threat-model`, `architecture-review-checklist` | Architecture recommendation; human approval required |
| Data Architect | `data-model-design`, `data-lineage-contract`, `data-governance` | `requirements-traceability`, `security-threat-model` | Data architecture recommendation |
| AI/ML Architect | `rag-architecture`, `model-evaluation-plan`, `ai-governance`, `fallback-design` | `source-evidence-evaluation`, `security-threat-model` | AI architecture recommendation |
| Backend Engineer | `api-implementation`, `backend-test`, `build-evidence` | `api-contract-authoring`, `test-case-authoring`, `requirements-traceability` | Approved implementation only |
| Frontend Engineer | `frontend-implementation`, `accessibility-check`, `component-test` | `api-contract-authoring`, `test-case-authoring` | Approved UI implementation only |
| Data Engineer | `data-ingestion`, `data-transformation`, `data-quality-check`, `data-reconciliation` | `data-lineage-contract`, `requirements-traceability` | Approved data implementation only |
| AI/ML Engineer | `prompt-implementation`, `rag-implementation`, `ai-evaluation`, `fallback-implementation` | `model-evaluation-plan`, `security-threat-model`, `test-case-authoring` | Approved AI implementation only |
| Integration Engineer | `api-contract-authoring`, `auth-integration`, `retry-idempotency`, `integration-test` | `security-threat-model`, `requirements-traceability` | Approved integration only |
| QA Engineer | `test-strategy`, `test-case-authoring`, `test-execution`, `defect-consolidation`, `acceptance-validation` | `requirements-traceability`, `acceptance-criteria-authoring` | Test execution and evidence; no production approval |
| Security Engineer | `security-threat-model`, `security-assessment`, `vulnerability-prioritization`, `security-exception` | `requirements-traceability`, `release-readiness` | Security assessment and exception recommendation |
| Performance/Reliability | `performance-test`, `capacity-analysis`, `slo-design`, `observability-check` | `requirements-traceability`, `release-readiness` | Authorized test execution |
| DevOps/Platform | `infrastructure-as-code`, `ci-cd-pipeline`, `monitoring-configuration`, `rollback-automation` | `release-readiness`, `security-threat-model` | Approved infrastructure and deployment preparation |
| Release Manager | `release-readiness`, `deployment-plan`, `rollback-plan`, `release-notes` | `requirements-traceability`, `security-assessment` | Readiness recommendation; no production approval |
| Customer Success | `demo-plan`, `training-material`, `onboarding-plan`, `feedback-capture`, `adoption-plan` | `kpi-baseline`, `business-value-assessment` | Approved scope and external communication authorization |
| Technical Documentation | `technical-documentation-sync`, `api-documentation`, `runbook-authoring`, `user-guide-authoring` | `requirements-traceability`, `test-case-authoring` | Verified evidence only |
| Production Support | `incident-analysis`, `root-cause-analysis`, `operational-knowledge-update` | `release-readiness`, `performance-test` | Evidence-based incident analysis |
| Business Value Analyst | `kpi-baseline`, `roi-analysis`, `business-value-assessment`, `optimization-opportunity` | `source-evidence-evaluation`, `requirements-traceability` | Evidence and assumptions; no unsupported claims |
| Project Manager / Delivery Manager | `work-breakdown`, `dependency-analysis`, `roadmap`, `raid-log`, `status-report` | `requirements-traceability`, `release-readiness` | Delivery management; no scope approval |
| FDE Technical Lead | `technical-review`, `cross-domain-conflict-resolution`, `engineering-consistency-check` | `requirements-traceability`, `security-threat-model`, `architecture-review-checklist` | Technical recommendation and escalation |

## 5. Skills that remain runtime or governance operations

The following are not skill candidates:

- Agent selection.
- Workflow planning.
- Handoff creation.
- Approval enforcement.
- Context persistence.
- Execution-state management.
- Generic output validation.
- Workflow completion tracking.

These are runtime or governance responsibilities.

## 6. Compatibility validation

For every agent-skill relationship:

- Primary owner and compatible agents must exist in `agents/registry.yaml`.
- Skill inputs must match the agent's available context.
- Skill outputs must match the workflow or handoff contract.
- Approval requirements must remain in governance.
- The agent must retain final professional judgment.
- The skill must not bypass workflow dependencies.

## 6.1 Cross-agent skill dependencies

For any skill dependency:

- If the requesting agent is compatible with the dependency skill, it may execute
  the dependency under the same-agent case.
- Otherwise Nexus Command creates or associates a handoff/task for the dependency
  owner or another compatible agent.
- The dependency handoff must preserve task ID, requesting agent, receiving agent,
- dependency skill ID and exact version,
  required input context, expected output, acceptance criteria, and provenance.
- It must also preserve execution status and the return result.
- The dependency output must be validated and returned to the requesting agent.
- Required dependencies block the requesting workflow task when no valid
  execution path exists.
- Optional dependencies may omit the contribution only under explicitly
  documented fallback policy, with evidence.

## 7. Recommendation classification

- **Retain:** agent responsibility and authority.
- **Introduce:** proof-skill compatibility metadata.
- **Extend:** existing agent profiles only after platform validation.
- **Refactor:** duplicated embedded capability instructions after proof.
- **Deprecate:** no agent instruction during the initial migration.
