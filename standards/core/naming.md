# Core Naming Standards

## Purpose

This document defines technology-independent requirements for naming software implementations and engineering artifacts.

These standards govern semantic clarity, domain terminology, consistency, operation names, Boolean values, measurement units, identifiers, collections, and data transformations.

The objective is to make software easier to understand, discover, verify, maintain, and evolve.

These standards extend the Core Engineering Principles, Core Architectural Standards, Core Project Structure Standards, and Core Coding Standards.

Language-specific casing, prefixes, suffixes, file naming patterns, and syntactic conventions are governed by applicable technology-specific and project-specific standards.

---

## NAME-001: Use meaningful names

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Variables, constants, functions, methods, classes, types, components, modules, files, and other named engineering artifacts.

### Requirement

Names SHOULD communicate the purpose, responsibility, or represented meaning of the named entity with sufficient clarity for its intended context.

### Rationale

Meaningful names reduce cognitive load, improve discoverability, and make implementations easier to understand without requiring unnecessary investigation.

### Exceptions

Short or conventional names may be appropriate when their meaning is sufficiently clear within a limited context.

### Enforcement

Code review, documentation review, and naming analysis where practical.

### Implementation Guidance

Names such as `data`, `value`, `item`, and `result` are not inherently inappropriate.

Their suitability depends on whether the surrounding context establishes their meaning.

Prefer names that communicate relevant information rather than unnecessarily long descriptions.

### Related Rules

- PRN-007
- CODE-001

---

## NAME-002: Maintain consistent domain terminology

**Status:** Draft

**Requirement level:** MUST

**Scope:** Implementations, contracts, schemas, documentation, and other artifacts representing established domain concepts.

### Requirement

Names representing established domain concepts MUST use the applicable authoritative domain terminology or an explicitly defined equivalent.

### Rationale

Inconsistent domain terminology creates ambiguity, obscures business relationships, and increases the risk of implementing incorrect business behavior.

A consistent domain vocabulary supports communication between developers, domain specialists, and AI agents.

### Exceptions

External contracts, legacy compatibility requirements, localization, and interoperability constraints may require alternative terminology when the corresponding semantic relationship is identifiable.

### Enforcement

Domain review, architecture review, contract review, and code review.

### Implementation Guidance

Projects may establish domain terminology through glossaries, domain models, business documentation, schemas, or other authoritative definitions.

External terminology may be translated into internal terminology at appropriate integration boundaries.

This requirement does not mandate a formal domain glossary for every project.

### Related Rules

- PRN-003
- PRN-009
- ARCH-008
- CODE-009

---

## NAME-003: Name equivalent concepts consistently

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Named entities representing equivalent concepts or responsibilities within a project.

### Requirement

Equivalent concepts and responsibilities SHOULD use consistent terminology and naming patterns.

### Rationale

Inconsistent naming makes related implementations difficult to discover and may incorrectly suggest meaningful differences between equivalent concepts.

### Exceptions

Alternative names may be justified by context, language conventions, external interfaces, compatibility requirements, or meaningful differences in abstraction level.

### Enforcement

Code review, repository inspection, and terminology analysis.

### Implementation Guidance

Avoid introducing multiple interchangeable terms for the same concept without a meaningful reason.

Consistency does not require identical names when different contexts require additional qualification.

### Related Rules

- PRN-009
- NAME-001
- NAME-002

---

## NAME-004: Distinguish semantically different concepts

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Named entities representing concepts, states, operations, or values with meaningfully different semantics.

### Requirement

Names SHOULD distinguish concepts whose differences are relevant to correct interpretation or usage.

### Rationale

Similar or interchangeable names for different concepts may lead to incorrect assumptions, invalid operations, and inconsistent business behavior.

### Exceptions

Shared terminology may be appropriate when the surrounding context reliably establishes the relevant distinction.

### Enforcement

Code review, domain review, and interface review.

### Implementation Guidance

Relevant distinctions may include:

- Customers and authenticated users.
- Orders and shopping carts.
- Gross amounts and net amounts.
- Requested quantities and available quantities.
- Creation timestamps and modification timestamps.
- Internal identifiers and external identifiers.
- Estimated values and confirmed values.

The required qualification depends on the surrounding context and the consequences of incorrect interpretation.

### Related Rules

- NAME-001
- NAME-002
- NAME-003

---

## NAME-005: Avoid unclear abbreviations

**Status:** Draft

**Requirement level:** SHOULD NOT

**Scope:** Names containing abbreviations, acronyms, shortened words, or project-specific shorthand.

### Requirement

Names SHOULD NOT use abbreviations or shortened terminology that materially reduce comprehensibility for their intended contributors.

### Rationale

Unclear abbreviations increase interpretation effort, complicate discovery, and may introduce ambiguity between unrelated concepts.

### Exceptions

Established domain abbreviations, widely understood technical terminology, conventional mathematical notation, and externally mandated names may be appropriate.

### Enforcement

Code review and naming analysis where practical.

### Implementation Guidance

Established terms such as API, HTTP, URL, ID, SQL, and DTO may be appropriate within relevant engineering contexts.

