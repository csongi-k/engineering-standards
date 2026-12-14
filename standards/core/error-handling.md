# Core Error-Handling Standards

## Purpose

This document defines technology-independent requirements for detecting, representing, propagating, translating, handling, recovering from, and reporting software failures.

The objective is to preserve correctness, data integrity, reliability, security, and diagnostic information when operations cannot complete as intended.

These standards extend the Core Engineering Principles, Core Architectural Standards, and Core Coding Standards.

The framework does not mandate exceptions, result objects, error codes, or any particular language-specific failure representation.

Projects may establish appropriate error-handling mechanisms according to their technologies, architecture, contracts, and operational requirements.

---

## ERR-001: Avoid redundant error handling

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Implementations invoking operations that may fail through exceptions, error results, or equivalent failure mechanisms.

### Requirement

Implementations SHOULD NOT intercept failures solely to propagate them unchanged when the interception provides no meaningful behavioral, diagnostic, architectural, or operational value.

### Rationale

Redundant error handling increases implementation complexity, obscures failure propagation, and may introduce unnecessary logging or accidental loss of diagnostic information.

Allowing failures to propagate naturally simplifies implementation and preserves established failure semantics.

### Exceptions

Explicit interception may be justified by language requirements, resource management, instrumentation, asynchronous execution semantics, or other meaningful technical constraints.

### Enforcement

Code review, static analysis, and language-specific linting where practical.

### Implementation Guidance

Meaningful local error handling may include:

- Recovering from a failure.
- Translating a failure into an appropriate abstraction.
- Adding relevant diagnostic context.
- Performing compensation.
- Releasing resources.
- Recording an operational event for which the component is responsible.

A failure does not need to be intercepted merely because the invoked operation may fail.

### Related Rules

- PRN-001
- CODE-012
- ERR-002
- ERR-005

---

## ERR-002: Establish appropriate error-handling boundaries

**Status:** Draft

**Requirement level:** MUST

**Scope:** Application entry points, request handlers, background jobs, user interactions, message consumers, and other execution boundaries responsible for operation outcomes.

### Requirement

Projects MUST establish identifiable error-handling boundaries responsible for processing failures that cannot be handled meaningfully within lower-level implementations.

### Rationale

Without identifiable error-handling boundaries, failures may be handled inconsistently, escape without appropriate reporting, or produce incorrect responses and operational behavior.

Defined boundaries establish responsibility for final failure handling.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Architecture review, integration testing, failure-path verification, and code review.

### Implementation Guidance

Error-handling boundaries may include:

- Global application error handlers.
- HTTP middleware.
- Request or command handlers.
- Background job execution handlers.
- Message processing boundaries.
- User interface error boundaries.
- Process-level failure handlers.

Different execution contexts may require different boundaries.

A framework-provided error-handling mechanism may satisfy this requirement when its behavior is appropriate and understood.

### Related Rules

- ARCH-001
- ARCH-002
- ARCH-014
- ERR-001

---

## ERR-003: Distinguish meaningful failure categories

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Systems in which different failure categories require different handling, recovery, reporting, or operational responses.

### Requirement

Failure representations SHOULD distinguish categories whose differences materially affect the appropriate handling of the failure.

### Rationale

Treating all failures identically may result in inappropriate recovery attempts, misleading responses, unnecessary alerts, and incorrect operational decisions.

Meaningful classification supports predictable handling.

### Exceptions

Simple or narrowly scoped operations may use a common failure representation when differentiated handling provides insufficient value.

### Enforcement

Architecture review, interface review, code review, and failure-path testing.

### Implementation Guidance

Relevant failure categories may include:

- Invalid input.
- Authentication failure.
- Authorization failure.
- Resource absence.
- Business rule rejection.
- State conflict.
- Temporary dependency failure.
- Permanent dependency failure.
- Resource exhaustion.
- Timeout.
- Cancellation.
- Unexpected implementation defect.

Classification should reflect actual handling requirements rather than introduce unnecessary error hierarchies.

### Related Rules

- PRN-002
- ARCH-012
- ERR-004
- ERR-011

---

## ERR-004: Establish explicit failure contracts

**Status:** Draft

**Requirement level:** MUST

**Scope:** Public interfaces and architecturally significant operations whose consumers depend on predictable failure behavior.

