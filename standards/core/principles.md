# Core Engineering Principles

## Purpose

This document establishes the fundamental engineering principles of the Engineering Standards Framework.

These principles guide software design, implementation, maintenance, architectural decisions, and engineering trade-offs.

They are technology-independent and apply across software engineering domains.

More specific standards may define concrete requirements and implementation conventions based on these principles.

Engineering principles must not be applied mechanically or independently of relevant project requirements, constraints, risks, and applicable mandatory standards.

---

## PRN-001: Prefer simplicity

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software design, implementation, architecture, and engineering processes.

### Requirement

Engineering solutions SHOULD minimize unnecessary complexity while satisfying applicable functional, quality, security, and operational requirements.

### Rationale

Unnecessary complexity increases implementation costs, cognitive load, defect risk, maintenance effort, and the difficulty of future changes.

The simplest adequate solution is generally easier to understand, verify, operate, and maintain.

### Exceptions

Additional complexity may be justified by demonstrated requirements, meaningful risk reduction, or measurable engineering benefits.

### Enforcement

Architecture review, code review, and evaluation of significant engineering decisions.

### Implementation Guidance

Simplicity does not mean minimizing lines of code or avoiding all abstractions.

A solution should be evaluated according to its overall conceptual, implementation, and operational complexity.

---

## PRN-002: Maintain proportionality

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Architecture, implementation, infrastructure, tooling, and development processes.

### Requirement

Engineering solutions and processes SHOULD be proportionate to the requirements, complexity, risks, and expected lifecycle of the system.

### Rationale

Overengineering increases development and maintenance costs, while insufficient engineering can introduce unacceptable reliability, security, and scalability risks.

Proportionate solutions balance engineering investment against actual needs.

### Exceptions

No predefined exceptions. Deviations are governed by the Engineering Standards Specification.

### Enforcement

Architecture review, technical planning, and evaluation of engineering costs and risks.

### Examples

#### Compliant

Using a modular monolith for an application whose requirements do not justify independently deployed services.

#### Noncompliant

Introducing distributed infrastructure solely because it is considered a modern architectural practice, without identifying a corresponding requirement.

---

## PRN-003: Maintain a single authoritative source of knowledge

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Business rules, configuration, constants, contracts, schemas, and other authoritative engineering knowledge.

### Requirement

Each authoritative piece of engineering or business knowledge SHOULD have a clearly identifiable source of truth.

### Rationale

Independent representations of the same knowledge may diverge, resulting in inconsistent behavior, defects, and increased maintenance effort.

### Exceptions

Multiple representations may be necessary for interoperability, performance, isolation, availability, or technology boundaries when their ownership and synchronization mechanisms are explicitly defined.

### Enforcement

Code review, architecture review, contract validation, and automated consistency checks where practical.

### Implementation Guidance

This principle concerns duplicated knowledge rather than every occurrence of similar code.

Independent implementations that happen to be structurally similar do not necessarily represent duplicated knowledge.

Generated representations, caches, replicas, and projections are compatible with this principle when their relationship to the authoritative source is clear.

---

## PRN-004: Separate concerns

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software systems, modules, components, functions, and engineering processes.

### Requirement

Distinct engineering responsibilities SHOULD be separated when doing so improves comprehensibility, maintainability, verifiability, or independent evolution.

### Rationale

Combining unrelated responsibilities increases coupling, complicates changes, and makes behavior more difficult to understand and verify.

### Exceptions

Responsibilities may remain together when separation would introduce disproportionate complexity without meaningful engineering benefit.

### Enforcement

Architecture review, code review, and architectural dependency analysis where practical.

### Implementation Guidance

Separation of concerns does not require every application to adopt a particular number of architectural layers.

Responsibilities should be separated according to meaningful boundaries rather than arbitrary structural conventions.

---

## PRN-005: Maintain high cohesion

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software modules, components, classes, functions, and related organizational units.

### Requirement

Responsibilities and behavior that contribute to a common purpose SHOULD be organized together.

### Rationale

High cohesion improves discoverability, comprehensibility, maintainability, and the ability to modify related behavior consistently.

### Exceptions

Responsibilities may be distributed when required by security boundaries, deployment constraints, technology limitations, or other justified architectural considerations.

### Enforcement

Architecture review and code review.

### Related Rules

- PRN-004

---

## PRN-006: Minimize unnecessary coupling

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software components, modules, services, systems, and external integrations.

### Requirement

Dependencies between independently evolving components SHOULD be limited to those necessary to satisfy their responsibilities.

### Rationale

Unnecessary coupling increases the impact of changes, complicates testing, reduces implementation flexibility, and increases the risk of unintended behavior.

### Exceptions

Additional coupling may be justified when reducing it would introduce disproportionate abstraction, operational complexity, or performance costs.

