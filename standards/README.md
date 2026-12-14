# Engineering Standards Specification

## 1. Purpose

This document defines how engineering standards are organized, written, interpreted, applied, enforced, and maintained within the Engineering Standards Framework.

All standards maintained in this repository must conform to this specification.

The objective is to ensure that standards remain consistent, unambiguous, maintainable, traceable, and suitable for both human developers and AI-assisted development workflows.

## 2. Standards Organization

Standards are organized into the following categories.

### 2.1. Core Standards

Core standards define universal engineering principles and requirements that are independent of specific programming languages, frameworks, platforms, and vendors.

Core standards establish the foundation upon which other standards are built.

They must not prescribe technology-specific implementation details or unnecessarily restrict valid architectural approaches.

### 2.2. Domain Standards

Domain standards define requirements applicable to particular areas of software engineering.

Examples include:

- Frontend development
- Backend development
- API design
- Database development
- Mobile development
- Infrastructure
- Distributed systems

Domain standards extend and specialize core standards within their respective scopes.

### 2.3. Technology Standards

Technology standards define requirements and recommendations specific to programming languages, frameworks, platforms, libraries, and development tools.

Technology standards may establish implementation conventions for satisfying applicable core and domain requirements.

Technology-specific requirements must remain within their declared scope.

### 2.4. Project Profiles

Project profiles define reusable combinations of applicable standards for particular types of software projects.

A profile may select core, domain, and technology standards, together with recommended tooling and quality gates.

Profiles primarily define applicability and composition. They should not duplicate requirements already defined in individual standards.

### 2.5. Project-Specific Standards

Individual projects may define additional requirements, architectural decisions, implementation conventions, and approved exceptions.

Project-specific standards must be maintained within the consuming project.

Reusable requirements should be considered for inclusion in the central framework when they provide value beyond an individual project.

## 3. Requirement Levels

The following normative keywords define the obligation associated with a requirement.

| Keyword | Meaning |
|---|---|
| MUST | An obligatory requirement. |
| MUST NOT | A prohibited action or behavior. |
| SHOULD | A recommended practice that may be disregarded when a valid justification exists. |
| SHOULD NOT | A discouraged practice that may be used when a valid justification exists. |
| MAY | An optional practice or permitted decision. |

These keywords are normative when used in uppercase within a requirement.

Lowercase occurrences are interpreted according to their ordinary meaning.

Mandatory requirements must be reserved for practices whose consistent application provides substantial engineering value or mitigates meaningful risk.

Recommendations should be preferred when the appropriate decision depends on project context, implementation constraints, or engineering trade-offs.

Optional practices should be documented only when they provide useful guidance.

## 4. Rule Identification

Every normative rule must have a unique and stable identifier.

Identifiers follow the format:

`CATEGORY-NNN`

Where:

- `CATEGORY` is the registered category prefix.
- `NNN` is a sequential numeric identifier containing at least three digits.

Examples:

- `PRN-001`
- `ARCH-001`
- `CODE-001`
- `SEC-001`
- `TS-001`

Identifiers must not depend on the position of a rule within a document.

Once published, a rule identifier must remain associated with the same requirement throughout its lifecycle.

Identifiers belonging to deprecated or retired rules must not be reassigned.

Moving a rule between documents must not change its identifier.

New category prefixes must be registered before use.

## 5. Rule Structure

Each normative rule must contain the following information.

### 5.1. Identifier and Title

A stable identifier and a concise, descriptive title.

### 5.2. Status

The current lifecycle status of the rule.

### 5.3. Requirement Level

The normative obligation associated with the rule.

### 5.4. Scope

The projects, technologies, components, situations, or engineering activities to which the rule applies.

### 5.5. Requirement

A clear and independently understandable statement of the expected or prohibited behavior.

A rule should express one primary requirement.

Independent requirements should be represented as separate rules.

### 5.6. Rationale

An explanation of the engineering problem addressed by the rule and the benefits of compliance.

