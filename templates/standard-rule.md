# Standard Rule Template

This template defines the recommended Markdown representation of an engineering rule.

All normative rules must comply with the Engineering Standards Specification in `standards/README.md`.

Replace all placeholders when creating a rule. Remove optional sections that do not provide meaningful information.

---

## CATEGORY-NNN: Rule title

**Status:** Draft

**Requirement level:** MUST | MUST NOT | SHOULD | SHOULD NOT | MAY

**Scope:** Describe the projects, technologies, components, situations, or engineering activities to which this rule applies.

### Requirement

Define the expected or prohibited behavior using the appropriate normative keyword.

Express one primary, independently understandable requirement.

### Rationale

Explain the engineering problem addressed by this rule.

Describe why the requirement provides value, reduces risk, improves maintainability, or supports other engineering objectives.

### Exceptions

Describe predefined conditions under which deviation from the requirement is permitted.

If no predefined exceptions exist, state:

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Describe how compliance with this requirement can be verified.

Identify applicable automated checks, testing mechanisms, architectural validation, code review, or other verification methods.

### Examples

*Optional.*

Provide compliant and noncompliant examples where they improve understanding.

Examples must illustrate the requirement without introducing additional normative obligations.

#### Compliant

Describe or demonstrate an implementation that satisfies the requirement.

#### Noncompliant

Describe or demonstrate an implementation that violates the requirement.

### Implementation Guidance

*Optional.*

Provide practical recommendations, implementation considerations, or context-dependent alternatives.

Guidance must not introduce additional normative requirements.

### Related Rules

*Optional.*

Reference related requirements using their stable rule identifiers.

### References

*Optional.*

Reference relevant specifications, documentation, research, or authoritative engineering resources.

### Migration Guidance

*Optional.*

Describe how existing implementations can be aligned with this requirement.

### Replacement Rules

*Optional.*

For deprecated or retired rules, identify applicable replacement rule identifiers.