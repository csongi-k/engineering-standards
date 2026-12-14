# Core Testing and Verification Standards

## Purpose

This document defines technology-independent requirements for software testing and implementation verification.

These standards govern testing strategy, risk-based verification, test design, test isolation, reproducibility, coverage, maintenance, verification integrity, and quality gates.

The objective is to establish reliable evidence that software satisfies its applicable requirements and continues to preserve required behavior throughout its evolution.

These standards extend the Core Engineering Principles, Core Architectural Standards, Core Coding Standards, and Core Error-Handling Standards.

The framework does not mandate a particular testing framework, testing methodology, coverage percentage, or universal distribution of test categories.

Testing approaches must remain proportionate to the requirements, architecture, complexity, lifecycle, and risks of the system.

---

## TEST-001: Establish a testing strategy

**Status:** Draft

**Requirement level:** MUST

**Scope:** Maintained software projects with behavior that requires verification.

### Requirement

Projects MUST establish an identifiable testing strategy appropriate to their requirements, architecture, operational characteristics, and risk profile.

### Rationale

Without an established testing strategy, verification efforts may become inconsistent, incomplete, unnecessarily expensive, or concentrated on low-value implementation details.

A testing strategy provides a foundation for deliberate verification decisions.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Project documentation review, architecture review, test infrastructure review, and quality assurance review.

### Implementation Guidance

A testing strategy may establish:

- Applicable testing levels and categories.
- Critical behavior requiring verification.
- Test execution environments.
- Test data management.
- Required verification commands.
- Quality gates.
- Responsibilities for maintaining tests.
- Known verification limitations.

Small projects may establish their testing strategy through concise project instructions and existing test infrastructure.

A separate formal testing strategy document is not universally required.

### Related Rules

- PRN-002
- PRN-014
- ARCH-017

---

## TEST-002: Apply risk-based verification

**Status:** Draft

**Requirement level:** MUST

**Scope:** Decisions concerning the scope, depth, and priority of software verification.

### Requirement

Verification efforts MUST account for the material risks and consequences associated with incorrect software behavior.

### Rationale

Uniform verification effort does not necessarily provide effective risk reduction.

Critical business operations, security boundaries, persistent data modifications, and complex integrations may require stronger verification than low-risk implementation details.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Test strategy review, change review, risk assessment, and test coverage review.

### Implementation Guidance

Relevant risk considerations may include:

- Financial consequences.
- Security and privacy implications.
- Data integrity.
- Business-critical workflows.
- Operational availability.
- Complexity.
- Frequency of execution.
- Likelihood of regression.
- Difficulty of detecting incorrect behavior.
- Reversibility of incorrect operations.

Risk-based verification does not require formal risk scoring for every implementation change.

### Related Rules

- PRN-002
- PRN-010
- PRN-012
- PRN-014
- PRN-017

---

## TEST-003: Select appropriate testing levels

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Selection and organization of software tests.

### Requirement

Verification SHOULD be performed at the testing levels that provide reliable evidence of required behavior with proportionate execution and maintenance costs.

### Rationale

Different testing levels establish different guarantees.

Selecting inappropriate testing levels may result in excessive execution costs, unreliable tests, duplicated verification, or undetected integration defects.

### Exceptions

Alternative testing levels may be appropriate when technical constraints, existing infrastructure, operational requirements, or verification limitations justify their use.

### Enforcement

Test strategy review, test design review, architecture review, and code review.

### Implementation Guidance

Applicable testing levels and categories may include:

- Unit testing.
- Component testing.
- Integration testing.
- Contract testing.
- System testing.
- End-to-end testing.
- Acceptance testing.
- Smoke testing.
- Performance testing.
- Security testing.
- Resilience testing.
- Property-based testing.

Prefer the lowest practical testing level that establishes the required guarantee without overlooking relevant integration behavior.

Higher-level tests remain necessary when lower-level tests cannot establish the required behavior reliably.

No universal test pyramid, testing ratio, or mandatory distribution of testing categories is established by this requirement.

