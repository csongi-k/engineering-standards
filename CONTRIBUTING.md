# Contributing to Engineering Standards

## 1. Purpose

This document defines how changes to the Engineering Standards Framework are proposed, evaluated, implemented, reviewed, and accepted.

The contribution process is intended to maintain technical quality, consistency, traceability, and compatibility without introducing unnecessary administrative overhead.

## 2. Contribution Principles

Contributions should:

- Address identifiable engineering problems.
- Provide practical value to consuming projects.
- Preserve the consistency of the framework.
- Avoid unnecessary complexity and duplication.
- Respect established standards and architectural decisions.
- Consider implementation and maintenance costs.
- Remain proportionate to the problem being addressed.
- Support both human developers and AI-assisted development workflows.

The number of standards is not a measure of framework quality.

A smaller collection of meaningful and well-defined requirements is preferable to a large collection of redundant or unnecessarily restrictive rules.

## 3. Types of Contributions

Contributions may include:

| Type | Description |
|---|---|
| Editorial correction | Correct spelling, grammar, formatting, or broken references without changing normative meaning |
| Clarification | Improve the explanation or interpretation of an existing requirement without changing its obligations |
| New standard | Introduce a new normative requirement or recommendation |
| Standard revision | Modify the scope, meaning, requirement level, or enforcement of an existing rule |
| Deprecation | Identify a rule that should be replaced or removed |
| Retirement | Remove a rule from current applicability while preserving its historical identity |
| Implementation guidance | Add examples, explanations, or recommended implementation approaches |
| Profile change | Modify the selection or composition of applicable standards |
| Tooling change | Introduce or modify automated enforcement and supporting tooling |
| Framework change | Modify the organization, governance, distribution, or interpretation of standards |

Contributions must be classified according to their actual impact rather than their size or apparent complexity.

## 4. Contribution Workflow

### 4.1. Identify the Problem

Describe the engineering problem, inconsistency, limitation, or improvement opportunity.

Determine whether the problem is already addressed by an existing standard.

Avoid introducing a new rule when clarification or implementation guidance would be sufficient.

### 4.2. Evaluate the Proposed Change

Consider:

- Technical correctness.
- Engineering value.
- Applicability and scope.
- Existing related standards.
- Alternative solutions.
- Potential conflicts.
- Implementation and maintenance costs.
- Enforcement feasibility.
- Compatibility implications.

Significant architectural or governance changes should include an explanation of the alternatives considered and the reasons for the proposed decision.

### 4.3. Prepare the Change

Implement the proposed change according to the relevant repository conventions.

New normative rules must follow:

- `standards/README.md`
- `standards/categories.md`
- `templates/standard-rule.md`

New rules must initially use Draft status.

Changes must preserve existing identifiers and authoritative definitions.

Update affected references, guidance, tooling, profiles, and documentation where necessary.

### 4.4. Verify the Change

Perform appropriate automated and manual verification.

Verification should confirm that the change:

- Follows the standards specification.
- Uses valid and unique rule identifiers.
- Defines appropriate scope and requirement levels.
- Does not introduce unintended duplication.
- Does not create unresolved conflicts.
- Preserves documentation consistency.
- Accurately reflects its compatibility implications.

Verification limitations must be disclosed.

### 4.5. Review the Change

Review requirements must be proportionate to the significance and risk of the change.

Editorial corrections may follow a lightweight review process.

New normative requirements, normative revisions, lifecycle changes, and significant framework changes require explicit maintainer approval.

AI-generated contributions are subject to the same review requirements as human-generated contributions.

Automated verification does not replace engineering judgment.

### 4.6. Accept the Change

Accepted normative rules may transition from Draft to Active status following maintainer approval.

Acceptance does not automatically publish a new framework release.

Meaningful changes must be recorded in the Unreleased section of `CHANGELOG.md`.

## 5. New Rule Evaluation

Before accepting a new normative rule, determine whether:

- The requirement addresses a meaningful engineering problem.
- The rule belongs in the selected standards layer and category.
- Its scope is sufficiently explicit.
- Its requirement level is proportionate.
- Its rationale explains the engineering benefit.
- It permits valid alternative implementations where appropriate.
- It does not duplicate or contradict existing requirements.
- Compliance can be evaluated through suitable verification mechanisms.
- Its benefits justify the costs imposed on consuming projects.

A proposed mandatory requirement should receive greater scrutiny than a recommendation or optional practice.

Popularity or widespread adoption of a practice is not sufficient justification for making it mandatory.

## 6. Modifying Existing Rules

Changes to existing rules must preserve their identifiers when the underlying requirement remains substantially the same.

When a proposed change replaces the underlying requirement with a materially different obligation, a new rule identifier should be introduced and the original rule deprecated or retired as appropriate.

Changes to requirement levels, applicability, exceptions, and enforcement must be evaluated for their effect on normative meaning.

Clarifications must not introduce new obligations under the appearance of editorial changes.

Related documentation and enforcement mechanisms must be updated when necessary.

## 7. Deprecation and Retirement

Rules may be deprecated when:

- A more appropriate requirement is available.
- The underlying engineering practice is no longer recommended.
- The requirement has become redundant.
- Its applicability or engineering value has materially changed.

Deprecation should include:

- The reason for deprecation.
- Replacement rule identifiers, where applicable.
- Migration guidance, where appropriate.
- The intended retirement conditions, where known.

Retired rule identifiers must remain permanently reserved.

Lifecycle transitions must follow the Engineering Standards Specification.

## 8. Compatibility Assessment

Every meaningful change must be evaluated according to its impact on consuming projects.

The assessment should distinguish:

- Changes that do not affect normative obligations.
- Backward-compatible additions and improvements.
- Changes requiring updates to tooling or adoption configuration.
- Changes that cause previously compliant projects to become noncompliant.

Incompatible changes must be clearly identified.

Versioning decisions must follow the Engineering Standards Specification.

## 9. Documentation and References

Contributions should use clear and consistent terminology.

External references should be included when they materially support a requirement or technical claim.

Prefer authoritative sources, official specifications, official technology documentation, and relevant engineering research.

References must be accurate and must not be fabricated.

A reference does not automatically establish that a practice is appropriate as a universal requirement.

## 10. Version Control

Changes should be organized into focused commits with descriptive commit messages.

Unrelated changes should be separated where practical.

Conventional Commit-style messages are recommended.

Examples:

- `docs: clarify standards applicability`
- `feat: introduce architecture standards`
- `fix: correct rule category references`
- `refactor: reorganize technology guidance`
- `chore: update validation tooling`

Significant changes should be submitted through a reviewable branch or pull request when collaboration or risk warrants it.

Published release history must remain traceable.

## 11. Release Management

Meaningful changes must be recorded in the Unreleased section of `CHANGELOG.md`.

Before publishing a release:

- Review the included changes.
- Confirm their compatibility classification.
- Verify applicable standards and tooling.
- Select the appropriate framework version.
- Finalize release documentation.
- Create the corresponding version tag.

Published releases must remain reproducible.

Release publication requires maintainer authorization.

## 12. AI-Assisted Contributions

AI agents must follow the repository instructions in `AGENTS.md`.

AI agents may research, propose, draft, review, and implement authorized changes.

AI-generated content must not be accepted solely because it appears comprehensive or technically convincing.

The maintainer remains responsible for approving normative changes, significant framework decisions, and releases.

## 13. Continuous Improvement

The framework should evolve based on practical adoption, engineering experience, identified risks, and feedback from consuming projects.

Requirements that create unnecessary complexity or provide insufficient value should be reconsidered.

The contribution process itself should be refined when it no longer provides proportionate value.