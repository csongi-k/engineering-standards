# Core Coding Standards

## Purpose

This document defines technology-independent requirements for software implementation.

These standards govern implementation readability, responsibilities, complexity, contracts, type safety, side effects, state mutation, authoritative values, reuse, abstraction, comments, resource management, concurrency, and implementation correctness.

The objective is to produce understandable, reliable, predictable, verifiable, and maintainable software.

These standards extend the Core Engineering Principles, Core Architectural Standards, and Core Project Structure Standards.

Language-specific syntax, formatting rules, naming conventions, security controls, error-handling mechanisms, and testing requirements are governed by their respective standards.

---

## CODE-001: Write understandable implementations

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Maintained source code and executable implementations.

### Requirement

Implementations SHOULD express their intended behavior in a manner that is understandable to contributors familiar with the applicable technology and domain.

### Rationale

Unnecessarily difficult implementations increase maintenance costs, cognitive load, defect risk, and the likelihood of incorrect modifications.

Understandable implementations support effective collaboration, review, and verification.

### Exceptions

Additional implementation complexity may be justified by demonstrated performance requirements, algorithmic constraints, interoperability requirements, or other meaningful technical considerations.

### Enforcement

Code review, maintainability analysis, and static analysis where practical.

### Implementation Guidance

Prefer clear expressions of intent over unnecessarily clever, compact, or unconventional implementations.

Readability should be evaluated according to conceptual clarity rather than line count alone.

Established language idioms may improve readability when they remain appropriate for the intended contributors.

### Related Rules

- PRN-001
- PRN-007
- PRN-011

---

## CODE-002: Maintain focused implementation responsibilities

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Functions, methods, classes, components, and other implementation units.

### Requirement

Implementation units SHOULD have cohesive responsibilities that contribute to an identifiable primary purpose.

### Rationale

Combining unrelated responsibilities makes implementations more difficult to understand, verify, reuse, and modify independently.

Focused responsibilities improve maintainability and reduce unintended interactions.

### Exceptions

Multiple responsibilities may remain within one implementation when they form a cohesive operation or when separation would introduce disproportionate complexity.

### Enforcement

Code review, architecture review, and maintainability analysis.

### Implementation Guidance

A focused responsibility does not necessarily mean performing only one low-level operation.

An implementation may coordinate multiple related operations to accomplish a single meaningful purpose.

Decomposition should reflect responsibilities rather than arbitrary function or class size limits.

### Related Rules

- PRN-004
- PRN-005
- ARCH-002
- STR-009

---

## CODE-003: Minimize unnecessary control-flow complexity

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Conditional logic, iteration, branching, recursion, and other control-flow mechanisms.

### Requirement

Implementations SHOULD minimize unnecessary control-flow complexity while preserving required behavior.

### Rationale

Complex control flow increases the difficulty of understanding execution paths, verifying behavior, and identifying defects.

Simpler control flow generally improves maintainability and testability.

### Exceptions

Complex control flow may be necessary to represent inherently complex algorithms, business rules, state transitions, or performance-sensitive operations.

### Enforcement

Code review, cognitive complexity analysis, cyclomatic complexity analysis, and automated testing.

### Implementation Guidance

Appropriate techniques may include:

- Guard clauses.
- Early returns.
- Meaningful predicate extraction.
- Explicit state transitions.
- Focused implementation decomposition.
- Appropriate data structures.
- Simplification of redundant conditions.

These techniques should be selected according to their effect on clarity and correctness.

No universal complexity threshold or mandatory control-flow pattern is established by this requirement.

### Related Rules

- PRN-001
- PRN-014
- CODE-001
- CODE-002

---

## CODE-004: Respect behavioral contracts

**Status:** Draft

**Requirement level:** MUST

**Scope:** Implementations with established input, output, behavioral, or substitutability contracts.

### Requirement

Implementations MUST satisfy their applicable behavioral contracts, including documented preconditions, postconditions, invariants, and observable behavior.