### Requirement

Operations within the declared scope MUST have identifiable failure contracts describing how relevant unsuccessful outcomes are represented and communicated.

### Rationale

Ambiguous failure semantics may cause consumers to incorrectly interpret missing values, partial results, exceptions, or unsuccessful operations.

Explicit failure contracts support reliable integration and predictable recovery.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Interface review, contract testing, type checking, schema validation, and code review.

### Implementation Guidance

Failure contracts may establish:

- Expected failure categories.
- Error result representations.
- Exception semantics.
- Absence semantics.
- Partial success semantics.
- Relevant recovery expectations.
- Cancellation behavior.

Not every possible unexpected runtime failure requires individual enumeration.

Failure contracts may be established through types, schemas, documentation, framework conventions, or equivalent mechanisms.

### Related Rules

- ARCH-012
- CODE-004
- CODE-020
- ERR-003

---

## ERR-005: Preserve original failure information

**Status:** Draft

**Requirement level:** MUST

**Scope:** Error propagation, wrapping, translation, reporting, and diagnostic processing.

### Requirement

Error handling MUST preserve original failure information necessary for appropriate diagnosis and handling when that information is available and permitted to be retained.

### Rationale

Discarding original failure information obscures root causes and makes diagnosis, recovery, and maintenance more difficult.

Preserving causal relationships allows higher-level handlers to understand the underlying failure.

### Exceptions

Sensitive information, privacy requirements, security restrictions, and technical boundaries may require redaction, omission, or controlled replacement of failure details.

### Enforcement

Code review, diagnostic verification, integration testing, and observability review.

### Implementation Guidance

Relevant failure information may include:

- Original error category.
- Original error code.
- Causal error relationships.
- Stack trace.
- Operation context.
- Dependency identity.
- Correlation information.

Preservation of diagnostic information does not require exposing it to every consumer.

Language-supported causal error mechanisms should be preferred where appropriate.

### Related Rules

- PRN-007
- ERR-006
- ERR-016

---

## ERR-006: Translate errors at appropriate boundaries

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Interactions between architectural components, abstraction levels, external integrations, and public interfaces.

### Requirement

Failures SHOULD be translated into representations appropriate to the receiving abstraction when exposing the original failure would violate its contract, reveal inappropriate implementation details, or introduce unnecessary coupling.

### Rationale

Uncontrolled propagation of implementation-specific errors may expose private details and make consumers dependent on underlying technologies.

Appropriate translation preserves architectural boundaries and stable failure contracts.

### Exceptions

Direct propagation may be appropriate when the original failure representation already satisfies the receiving contract.

### Enforcement

Architecture review, interface review, contract testing, and code review.

### Implementation Guidance

Examples include:

- Translating a persistence constraint violation into a domain conflict.
- Translating a domain rejection into an appropriate API error response.
- Translating a vendor-specific failure into an integration-level failure category.

Error translation should preserve meaningful causal information in accordance with ERR-005.

Translation at every architectural layer is not required.

### Related Rules

- ARCH-004
- ARCH-010
- ARCH-012
- ERR-004
- ERR-005

---

## ERR-007: Do not silently discard significant failures

**Status:** Draft

**Requirement level:** MUST NOT

**Scope:** Failures whose occurrence materially affects correctness, reliability, security, data integrity, operation outcomes, or required diagnostic visibility.

### Requirement

Implementations MUST NOT silently discard significant failures without an appropriate handling, propagation, recovery, or reporting mechanism.

### Rationale

Silently discarded failures may conceal defects, prevent recovery, produce inconsistent state, and make operational problems difficult to detect.

Significant failures require an intentional and appropriate response.

### Exceptions

An established contract may permit suppression of a known failure when the failure has no material effect on required behavior or diagnostic obligations.

### Enforcement

Code review, static analysis, failure-path testing, and operational verification.

### Implementation Guidance

Potential violations include:

- Empty exception handlers that discard significant failures.
- Ignoring unsuccessful results from required operations.
- Discarding rejected asynchronous operations.
- Suppressing persistence failures without appropriate handling.
- Continuing an operation after a required prerequisite has failed.

Not every handled failure requires logging or escalation.

Expected and successfully recovered failures may require no additional reporting.

### Related Rules