### Related Rules

- PRN-002
- PRN-014
- TEST-001
- TEST-002

---

## TEST-004: Verify new and modified behavior

**Status:** Draft

**Requirement level:** MUST

**Scope:** Changes that introduce or modify observable behavior, business rules, contracts, data transformations, or operational guarantees.

### Requirement

New and modified behavior MUST be verified through appropriate mechanisms that establish compliance with its applicable requirements.

### Rationale

Implementation changes without meaningful verification may introduce defects, regressions, or unintended behavior.

Verification establishes evidence that the change satisfies its intended purpose.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Automated testing, integration testing, contract testing, appropriate manual verification, and change review.

### Implementation Guidance

Existing tests may satisfy this requirement when they adequately verify the changed behavior.

New tests should be introduced when existing verification is insufficient.

Automated verification is preferable for repeatable and objectively verifiable behavior.

Manual verification may be appropriate when automation is impractical or disproportionate.

Purely editorial changes do not necessarily require additional behavioral tests.

### Related Rules

- PRN-010
- PRN-014
- PRN-015
- CODE-004
- TEST-002

---

## TEST-005: Prevent recurrence of known defects

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Changes correcting identified software defects.

### Requirement

Defect corrections SHOULD introduce or improve repeatable regression verification when existing verification does not adequately detect the corrected defect.

### Rationale

A corrected defect may recur during subsequent changes when its failure conditions are not represented in the verification suite.

Regression verification preserves knowledge of previously identified failure conditions.

### Exceptions

Additional regression verification may be disproportionate or impractical for defects involving inaccessible external conditions, non-reproducible environments, temporary infrastructure, or other justified limitations.

### Enforcement

Regression testing, defect review, and code review.

### Implementation Guidance

Where practical, establish that the regression test detects the defect before applying the correction.

After the correction, verify that the same test passes for the intended reason.

Regression verification should target the underlying incorrect behavior rather than unnecessarily reproduce incidental implementation details.

### Related Rules

- PRN-014
- CODE-020
- TEST-004
- TEST-009

---

## TEST-006: Verify critical workflows

**Status:** Draft

**Requirement level:** MUST

**Scope:** Business-critical, security-critical, data-critical, or operationally critical workflows.

### Requirement

Critical workflows MUST be verified at a level sufficient to establish their required end-to-end behavioral guarantees.

### Rationale

Individually correct components do not necessarily produce a correct overall workflow.

Critical workflows may fail because of incorrect coordination, integration assumptions, configuration, or state transitions.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

System testing, integration testing, end-to-end testing, acceptance testing, and appropriate operational verification.

### Implementation Guidance

Examples of critical workflows may include:

- Authentication and account access.
- Order creation and payment processing.
- Financial transactions.
- Permission-sensitive operations.
- Persistent data modifications.
- Account recovery.
- Critical background processing.
- Data import and export.
- Recovery from operational failures.

Verification does not necessarily require browser-based or user-interface-driven tests.

The selected testing level should establish the relevant workflow guarantees across the necessary components.

### Related Rules

- PRN-010
- ARCH-012
- ARCH-014
- TEST-002
- TEST-003

---

## TEST-007: Verify significant failure paths

**Status:** Draft

**Requirement level:** MUST

**Scope:** Failure behavior whose incorrect handling could materially affect correctness, data integrity, security, reliability, or required operation outcomes.

### Requirement

Significant failure paths MUST be verified in accordance with ERR-017.

### Rationale

Successful execution tests alone do not establish that software behaves correctly when dependencies, operations, or assumptions fail.

Failure-path verification provides evidence that required guarantees remain valid under unsuccessful execution conditions.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Failure simulation, integration testing, regression testing, security testing, resilience testing, and appropriate manual verification.

### Implementation Guidance

Relevant scenarios may include:

- Invalid inputs.
- Business rule rejections.
- Unauthorized operations.
- Unavailable dependencies.
- Timeouts.
- Partial operation completion.
- Concurrent state changes.
- Retry exhaustion.
- Cancellation.
- Resource cleanup.