The rationale should explain why the requirement exists rather than merely restating it.

### 5.7. Exceptions

Conditions under which deviation from the requirement is permitted.

If no predefined exceptions exist, this must be stated explicitly.

Project-specific exceptions are governed by the exception management process defined in this document.

### 5.8. Enforcement

The mechanisms through which compliance can be verified.

Enforcement may include automated analysis, testing, architectural validation, code review, or other appropriate verification processes.

### 5.9. Optional Information

Rules may additionally contain:

- Compliant examples
- Noncompliant examples
- Implementation guidance
- Related rule identifiers
- References
- Replacement rule identifiers
- Migration guidance

Examples and implementation guidance must not introduce additional normative requirements that are absent from the rule itself.

## 6. Rule Writing Principles

Standards must be written in clear, concise, and unambiguous language.

Rules must describe observable requirements wherever reasonably possible.

Rules should:

- Address an identifiable engineering problem.
- Provide meaningful engineering value.
- Be proportionate to the risks and costs involved.
- Define their applicability explicitly.
- Avoid unnecessary restrictions on valid solutions.
- Be independently understandable.
- Avoid duplicating existing requirements.
- Support consistent interpretation by humans and AI agents.
- Be verifiable wherever reasonably possible.

Rules must not:

- Introduce arbitrary restrictions without sufficient justification.
- Mandate unnecessary abstractions or complexity.
- Treat subjective preferences as universal engineering requirements.
- Prescribe technology-specific solutions within core standards.
- Duplicate requirements already defined elsewhere.
- Rely on ambiguous terms without sufficient context.
- Present illustrative examples as the only valid implementation unless explicitly required.

Related requirements should reference existing rule identifiers rather than reproduce their content.

## 7. Applicability

A rule applies when its declared scope matches the project, technology, component, or activity under consideration.

Core standards apply according to their individual scopes.

Domain standards apply when the corresponding engineering domain is present.

Technology standards apply when the corresponding technology is used.

Project profiles may assist in selecting applicable standards.

A rule that does not apply to a project does not require an exception.

Projects adopting the framework must identify the applicable standards and the framework version being used.

## 8. Composition and Specialization

Applicable standards are composed from the following layers:

1. Core standards
2. Domain standards
3. Technology standards
4. Project-specific standards

Project profiles assist in selecting and combining these layers.

More specific standards may:

- Clarify general requirements.
- Define context-specific implementation conventions.
- Establish additional requirements.
- Strengthen existing requirements.
- Select an implementation where a general requirement permits multiple alternatives.

More specific standards must not silently contradict, weaken, or invalidate applicable mandatory requirements.

Specialization must preserve the intent of the original requirement.

## 9. Conflict Resolution

When applicable standards appear to conflict, their scope, requirement levels, rationale, and intended behavior must be evaluated.

Conflicts should first be resolved through compatible interpretation or implementation.

When compatible interpretation is not possible:

- Conflicts between mandatory requirements must be resolved explicitly.
- Mandatory requirements take precedence over conflicting recommendations unless an approved exception applies.
- Conflicts between recommendations should be resolved according to project requirements, risk, and engineering trade-offs.
- Optional practices must not prevent compliance with mandatory requirements.

The order of standards layers alone does not authorize overriding a mandatory requirement.

Unresolved conflicts must be documented and escalated to the appropriate project or standards maintainer.

AI agents must not silently resolve conflicts by disregarding applicable mandatory requirements.

## 10. Exception Management

Exceptions permit controlled deviation from applicable requirements when compliance is impractical, inappropriate, or incompatible with legitimate project constraints.

Deviations from mandatory requirements require explicit approval and documentation.

Deviations from recommendations require proportionate justification. Persistent or significant deviations should be documented.

An exception to a mandatory requirement must identify:

- The affected rule identifier.
- The affected project, component, or implementation.
- The reason for the exception.
- Relevant risks and consequences.
- Compensating measures, where applicable.
- The responsible approver.
- The review date or expiration condition, where applicable.

