# Conversation & Decision Sync Guide

Sync decision logs and session summaries to the Feishu wiki.

## Decision Logs

When the agent makes an important architectural or design decision, create a decision log entry.

### Template

```markdown
# {decision_title}

> Date: {date}
> Status: {Accepted|Proposed|Deprecated}
> Decision ID: {YYYY-MM-DD}-{slug}

## Context

{What is the issue that we're seeing that is motivating this decision or change?}

## Decision

{What is the change that we're proposing and/or doing?}

## Consequences

{What becomes easier or more difficult to do because of this change?}

## Alternatives Considered

- **Alternative 1**: {description} — Rejected because {reason}
- **Alternative 2**: {description} — Rejected because {reason}

## References

- {Links to relevant documents, discussions, or code}
```

### Sync Command

```bash
lark-cli docs +create \
  --title "2026-05-14-auth-design" \
  --wiki-node <决策日志_NODE_TOKEN> \
  --markdown "$(cat <<'EOF'
# Authentication Architecture Decision

> Date: 2026-05-14
> Status: Accepted
> Decision ID: 2026-05-14-auth-design

## Context

The application needs a secure authentication system that supports
both local and OAuth2-based authentication flows.

## Decision

We will use JWT tokens with refresh token rotation...

## Consequences

- Easier: Stateless auth, mobile-friendly
- More difficult: Token revocation requires blacklist

## Alternatives Considered

- **Session-based auth**: Rejected because not stateless
- **API keys**: Rejected because no user context

## References

- src/auth/jwt.ts
- docs/auth-flow.md
EOF
)"
```

## Session Summaries

At the end of each significant session, create a structured summary.

### Template

```markdown
# {session_title}

> Date: {date}
> Duration: {approximate_duration}
> Session Type: {Feature Implementation|Bug Fix|Refactoring|Research|Configuration}

## Summary

{2-3 sentence overview of what was accomplished}

## Key Changes

- {change_1}
- {change_2}
- {change_3}

## Files Modified

| File | Change Type | Description |
|------|------------|-------------|
| src/auth.ts | Created | New JWT authentication module |
| package.json | Modified | Added jsonwebtoken dependency |

## Decisions Made

- {decision_1}: {brief_description}
- {decision_2}: {brief_description}

## Issues Encountered

- {issue_1}: {how_it_was_resolved}
- {issue_2}: {status_if_unresolved}

## Next Steps

- [ ] {next_step_1}
- [ ] {next_step_2}

## Lessons Learned

- {lesson_1}
- {lesson_2}
```

### Sync Command

```bash
lark-cli docs +create \
  --title "2026-05-14-auth-feature" \
  --wiki-node <会话摘要_NODE_TOKEN> \
  --markdown "$(cat <<'EOF'
# Authentication Feature Implementation

> Date: 2026-05-14
> Duration: ~2 hours
> Session Type: Feature Implementation

## Summary

Implemented JWT-based authentication with refresh token rotation.
The system supports both local credentials and OAuth2 providers.

## Key Changes

- Created JWT authentication module
- Added login/logout API endpoints
- Implemented refresh token rotation

...
EOF
)"
```

## Auto-Trigger Rules

### Decision Log Triggers

Create a decision log when:
- Choosing between multiple architectural approaches
- Selecting a library or framework
- Changing a fundamental design pattern
- Making security-related decisions
- Deciding on data model changes

### Session Summary Triggers

Create a session summary when:
- The session lasted more than 30 minutes
- Multiple files were modified (>5)
- A significant feature was completed
- A complex bug was fixed
- The user explicitly asks for a summary
