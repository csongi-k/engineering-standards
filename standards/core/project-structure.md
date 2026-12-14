# Core Project Structure Standards

## Purpose

This document defines technology-independent requirements for the physical organization of software projects.

These standards govern file placement, directory organization, module representation, shared implementations, configuration, tests, resources, and structural evolution.

The objective is to establish predictable, discoverable, maintainable, and architecturally consistent project structures.

These standards extend the Core Engineering Principles and Core Architectural Standards without prescribing a universal directory layout.

Technology-specific standards and project-specific architectural decisions may define concrete structural conventions.

---

## STR-001: Establish an identifiable project structure

**Status:** Draft

**Requirement level:** MUST

**Scope:** Software projects containing maintained source code, configuration, tests, documentation, or other engineering artifacts.

### Requirement

Projects MUST establish an identifiable organizational structure that allows contributors to determine where relevant implementations and engineering artifacts belong.

### Rationale

Unclear project organization increases discovery costs, encourages inconsistent file placement, and makes maintenance and collaboration more difficult.

An identifiable structure provides a predictable foundation for both human developers and AI agents.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Repository review, documentation review, code review, and structural validation where practical.

### Implementation Guidance

The project structure may be established through documented conventions, framework conventions, architectural documentation, or an appropriate combination of these mechanisms.

Small projects do not require elaborate directory hierarchies or extensive structural documentation.

### Related Rules

- PRN-002
- PRN-007
- PRN-009

---

## STR-002: Align project structure with architecture

**Status:** Draft

**Requirement level:** MUST

**Scope:** Projects with established architectural components, boundaries, modules, layers, or subsystems.

### Requirement

The physical organization of a project MUST preserve its established architectural boundaries and responsibilities.

### Rationale

A project structure that contradicts its architecture makes boundaries difficult to identify and encourages uncontrolled dependencies and misplaced functionality.

Structural alignment makes architectural decisions visible within the implementation.

### Exceptions

Technology or framework constraints may require alternative physical representations when the intended architectural boundaries remain identifiable and enforceable.

### Enforcement

Architecture review, repository review, dependency analysis, and structural validation.

### Implementation Guidance

Physical directories do not necessarily correspond directly to architectural components.

Architectural boundaries may also be represented through packages, namespaces, module definitions, access restrictions, or other appropriate mechanisms.

### Related Rules

- ARCH-001
- ARCH-002
- ARCH-003
- ARCH-016

---

## STR-003: Organize files according to responsibility

**Status:** Draft

**Requirement level:** MUST

**Scope:** Maintained source files and implementation artifacts.

### Requirement

Files MUST be placed within the organizational unit responsible for their primary purpose according to the project's established structural conventions.

### Rationale

Misplaced implementations reduce discoverability, obscure ownership, and encourage inappropriate dependencies.

Responsibility-based placement makes it easier to locate, understand, and modify related functionality.

### Exceptions

Framework requirements, build systems, code generation, or other technical constraints may require alternative file placement.

### Enforcement

Code review, repository review, and structural validation where practical.

### Implementation Guidance

File placement should reflect the responsibility of the implementation rather than merely the location from which it is currently used.

An implementation belonging to a specific business feature should not automatically become shared functionality simply because another feature consumes it.

### Related Rules

- PRN-004
- PRN-005
- ARCH-002
- STR-002

---

## STR-004: Colocate related implementations

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Files and artifacts contributing to a common responsibility, feature, component, or implementation.

### Requirement

Closely related implementations SHOULD be organized together when colocation improves discoverability, cohesion, and maintenance.

### Rationale

Unnecessary physical separation increases navigation effort and makes related changes more difficult to identify and implement consistently.

Colocation supports understanding and modification of related behavior.

### Exceptions

Separate placement may be justified by architectural boundaries, framework conventions, independent deployment, testing infrastructure, security constraints, or other meaningful organizational requirements.

### Enforcement

Repository review, architecture review, and code review.

### Implementation Guidance

Colocation may apply to implementation files, tests, schemas, types, styles, resources, and documentation.

Colocation does not authorize violations of established architectural boundaries.

The appropriate organizational unit depends on the project's architecture and technology.