Verification should account for both the reported operation outcome and the resulting system state where relevant.

### Related Rules

- ARCH-014
- ERR-009
- ERR-013
- ERR-017
- TEST-002

---

## TEST-008: Verify significant integration boundaries

**Status:** Draft

**Requirement level:** MUST

**Scope:** Integration boundaries whose incorrect behavior could materially affect required system guarantees.

### Requirement

Significant integration boundaries MUST be verified through mechanisms capable of detecting relevant contract and interaction failures.

### Rationale

Independently verified implementations may still fail when combined because of incompatible assumptions, configuration, data representations, or interaction behavior.

Integration verification establishes evidence that participating components interact correctly.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Integration testing, contract testing, schema validation, system testing, and controlled external integration verification.

### Implementation Guidance

Relevant integration boundaries may include:

- Application and database interactions.
- Communication between architectural components.
- External API integrations.
- Message producers and consumers.
- Authentication providers.
- Payment providers.
- File storage systems.
- Client and server contracts.

Verification may use real dependencies, controlled test environments, representative implementations, or independently verified contracts.

Mocks alone do not establish compatibility with a real dependency unless the relevant assumptions are independently verified.

### Related Rules

- ARCH-004
- ARCH-010
- ARCH-012
- TEST-003
- TEST-014

---

## TEST-009: Verify observable behavior

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Automated tests and other repeatable behavioral verification mechanisms.

### Requirement

Tests SHOULD verify required observable behavior rather than unnecessarily depend on private implementation details.

### Rationale

Tests coupled to incidental implementation details may fail during valid refactoring even when required behavior remains unchanged.

Behavior-focused tests support implementation evolution while preserving meaningful guarantees.

### Exceptions

Implementation-specific verification may be appropriate when internal behavior itself represents an applicable requirement, architectural constraint, security guarantee, performance requirement, or significant correctness invariant.

### Enforcement

Test design review, code review, and regression verification.

### Implementation Guidance

Observable behavior may include:

- Returned values.
- Documented failure outcomes.
- Persistent state changes.
- Published events.
- User-visible behavior.
- Required external interactions.
- Enforced invariants.
- Contractually significant side effects.

Internal interaction assertions may be appropriate when those interactions are part of the required behavior.

### Related Rules

- ARCH-004
- CODE-004
- TEST-003
- TEST-010

---

## TEST-010: Use meaningful assertions

**Status:** Draft

**Requirement level:** MUST

**Scope:** Automated tests and other verification mechanisms that evaluate expected outcomes.

### Requirement

Verification mechanisms MUST evaluate meaningful conditions capable of detecting violations of the behavior or guarantee they are intended to verify.

### Rationale

Executing an implementation without evaluating its relevant outcomes may create an appearance of verification without establishing correctness.

Meaningful assertions provide evidence that required behavior is preserved.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Test review, mutation testing where practical, regression verification, and code review.

### Implementation Guidance

Meaningful assertions may evaluate:

- Expected values.
- State transitions.
- Error categories.
- Data invariants.
- Permission enforcement.
- Required side effects.
- Absence of prohibited side effects.
- Resource lifecycle guarantees.

Successful execution without an explicit assertion may be sufficient when successful completion itself is the intended guarantee.

Assertions should not merely reproduce the implementation logic under test.

### Related Rules

- PRN-014
- CODE-004
- TEST-009
- TEST-022

---

## TEST-011: Maintain test independence

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Automated tests intended to represent independently verifiable scenarios.

### Requirement

Tests SHOULD execute without relying on undocumented execution order, residual state, or successful execution of unrelated tests.

### Rationale

Order-dependent tests may pass or fail according to unrelated execution conditions, making verification unreliable and difficult to diagnose.

Test independence supports selective execution, parallelization, and reproducibility.

### Exceptions

Explicitly defined multi-step scenarios and controlled sequential verification workflows may depend on earlier steps when those dependencies are part of the intended scenario.

### Enforcement