### Enforcement

Architecture review, code review, and dependency analysis where practical.

### Implementation Guidance

Loose coupling does not require an abstraction or interface for every dependency.

Dependencies should be evaluated according to their stability, ownership, change frequency, and impact on the consuming component.

---

## PRN-007: Prefer explicit behavior

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software behavior, dependencies, configuration, contracts, and engineering decisions.

### Requirement

Behavior, dependencies, assumptions, and constraints that materially affect correctness or maintainability SHOULD be explicit and discoverable.

### Rationale

Hidden dependencies and implicit assumptions make software more difficult to understand, modify, verify, and diagnose.

### Exceptions

Established conventions and abstractions may encapsulate implementation details when their behavior remains predictable and appropriately documented.

### Enforcement

Code review, architecture review, and documentation review.

### Implementation Guidance

Explicitness should focus on information necessary to understand and safely use an implementation.

Exposing every internal implementation detail is neither required nor desirable.

---

## PRN-008: Avoid speculative implementation

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Software functionality, abstractions, infrastructure, and architectural capabilities.

### Requirement

Engineering capabilities SHOULD NOT be implemented solely to address hypothetical future requirements that lack sufficient justification.

### Rationale

Speculative implementation increases complexity, maintenance costs, and the likelihood of developing solutions that do not match eventual requirements.

### Exceptions

Anticipatory implementation may be justified by credible planned requirements, significant future migration costs, regulatory obligations, security considerations, or difficult-to-reverse architectural decisions.

### Enforcement

Technical planning, architecture review, and code review.

### Implementation Guidance

Avoiding speculative implementation does not prohibit designing software to remain reasonably adaptable.

Extensibility should be introduced when its expected value justifies its present cost.

---

## PRN-009: Prefer established consistency

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Architecture, implementation patterns, naming, project structure, tooling, and development processes.

### Requirement

Engineering decisions SHOULD follow established project conventions when those conventions remain technically appropriate.

### Rationale

Consistency reduces cognitive load, improves discoverability, simplifies maintenance, and supports collaboration between developers and AI agents.

### Exceptions

Deviation may be justified when an established convention is unsuitable, incorrect, insecure, obsolete, or materially inferior to an alternative.

### Enforcement

Code review, architecture review, and automated convention checks where practical.

### Implementation Guidance

Consistency should not preserve defective practices.

When an established convention requires improvement, the replacement should be evaluated and introduced deliberately rather than through uncontrolled local variations.

---

## PRN-010: Preserve required correctness

**Status:** Draft

**Requirement level:** MUST

**Scope:** Software behavior, business operations, data handling, and system state transitions.

### Requirement

Engineering implementations MUST preserve applicable behavioral requirements, data invariants, and system constraints.

### Rationale

Software that violates its required behavior or invariants may cause data corruption, incorrect business outcomes, security failures, and loss of reliability.

Implementation convenience does not justify knowingly violating applicable correctness requirements.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Automated testing, contract validation, invariant verification, static analysis, and engineering review as appropriate.

### Implementation Guidance

Correctness is evaluated against applicable requirements and explicitly accepted behavior.

This principle does not imply that software can be guaranteed to contain no defects.

Approximate, probabilistic, or eventually consistent behavior may be valid when explicitly supported by the applicable requirements.

---

## PRN-011: Consider long-term maintainability

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software design, implementation, infrastructure, tooling, and technical documentation.

### Requirement

Engineering decisions SHOULD consider the expected cost and difficulty of understanding, modifying, verifying, operating, and maintaining the resulting solution throughout its anticipated lifecycle.

### Rationale

Initial implementation cost represents only part of the total cost of software ownership.

Solutions that are difficult to maintain may increase defect rates, slow future development, and create dependency on specialized knowledge.

### Exceptions

Short-lived prototypes, experiments, and explicitly temporary implementations may prioritize delivery speed when their limitations and intended lifecycle are understood.

### Enforcement

Architecture review, code review, and technical planning.

---

## PRN-012: Base significant decisions on evidence

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Significant architectural, implementation, performance, infrastructure, and technology decisions.

### Requirement

Significant engineering decisions SHOULD be supported by evidence proportionate to their expected impact, uncertainty, and risk.

### Rationale

Decisions based solely on assumptions, popularity, or personal preference may introduce unnecessary complexity, costs, and technical limitations.

### Exceptions

Decisions may proceed under uncertainty when obtaining additional evidence is impractical and the associated risks are understood.

### Enforcement

Architecture review, technical planning, and review of significant engineering decisions.

### Implementation Guidance

Relevant evidence may include:

- Established requirements.
- Existing system behavior.
- Official technical documentation.
- Measurements and benchmarks.
- Prototypes and experiments.
- Production observations.
- Previous engineering experience.
- Risk and cost assessments.