Project-specific abbreviations should be used only when their meaning is sufficiently established.

Avoid abbreviating names solely to reduce their length.

### Related Rules

- CODE-001
- NAME-001
- NAME-002

---

## NAME-006: Name operations according to their intent

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Functions, methods, commands, handlers, and other named operations.

### Requirement

Operation names SHOULD communicate their primary intent or externally observable responsibility.

### Rationale

Operation names that communicate intent allow consumers to understand expected behavior without unnecessarily inspecting implementation details.

### Exceptions

Language conventions, framework lifecycle methods, protocol requirements, and established mathematical notation may require alternative naming patterns.

### Enforcement

Code review, interface review, and behavioral contract review.

### Implementation Guidance

Operation names may distinguish responsibilities such as:

- Retrieving information.
- Searching for matching information.
- Calculating a value.
- Validating an input.
- Creating an entity.
- Updating existing state.
- Removing an entity.
- Transforming a representation.
- Executing a business operation.

The precise semantics of operation prefixes should be established consistently within the applicable project or technology.

This requirement does not mandate verb-based naming for every callable implementation.

### Related Rules

- ARCH-012
- CODE-002
- CODE-004
- NAME-001

---

## NAME-007: Communicate Boolean semantics

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Boolean values, predicates, Boolean-returning operations, and Boolean configuration options.

### Requirement

Names representing Boolean semantics SHOULD communicate the condition, capability, state, or decision represented by their true and false values.

### Rationale

Ambiguous Boolean names make conditional logic difficult to understand and increase the likelihood of inverted conditions and incorrect behavior.

### Exceptions

Established protocol fields, domain terminology, framework conventions, and sufficiently clear local contexts may use alternative naming patterns.

### Enforcement

Code review, naming analysis, and conditional logic review.

### Implementation Guidance

Common naming patterns may communicate:

- State: `isActive`
- Existence: `hasAddress`
- Capability: `canEdit`
- Requirement: `requiresApproval`
- Configuration: `enableNotifications`
- Decision: `shouldRetry`

Prefer positive conditions when they improve readability and avoid unnecessary double negation.

Negative conditions may be appropriate when they accurately represent an established domain concept.

Specific prefixes are not universally mandated.

### Related Rules

- CODE-003
- NAME-001
- NAME-006

---

## NAME-008: Communicate significant side effects through operation names

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Named operations that perform significant state modifications, persistent writes, external actions, or other observable side effects.

### Requirement

Operation names SHOULD communicate significant side effects when those effects would otherwise be unexpected from the operation's apparent purpose.

### Rationale

Unexpected side effects may lead to unintended state changes, duplicate operations, incorrect assumptions, and unreliable composition.

### Exceptions

Established interfaces, framework conventions, and documented operation contracts may communicate side effects through mechanisms other than the operation name.

### Enforcement

Code review, interface review, and behavioral contract review.

### Implementation Guidance

An operation that retrieves information should not unexpectedly create, delete, or materially modify business state.

Internal caching, instrumentation, and other implementation details may remain encapsulated when they do not contradict the operation's contract.

Names should communicate meaningful observable behavior rather than enumerate every internal operation.

### Related Rules

- CODE-004
- CODE-006
- NAME-006
- NAME-013

---

## NAME-009: Make measurement units identifiable

**Status:** Draft

**Requirement level:** MUST

**Scope:** Values representing durations, timestamps, distances, sizes, monetary amounts, percentages, rates, and other quantities for which unit ambiguity could cause incorrect behavior.

### Requirement

The measurement units and representations of quantities within the declared scope MUST be identifiable from their names, types, schemas, contracts, or sufficiently explicit surrounding context.

### Rationale

Ambiguous measurement units may cause incorrect calculations, invalid timeouts, financial discrepancies, resource allocation errors, and integration failures.

### Exceptions

No predefined exceptions. Project-specific exceptions are governed by the Engineering Standards Specification.

### Enforcement

Code review, schema validation, type checking, contract testing, and automated analysis where practical.

### Implementation Guidance

Examples of explicit names include:

- `timeoutMs`
- `durationSeconds`
- `fileSizeBytes`
- `distanceMeters`
- `amountMinorUnits`
- `discountPercent`
- `discountRatio`

Unit suffixes are not required when a dedicated type, schema, or established contract already communicates the unit reliably.

Monetary values should have identifiable currency and amount representation where relevant.

Timestamp representations should distinguish units and relevant temporal semantics where ambiguity could affect correctness.

### Related Rules

- PRN-007
- PRN-010
- CODE-004
- CODE-016

---

## NAME-010: Distinguish collections from individual values

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Names representing individual entities, collections, grouped values, mappings, and aggregate representations.

### Requirement

Names SHOULD communicate whether the represented value is an individual entity, collection, mapping, or aggregate when that distinction is relevant to correct interpretation.

### Rationale

Ambiguous cardinality and collection semantics make implementations more difficult to understand and may lead to incorrect assumptions about data structures.

### Exceptions