Isolated test execution, randomized execution order, parallel execution where appropriate, and test review.

### Implementation Guidance

Shared setup infrastructure may be appropriate when it preserves isolation between relevant scenarios.

Tests may use transactions, controlled fixtures, environment resets, isolated resources, or equivalent mechanisms.

A multi-step business workflow may be represented as one coordinated test scenario.

### Related Rules

- CODE-008
- CODE-018
- TEST-012
- TEST-013

---

## TEST-012: Maintain reliable and deterministic tests

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Repeatable automated tests and verification mechanisms.

### Requirement

Tests SHOULD produce consistent verification outcomes under equivalent relevant execution conditions.

### Rationale

Uncontrolled nondeterminism reduces confidence in test results, increases diagnostic effort, and encourages contributors to disregard legitimate failures.

Reliable tests provide actionable verification evidence.

### Exceptions

Statistical testing, randomized testing, concurrency testing, performance testing, and other intentionally variable verification mechanisms may use controlled nondeterminism appropriate to their objectives.

### Enforcement

Repeated execution, flaky-test analysis, test review, and controlled environment verification.

### Implementation Guidance

Potential sources of unintended nondeterminism include:

- Uncontrolled system time.
- Random values.
- Shared mutable state.
- External network dependencies.
- Execution ordering.
- Asynchronous timing assumptions.
- Environment-specific configuration.

Where appropriate, use controlled clocks, recorded random seeds, explicit synchronization, isolated resources, and predictable test inputs.

Avoid arbitrary delays as substitutes for reliable synchronization when an appropriate synchronization mechanism is available.

### Related Rules

- CODE-008
- CODE-018
- TEST-011
- TEST-018

---

## TEST-013: Control test data

**Status:** Draft

**Requirement level:** MUST

**Scope:** Test fixtures, generated test data, seeded environments, and data required for verification.

### Requirement

Verification mechanisms MUST establish and control the data assumptions necessary to produce meaningful and reproducible verification outcomes.

### Rationale

Uncontrolled test data may cause unreliable results, obscure failure conditions, introduce environmental dependencies, and expose sensitive information.

Controlled test data supports reproducibility and reliable scenario verification.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Fixture review, environment verification, test review, and automated test execution.

### Implementation Guidance

Appropriate test data mechanisms may include:

- Explicit fixtures.
- Data factories.
- Seeded datasets.
- Synthetic data.
- Controlled database state.
- Recorded and sanitized integration responses.
- Reproducible generated inputs.

Test data should represent relevant valid, invalid, boundary, and exceptional conditions.

Sensitive and production-derived data remain subject to applicable security and privacy requirements.

### Related Rules

- PRN-013
- CODE-016
- TEST-011
- TEST-012
- TEST-019

---

## TEST-014: Use test doubles appropriately

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Mocks, stubs, fakes, spies, simulators, and equivalent replacements for real dependencies.

### Requirement

Test doubles SHOULD be used in a manner that preserves the meaningful verification guarantees of the test without introducing unjustified assumptions about the replaced dependency.

### Rationale

Excessive or inaccurate dependency replacement may produce successful tests that do not reflect actual system behavior.

Appropriate test doubles support isolation, reproducibility, and efficient verification.

### Exceptions

Highly isolated verification may intentionally replace complex dependencies when the test objective does not include their actual behavior and relevant integration guarantees are verified separately.

### Enforcement

Test design review, integration testing, contract testing, and code review.

### Implementation Guidance

Test doubles may be appropriate for:

- Expensive external operations.
- Unavailable external systems.
- Controlled failure simulation.
- Deterministic behavior.
- Isolated business logic verification.
- Avoiding destructive side effects.

Avoid replacing the behavior that the test is intended to verify.

Mocked contracts should remain consistent with the relevant real interfaces.

Interaction assertions should be used when the interaction itself represents a meaningful requirement.

### Related Rules

- ARCH-012
- TEST-003
- TEST-008
- TEST-009
- TEST-010

---