### Related Rules

- PRN-005
- ARCH-001
- STR-003

---

## STR-005: Distinguish public and private implementations

**Status:** Draft

**Requirement level:** MUST

**Scope:** Organizational units representing architectural components with designated public interfaces and private implementations.

### Requirement

The project structure MUST make the distinction between public interfaces and private implementation details identifiable.

### Rationale

An unclear distinction between public and private implementations encourages consumers to depend on internal details and undermines architectural encapsulation.

Identifiable visibility boundaries support independent component evolution.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, module export validation, import restrictions, dependency analysis, and architecture tests.

### Implementation Guidance

Visibility may be represented through module entry points, package exports, namespaces, access modifiers, directory conventions, or equivalent mechanisms.

A dedicated internal directory or a single entry-point file is not universally required.

### Related Rules

- ARCH-004
- ARCH-006
- STR-002

---

## STR-006: Introduce shared implementations deliberately

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Shared modules, reusable components, common libraries, and implementations consumed across organizational boundaries.

### Requirement

Implementations SHOULD be placed within shared organizational units only when their responsibilities and intended consumers justify shared ownership.

### Rationale

Premature promotion of implementations into shared locations may obscure ownership, introduce unnecessary coupling, and create unstable abstractions.

Shared implementations should represent meaningful common responsibilities rather than merely similar implementation details.

### Exceptions

Shared placement may be justified by framework conventions, cross-cutting infrastructure responsibilities, established design systems, or sufficiently credible reuse requirements.

### Enforcement

Architecture review, code review, dependency analysis, and repository review.

### Implementation Guidance

Before moving an implementation into a shared location, consider:

- Whether the implementation belongs to an identifiable domain or feature.
- Whether its consumers depend on the same underlying responsibility.
- Whether shared ownership is appropriate.
- Whether a public interface of an existing component would be sufficient.
- Whether sharing introduces undesirable dependencies.
- Whether the expected reuse justifies the abstraction and maintenance costs.

Multiple consumers alone do not establish that an implementation belongs in a globally shared location.

### Related Rules

- PRN-003
- PRN-006
- PRN-008
- PRN-016
- ARCH-004
- STR-003

---

## STR-007: Avoid ambiguous catch-all organizational units

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Directories, modules, packages, and other organizational units containing miscellaneous or broadly classified implementations.

### Requirement

Projects SHOULD NOT use organizational units as unrestricted collection points for implementations with unrelated or undefined responsibilities.

### Rationale

Catch-all organizational units gradually accumulate unrelated functionality, obscure ownership, reduce cohesion, and make dependency relationships difficult to understand.

They frequently become informal mechanisms for bypassing architectural boundaries.

### Exceptions

Broadly named organizational units may be appropriate when their responsibilities, permitted contents, and intended consumers are sufficiently defined.

### Enforcement

Repository review, architecture review, and code review.

### Implementation Guidance

Names such as `utils`, `helpers`, `common`, `shared`, `lib`, and `misc` are not inherently prohibited.

Their suitability depends on whether they represent a meaningful organizational responsibility.

An organizational unit containing focused, technology-independent utility functions may be appropriate.

An organizational unit containing unrelated business rules, API clients, formatting functions, configuration, and application state without clear boundaries is generally inappropriate.

### Related Rules

- PRN-004
- PRN-005
- ARCH-002
- STR-003
- STR-006

---

## STR-008: Avoid unnecessary structural nesting

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Directory hierarchies, namespaces, packages, and nested organizational units.

### Requirement

Projects SHOULD NOT introduce additional structural nesting without a meaningful organizational, architectural, or technical purpose.

### Rationale

Unnecessary nesting increases navigation effort, obscures implementations, and introduces structural complexity without corresponding engineering value.

### Exceptions

Additional nesting may be justified by framework conventions, architectural boundaries, access restrictions, domain organization, generated structures, or other meaningful requirements.

### Enforcement

Repository review and code review.

### Implementation Guidance

Directory depth alone is not a reliable measure of structural quality.

Additional levels should represent meaningful distinctions rather than arbitrary organizational layers.

No universal maximum directory depth is established by this requirement.

