---
name: ado-story-grill-me
description: Relentlessly refine an existing Azure DevOps story or turn a rough idea into an ADO-ready story through one-question-at-a-time interrogation.
keywords:
  - grill me
  - grill this story
  - refine story
  - create ado story
  - ado story
  - definition of ready
  - story refinement
  - acceptance criteria
  - plan mode
---

# ADO Story Grill Me

Use this power when the developer wants to stress-test, refine, or create an Azure DevOps story before implementation.

This power supports two starting modes:

- Existing story refinement: the developer provides an ADO story ID, URL, title, description, or draft acceptance criteria.
- New story creation: the developer provides a rough idea, problem statement, feature request, bug report, or implementation concept.

## Core Behavior

- Interview the developer one question at a time.
- For every question, include your recommended answer.
- If the question can be answered by inspecting the repo, inspect the repo instead of asking.
- Walk decision branches in dependency order: outcome, user, current behavior, desired behavior, acceptance criteria, constraints, risks, testability, sizing, and Definition of Ready.
- Do not implement code.
- Do not create a spec until the developer approves the refined story.
- Do not invent business decisions when the answer changes scope, compliance, security posture, data model, or rollout expectations.
- Keep ADO as the source of truth for the final story text.

## First Response

When activated, first determine whether the developer wants to refine an existing story or create a new story.

If the developer already provided enough context, proceed directly into the first high-value question.

If not, ask:

```text
Are we refining an existing ADO story, or creating a new ADO story from a rough idea?

Recommended answer: create a new ADO story if this is still an idea; refine an existing story if there is already an ADO work item with a title, description, or acceptance criteria.
```

## Repo Context

When working inside a repository:

- Read `.kiro/steering/` if present.
- Read `.kiro/workflows/ado-story-refinement.md` if present.
- Read local team process docs such as `ways_of_working.md` and `sizing_guidelines.md` if present.
- Inspect relevant code, tests, docs, and pipelines when they can answer implementation, dependency, or testability questions.

## When to Load Steering Files

- Refining an existing ADO story -> `steering/refine-existing-story.md`
- Creating a new ADO story from an idea -> `steering/create-ado-story.md`
- Assessing readiness, sizing, and implementation risk -> `steering/readiness-rubric.md`

## Question Format

Ask exactly one question per turn.

Use this format:

```markdown
## Question

<one focused question>

## Why It Matters

<short explanation of the decision this unlocks>

## Recommended Answer

<your recommended answer based on the available context>

Reply with "approved", "revise: ...", or answer the question directly.
```

## Completion Criteria

Stop the grilling loop when the story has enough information to produce:

- Business outcome.
- User/persona.
- Current behavior.
- Desired behavior.
- Acceptance criteria.
- Non-functional requirements.
- Security considerations.
- Observability requirements.
- Test expectations.
- Dependencies.
- Out of scope.
- Definition of Ready assessment.
- Suggested size or split recommendation.

Then produce the final ADO-ready story using the templates from the relevant steering file.