Established language conventions, collective nouns, domain terminology, and sufficiently explicit types or surrounding contexts may provide the necessary distinction.

### Enforcement

Code review, type review, and naming analysis where practical.

### Implementation Guidance

Plural names may be appropriate for collections.

Additional qualification may communicate meaningful organization, such as:

- `products`
- `selectedProducts`
- `productsById`
- `productCount`
- `productGroups`

Names should communicate relevant collection semantics without unnecessarily encoding implementation-specific data structures.

### Related Rules

- NAME-001
- NAME-004

---

## NAME-011: Distinguish identifier semantics

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Identifiers representing entities, external references, database records, business references, correlation values, and other identity-bearing values.

### Requirement

Identifier names SHOULD communicate the represented identity and distinguish materially different identifier namespaces or purposes.

### Rationale

Confusing identifiers from different entities, systems, or identity namespaces may cause incorrect data access, integration failures, and unintended operations.

### Exceptions

Generic identifier names may be appropriate when the surrounding entity, type, or contract reliably establishes their meaning.

### Enforcement

Code review, type checking, schema review, and contract testing.

### Implementation Guidance

Relevant distinctions may include:

- `customerId`
- `orderId`
- `externalOrderId`
- `paymentTransactionId`
- `requestId`
- `correlationId`
- `orderNumber`

A human-readable business reference is not necessarily equivalent to an internal entity identifier.

Dedicated identifier types may provide stronger semantic guarantees than naming conventions alone.

### Related Rules

- NAME-001
- NAME-004
- CODE-004
- CODE-005

---

## NAME-012: Communicate data transformation intent

**Status:** Draft

**Requirement level:** SHOULD

**Scope:** Operations that transform, convert, normalize, parse, serialize, format, map, or otherwise change data representations.

### Requirement

Names of data transformation operations SHOULD communicate their intended transformation and relevant representation semantics.

### Rationale

Different transformations provide different guarantees and may alter data in materially different ways.

Clear naming helps consumers select the correct operation and understand its expected result.

### Exceptions

Established language APIs, framework conventions, external contracts, and sufficiently clear surrounding contexts may use alternative naming patterns.

### Enforcement

Code review, interface review, and behavioral contract testing.

### Implementation Guidance

Potential transformation concepts include:

- Parsing an external representation.
- Formatting a value for presentation.
- Normalizing values into an established representation.
- Mapping between domain or transport models.
- Serializing and deserializing data.
- Converting measurement units.
- Validating data against a contract.

Projects should distinguish these concepts when their differences affect behavior.

A transformation name should not imply validation, sanitization, or other guarantees that the implementation does not provide.

### Related Rules

- CODE-004
- CODE-016
- NAME-006
- NAME-013

---

## NAME-013: Do not use materially misleading names

**Status:** Draft

**Requirement level:** MUST NOT

**Scope:** Names whose apparent meaning materially contradicts the represented behavior, state, responsibility, or guarantees.

### Requirement

Contributors MUST NOT introduce or retain materially misleading names in changed implementations when those names could reasonably cause incorrect usage or interpretation.

### Rationale

Misleading names establish incorrect expectations and may cause defects even when the underlying implementation is technically correct.

### Exceptions

Existing public interfaces or external contracts may require retention of misleading names for compatibility when the actual semantics are explicitly documented and appropriate migration measures are considered.

### Enforcement

Code review, interface review, behavioral contract testing, and documentation review.

### Implementation Guidance

Potential violations include:

- Naming a destructive operation as a read-only operation.
- Naming an unvalidated value as validated.
- Naming a monetary amount in minor units as an amount in major units.
- Naming an estimated value as confirmed.
- Naming an operation as successful when its result does not establish success.
- Naming a reversible transformation as lossless when information may be discarded.

This requirement addresses materially incorrect semantics rather than subjective naming preferences.

### Related Rules

- PRN-007
- PRN-010
- CODE-004
- CODE-020
- NAME-004
- NAME-008
- NAME-009

---

## NAME-014: Follow established naming conventions

**Status:** Draft

**Requirement level:** MUST

**Scope:** Named implementation entities and engineering artifacts subject to applicable project, domain, or technology-specific naming conventions.

### Requirement

Contributors MUST follow applicable established naming conventions when introducing or modifying named entities.

### Rationale

Consistent naming conventions improve predictability, discoverability, automated tooling compatibility, and collaboration.

### Exceptions

External interfaces, generated artifacts, framework requirements, interoperability constraints, and explicitly approved exceptions may require alternative naming conventions.

### Enforcement

Linters, static analysis, repository validation, CI quality gates, and code review.

### Implementation Guidance

Specific conventions may govern:

- Identifier casing.
- File and directory names.
- Type and class names.
- Constants.
- Module and package names.
- Test names.
- Database identifiers.
- API fields and resources.
- Technology-specific prefixes and suffixes.

These conventions should be established at the appropriate technology, domain, or project-specific layer.

Existing conventions should be improved through deliberate changes rather than uncontrolled local deviations.

### Related Rules

- PRN-009
- STR-010
- CODE-021
- NAME-002
- NAME-003