The required depth of investigation should remain proportionate to the decision.

---

## PRN-013: Incorporate security and privacy by design

**Status:** Draft

**Requirement level:** MUST

**Scope:** Software systems, architecture, implementation, data handling, infrastructure, and operational processes.

### Requirement

Engineering activities MUST address applicable security and privacy requirements throughout the design, implementation, verification, deployment, and maintenance of software systems.

### Rationale

Security and privacy weaknesses introduced during design and implementation may be difficult or costly to correct after deployment.

Early consideration reduces avoidable risks and supports appropriate protection throughout the system lifecycle.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

Exceptions cannot authorize violations of binding external obligations.

### Enforcement

Security review, privacy assessment, threat modeling, automated security analysis, testing, and operational verification as appropriate.

### Implementation Guidance

Security and privacy measures should be proportionate to the system's exposure, data sensitivity, trust boundaries, and applicable obligations.

Detailed security and privacy requirements are defined in their respective standards.

---

## PRN-014: Design for verifiability

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software behavior, architecture, implementation, infrastructure, and engineering requirements.

### Requirement

Engineering solutions SHOULD be designed so that important behavior and applicable requirements can be verified reliably.

### Rationale

Behavior that cannot be effectively verified increases uncertainty, regression risk, and the difficulty of maintaining confidence in system changes.

### Exceptions

Some behavior may be impractical to verify directly because of external dependencies, nondeterministic processes, or operational constraints.

Alternative verification mechanisms should be considered in such situations.

### Enforcement

Test design review, architecture review, code review, and evaluation of verification coverage.

### Implementation Guidance

Verification may include automated tests, static analysis, contract validation, monitoring, simulation, and appropriate manual review.

Verifiability does not require every implementation detail to be independently unit tested.

---

## PRN-015: Evolve systems deliberately

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Existing software systems, architecture, contracts, data structures, dependencies, and infrastructure.

### Requirement

Engineering changes SHOULD account for their impact on existing behavior, dependencies, consumers, data, and operational environments.

### Rationale

Uncontrolled changes may introduce regressions, compatibility failures, data loss, and operational disruption.

Deliberate evolution enables software to adapt while preserving required system behavior.

### Exceptions

Explicitly approved breaking changes, emergency remediation, and controlled replacement of obsolete systems may require different compatibility or migration strategies.

### Enforcement

Change review, automated testing, compatibility verification, migration validation, and deployment review.

### Implementation Guidance

Controlled evolution may involve incremental changes, migration strategies, compatibility periods, staged deployments, or rollback mechanisms.

The appropriate approach depends on the significance and risk of the change.

---

## PRN-016: Introduce abstractions deliberately

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Software design, reusable components, shared modules, interfaces, and architectural abstractions.

### Requirement

Abstractions SHOULD represent meaningful concepts, responsibilities, or stable common behavior whose expected benefits justify their complexity and maintenance costs.

### Rationale

Appropriate abstractions improve comprehensibility, reuse, isolation, and maintainability.

Premature or incorrect abstractions may couple unrelated requirements and make future changes more difficult than maintaining separate implementations.

### Exceptions

An abstraction may be introduced in anticipation of a sufficiently credible requirement when its expected benefits justify its present cost.

### Enforcement

Architecture review and code review.

### Implementation Guidance

Similar implementation code does not necessarily indicate a shared abstraction.

Evaluate whether the implementations represent the same underlying knowledge, responsibility, or reason for change.

Abstractions should not be introduced solely to eliminate superficial duplication.

### Related Rules

- PRN-001
- PRN-003
- PRN-005
- PRN-006
- PRN-008

---

## PRN-017: Evaluate engineering trade-offs

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Engineering decisions involving competing requirements, principles, constraints, or quality attributes.

### Requirement

Engineering decisions involving meaningful competing considerations SHOULD evaluate the relevant benefits, costs, risks, constraints, and alternatives.

### Rationale

Engineering principles and quality attributes may conflict.

Applying an individual principle without considering its wider consequences may produce a solution that is less appropriate for the system as a whole.

### Exceptions

Routine, low-impact decisions do not require formal trade-off analysis.

Urgent decisions may proceed with limited analysis when the associated risks are understood.

### Enforcement

Architecture review, technical planning, code review, and review of significant engineering decisions.

### Implementation Guidance

Relevant considerations may include:

- Correctness and reliability.
- Security and privacy.
- Simplicity.
- Maintainability.
- Performance.
- Scalability.
- Compatibility.
- Development and operational costs.
- Delivery constraints.
- Reversibility.
- Expected system lifecycle.

No individual engineering principle automatically takes precedence over every other principle.

Applicable mandatory requirements and binding external obligations must be respected.

Conflicts between applicable requirements are governed by the Engineering Standards Specification.