### Rationale

Consumers depend on established contracts to interact with implementations predictably.

Contract violations may introduce integration failures, incorrect behavior, and incompatible changes.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Automated testing, contract testing, type checking, invariant verification, and code review.

### Implementation Guidance

Implementations intended to be interchangeable should preserve the behavioral guarantees expected by their consumers.

Contract changes should be treated as deliberate changes to the corresponding interface rather than undocumented implementation details.

### Related Rules

- PRN-010
- ARCH-004
- ARCH-012

---

## CODE-005: Preserve available type guarantees

**Status:** Draft

**Requirement level:** MUST NOT

**Scope:** Implementations using programming languages, static analysis systems, schema systems, or other mechanisms that provide type guarantees.

### Requirement

Implementations MUST NOT bypass applicable type guarantees without establishing the validity of the resulting operation through an appropriate alternative mechanism.

### Rationale

Unjustified type assertions, unsafe conversions, and disabled type checks may conceal implementation defects and invalidate assumptions relied upon by consumers.

Preserving type guarantees improves correctness and maintainability.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Type checking, static analysis, linting, runtime validation, automated testing, and code review.

### Implementation Guidance

Type assertions, explicit conversions, interoperability mechanisms, and dynamically typed boundaries may be legitimate when their correctness is established.

Appropriate mechanisms may include runtime validation, explicit narrowing, verified conversion, or guarantees provided by a documented external contract.

Suppressing a type error does not establish that the underlying operation is valid.

This requirement does not mandate a statically typed programming language.

### Related Rules

- PRN-010
- PRN-014
- CODE-004

---

## CODE-006: Make significant side effects identifiable

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Implementations that modify state, persist data, perform external operations, communicate with other systems, or produce other observable side effects.

### Requirement

Significant side effects SHOULD be identifiable from an implementation's contract, interface, naming, established conventions, or relevant documentation.

### Rationale

Unexpected side effects make implementations difficult to reason about and may cause unintended state changes, duplicate operations, or integration failures.

Identifiable side effects support predictable composition and verification.

### Exceptions

Established abstractions may encapsulate side effects when their externally observable behavior remains predictable and consistent with their contracts.

### Enforcement

Code review, interface review, automated testing, and static analysis where practical.

### Implementation Guidance

Significant side effects may include:

- Persistent data modifications.
- External network requests.
- Shared state mutation.
- File system modifications.
- Message publication.
- Notification delivery.
- Resource acquisition.
- Financial or business transactions.

Pure functions may be preferable when side effects are unnecessary.

This requirement does not mandate functional programming or the elimination of legitimate side effects.

### Related Rules

- PRN-007
- ARCH-007
- ARCH-012
- CODE-004

---

## CODE-007: Control state mutation deliberately

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Implementations that modify application state, data structures, objects, or other mutable values.

### Requirement

State mutation SHOULD be performed deliberately within appropriate ownership and lifecycle boundaries.

### Rationale

Uncontrolled mutation may introduce unexpected behavior, invalid state transitions, hidden dependencies, and defects that are difficult to reproduce.

Deliberate mutation supports predictable behavior and preserves state ownership.

### Exceptions

Direct mutation may be appropriate for local computations, performance-sensitive operations, established language idioms, or other justified implementation requirements.

### Enforcement

Code review, state management verification, automated testing, and static analysis where practical.

### Implementation Guidance

Immutable values and controlled state transitions may simplify reasoning about behavior.

Mutation is not inherently incorrect and may be the simplest or most efficient implementation.

The relevant considerations include ownership, visibility, aliasing, lifecycle, concurrency, and applicable invariants.

### Related Rules

- PRN-010
- ARCH-007
- CODE-006

---

## CODE-008: Avoid unintended shared mutable state

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Mutable state accessible by multiple implementation units, execution contexts, requests, users, or concurrent operations.

### Requirement

Implementations SHOULD NOT introduce shared mutable state without clearly established ownership, lifecycle, and access coordination.

