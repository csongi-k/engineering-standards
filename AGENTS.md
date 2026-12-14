# Agent Instructions

## 1. Repository Purpose

This repository maintains a reusable Engineering Standards Framework for human developers and AI-assisted software development.

The framework defines technology-independent engineering requirements, domain-specific standards, technology-specific conventions, project profiles, and supporting enforcement mechanisms.

The repository must remain consistent, maintainable, extensible, and suitable for adoption across different software projects.

## 2. Authoritative Documentation

Before creating or modifying standards, read the relevant authoritative documentation:

| Document | Responsibility |
|---|---|
| `README.md` | Framework purpose, scope, and design principles |
| `standards/README.md` | Standards specification, interpretation, composition, and governance |
| `standards/categories.md` | Registered rule categories and identifier prefixes |
| `templates/standard-rule.md` | Canonical rule authoring template |
| `CONTRIBUTING.md` | Contribution, review, and maintenance process |
| `CHANGELOG.md` | Framework release history |

Read existing related standards before proposing or implementing changes.

The standards specification governs the structure and interpretation of normative rules.

Conflicts between authoritative documents must be reported and resolved explicitly rather than silently interpreted.

## 3. General Agent Behavior

Agents must:

- Understand the requested objective before making changes.
- Inspect existing documentation and repository conventions.
- Preserve established decisions unless a change is explicitly requested or approved.
- Prefer focused, proportionate changes.
- Avoid unrelated modifications and unnecessary restructuring.
- Maintain consistency across affected documents.
- Distinguish established requirements from proposed improvements.
- Report material assumptions, conflicts, limitations, and unresolved issues.
- Avoid claiming that verification has been performed when it has not.

Agents should exercise independent engineering judgment rather than automatically agreeing with proposed decisions.

When a proposed change introduces unnecessary complexity, questionable requirements, conflicting standards, or significant maintenance costs, explain the concerns and recommend appropriate alternatives.

## 4. Standards Authoring

When creating or modifying a normative rule, agents must:

- Follow the Engineering Standards Specification.
- Use the canonical rule template.
- Select an appropriate registered category.
- Allocate a unique rule identifier.
- Define explicit applicability and scope.
- Select a proportionate requirement level.
- Express one primary requirement.
- Provide meaningful rationale.
- Define exceptions and enforcement.
- Reference related rules where appropriate.
- Check for duplication and conflicts.

New rules must remain in Draft status unless their activation has been explicitly authorized.

Existing rule identifiers must be preserved.

Deprecated and retired identifiers must not be reused.

Examples and implementation guidance must not introduce undocumented normative requirements.

## 5. Critical Evaluation of Standards

Before proposing a new rule or strengthening an existing requirement, evaluate:

- The engineering problem being addressed.
- The technical correctness of the proposed requirement.
- The expected benefits and potential drawbacks.
- Whether the requirement is universally applicable or context-dependent.
- Whether an existing rule already addresses the problem.
- Whether the requirement belongs in the core, domain, or technology layer.
- Whether the selected requirement level is proportionate.
- Whether valid alternative implementations would be unnecessarily prohibited.
- Whether compliance can be reliably verified.
- The implementation and maintenance costs imposed on consuming projects.

Mandatory requirements must not be introduced merely because a practice is popular, conventional, or personally preferred.

When the appropriate solution depends on context, prefer a recommendation or decision-making guidance over an unconditional requirement.

## 6. Standards Boundaries

Core standards must remain independent of specific languages, frameworks, platforms, and vendors.

Domain standards must remain within their declared engineering domains.

Technology standards must remain within their declared technology scopes.

Project profiles should compose applicable standards rather than duplicate normative requirements.

Project-specific implementation decisions must not be promoted into universal standards without sufficient justification.

Each normative requirement must have one authoritative definition.

## 7. Changes Requiring Approval

Agents must obtain explicit maintainer approval before:

- Activating draft rules.
- Changing the normative meaning of active requirements.
- Strengthening or weakening mandatory requirements.
- Deprecating or retiring published rules.
- Approving exceptions to mandatory requirements.
- Changing the standards hierarchy or conflict resolution policy.
- Changing the framework's public adoption or distribution contracts.
- Publishing releases or creating release tags.
- Introducing significant repository restructuring.

Explicit authorization within the current task may satisfy the approval requirement.

Agents may prepare proposed changes for review without treating those changes as approved or published requirements.

## 8. Documentation Conventions

Use clear, concise, professional English.

Maintain consistent Markdown structure and terminology.

Prefer explicit descriptions over ambiguous instructions.

Use relative repository links where practical.

Avoid unnecessary duplication between documentation files.

Preserve stable rule identifiers and references.

Do not introduce unsupported technical claims, fabricated references, or unverifiable evidence.

## 9. Compatibility and Versioning

Evaluate changes according to their impact on consuming projects.

Distinguish between:

- Editorial corrections.
- Non-normative clarifications.
- Backward-compatible additions.
- Changes to normative requirements.
- Incompatible changes.

Do not describe a normative change as an editorial correction.

Record meaningful changes in the Unreleased section of `CHANGELOG.md`.

Do not independently assign release versions or publish releases without authorization.

## 10. Verification

Before completing a change, verify as applicable:

- Compliance with the standards specification.
- Completeness of required rule sections.
- Uniqueness of rule identifiers.
- Validity of category prefixes.
- Consistency of requirement levels and lifecycle statuses.
- Correctness of internal references.
- Absence of unintended duplication or conflicts.
- Appropriate compatibility classification.
- Accuracy of changelog entries.
- Successful execution of available repository validation checks.

If automated validation is unavailable, perform a proportionate manual review and report its limitations.

Do not weaken validation mechanisms solely to obtain a successful result.

## 11. Completion Reporting

When completing a task, summarize:

- Changes made.
- Significant decisions and their rationale.
- Relevant verification performed.
- Compatibility implications, where applicable.
- Remaining concerns, assumptions, or unresolved issues.

Keep completion reports proportionate to the scope and complexity of the task.