- CODE-020
- ERR-002
- ERR-009
- ERR-010

---

## ERR-008: Avoid redundant error logging

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Failure logging and diagnostic reporting across multiple implementation and architectural layers.

### Requirement

Implementations SHOULD NOT repeatedly record equivalent diagnostic events for the same failure occurrence without meaningful additional context or operational purpose.

### Rationale

Redundant logging increases operational noise, storage costs, alert volume, and diagnostic complexity.

Clear reporting responsibilities improve observability and incident investigation.

### Exceptions

Multiple diagnostic events may be appropriate across independently operated systems, security audit boundaries, distributed tracing mechanisms, or distinct operational responsibilities.

### Enforcement

Code review, logging review, observability analysis, and operational verification.

### Implementation Guidance

A lower-level implementation may propagate a failure while an appropriate execution boundary records the final diagnostic event.

Intermediate components may contribute meaningful context without necessarily producing independent error log entries.

Separate retry attempts, distinct failures, audit events, and distributed trace events are not inherently redundant.

This requirement does not prohibit recording multiple events associated with a single operation.

### Related Rules

- PRN-001
- ERR-001
- ERR-002
- ERR-005

---

## ERR-009: Recover only when meaningful recovery is possible

**Status:** Draft

**Requirement level:** MUST

**Scope:** Error handlers that attempt to recover from failures or continue affected operations.

### Requirement

Recovery mechanisms MUST establish that continued execution is valid under the applicable operation contract and system invariants.

### Rationale

Continuing after an unrecoverable failure may produce invalid state, incorrect results, and additional failures.

Recovery is appropriate only when the system can establish a valid continuation or alternative outcome.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Failure-path testing, invariant verification, integration testing, and code review.

### Implementation Guidance

Meaningful recovery may include:

- Obtaining a valid alternative resource.
- Repeating a safely retryable operation.
- Restoring a known valid state.
- Completing an explicitly supported alternative workflow.
- Compensating for an unsuccessful operation.
- Returning a contractually supported degraded result.

When valid recovery cannot be established, the failure should propagate or be represented as an unsuccessful outcome.

### Related Rules

- PRN-010
- CODE-016
- CODE-020
- ERR-010
- ERR-013

---

## ERR-010: Preserve truthful fallback semantics

**Status:** Draft

**Requirement level:** MUST

**Scope:** Fallback values, degraded operation, partial results, default responses, and alternative behavior following failures.

### Requirement

Fallback behavior MUST preserve the applicable operation contract and accurately represent the resulting outcome.

### Rationale

Fallbacks that conceal failed required operations or fabricate valid-looking results may produce incorrect business decisions and prevent appropriate recovery.

Truthful fallback semantics allow consumers to distinguish supported alternative outcomes from unsuccessful operations.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Contract testing, regression testing, failure-path verification, and code review.

### Implementation Guidance

Appropriate fallback behavior may include:

- Returning cached information under an established freshness contract.
- Displaying a supported placeholder for unavailable optional content.
- Returning an explicitly supported partial result.
- Selecting an authorized alternative dependency.
- Entering a documented degraded operating mode.

A fallback does not necessarily require an explicit failure indicator when the resulting behavior fully satisfies the established contract.

Fallbacks must not be used to circumvent CODE-020.

### Related Rules

- CODE-004
- CODE-020
- ERR-004
- ERR-009

---

## ERR-011: Control retry behavior

**Status:** Draft

**Requirement level:** MUST

**Scope:** Automatic retries of failed operations, including external requests, background jobs, persistence operations, and message processing.

### Requirement

Automatic retry mechanisms MUST operate under a defined retry policy that accounts for failure eligibility, execution limits, and the correctness implications of repeated execution.

### Rationale

Uncontrolled retries may amplify failures, overload dependencies, duplicate side effects, and create invalid business outcomes.

Controlled retry policies improve resilience without introducing unacceptable operational or correctness risks.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Configuration review, integration testing, failure simulation, concurrency testing, and operational monitoring.

### Implementation Guidance

Relevant retry policy considerations include:

- Retryable failure categories.
- Maximum attempts or execution deadlines.
- Delay and backoff strategies.
- Randomized delay where synchronized retries are a concern.
- Dependency-provided retry instructions.
- Idempotency and duplicate execution protection.
- Cancellation.
- Final failure behavior.