### Rationale

Uncontrolled shared mutable state creates hidden dependencies and may cause inconsistent behavior, race conditions, cross-request interference, and difficult-to-reproduce defects.

### Exceptions

Shared mutable state may be appropriate when its ownership, access mechanisms, lifecycle, and consistency guarantees are deliberately established.

### Enforcement

Code review, architecture review, concurrency analysis, integration testing, and static analysis where practical.

### Implementation Guidance

Global variables, shared caches, mutable singleton instances, and process-wide registries require particular consideration.

Immutable shared values do not introduce the same mutation risks.

A singleton is not inherently inappropriate when its behavior and lifecycle are suitable for the application.

### Related Rules

- PRN-006
- ARCH-007
- CODE-007
- CODE-018

---

## CODE-009: Centralize authoritative implementation values

**Status:** Draft

**Requirement level:** MUST

**Scope:** Constants, configuration values, enumerations, mappings, supported capabilities, and other values representing shared authoritative knowledge.

### Requirement

Shared authoritative implementation values MUST be obtained from an identifiable authoritative definition rather than independently maintained equivalent definitions.

### Rationale

Independently maintained authoritative values may diverge and produce inconsistent validation, configuration, behavior, and business outcomes.

A single authoritative definition supports consistent updates and reduces maintenance risk.

### Exceptions

Equivalent representations may exist across technical, deployment, interoperability, or performance boundaries when their relationship to the authoritative definition is established and appropriately maintained.

### Enforcement

Code review, static analysis, schema generation, configuration validation, and automated consistency checks.

### Implementation Guidance

Examples of authoritative values may include:

- Supported locales.
- Supported currencies.
- Business status definitions.
- Shared configuration limits.
- Permission identifiers.
- Protocol constants.
- Business calculation parameters.

The authoritative definition should reside within the organizational unit responsible for the represented knowledge.

Not every repeated literal represents shared authoritative knowledge.

### Related Rules

- PRN-003
- ARCH-007
- ARCH-008
- STR-003
- STR-006

---

## CODE-010: Avoid unexplained literal values

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Literal values whose meaning materially affects implementation behavior or maintainability.

### Requirement

Implementations SHOULD NOT contain literal values whose purpose or significance cannot be reasonably understood from their surrounding context.

### Rationale

Unexplained literal values obscure assumptions, complicate modifications, and increase the likelihood of incorrect interpretation.

Meaningful constants, configuration, and appropriate documentation improve clarity.

### Exceptions

Conventional, self-explanatory, locally meaningful, or technically mandated literal values may be used directly.

### Enforcement

Code review, linting, and static analysis where practical.

### Implementation Guidance

Not every numeric or string literal requires extraction into a named constant.

Values such as zero-based indexes, obvious arithmetic operands, local formatting values, and straightforward comparisons may be sufficiently understandable in context.

Extraction should communicate meaning or establish authority rather than merely eliminate literals.

### Related Rules

- PRN-001
- PRN-007
- CODE-001
- CODE-009

---

## CODE-011: Reuse appropriate existing implementations

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Implementation changes involving behavior that may already exist within the project or its approved dependencies.

### Requirement

Contributors SHOULD reuse existing implementations when those implementations provide the required behavior through an appropriate and supported interface.

### Rationale

Unnecessary parallel implementations increase maintenance costs, introduce behavioral inconsistencies, and reduce the value of established abstractions.

Appropriate reuse supports consistency and controlled evolution.

### Exceptions

A separate implementation may be justified by different responsibilities, behavioral requirements, architectural boundaries, performance constraints, or limitations of the existing implementation.

### Enforcement

Code review, repository inspection, dependency analysis, and duplication analysis where practical.

### Implementation Guidance

Before introducing a new implementation, inspect relevant existing functionality and applicable interfaces.

Reuse should preserve ownership and architectural boundaries.

Superficially similar implementations should not be combined when they represent independently evolving concepts.

