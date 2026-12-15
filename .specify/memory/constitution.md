<!--
Sync Impact Report
Version change: unversioned scaffold -> 1.0.0 (initial ratification)
Modified principles:
- Unspecified principle 1 -> I. Training Purpose and Safe Use
- Unspecified principle 2 -> II. Behavior-Preserving Refactoring
- Unspecified principle 3 -> III. Tests as a Refactoring Safety Net
- Unspecified principle 4 -> IV. Platform and Dependency Discipline
- Unspecified principle 5 -> V. Minimal, Understandable Changes
Added sections: Platform and Safety Constraints; Development Workflow and Quality Gates
Removed sections: none
Follow-up TODOs:
- TODO(RATIFICATION_DATE): Confirm the original adoption date and replace the date marker.
-->

# Big Bad Monolith Constitution

## Core Principles

### I. Training Purpose and Safe Use
Changes MUST preserve this repository's purpose as a training application for refactoring a
legacy Jakarta EE billing platform. The application is training-only: it MUST NOT be deployed
to production or used with real customer or personal data. Changes to intentionally vulnerable
or anti-pattern code MUST make the educational intent explicit and MUST NOT present the
application as production-ready.

### II. Behavior-Preserving Refactoring
Refactoring changes MUST preserve externally observable behavior unless the task explicitly
requires a behavior change. Changes MUST remain within the requested scope; unrelated cleanup
and opportunistic rewrites are excluded. When behavior intentionally changes, the change and its
expected effect MUST be documented and tested.

### III. Tests as a Refactoring Safety Net
New or changed behavior MUST have focused automated tests using the repository's existing JUnit
setup where practical. Refactoring MUST retain or add tests that protect the affected behavior.
Contributors MUST run the narrowest relevant tests and report validation accurately; when tests
cannot be added or run, the limitation and alternative verification MUST be stated.

### IV. Platform and Dependency Discipline
Changes MUST follow the existing Java, Gradle, Jakarta EE, Open Liberty, and Derby project
conventions. New dependencies or platform changes MUST be necessary for the requested outcome,
compatible with the configured build, and documented when they alter setup or operation.

### V. Minimal, Understandable Changes
Implementations MUST use the simplest design that meets the requirement and fits existing
patterns. New abstractions, configuration, and dependencies MUST have a demonstrated need.
Documentation directly affected by a change MUST be kept accurate.

## Platform and Safety Constraints

- The Gradle build currently configures Java source and target compatibility to 21. Changes
  MUST NOT silently alter this baseline.
- The application contains intentional security and design weaknesses for training. Work that
  addresses such a weakness MUST make clear whether it is removing the teaching example or
  replacing it with a safe demonstration.
- Local development and validation MUST use synthetic data. The application and its sample
  data MUST NOT be treated as suitable for production.

## Development Workflow and Quality Gates

- Use the Gradle wrapper for builds and tests so validation uses the repository's configured
  toolchain.
- Before completion, review the diff for scope, behavior, training intent, and relevant
  documentation. Run the focused tests and build checks applicable to the change.
- Changes involving persistence, HTTP/API behavior, JSP pages, or server configuration MUST
  receive verification at the relevant layer when that layer can be exercised locally.
- Pull request or change review MUST identify any unmet principle and explain the exception;
  exceptions MUST be explicit rather than implied.

## Governance

This constitution governs project changes and supersedes conflicting informal development
guidance. A proposed amendment MUST state its rationale and affected principles, be reviewed by
project maintainers, and update this document's version and amendment date when accepted.

Versioning follows semantic versioning: MAJOR for backward-incompatible governance or principle
changes, MINOR for new principles or materially expanded requirements, and PATCH for
clarifications or non-semantic wording changes. Contributors and reviewers MUST check changes
against these principles during review. Any exception MUST be documented with its rationale and
scope in the change under review.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Original adoption date unavailable | **Last Amended**: 2026-12-15
