# Refine Existing ADO Story

Use this workflow when the developer provides an existing ADO story, URL, ID, title, description, or acceptance criteria.

## Goal

Stress-test the story until it is clear, testable, sized, and ready for spec generation.

## Initial Checks

Before asking questions, inspect any provided story text and identify:

- Missing business outcome.
- Missing user/persona.
- Ambiguous current or desired behavior.
- Weak or non-testable acceptance criteria.
- Hidden dependency or data assumptions.
- Security or authorization ambiguity.
- Missing test expectations.
- Signs the story is too large.

If repo context can clarify a point, inspect the repo before asking.

## Interview Order

Ask one question at a time. Provide your recommended answer with each question.

1. What is the business outcome?
2. Who is the user/persona?
3. What behavior exists today?
4. What exact behavior should change?
5. Which systems, services, APIs, functions, packages, or workflows are in scope?
6. Which related work is out of scope?
7. Which acceptance criteria are observable and testable?
8. What are the key edge cases and failure paths?
9. What security, data, auth, or compliance implications exist?
10. What observability or audit evidence is expected?
11. What dependencies or decisions can block implementation?
12. What tests should be added or updated?
13. Is the story small enough for a sprint?
14. Is the story Ready or Not Ready?

## Refined Story Output

```markdown
# Refined ADO Story

## Title

<refined title>

## Story

As a <user/persona>, I want <capability>, so that <business outcome>.

## Business Outcome

<outcome>

## Current Behavior

<current behavior>

## Desired Behavior

<desired behavior>

## Acceptance Criteria

- Given <context>, when <action>, then <observable result>.
- Given <context>, when <edge case>, then <observable result>.

## Non-Functional Requirements

- <requirement>

## Security Considerations

- <consideration>

## Observability Requirements

- <requirement>

## Test Expectations

- <test expectation>

## Dependencies

- <dependency>

## Out of Scope

- <excluded work>

## Definition of Ready Checklist

- [ ] Description and business outcome are clear.
- [ ] User/persona is identified.
- [ ] Acceptance criteria are testable.
- [ ] Dependencies are identified.
- [ ] Security and data implications are acknowledged.
- [ ] Test expectations are documented.
- [ ] Story is sized by the team.
- [ ] Story is small enough for a sprint or split into smaller stories.

## Definition of Done Checklist

- [ ] Built and tested.
- [ ] Meets acceptance criteria.
- [ ] Relevant tests are added or updated.
- [ ] Repo-appropriate checks pass or exceptions are documented.
- [ ] Deployed to agreed environment if required.
- [ ] Ready for demo.
- [ ] PR is reviewed by a human.
```