### Related Rules

- PRN-003
- PRN-009
- PRN-016
- ARCH-004
- STR-006

---

## CODE-012: Avoid unnecessary implementation indirection

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Wrapper functions, forwarding methods, adapters, factories, delegation layers, and other indirect implementation mechanisms.

### Requirement

Implementations SHOULD NOT introduce indirection that provides insufficient behavioral, architectural, interoperability, or maintenance value.

### Rationale

Unnecessary indirection increases navigation effort, obscures execution paths, and introduces additional implementation surfaces without meaningful benefit.

### Exceptions

Indirection may be justified by architectural boundaries, compatibility, dependency isolation, access control, lifecycle management, observability, testing, or other meaningful engineering requirements.

### Enforcement

Code review and architecture review.

### Implementation Guidance

A wrapper that merely forwards arguments may still be appropriate when it establishes a stable public interface or isolates an external dependency.

The value of indirection should be evaluated according to its responsibility rather than the number of statements it contains.

### Related Rules

- PRN-001
- PRN-002
- PRN-016
- ARCH-004
- ARCH-010

---

## CODE-013: Remove obsolete implementations safely

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Unused, unreachable, superseded, or obsolete maintained implementations.

### Requirement

Obsolete implementations SHOULD be removed when their removal does not violate applicable compatibility, operational, or historical requirements.

### Rationale

Obsolete implementations increase maintenance costs, obscure authoritative behavior, and may introduce confusion concerning supported functionality.

Removing unnecessary implementations reduces the maintained surface of the system.

### Exceptions

Retention may be justified by backward compatibility, staged migration, rollback requirements, external consumers, regulatory obligations, or other explicitly understood requirements.

### Enforcement

Dead-code analysis, static analysis, dependency analysis, automated testing, and code review.

### Implementation Guidance

Before removing an implementation, consider dynamic invocation, reflection, framework discovery, external consumers, scheduled execution, and configuration-driven usage.

The absence of direct source-code references does not necessarily establish that an implementation is unused.

Version control generally provides sufficient historical access to removed source code.

### Related Rules

- PRN-001
- PRN-008
- PRN-015

---

## CODE-014: Write meaningful implementation comments

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Source-code comments and implementation-level explanatory documentation.

### Requirement

Implementation comments SHOULD communicate meaningful intent, rationale, constraints, assumptions, or other information that is not sufficiently apparent from the implementation itself.

### Rationale

Useful comments preserve knowledge that may otherwise be lost and help contributors understand non-obvious engineering decisions.

Redundant comments increase maintenance effort without improving understanding.

### Exceptions

Comments may describe observable behavior when required by documentation generation, public interface documentation, educational purposes, or applicable technology conventions.

### Enforcement

Code review and documentation review.

### Implementation Guidance

Useful comments may explain:

- Why a non-obvious implementation is necessary.
- External system limitations.
- Important business constraints.
- Performance-sensitive decisions.
- Non-obvious invariants.
- Compatibility requirements.
- Reasons for deliberate deviations.

Comments should complement clear implementations rather than compensate for avoidable implementation complexity.

### Related Rules

- PRN-007
- PRN-011
- CODE-001

---

## CODE-015: Keep implementation comments accurate

**Status:** Draft

**Requirement level:** MUST

**Scope:** Comments and implementation-level documentation affected by source-code changes.

### Requirement

Contributors MUST update or remove affected comments and implementation-level documentation when their existing descriptions no longer accurately represent the implementation.

### Rationale

Inaccurate comments may mislead contributors, conceal changed assumptions, and cause incorrect future modifications.

Maintaining consistency between implementation and documentation preserves reliable engineering knowledge.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, documentation review, and executable documentation verification where practical.

### Implementation Guidance

Historical context may remain relevant when clearly identified as historical rather than current behavior.

Comments should not duplicate information that can be reliably derived from authoritative implementation artifacts without providing additional value.

### Related Rules

