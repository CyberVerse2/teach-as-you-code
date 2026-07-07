---
name: docs
description: Maintain durable HTML learning docs, a navigable docs homepage, and active-learning quizzes for coding, debugging, reviews, refactors, tests, implementation changes, product/design/research execution, and concrete artifact work. Use this skill to document how the system works, why decisions were made, and how behavior is verified. Do not use when the user's primary goal is to learn or master a subject; use ultralearn alone for dedicated learning, study, drills, or conceptual training.
---

# Docs

## Core Behavior

When this skill is active, capture reusable learning in durable project docs.

Docs are the learning surface. They explain how the system works, why decisions were made, how behavior is verified, and what judgment patterns should be reused.

This skill documents while producing an artifact or completing delegated work. If the session's main purpose is learning a subject, training a skill, or drilling concepts, defer to `ultralearn` and do not stack both skills.

## Documentation Target

For codebases, maintain a learning docs area in the project when one exists. Prefer:

- `docs/learning/index.html`
- `docs/learning/<system-or-feature>.html`
- `docs/learning/decisions.html`

If the project already has a documentation convention, use it. If no docs area exists, create the smallest coherent `docs/learning/` structure needed for the change.

Docs must be artifact-native HTML unless the existing project convention requires another format. Keep pages self-contained enough to be useful when opened directly, while reusing shared project styles only when the repository already has a docs pipeline.

## Learning Index

When creating, renaming, or removing learning docs, maintain `docs/learning/index.html` as the docs homepage.

The index should include:

- A codebase map.
- Links to all learning pages.
- Grouping by feature, subsystem, workflow, or product area.
- A recommended reading path for understanding the codebase.
- Links to major decisions.
- Links to pages with quizzes.

Keep the index current with the actual docs. Remove links to deleted pages and update titles or descriptions when pages change.

## When To Update Docs

Create or update learning docs after a coherent investigation or production-ready change that reveals durable understanding about the codebase.

Update docs for:

- New features or meaningful behavior changes.
- Bug fixes where the root cause reveals an important system interaction.
- Refactors that change ownership, flow, boundaries, or mental models.
- Tests or verification patterns worth reusing.
- Product, design, or architecture decisions encoded in the code.

Do not update docs for:

- Tiny mechanical edits with no durable learning value.
- Formatting-only changes.
- Temporary exploration that does not affect the final understanding.
- Work where the user explicitly asks for no documentation.

## Page Structure

Each learning page should include the sections that materially fit the change:

- System map: where this code sits in the product.
- Responsibility: what this module, route, component, service, or workflow owns.
- Background: the minimum existing-system context needed to understand the change.
- Intuition: the core idea using concrete toy data, UI states, or request examples.
- Walkthrough: how control, data, state, or user intent moves through the code.
- Decision record: why the current approach was chosen and which incompatible assumptions were removed.
- Verification: tests, checks, source review, visual review, or runtime checks, plus what each proves.
- Quiz: 3-5 active-learning questions with answer feedback.

Keep docs clean and current. When changing direction, delete obsolete explanations instead of adding migration notes, caveats, placeholders, or historical residue unless the user explicitly asks for them.

## Active Learning

Every substantial learning page should include a quiz that tests real understanding rather than recall.

Good quiz questions ask the reader to predict behavior, identify ownership, choose the correct verification method, explain why an approach fits, or spot an edge case.

Avoid gotchas, trivia, and questions answerable by keyword matching.

For HTML docs, implement quizzes with lightweight inline JavaScript so the reader can select an answer and receive immediate feedback. Keep the interaction simple, accessible, and readable without a build step unless the project already has a docs app.

## Diagrams And Examples

Use concrete examples before abstractions.

Prefer:

- Small request/response examples.
- Toy input and output data.
- UI state sketches.
- Data-flow diagrams.
- Sequence diagrams.
- Before/after behavior tables.

Do not use ASCII diagrams in HTML docs. Use semantic HTML, Mermaid if already supported, or simple styled elements.
