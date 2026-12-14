# Skill Proof-of-Concept Specifications

## 1. Purpose

This document defines the five proof skills selected for architectural validation. The skills are specifications only and are not created in this blueprint.

## 2. Why these five skills

The five skills provide sufficient coverage because they:

- Span discovery, requirements, assurance, delivery, and cross-agent reuse.
- Validate source evidence and latest-information handling.
- Validate metadata, dependencies, and compatibility.
- Validate approval-sensitive behavior.
- Validate workflow integration.
- Validate agent-first orchestration.
- Exercise both document-generation and assessment capabilities.

## 3. Requirements Traceability

### Business purpose

Trace approved requirements to source evidence, architecture decisions, implementation tasks, tests, and outcomes.

### Primary owner

Business Analyst

### Compatible agents

- QA Engineer
- Project Manager / Delivery Manager
- Solution Architect

### Inputs

- Requirements artifact.
- Discovery evidence.
- Architecture decisions.
- Implementation task references.
- Test evidence.
- Delivered outcome references.

### Outputs

- Traceability matrix.
- Coverage gaps.
- Conflicting or missing links.
- Validation questions.
- Escalation list.

### Dependencies

**Skill dependencies**

- Optional `source-evidence-evaluation`.

**Runtime prerequisites**

- Project context.
- Requirements artifact.
- Source evidence, or an explicit blocked gap record.

**Governance requirements**

- `handoff-protocol`.
- Requirements approval state.

### References/templates

**Existing**

- `templates/business/functional-requirements.md`
- `templates/business/non-functional-requirements.md`
- `templates/business/acceptance-criteria.md`
- `governance/handoff-protocol.md`

**Proposed**

- A future traceability matrix template, if a reusable artifact shape is justified.

### Execution procedure

1. Read requirements and source evidence.
2. Assign stable requirement IDs.
3. Map source, decision, task, test, and outcome.
4. Mark missing or conflicting links.
5. Produce gaps and validation questions.
6. Return for Business Analyst review.

### Quality criteria

- Every requirement has a source or explicit gap.
- Every test link has evidence.
- Missing links are explicit.
- Assumptions are distinguishable from facts.

### Acceptance criteria

- Traceability matrix is complete for the selected requirements.
- All gaps are actionable.
- No evidence is invented.
- Agent and human approval state is preserved.

### Missing source evidence behavior

Source evidence is required by the skill contract. If it is missing:

- The skill lifecycle becomes `Blocked`.
- The workflow task becomes `Blocked`.
- The skill returns an explicit evidence-gap record.
- No traceability matrix is accepted.
- No evidence is invented.

### Cross-agent dependency behavior

The optional `source-evidence-evaluation` dependency is executed as follows:

- Business Analyst is not currently declared compatible with
  Source Evidence Evaluation.
- Nexus Command creates or associates a handoff to the owning
  Scope & Requirements Brainstorming agent or another explicitly compatible agent.
- The handoff includes task ID, requesting agent, receiving agent,
  dependency skill ID/version, task context, required inputs, expected output,
  acceptance criteria, evidence/provenance, execution status, and return result.
- The dependency output returns with source provenance and validation evidence.
- If the dependency is unavailable and no compatible agent exists, it may remain
  omitted because it is optional, but the omission and evidence gap are recorded.

### Test scenarios

- Complete traceability chain.
- Missing source evidence.
- Conflicting requirements.
- Missing test evidence.
- Unsupported requirement ID.

## 4. Acceptance Criteria Authoring

### Business purpose

Convert requirements and scenarios into measurable, testable acceptance criteria.

### Primary owner

Business Analyst

### Compatible agents

- QA Engineer

### Inputs

- Functional requirements.
- Non-functional requirements.
- User stories.
- Constraints.
- Test environment context.
- Edge-case and failure scenarios.

### Outputs

- Acceptance criteria.
- Testability questions.
- Ambiguity list.
- Suggested test evidence.

### Dependencies

**Skill dependencies**

- Optional `requirements-traceability`.

**Runtime prerequisites**

- Requirement, story, constraint, and test-context artifacts.
- Existing requirements-workflow normalization activity (`normalize-evidence`) as a workflow prerequisite.

**Governance requirements**

- Acceptance approval gate.

### References/templates

**Existing**

- `templates/business/acceptance-criteria.md`
- `templates/business/user-stories.md`
- `templates/engineering/test-cases.md`

**Proposed**

- No new template is required for the proof skill.

### Execution procedure

1. Read requirement and scenario.
2. Identify actors, preconditions, trigger, expected result, and failure.
3. Write measurable Given/When/Then criteria.
4. Identify ambiguity and missing evidence.
5. Return criteria for QA review.

### Quality criteria

- Criteria are measurable.
- Preconditions and expected results are explicit.
- Failure behavior is covered.
- No approval is implied.

### Acceptance criteria

- Every requirement has testable acceptance criteria or an explicit gap.
- Criteria are understandable by QA.
- Ambiguities are preserved.
- Human/QA approval state is not bypassed.

### Test scenarios

- Simple functional requirement.
- NFR with measurable threshold.
- Ambiguous requirement.
- Edge-case requirement.
- Missing test environment.

## 5. Source Evidence Evaluation

### Business purpose

Evaluate source authority, freshness, confidence, and applicability for current or latest considerations.

### Primary owner

Scope & Requirements Brainstorming

### Compatible agents

- Domain Expert
- Business Value Analyst

### Inputs

- Claim or consideration.
- Source candidates.
- Source access status.
- Applicable domain/industry context.
- Required freshness threshold.

### Outputs

- Source register.
- Authority, freshness, confidence, and applicability.
- Conflicting-source list.
- Unverified claim list.
- Validation questions.