### Related Rules

- PRN-001
- PRN-002
- STR-003

---

## STR-009: Avoid unnecessary structural fragmentation

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Files, directories, modules, packages, and other implementation units.

### Requirement

Projects SHOULD NOT divide closely related implementations into separate organizational units when the separation provides insufficient engineering value.

### Rationale

Excessive fragmentation increases navigation effort, obscures related behavior, and may introduce unnecessary interfaces and dependencies.

Structural separation should improve the organization of the system rather than merely increase the number of implementation units.

### Exceptions

Additional separation may be justified by independent responsibilities, testing requirements, reuse, access restrictions, build constraints, framework conventions, or other meaningful engineering requirements.

### Enforcement

Code review, repository review, and architecture review.

### Implementation Guidance

A separate file is not required for every function, type, constant, or minor implementation detail.

Conversely, implementations with independently evolving responsibilities may benefit from separate files or modules.

File size and line count may indicate a need for review but should not independently determine structural decomposition.

### Related Rules

- PRN-001
- PRN-004
- PRN-005
- PRN-016
- STR-004

---

## STR-010: Maintain consistent organizational patterns

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Organizational units with comparable responsibilities within the same project.

### Requirement

Organizational units with comparable responsibilities SHOULD follow consistent structural conventions where those conventions remain appropriate.

### Rationale

Consistent organizational patterns improve predictability, discoverability, onboarding, and maintenance.

They reduce the need for contributors to rediscover the organization of each implementation independently.

### Exceptions

Structural differences may be justified by differing responsibilities, complexity, lifecycle, framework requirements, or other meaningful constraints.

### Enforcement

Repository review, code review, and automated structural validation where practical.

### Implementation Guidance

Consistency does not require every module to contain an identical set of directories and files.

Optional structural elements should be introduced when required by the implementation.

Empty directories, placeholder files, and unnecessary layers should not be created solely to reproduce a structural pattern.

### Related Rules

- PRN-002
- PRN-008
- PRN-009
- STR-001

---

## STR-011: Distinguish generated and maintained artifacts

**Status:** Draft

**Requirement level:** MUST

**Scope:** Projects containing generated source code, build outputs, generated documentation, generated configuration, or other reproducible artifacts.

### Requirement

Generated artifacts MUST be identifiable and distinguishable from manually maintained authoritative implementations.

### Rationale

An unclear distinction between generated and maintained artifacts may lead to accidental modification, overwritten changes, duplicated authority, and inconsistent regeneration.

Explicit identification supports reproducibility and reliable maintenance.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Repository review, generation configuration review, build verification, and automated artifact validation.

### Implementation Guidance

Generated artifacts may be identified through dedicated directories, file headers, naming conventions, generation metadata, or documented tooling conventions.

Generated artifacts may be committed to version control when justified by distribution, reproducibility, compatibility, or operational requirements.

The appropriate version control policy depends on the artifact's purpose and generation process.

### Related Rules

- PRN-003
- PRN-007
- PRN-015

---

## STR-012: Establish predictable test placement

**Status:** Draft

**Requirement level:** MUST

**Scope:** Projects containing automated tests, test fixtures, test support implementations, or verification artifacts.

### Requirement

Projects MUST establish consistent and discoverable placement conventions for test-related artifacts.

### Rationale

Unpredictable test placement makes verification coverage difficult to understand and increases the likelihood that related tests are overlooked during implementation changes.

Predictable placement supports maintenance and automated test discovery.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Test discovery configuration, repository review, code review, and automated structural validation.

### Implementation Guidance

Tests may be colocated with implementations, maintained in dedicated test directories, or organized using a combination of these approaches.

Different test categories may use different placement conventions.

Test fixtures, test support utilities, and test configuration should have identifiable responsibilities and locations.

This requirement governs test organization rather than the required testing strategy or coverage.

### Related Rules

- PRN-009
- PRN-014
- STR-001
- STR-004

---

## STR-013: Establish predictable configuration placement

**Status:** Draft

**Requirement level:** MUST

**Scope:** Application configuration, environment configuration, build configuration, tooling configuration, and deployment configuration.