## TEST-015: Verify relevant boundary conditions

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Implementations whose behavior depends on input ranges, state transitions, limits, classifications, or conditional decisions.

### Requirement

Verification SHOULD include relevant boundary conditions and representative input categories where incorrect handling could affect required behavior.

### Rationale

Defects frequently occur at limits, transitions, empty states, exceptional inputs, and other conditions not represented by typical successful examples.

Boundary verification improves confidence in implementation correctness.

### Exceptions

Additional boundary verification may be unnecessary when the relevant guarantees are reliably established through existing contracts, type systems, constraints, or other verification mechanisms.

### Enforcement

Test design review, boundary-value testing, property-based testing, and automated testing.

### Implementation Guidance

Relevant conditions may include:

- Empty and absent values.
- Minimum and maximum supported values.
- Values immediately outside supported limits.
- Invalid input combinations.
- State transition boundaries.
- Date and time transitions.
- Precision and rounding boundaries.
- Duplicate values.
- Large collections.

Exhaustive enumeration is not universally required.

Verification should reflect meaningful equivalence classes and applicable risks.

### Related Rules

- CODE-004
- CODE-016
- NAME-009
- TEST-002
- TEST-007

---

## TEST-016: Maintain understandable tests

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Maintained test implementations and verification artifacts.

### Requirement

Tests SHOULD communicate their intended scenario, relevant setup, execution behavior, and expected outcome with sufficient clarity for their intended contributors.

### Rationale

Unclear tests are difficult to maintain, diagnose, and evaluate for meaningful verification.

Understandable tests preserve knowledge of expected software behavior.

### Exceptions

Generated tests, property-based tests, specialized verification frameworks, and other justified mechanisms may use alternative representations when their verification objectives remain identifiable.

### Enforcement

Test review, code review, and maintainability analysis.

### Implementation Guidance

Appropriate organizational patterns may include:

- Arrange, Act, Assert.
- Given, When, Then.
- Descriptive scenario names.
- Parameterized test cases.
- Focused setup functions.
- Reusable test data factories.

Test abstractions should improve clarity without hiding information necessary to understand the scenario.

Applicable coding and naming standards also apply to maintained test implementations.

### Related Rules

- CODE-001
- CODE-002
- CODE-012
- NAME-001
- TEST-010

---

## TEST-017: Maintain reproducible test execution

**Status:** Draft

**Requirement level:** MUST

**Scope:** Automated verification suites and repeatable project verification workflows.

### Requirement

Projects MUST provide identifiable and reproducible mechanisms for executing their applicable verification suites under supported execution conditions.

### Rationale

Verification that depends on undocumented commands, local machine state, or inaccessible configuration cannot be reliably reproduced by contributors or automated systems.

Reproducible execution supports collaboration, CI, and consistent quality assessment.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Clean-environment execution, CI verification, documentation review, and test infrastructure review.

### Implementation Guidance

Reproducible execution may require:

- Documented execution commands.
- Declared dependencies.
- Supported runtime versions.
- Environment configuration.
- Required test services.
- Test data initialization.
- Resource cleanup.
- Identifiable execution results.

Local and CI environments should preserve materially equivalent verification conditions where relevant.

Identical physical execution environments are not universally required.

### Related Rules

- PRN-007
- PRN-014
- STR-012
- STR-013
- TEST-013

---

## TEST-018: Address unreliable verification

**Status:** Draft

**Requirement level:** MUST

**Scope:** Tests and verification mechanisms exhibiting known intermittent, misleading, or otherwise unreliable outcomes.

### Requirement

Known verification unreliability MUST be addressed through correction or an explicitly controlled process that preserves visibility of the affected verification limitations.

### Rationale

Unreliable tests reduce confidence in verification results and may conceal legitimate regressions.

Ignoring intermittent failures encourages contributors to treat unsuccessful verification as normal.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Flaky-test monitoring, test review, CI analysis, defect tracking, and repeated execution.

### Implementation Guidance

Appropriate responses may include:

