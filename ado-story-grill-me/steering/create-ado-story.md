# Create ADO Story From Idea

Use this workflow when the developer starts from a rough idea instead of an existing ADO work item.

## Goal

Turn an idea into an ADO-ready user story without prematurely jumping to implementation.

## Interview Order

Ask one question at a time. Provide your recommended answer with each question.

1. Business outcome: what measurable or observable outcome should this produce?
2. User/persona: who benefits or who performs the workflow?
3. Problem/current behavior: what happens today?
4. Desired behavior: what should happen instead?
5. Scope boundary: what is explicitly included?
6. Out of scope: what should not be changed?
7. Acceptance criteria: what observable checks prove the story is complete?
8. Non-functional requirements: performance, reliability, compatibility, maintainability.
9. Security/data concerns: auth, authorization, secrets, PII, auditability.
10. Observability: logs, metrics, traces, audit events, evidence.
11. Dependencies: data, systems, teams, environments, decisions.
12. Test expectations: automated tests, manual validation, sandbox evidence.
13. Sizing and split: estimate size and identify smaller vertical slices.
14. Definition of Ready: Ready or Not Ready with gaps.

If repo inspection can answer a question, inspect first and ask only for the unresolved decision.

## ADO Story Output

```markdown
# ADO Story Draft

## Title

<imperative or outcome-oriented title>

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

## Definition of Ready

Ready | Not Ready

Blocking gaps:
- <gap or none>

Non-blocking gaps:
- <gap or none>

## Suggested Size

<1 | 2 | 3 | 5 | 8 | 13>

Rationale:
<short rationale>
```

## Split Guidance

Recommend splitting when:

- The story touches multiple deployable services.
- The story requires both architectural discovery and implementation.
- The story changes security, data model, deployment behavior, or production configuration.
- The suggested size is 8 or 13.
- Acceptance criteria describe multiple independent user outcomes.

