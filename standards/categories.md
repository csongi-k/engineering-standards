# Engineering Standards Category Registry

## 1. Purpose

This document defines the registered categories and identifier prefixes used by the Engineering Standards Framework.

The category registry provides a consistent classification system for normative requirements and supports stable rule identification, traceability, discoverability, and automated validation.

All normative rule identifiers must use a registered category prefix.

## 2. Identifier Format

Rule identifiers follow the format:

`CATEGORY-NNN`

Where:

- `CATEGORY` is a registered category prefix.
- `NNN` is a numeric identifier containing at least three digits.

Examples:

- `ARCH-001`
- `SEC-012`
- `TS-003`

Rule identifiers must comply with the identification and lifecycle requirements defined in `standards/README.md`.

## 3. Core Categories

Core categories represent technology-independent engineering concerns.

| Prefix | Category | Responsibility |
|---|---|---|
| PRN | Engineering Principles | Fundamental engineering principles and decision-making practices |
| ARCH | Architecture | Architectural boundaries, responsibilities, dependencies, coupling, and system design |
| STR | Project Structure | Project organization, module structure, file placement, and structural consistency |
| CODE | Coding Standards | Implementation quality, readability, maintainability, and code complexity |
| NAME | Naming | Naming conventions and semantic consistency |
| ERR | Error Handling | Failure detection, error propagation, recovery, and error reporting |
| TEST | Testing | Test design, verification strategies, coverage, and quality assurance |
| SEC | Security | Security controls, secure development, vulnerability prevention, and trust boundaries |
| PRIV | Privacy | Personal data handling, data minimization, retention, and privacy protection |
| DEP | Dependencies | Dependency selection, lifecycle management, compatibility, and supply-chain considerations |
| DOC | Documentation | Technical documentation, architectural decisions, and knowledge maintenance |
| OBS | Observability | Logging, monitoring, tracing, diagnostics, and operational visibility |
| PERF | Performance | Resource efficiency, responsiveness, scalability, and performance verification |
| DATA | Data Management | Data ownership, integrity, consistency, lifecycle, and data handling |

## 4. Domain Categories

Domain categories represent requirements associated with specific areas of software engineering.

| Prefix | Category | Responsibility |
|---|---|---|
| FE | Frontend | User interface architecture, rendering, state management, and frontend behavior |
| BE | Backend | Server-side application design, business operations, and backend responsibilities |
| API | API Design | API contracts, interfaces, request and response conventions, and compatibility |
| DB | Database | Database design, schemas, queries, migrations, indexes, and transactions |
| MOB | Mobile | Mobile application architecture, lifecycle, platform integration, and behavior |
| INFRA | Infrastructure | Hosting, networking, infrastructure configuration, and operational environments |
| DIST | Distributed Systems | Distributed communication, consistency, resilience, and coordination |
| A11Y | Accessibility | Accessible interfaces and inclusive interaction design |
| I18N | Internationalization | Localization, translation, regional formatting, and language support |
| UX | User Experience | Interaction behavior, usability, feedback, and user-facing consistency |

## 5. Development Workflow Categories

Development workflow categories represent requirements governing software development and delivery processes.

| Prefix | Category | Responsibility |
|---|---|---|
| DEV | Development Workflow | Development practices, task execution, and implementation processes |
| GIT | Version Control | Branches, commits, repository management, and version control practices |
| REV | Code Review | Review responsibilities, verification, and change acceptance |
| CI | Continuous Integration | Automated integration, verification, and quality gates |
| CD | Continuous Delivery and Deployment | Release processes, deployment, rollback, and environment promotion |
| AI | AI-Assisted Development | AI agent behavior, verification, responsibilities, and development constraints |

## 6. Technology Categories

Technology categories represent requirements specific to programming languages, frameworks, platforms, and tools.

The following prefixes are initially registered.

| Prefix | Technology |
|---|---|
| JS | JavaScript |
| TS | TypeScript |
| PHP | PHP |
| REACT | React |
| NEXT | Next.js |
| RN | React Native |
| EXPO | Expo |
| SUPA | Supabase |
| PG | PostgreSQL |
| MDB | MariaDB |
| DOCKER | Docker |

Additional technology categories may be registered as the framework expands.

A registered category does not imply that standards for the corresponding technology have already been implemented.

## 7. Category Selection

A rule must be assigned to the category that best represents its primary engineering responsibility.

Category selection should consider:

- The primary problem addressed by the requirement.
- The intended scope of the requirement.
- Whether the requirement is technology-independent or technology-specific.
- Existing related requirements.
- The most appropriate classification for long-term maintenance.

A rule may relate to multiple categories but must have only one authoritative identifier.

Related requirements should be connected through rule references rather than duplicate definitions.

Category prefixes do not independently determine rule applicability, requirement level, or standards precedence.

Applicability is determined by the declared scope of the rule and the standards composition defined in the Engineering Standards Specification.

## 8. Category Registration

New categories must be registered before their prefixes are used in normative rule identifiers.

A new category should be introduced only when:

- Existing categories do not adequately represent the intended requirements.
- The category has a clearly distinguishable responsibility.
- The category provides meaningful organizational or maintenance value.
- The proposed prefix does not conflict with an existing or retired prefix.

Each registered category must define:

- A unique prefix.
- A descriptive category name.
- Its primary responsibility.

Category prefixes must consist of uppercase ASCII letters and, where appropriate, digits.

Categories must not be introduced solely to classify an individual rule when an existing category is sufficient.

## 9. Identifier Allocation

New rule identifiers must be unique within the framework.

Numeric identifiers should be allocated sequentially within their registered category.

Existing identifiers must not be changed solely to maintain sequential ordering or document organization.

Gaps in numeric sequences are permitted.

Deprecated and retired rule identifiers remain permanently reserved.

When rules are moved between documents or reorganized, their existing identifiers must be preserved.

## 10. Category Lifecycle

Categories may be introduced, clarified, deprecated, or retired as the framework evolves.

Changes to category definitions must preserve the identity and traceability of existing rules.

Retired category prefixes must not be reassigned to unrelated categories.

Category changes must follow the repository's contribution and review process.

Significant changes must be documented in the framework's release history.