A timeout does not necessarily establish that an operation was not executed.

Retries of operations with significant side effects require appropriate guarantees against unintended duplicate effects.

Retry behavior should account for retries already performed by other architectural layers or external libraries.

### Related Rules

- ARCH-014
- CODE-018
- ERR-003
- ERR-009
- ERR-012

---

## ERR-012: Establish appropriate execution timeouts

**Status:** Draft

**Requirement level:** MUST

**Scope:** Operations whose indefinite or excessively prolonged execution could materially affect system availability, resource consumption, correctness, or required response times.

### Requirement

Operations within the declared scope MUST have appropriate execution limits or cancellation mechanisms consistent with their operational requirements.

### Rationale

Unbounded operations may consume resources indefinitely, prevent dependent operations from completing, and contribute to cascading failures.

Appropriate execution limits support predictable resource usage and failure handling.

### Exceptions

Intentionally long-lived operations may remain active without a fixed execution timeout when their lifecycle, resource usage, termination behavior, and operational responsibilities are appropriately controlled.

### Enforcement

Configuration review, integration testing, timeout simulation, resource monitoring, and code review.

### Implementation Guidance

Relevant operations may include:

- External network requests.
- Database queries.
- Lock acquisition.
- Background jobs.
- Message processing.
- Distributed operations.

Execution limits may be established through timeouts, deadlines, cancellation mechanisms, infrastructure controls, or equivalent approaches.

A timeout at the caller does not necessarily terminate the underlying operation.

Timeout behavior should account for the possibility of continued execution and uncertain operation outcomes.

### Related Rules

- ARCH-014
- CODE-017
- NAME-009
- ERR-011
- ERR-015

---

## ERR-013: Preserve integrity during partial failures

**Status:** Draft

**Requirement level:** MUST

**Scope:** Operations consisting of multiple dependent actions whose partial completion could violate business rules, data invariants, or system consistency requirements.

### Requirement

Multi-step operations within the declared scope MUST account for partial failure in a manner that preserves applicable integrity and consistency guarantees.

### Rationale

Failures occurring after some actions have completed may leave systems in invalid or inconsistent states.

Explicit partial failure handling preserves required business and technical invariants.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Integration testing, transaction verification, failure simulation, architecture review, and code review.

### Implementation Guidance

Appropriate mechanisms may include:

- Atomic transactions.
- Compensating operations.
- Durable workflow state.
- Idempotent execution.
- Reconciliation processes.
- Controlled intermediate states.
- Explicit partial completion contracts.

The appropriate mechanism depends on the operation's consistency requirements and architectural boundaries.

Distributed operations do not necessarily support atomic rollback.

Compensation and reconciliation mechanisms may themselves fail and should be considered accordingly.

### Related Rules

- PRN-010
- ARCH-007
- ARCH-014
- CODE-018
- ERR-009

---

## ERR-014: Ensure resource cleanup during failures

**Status:** Draft

**Requirement level:** MUST

**Scope:** Operations managing resources whose lifecycle obligations remain applicable when execution fails.

### Requirement

Failure paths MUST satisfy the resource lifecycle obligations established by CODE-017.

### Rationale

Failure paths frequently bypass normal completion logic and may leave resources acquired, locks held, subscriptions active, or temporary artifacts retained.

Reliable cleanup prevents resource exhaustion and operational instability.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Failure-path testing, resource monitoring, static analysis, and code review.

### Implementation Guidance

Appropriate mechanisms may include:

- Guaranteed cleanup blocks.
- Scoped resource management.
- Automatic resource disposal.
- Lifecycle-managed abstractions.
- Explicit ownership transfer.

Cleanup failures should be handled without unnecessarily losing the original failure information.

### Related Rules

- CODE-017
- ERR-005
- ERR-015

---

## ERR-015: Preserve cancellation semantics

**Status:** Draft

**Requirement level:** MUST

**Scope:** Operations supporting cancellation, interruption, or externally controlled termination.

### Requirement

Implementations MUST preserve applicable cancellation semantics and lifecycle guarantees when cancellation occurs.

### Rationale

Treating cancellation incorrectly may cause unnecessary retries, continued unwanted execution, leaked resources, and misleading failure reporting.