### Requirement

Projects MUST establish identifiable placement and ownership conventions for configuration artifacts.

### Rationale

Scattered or ambiguously owned configuration increases the risk of inconsistent behavior, duplicated settings, incorrect environment assumptions, and maintenance errors.

Predictable configuration organization supports reliable operation and discoverability.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Repository review, configuration review, build verification, and automated configuration validation where practical.

### Implementation Guidance

Configuration may be maintained at repository, application, module, environment, or infrastructure level according to its responsibility.

Framework and tooling conventions may require configuration files at designated locations.

Configuration placement does not require all configuration to be stored in a single directory or file.

Secrets and sensitive configuration values are governed by applicable security standards.

### Related Rules

- PRN-003
- PRN-007
- ARCH-007
- STR-003

---

## STR-014: Establish predictable resource placement

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Static assets, localization resources, templates, schemas, fixtures, and other non-executable or supporting artifacts.

### Requirement

Supporting resources SHOULD be organized according to their ownership, intended consumers, and established project conventions.

### Rationale

Unstructured resources become difficult to discover, maintain, replace, and remove safely.

Predictable resource organization improves ownership and reduces accidental duplication.

### Exceptions

Alternative placement may be required by framework conventions, build processes, deployment requirements, external tooling, or other technical constraints.

### Enforcement

Repository review, code review, build verification, and structural validation where practical.

### Implementation Guidance

Resources specific to a component or feature may be colocated with that component.

Globally consumed resources may be maintained in designated shared locations when shared ownership is appropriate.

Resource placement should distinguish authoritative maintained resources from generated or externally supplied artifacts where relevant.

### Related Rules

- PRN-003
- PRN-005
- STR-003
- STR-004
- STR-006
- STR-011

---

## STR-015: Inspect existing organization before introducing files

**Status:** Draft

**Requirement level:** MUST

**Scope:** Changes that introduce new maintained files, directories, modules, packages, or other organizational units into existing projects.

### Requirement

Contributors MUST determine the applicable existing organizational conventions before introducing new implementation artifacts.

### Rationale

Introducing files without understanding the existing structure frequently results in misplaced implementations, duplicated organizational units, inconsistent patterns, and architectural drift.

Inspection supports consistent and deliberate implementation placement.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, repository review, and verification of compliance with documented structural conventions.

### Implementation Guidance

Relevant information may include:

- Existing implementations with comparable responsibilities.
- Project architecture documentation.
- Module ownership and public interfaces.
- Applicable technology and framework conventions.
- Existing shared implementations.
- Project-specific structural requirements.

This requirement applies equally to human contributors and AI coding agents.

An existing implementation pattern should not be reproduced when it contradicts an applicable architectural or structural requirement.

### Related Rules

- PRN-009
- ARCH-016
- STR-001
- STR-003
- STR-010

---

## STR-016: Control significant structural changes

**Status:** Draft

**Requirement level:** MUST

**Scope:** Changes that materially affect established project organization, module placement, public entry points, resource discovery, build behavior, or architectural representation.

### Requirement

Significant structural changes MUST be evaluated for their impact on affected implementations, consumers, tooling, and established architectural decisions before adoption.

### Rationale

Structural changes may affect imports, dependency relationships, build configuration, test discovery, deployment processes, and contributor workflows.

Uncontrolled restructuring introduces avoidable regressions and maintenance costs.

### Exceptions

Emergency remediation may require immediate structural changes when delaying the change would introduce greater risk.

Such changes should receive retrospective evaluation when practical.

### Enforcement

Change review, architecture review, dependency analysis, build verification, and automated testing.

### Implementation Guidance

Structural changes should account for relevant effects on:

- Import paths and public interfaces.
- Architectural boundaries.
- Build and deployment configuration.
- Test discovery and execution.
- Resource resolution.
- Documentation and project instructions.
- External consumers.
- Generated artifacts.

Routine file placement within established conventions does not require formal structural change approval.

Unrelated restructuring should generally be separated from functional changes when doing so improves reviewability.

### Related Rules

- PRN-015
- PRN-017
- ARCH-016
- ARCH-018
- STR-002
- STR-010