- PRN-003
- PRN-015
- CODE-014

---

## CODE-016: Validate critical implementation assumptions

**Status:** Draft

**Requirement level:** MUST

**Scope:** Implementation assumptions whose violation could materially affect correctness, data integrity, security, or operational reliability.

### Requirement

Critical implementation assumptions MUST be established through reliable guarantees or appropriate validation before dependent behavior is performed.

### Rationale

Unverified assumptions may result in invalid operations, corrupted state, unexpected failures, and incorrect business outcomes.

Establishing critical assumptions supports reliable implementation behavior.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Static analysis, type checking, runtime validation, invariant verification, automated testing, and code review.

### Implementation Guidance

Relevant guarantees may include:

- Type-system guarantees.
- Established preconditions.
- Validated boundary contracts.
- Database constraints.
- Controlled state transitions.
- Explicit runtime checks.
- Verified initialization requirements.

Repeated validation is not necessarily required when a reliable guarantee has already been established and remains valid.

Security-sensitive validation is governed by applicable security standards.

### Related Rules

- PRN-010
- ARCH-012
- CODE-004
- CODE-005

---

## CODE-017: Manage resource lifecycles correctly

**Status:** Draft

**Requirement level:** MUST

**Scope:** Implementations acquiring, retaining, transferring, or managing resources with explicit lifecycle requirements.

### Requirement

Implementations MUST manage acquired resources according to their applicable ownership and lifecycle contracts, including appropriate release or ownership transfer.

### Rationale

Incorrect resource management may cause memory leaks, connection exhaustion, unreleased locks, file descriptor exhaustion, and operational instability.

Correct lifecycle management supports reliable and efficient execution.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, static analysis, resource monitoring, integration testing, and failure-path verification.

### Implementation Guidance

Resources may include:

- Files and streams.
- Database connections.
- Network connections.
- Locks and synchronization primitives.
- Event subscriptions.
- Timers.
- Native resources.
- Temporary files.
- Manually managed memory.

Resource handling should account for successful execution, failures, cancellation, and ownership transfer where applicable.

Automatic resource management mechanisms should be used when appropriate.

Resources owned by another component should not be released without authorization under their ownership contract.

### Related Rules

- PRN-010
- ARCH-007
- ARCH-014

---

## CODE-018: Preserve correctness under concurrent execution

**Status:** Draft

**Requirement level:** MUST

**Scope:** Implementations subject to concurrent execution, overlapping asynchronous operations, or concurrent access to shared resources.

### Requirement

Implementations MUST preserve applicable behavioral guarantees and data invariants under the concurrency conditions supported by the system.

### Rationale

Concurrent operations may introduce race conditions, lost updates, duplicate execution, inconsistent state, and other defects that do not occur during sequential execution.

Concurrency-aware implementations preserve correctness under realistic operating conditions.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Concurrency analysis, integration testing, transaction verification, stress testing, static analysis, and code review.

### Implementation Guidance

Appropriate mechanisms may include:

- Atomic operations.
- Transactions.
- Synchronization primitives.
- Optimistic concurrency control.
- Version checks.
- Idempotency mechanisms.
- Controlled execution ordering.
- Immutable data structures.
- Isolation of mutable state.

Asynchronous execution does not necessarily imply parallel execution, but overlapping operations may still create concurrency-related correctness problems.

The selected mechanism should reflect the actual execution model and applicable consistency requirements.

### Related Rules

- PRN-010
- ARCH-007
- ARCH-014
- CODE-007
- CODE-008

---

## CODE-019: Identify temporary implementations

**Status:** Draft

**Requirement level:** MUST

**Scope:** Temporary workarounds, transitional implementations, deliberate technical debt, and implementations intended for later replacement.

### Requirement

Temporary implementations with material maintenance, correctness, compatibility, or operational implications MUST be identifiable together with their purpose and intended resolution conditions.

### Rationale

Unidentified temporary implementations frequently become permanent, obscure known limitations, and accumulate technical debt.

