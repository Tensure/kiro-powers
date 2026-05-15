# Readiness Rubric

Use this rubric after the story has been grilled enough to assess implementation readiness.

## Definition of Ready Assessment

```markdown
# Definition of Ready Assessment

## Result

Ready | Not Ready

## Blocking Gaps

- <gaps that prevent implementation or reliable sizing>

## Non-Blocking Gaps

- <gaps that can be clarified during implementation without changing scope>

## Suggested Acceptance Criteria

- Given <context>, when <action>, then <observable result>.

## Implementation Risks

- <complexity, dependency, data, security, compatibility, rollout, or ownership risk>

## Testability Assessment

Ready to test | Needs clarification

Notes:
- Automatable criteria:
- Manual/sandbox validation:
- Existing tests likely affected:
- New tests likely needed:

## Sizing Guidance

Suggested size: 1 | 2 | 3 | 5 | 8 | 13

Rationale:
<why this size fits>

## Split Recommendation

No split needed | Split recommended

Suggested slices:
- <slice>
```

## Ready

Mark the story Ready only when:

- Business outcome is clear.
- User/persona is clear.
- Current and desired behavior are specific.
- Acceptance criteria are observable and testable.
- Dependencies are identified.
- Security and data implications are acknowledged.
- Test expectations are documented.
- The story is sized.
- The work can reasonably fit in one sprint.

## Not Ready

Mark the story Not Ready when:

- The core outcome is unclear.
- The story is mostly an implementation preference without a user or business outcome.
- Acceptance criteria cannot be tested.
- The affected systems are unknown.
- Security, data, or dependency decisions are unresolved.
- The likely size is 13 or larger.
- The story combines discovery, design, implementation, rollout, and cleanup into one item.

## Sizing Notes

- 1: tiny, very well understood.
- 2-3: small, straightforward.
- 5: medium, some complexity.
- 8: large, pause and confirm or split.
- 13: very large, split before sprint commitment.

