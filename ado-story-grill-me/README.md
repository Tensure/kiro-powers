# ADO Story Grill Me Kiro Power

This is a documentation-only Kiro power that adapts the `grill-me` interviewing pattern for Azure DevOps story creation and refinement.

## What It Does

- Starts from either an existing ADO story or a rough idea.
- Asks one question at a time.
- Provides a recommended answer for each question.
- Inspects the repository when code context can answer a question.
- Produces an ADO-ready story draft and Definition of Ready assessment.
- Stops before spec generation or implementation until the developer approves.

## Local Installation

In Kiro IDE:

1. Open the Powers panel.
2. Choose Add Custom Power.
3. Choose Add power from Local Path.
4. Select this directory: `kiro-powers/ado-story-grill-me`.

## Activation Examples

```text
Grill me on this ADO story before I create a spec.
```

```text
Create an ADO story from this idea and grill me until it is ready.
```

```text
Refine this story using the ADO Story Grill Me power: <paste story>
```

## Recommended Pairing

In this repo, use this power before:

- `.kiro/workflows/story-to-spec.md`
- `.kiro/workflows/implementation-pr.md`

The intended lifecycle is:

```text
Idea or ADO Story
  -> ADO Story Grill Me
  -> Definition of Ready assessment
  -> Developer approval
  -> Kiro spec generation
  -> Developer approval
  -> Implementation
  -> PR
  -> Human review
```