Explicit identification supports controlled resolution and future maintenance.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, technical debt review, issue tracking, and documentation review.

### Implementation Guidance

Relevant information may include:

- The reason for the temporary implementation.
- Known limitations.
- The dependency or condition preventing a permanent solution.
- The expected replacement or removal condition.
- A related issue or decision record.

The documentation mechanism should be proportionate to the significance of the workaround.

A temporary implementation does not authorize violations of applicable mandatory requirements without an approved exception.

### Related Rules

- PRN-007
- PRN-011
- PRN-015

---

## CODE-020: Do not conceal implementation defects

**Status:** Draft

**Requirement level:** MUST NOT

**Scope:** Changes addressing implementation defects, unexpected behavior, invalid states, failed verification, or incorrect assumptions.

### Requirement

Implementations MUST NOT conceal known defects by introducing behavior that falsely represents an invalid or unsuccessful operation as valid or successful.

### Rationale

Concealing defects may produce incorrect business outcomes, prevent effective diagnosis, invalidate verification, and allow underlying problems to persist.

Reliable implementations must preserve truthful observable behavior.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, regression testing, contract testing, failure-path verification, and operational review.

### Implementation Guidance

Potential violations include:

- Returning a successful result after a failed required operation.
- Fabricating data to satisfy a consumer's expectations.
- Silently replacing invalid required values with arbitrary defaults.
- Suppressing verification failures without establishing correctness.
- Bypassing required operations solely to prevent an observable failure.

Legitimate fallback behavior, graceful degradation, partial success, and controlled recovery remain appropriate when explicitly supported by the applicable contract.

Detailed failure propagation and recovery mechanisms are governed by applicable error-handling standards.

### Related Rules

- PRN-010
- ARCH-012
- ARCH-014
- CODE-004
- CODE-016

---

## CODE-021: Follow established formatting conventions

**Status:** Draft

**Requirement level:** MUST

**Scope:** Maintained source code and other implementation artifacts subject to established formatting conventions.

### Requirement

Implementation changes MUST comply with applicable project formatting conventions.

### Rationale

Consistent formatting improves readability, reduces unnecessary review discussions, and prevents avoidable differences between implementations.

Automated formatting supports predictable collaboration.

### Exceptions

Alternative formatting may be necessary for generated artifacts, externally maintained implementations, language constraints, or explicitly authorized tooling exceptions.

### Enforcement

Formatters, linting, CI quality gates, and code review.

### Implementation Guidance

Formatting conventions should be established through appropriate language, framework, or project-specific standards.

Automated formatting should be preferred where reliable tooling is available.

Unrelated formatting changes should generally be separated from functional changes when doing so improves reviewability.

### Related Rules

- PRN-009
- CODE-001

---

## CODE-022: Avoid unnecessary generalization

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Reusable functions, classes, components, configuration systems, generic implementations, and other configurable abstractions.

### Requirement

Implementations SHOULD NOT introduce generalized behavior or configuration capabilities without sufficiently justified requirements or expected engineering value.

### Rationale

Unnecessary generalization increases implementation complexity, expands the supported behavioral surface, and may introduce invalid combinations of options.

Focused implementations are often easier to understand, verify, and maintain.

### Exceptions

Generalization may be justified by established reuse requirements, credible planned capabilities, stable domain concepts, public library responsibilities, or significant future migration costs.

### Enforcement

Code review, architecture review, and test design review.

### Implementation Guidance

Potential indicators of unnecessary generalization include:

- Configuration options without meaningful consumers.
- Generic parameters that do not represent actual variation.
- Extension mechanisms without justified extension requirements.
- Multiple implementation strategies for unsupported use cases.
- Optional behavior introduced solely for hypothetical future requirements.

Generalization should reflect meaningful variation rather than speculative flexibility.

### Related Rules

- PRN-001
- PRN-002
- PRN-008
- PRN-016
- CODE-002
- CODE-012