Exceptions must be limited to their declared scope.

Temporary exceptions should be reviewed and removed when their underlying constraints no longer apply.

Exceptions must not authorize violations of applicable legal, regulatory, contractual, or other binding external obligations.

AI agents may identify and propose exceptions but must not independently approve them unless explicitly authorized.

## 11. Rule Lifecycle

Rules have one of the following lifecycle statuses.

| Status | Meaning |
|---|---|
| Draft | Proposed requirement that is not yet normative. |
| Active | Published requirement applicable according to its scope and requirement level. |
| Deprecated | Published requirement scheduled for replacement or removal. |
| Retired | Historical requirement that is no longer applicable in the current framework version. |

Draft rules must not be treated as mandatory requirements.

Deprecated rules remain applicable according to their existing requirement level until retired or explicitly superseded.

Deprecation notices should identify replacement rules and provide migration guidance where applicable.

Retired rule identifiers must remain reserved.

Rule lifecycle changes must be traceable through version control and release documentation.

## 12. Automated Enforcement

Compliance should be verified automatically wherever reliable and proportionate enforcement mechanisms exist.

Enforcement mechanisms may include:

- Formatting and linting tools
- Static analysis
- Type checking
- Dependency and architecture validation
- Automated tests
- Security scanning
- Configuration validation
- CI/CD quality gates

Automated enforcement should reference the corresponding rule identifiers wherever practical.

Automated checks must reflect documented requirements rather than introduce undocumented restrictions.

A successful automated check does not necessarily establish complete compliance with a rule.

Requirements that cannot be reliably verified through automation must be evaluated through appropriate review processes.

Enforcement mechanisms must not be bypassed or weakened solely to obtain a successful verification result.

## 13. Versioning and Compatibility

The Engineering Standards Framework is versioned using semantic versioning.

Changes must be evaluated according to their impact on consuming projects.

After the framework reaches a stable major version:

- Major releases introduce incompatible changes to existing requirements or adoption contracts.
- Minor releases introduce backward-compatible additions and improvements.
- Patch releases introduce backward-compatible corrections and clarifications.

New or strengthened mandatory requirements that cause previously compliant projects to become noncompliant constitute incompatible changes unless introduced through an explicitly opt-in mechanism.

Changes during initial development may be incompatible and must be clearly documented.

Published framework versions must remain reproducible.

Consuming projects should adopt framework updates deliberately.

Changes to the central repository must not silently modify the requirements associated with an already adopted framework version.

## 14. Single Source of Truth

Each normative requirement must have one authoritative definition.

Other standards, profiles, templates, tooling configurations, and project documentation should reference the authoritative rule rather than duplicate its content.

Technology-specific guidance may explain how to satisfy a general requirement without redefining it.

Generated or synchronized representations must remain traceable to their authoritative source and framework version.

## 15. Standards Maintenance

Standards must be maintained as evolving engineering assets.

New and modified rules should be evaluated against the following criteria:

- Technical correctness
- Practical applicability
- Clarity
- Engineering value
- Proportionality
- Enforceability
- Compatibility
- Maintainability

Standards should be refined based on practical experience, evidence, identified risks, and changes in engineering practices.

Rules that no longer provide sufficient value should be revised, deprecated, or retired.

Changes must follow the repository's contribution and review process.

## 16. Interpretation by AI Agents

AI agents working with the framework must:

- Identify the applicable standards before performing relevant work.
- Respect the declared scope and requirement level of each rule.
- Distinguish mandatory requirements from recommendations and optional practices.
- Use authoritative rule definitions when clarification is necessary.
- Respect project-specific decisions and approved exceptions.
- Identify conflicts and unresolved ambiguities.
- Avoid inventing requirements that are not established by the applicable standards.
- Report known deviations and verification limitations.

AI-generated summaries and interpretations do not replace authoritative standards.

When uncertainty materially affects compliance, the agent must seek clarification or explicitly report the unresolved issue.