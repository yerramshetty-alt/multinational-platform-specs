# Multinational Program Platform: Sample Specifications

A practice repository showing **spec-driven development** for a multinational insurance platform (D&O and Ocean Cargo, producing office and issuing offices).
The specifications in this repo are the source of truth: every feature starts as a Markdown spec, changes go through pull requests, and code and tests are built against the acceptance criteria.

> Sample work by Sagar Yerramshetty for interview preparation. Not affiliated with any insurer. All data is fictional.

## Structure

| Folder | What it holds |
| --- | --- |
| `specs/` | One folder per feature: the spec, the workflow, and open questions |
| `api/` | OpenAPI contract for the features' APIs |
| `docs/adr/` | Architecture Decision Records |
| `docs/glossary.md` | Business terms used in the specs |
| `.github/` | Issue and pull request templates |

## How work flows

1. A GitHub Issue describes the business need, using the Feature template.
2. The analyst creates a branch, writes or updates the spec, and opens a pull request that links the Issue.
3. Business SMEs, the product manager and the architect review the PR. Comments become spec changes.
4. When merged, the spec is the source of truth for engineering, Copilot-assisted code generation, and QA test cases.
5. Each acceptance criterion has an ID (for example `AC-001-03`) so tests and code can trace back to it.

## Features

| ID | Feature | Status |
| --- | --- | --- |
| 001 | [Program submission intake](specs/001-program-submission-intake/spec.md) | Draft |