- Correcting the underlying implementation defect.
- Correcting the test implementation.
- Stabilizing the execution environment.
- Removing uncontrolled timing dependencies.
- Temporarily quarantining an unreliable test.
- Replacing an unsuitable verification mechanism.

Temporary quarantine should identify the affected behavior, reason, ownership, and intended resolution conditions.

Repeated execution until a test passes does not independently establish that the underlying behavior is reliable.

### Related Rules

- CODE-019
- CODE-020
- TEST-012
- TEST-022
- TEST-023

---

## TEST-019: Isolate test execution from protected environments

**Status:** Draft

**Requirement level:** MUST

**Scope:** Verification involving persistent data, external services, infrastructure resources, user accounts, or operations with potentially harmful side effects.

### Requirement

Test execution MUST be appropriately isolated or controlled to prevent unauthorized modifications, unintended side effects, and unacceptable risks to protected environments and data.

### Rationale

Tests may create, modify, or remove data, invoke external services, consume resources, or trigger real business operations.

Insufficient isolation may cause production incidents, financial consequences, privacy violations, and data loss.

### Exceptions

Explicitly authorized production verification may be performed when its scope, side effects, access permissions, and operational risks are appropriately controlled.

### Enforcement

Environment configuration review, access control verification, infrastructure review, security testing, and test execution safeguards.

### Implementation Guidance

Appropriate isolation mechanisms may include:

- Dedicated test databases.
- Disposable environments.
- Sandboxed external integrations.
- Synthetic test accounts.
- Restricted credentials.
- Transaction rollback.
- Network restrictions.
- Explicit environment safeguards.

Production smoke tests and synthetic monitoring may be appropriate when their effects are deliberately controlled.

Test execution must remain subject to applicable security and privacy requirements.

### Related Rules

- PRN-013
- ARCH-011
- CODE-017
- TEST-013

---

## TEST-020: Evaluate verification coverage meaningfully

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Evaluation of software verification completeness and test coverage.

### Requirement

Projects SHOULD evaluate verification coverage according to meaningful behavior, requirements, risks, and relevant execution paths rather than rely exclusively on numerical coverage metrics.

### Rationale

High source-code coverage does not necessarily establish correct behavior, meaningful assertions, adequate boundary verification, or reliable integration.

Coverage evaluation should identify important verification gaps rather than merely optimize reported percentages.

### Exceptions

Simplified coverage evaluation may be appropriate for small, low-risk, temporary, or experimental implementations.

### Enforcement

Coverage analysis, requirements traceability, test review, mutation testing where practical, and risk-based verification review.

### Implementation Guidance

Relevant coverage measures may include:

- Requirement coverage.
- Business rule coverage.
- Critical workflow coverage.
- Failure-path coverage.
- Integration boundary coverage.
- Statement coverage.
- Branch coverage.
- Mutation testing results.

Numerical coverage thresholds may be established by applicable project or technology standards when they provide meaningful value.

No universal minimum coverage percentage is established by this requirement.

### Related Rules

- PRN-002
- PRN-014
- TEST-002
- TEST-006
- TEST-010

---

## TEST-021: Maintain verification alongside implementations

**Status:** Draft

**Requirement level:** MUST

**Scope:** Implementation changes affecting existing verification artifacts, test contracts, fixtures, or expected behavior.

### Requirement

Contributors MUST maintain affected verification artifacts so that they continue to accurately evaluate the applicable requirements after implementation changes.

### Rationale

Tests that no longer represent required behavior may produce misleading failures, conceal defects, or provide invalid confidence in implementation correctness.

Maintaining verification alongside implementations preserves its engineering value.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, test execution, regression verification, and contract review.

### Implementation Guidance

Tests may require modification when:

- Applicable requirements change.
- Public contracts change.
- Existing tests contain incorrect assumptions.
- Test infrastructure changes.
- Verification becomes redundant or obsolete.

Valid tests should not be changed merely because an implementation fails to satisfy an unchanged requirement.

Behavior-preserving refactoring should generally preserve existing behavioral verification.

### Related Rules

- PRN-015
- CODE-004
- TEST-004
- TEST-009
- TEST-022