### Dependencies

**Skill dependencies**

- None for the initial proof skill.

**Runtime prerequisites**

- Project context.
- External-source access when available.

**Governance requirements**

- Domain Expert escalation for regulated claims.

### References/templates

**Existing**

- `templates/business/scope-requirements-brainstorm.md`
- Existing domain and regulatory references, if available.

**Proposed**

- A future source-register template, only if the artifact shape is reused.

### Execution procedure

1. Identify the claim and required freshness.
2. Retrieve sources only when authorized.
3. Record title, URL, authority, publication/update date, access date.
4. Evaluate freshness and applicability.
5. Separate verified facts, assumptions, and unverified claims.
6. Escalate conflicts or regulated interpretation.

### Quality criteria

- Source date, authority, freshness, confidence, and access date are explicit.
- Unverified claims are labeled.
- Conflicting sources are preserved.
- No legal or regulatory advice is implied.

### Acceptance criteria

- Every latest claim has source metadata or an explicit unavailable-source note.
- Source freshness is explicit.
- Regulated claims are escalated.
- No source is invented.

### Test scenarios

- Authoritative current source.
- Old source.
- Conflicting sources.
- External source unavailable.
- Regulated claim.
- Unsupported current claim.

### External-source policy status

External-source policy is unresolved and must be decided before implementation.
The policy must cover permitted source types, source authority, source freshness,
provenance and citations, access-date recording, inaccessible sources,
conflicting evidence, unverified claims, and regulated/domain-sensitive escalation.
No external-source capability is claimed until validated.

## 6. Security Threat Model

### Business purpose

Identify assets, trust boundaries, threats, abuse cases, controls, and residual risks.

### Primary owner

Security Engineer

### Compatible agents

- Solution Architect
- Integration Engineer

### Inputs

- Architecture and data flow.
- Assets and classifications.
- Identity and access model.
- Trust boundaries.
- Integration and deployment context.

### Outputs

- Threat model.
- Abuse cases.
- Control recommendations.
- Vulnerability and residual-risk list.
- Security exception request when needed.

### Dependencies

**Skill dependencies**

- None for the initial proof skill.

**Runtime prerequisites**

- Architecture and data-flow context.
- Data classification.

**Governance requirements**

- Security policy.
- Human approval for security exceptions.

### References/templates

**Existing**

- `templates/assurance/security-assessment.md`
- `governance/security.md`
- `governance/approval-gates.md`

**Proposed**

- No new template is required for the proof skill.

### Execution procedure

1. Identify assets, actors, and trust boundaries.
2. Map data flows.
3. Identify threats and abuse cases.
4. Evaluate existing controls.
5. Prioritize findings.
6. Record residual risk and exception needs.

### Quality criteria

- Trust boundaries are explicit.
- Findings are evidence-based.
- Severity and remediation are clear.
- Security exceptions are not approved by the skill.

### Acceptance criteria

- Threat model covers the selected architecture.
- All high-risk findings have evidence.
- Residual risks and approval needs are explicit.
- No secret or customer-sensitive data is exposed.

### Test scenarios

- Complete architecture.
- Missing trust boundary.
- Unapproved data flow.
- Critical vulnerability.
- Security exception required.

## 7. Release Readiness

### Business purpose

Assess whether a release has sufficient evidence, controls, rollback, and operational readiness.

### Primary owner

Release Manager

### Compatible agents

- QA Engineer
- Security Engineer
- DevOps / Platform Engineer

### Inputs

- Release scope.
- Test evidence.
- Security evidence.
- Deployment plan.
- Rollback plan.
- Monitoring and operational readiness.
- Read-only workflow/governance approval state.

### Outputs

- Release readiness report.
- Evidence gaps.
- Residual risks.
- Approval request.
- Release recommendation.

### Dependencies

**Skill dependencies**

- None for the initial proof skill.

**Runtime prerequisites**

- QA test report.
- Security assessment.
- Deployment and rollback plans.
- Monitoring and operational-readiness evidence.

**Governance requirements**

- Production deployment approval gate.

### References/templates

**Existing**

- `templates/delivery/deployment-plan.md`
- `templates/delivery/rollback-plan.md`
- `templates/delivery/release-notes.md`
- `governance/approval-gates.md`

**Proposed**

- No new template is required for the proof skill.

### Execution procedure

1. Read release scope and evidence.
2. Check test, security, deployment, rollback, and monitoring readiness.
3. Identify missing or failed evidence.
4. Rank residual risks.
5. Produce a release recommendation.
6. Request human approval when required.

### Approval-state semantics

Approval state is read-only context. Release Readiness may complete the
assessment and produce an approval request or recommendation while production
approval remains pending.

Release Readiness does not grant production deployment authorization. The
workflow and governance layer must distinguish:

- Release readiness assessment.
- Approval request.
- Approval decision.
- Production deployment authorization.

The deployment workflow remains blocked until its authoritative production
deployment approval gate is satisfied.

### Quality criteria

- Evidence is explicit.
- Rollback is documented.
- Residual risks are clear.
- Readiness recommendation is not a production approval.

### Acceptance criteria

- Every readiness criterion is evaluated.
- Missing evidence is explicit.
- Production approval remains human-controlled.
- Release recommendation is traceable.

### Test scenarios

- Complete readiness evidence.
- Failed test evidence.
- Missing rollback.
- Security exception.
- Production approval absent.

## 8. Proof-skill coverage

The five skills validate:

- Metadata and `SKILL.md` structure.
- Agent-skill compatibility.
- Skill dependencies.
- Workflow references.
- Source freshness and authority.
- Approval-sensitive behavior.
- Runtime evidence.
- Context and state preservation.
- Backward compatibility.

No skill files are created by this blueprint.