Predictable cancellation behavior supports controlled execution and resource management.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Cancellation testing, integration testing, lifecycle verification, and code review.

### Implementation Guidance

Cancellation may represent an intentional operation termination rather than an unexpected defect.

Relevant considerations include:

- Propagation of cancellation signals.
- Resource cleanup.
- Prevention of inappropriate retries.
- Handling of already completed side effects.
- Consistency of operation state.
- Appropriate diagnostic classification.

Cancellation does not necessarily reverse actions that have already completed.

### Related Rules

- CODE-017
- ERR-003
- ERR-011
- ERR-012
- ERR-014

---

## ERR-016: Prevent inappropriate exposure of failure information

**Status:** Draft

**Requirement level:** MUST NOT

**Scope:** Error responses, user-visible messages, diagnostic output, logs, telemetry, and failure information communicated across trust boundaries.

### Requirement

Error-handling mechanisms MUST NOT expose sensitive or restricted failure information to recipients that are not authorized to receive it.

### Rationale

Failure information may contain credentials, personal information, internal system details, infrastructure identifiers, or other information that could compromise security and privacy.

Controlled disclosure preserves diagnostic value without exposing inappropriate information.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

Exceptions cannot authorize violations of binding security, privacy, or regulatory obligations.

### Enforcement

Security review, privacy review, response inspection, log inspection, and security testing.

### Implementation Guidance

Potentially sensitive information may include:

- Credentials and access tokens.
- Personal information.
- Internal stack traces.
- Database queries containing sensitive values.
- Internal file paths.
- Restricted configuration values.
- External dependency credentials.
- Confidential business information.

Consumer-facing error representations may differ from internal diagnostic representations.

Internal diagnostic systems are also subject to applicable access, retention, and privacy requirements.

### Related Rules

- PRN-013
- ARCH-011
- ERR-005
- ERR-006

---

## ERR-017: Verify significant failure paths

**Status:** Draft

**Requirement level:** MUST

**Scope:** Failure behavior whose incorrect handling could materially affect correctness, data integrity, security, reliability, or required operation outcomes.

### Requirement

Significant failure-handling behavior MUST be verified through appropriate and reliable verification mechanisms.

### Rationale

Successful execution tests do not establish that an implementation behaves correctly when operations fail.

Failure-path verification reduces the risk of concealed defects, invalid recovery, resource leaks, and inconsistent state.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Automated testing, integration testing, contract testing, failure simulation, security testing, and appropriate manual verification.

### Implementation Guidance

Relevant failure scenarios may include:

- Invalid input.
- Unavailable dependencies.
- Unexpected dependency responses.
- Timeouts.
- Partial operation completion.
- Retry exhaustion.
- Duplicate execution.
- Cancellation.
- Cleanup failures.
- Unauthorized operations.
- Unexpected implementation failures.

Verification should be proportionate to the significance and likelihood of the failure.

Detailed testing strategies and coverage requirements are governed by applicable testing standards.

### Related Rules

- PRN-014
- ARCH-014
- ERR-009
- ERR-011
- ERR-013
- ERR-014

---

## ERR-018: Avoid exception-driven routine control flow

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Implementations using exceptions or equivalent nonlocal failure mechanisms for ordinary execution decisions.

### Requirement

Implementations SHOULD NOT use exceptional failure mechanisms solely to represent routine control-flow decisions when a clearer and more appropriate mechanism is available.

### Rationale

Using exceptional failure mechanisms for ordinary branching may obscure intended behavior, complicate reasoning, and introduce unnecessary execution or diagnostic costs.

Routine outcomes should be represented according to their actual semantics and established contracts.

### Exceptions

Exception-based control flow may be appropriate when established by language semantics, framework conventions, external interfaces, parser implementations, or other justified technical requirements.

### Enforcement

Code review, interface review, and static analysis where practical.

### Implementation Guidance

Routine outcomes may include:

- Optional resource absence.
- Ordinary Boolean decisions.
- Expected search results.
- Supported alternative execution paths.

Expected business failures may still be represented through exceptions when that approach is consistent with the project's established failure model.

The distinction between routine outcomes and failures should reflect the operation contract rather than a universal preference for a particular error representation.

### Related Rules

- CODE-003
- CODE-004
- ERR-003
- ERR-004