---

## TEST-022: Do not manipulate verification outcomes

**Status:** Draft

**Requirement level:** MUST NOT

**Scope:** Changes to tests, assertions, verification tooling, quality gates, configuration, and verification reporting.

### Requirement

Contributors MUST NOT weaken, bypass, disable, or manipulate verification mechanisms solely to obtain a successful verification outcome without establishing the underlying required guarantees.

### Rationale

Manipulating verification outcomes conceals defects and invalidates the evidence used to assess software quality.

Verification mechanisms must remain trustworthy.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, CI configuration review, test change review, audit mechanisms, and regression verification.

### Implementation Guidance

Potential violations include:

- Removing a valid assertion because it fails.
- Changing an expected result to match incorrect behavior.
- Disabling a failing test without addressing or controlling its underlying issue.
- Mocking the behavior that the test is intended to verify.
- Suppressing meaningful static analysis errors without establishing correctness.
- Reducing required coverage thresholds solely to pass a quality gate.
- Ignoring unsuccessful verification commands.
- Fabricating successful verification results.

Legitimate changes to incorrect, obsolete, redundant, or unreliable verification mechanisms remain appropriate when their justification is established.

Authorized temporary exceptions must preserve visibility of the affected verification limitations.

### Related Rules

- CODE-005
- CODE-020
- TEST-010
- TEST-018
- TEST-021
- TEST-023

---

## TEST-023: Report verification results accurately

**Status:** Draft

**Requirement level:** MUST

**Scope:** Verification reports, change summaries, CI results, code reviews, release assessments, and human or AI-generated implementation reports.

### Requirement

Verification reporting MUST accurately distinguish completed verification, unsuccessful verification, incomplete verification, unexecuted verification, and known verification limitations.

### Rationale

Incorrect verification reporting may cause contributors to rely on guarantees that have not been established.

Accurate reporting supports informed engineering decisions and trustworthy collaboration.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Review of execution records, CI results, change reports, and verification evidence.

### Implementation Guidance

Relevant reporting information may include:

- Verification commands executed.
- Successful and unsuccessful results.
- Tests or checks that were not executed.
- Skipped or quarantined tests.
- Environmental limitations.
- Unavailable dependencies.
- Known pre-existing failures.
- Verification performed manually.
- Remaining verification gaps.

Successful execution of a limited verification suite does not establish that every applicable requirement has been verified.

AI agents must not claim to have executed verification mechanisms that they have not actually executed.

### Related Rules

- PRN-012
- PRN-014
- CODE-020
- TEST-018
- TEST-022

---

## TEST-024: Establish required verification gates

**Status:** Draft

**Requirement level:** MUST

**Scope:** Maintained projects with defined change acceptance, integration, release, or deployment processes.

### Requirement

Projects MUST establish identifiable verification conditions that must be satisfied before changes are accepted into applicable protected integration, release, or deployment stages.

### Rationale

Verification without defined acceptance conditions may allow known defects, incompatible changes, or failed quality checks to enter protected environments.

Verification gates establish consistent quality expectations and reduce uncontrolled integration risk.

### Exceptions

Emergency changes or other explicitly authorized deviations may proceed through an established exception process that accounts for the associated risks and remaining verification obligations.

### Enforcement

CI configuration, repository protection rules, release verification, deployment controls, and change review.

### Implementation Guidance

Applicable verification gates may include:

- Automated tests.
- Formatting verification.
- Linting.
- Type checking.
- Static analysis.
- Build verification.
- Architectural validation.
- Security scanning.
- Database migration verification.
- Required review or approval.
- Smoke testing.

Verification gates should reflect the project's testing strategy and applicable engineering requirements.

Not every verification mechanism must execute at every integration or deployment stage.

Detailed pipeline organization and execution policies are governed by applicable continuous integration and delivery standards.

### Related Rules

- PRN-010
- PRN-014
- ARCH-017
- TEST-001
- TEST-002
- TEST-017
- TEST-022
- TEST-023