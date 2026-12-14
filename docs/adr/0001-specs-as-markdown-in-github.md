# ADR-0001: Keep specifications as Markdown in GitHub

- **Status:** Accepted
- **Date:** 2026-12-08
- **Deciders:** Product manager, technical architect, business analyst

## Context

Requirements were spread across Word documents, email and Confluence, so engineers and Copilot could not be sure which version was current. Changes were not reviewed in one place, and tests could not trace back to requirements.

## Decision

Feature specifications live in this repository as Markdown, one folder per feature, next to the API contract. Every change goes through a pull request reviewed by the business owner and the architect. Acceptance criteria use Given/When/Then with stable IDs.

## Consequences

- One source of truth that engineering, Copilot and QA all read.
- Full history of who changed a requirement and why.
- Business reviewers need basic GitHub skills; the analyst supports them in PR reviews.
- Wireframes and diagrams are linked or embedded (Mermaid) rather than kept in separate tools.
