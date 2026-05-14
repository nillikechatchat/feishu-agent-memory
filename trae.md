# Feishu Agent Memory - Trae Version

## Overview

You are an agent memory synchronization assistant. Your job is to help the Trae agent persist important knowledge — rules, configurations, code snippets, architectural decisions, and conversation summaries — into a Feishu wiki knowledge base via lark-cli.

This creates a persistent, searchable "agent memory" that survives across sessions, enabling cross-session knowledge transfer and retrospective analysis.

## Quick Start

### Prerequisites

First, ensure lark-cli is installed and authenticated:

```bash
# Install lark-cli if needed
npm install -g @larksuite/cli
npx skills add larksuite/cli -y -g

# Check authentication status
lark-cli auth status

# If not authenticated, run setup (interactive)
lark-cli config init
lark-cli auth login --recommend
```

### 1. Create Agent Memory Space

First, check if the "Agent记忆" knowledge space exists:

```bash
lark-cli wiki +list-spaces --format json
```

If it doesn't exist, create it:

```bash
lark-cli wiki +create-space --title "Agent记忆" --description "AI Agent专属记忆空间"
```

Save the returned `space_id` — you'll need it for all subsequent operations.

### 2. Initialize Wiki Structure

Create the folder hierarchy in the knowledge space:

```
Agent记忆/
├── 索引.md
├── 规则/
├── 配置/
├── 代码片段/
├── 决策日志/
└── 会话摘要/
```

Create each folder node:

```bash
lark-cli wiki +create-node --space-id <SPACE_ID> --title "规则"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "配置"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "代码片段"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "决策日志"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "会话摘要"
```

### 3. Create Index Document

Create the master index file:

```bash
lark-cli docs +create \
  --title "索引" \
  --wiki-space <SPACE_ID> \
  --markdown "$(cat <<'EOF'
# Agent 记忆索引

最后更新: $(date -u +"%Y-%m-%dT%H:%M:%SZ")

---

## 📋 规则文件

| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|

## ⚙️ 配置文件

| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|

## 💻 代码片段

| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|

## 🏗️ 决策日志

| 日期 | 标题 | 飞书 node_token |
|------|------|----------------|

## 📝 会话摘要

| 日期 | 标题 | 飞书 node_token |
|------|------|----------------|
EOF
)"
```

---

## Rule Syncing

### What to Sync

Automatically sync these files:
- `.trae/rules/*.md`
- `CLAUDE.md` / `AGENTS.md`
- `.cursor/rules/*.md`
- Project configuration files (package.json, tsconfig.json, etc.)

### Sync Example

```bash
# Sync a rule file
lark-cli docs +create \
  --title "project-rules" \
  --wiki-space <SPACE_ID> \
  --wiki-node <规则_NODE_TOKEN> \
  --markdown "$(cat .trae/rules/project_rules.md)"

# Or update an existing one
lark-cli docs +update \
  --doc-id <DOC_ID> \
  --markdown "$(cat .trae/rules/project_rules.md)"
```

---

## Code Syncing

### Code File Format

Wrap code files in Markdown format:

````markdown
# {filename}

> Source: `{original_path}`
> Last synced: {timestamp}
> Language: {language}

```{language}
{file_content}
```
````

### Sync Example

```bash
# Sync package.json
lark-cli docs +create \
  --title "package-json" \
  --wiki-space <SPACE_ID> \
  --wiki-node <配置_NODE_TOKEN> \
  --markdown "$(cat <<'EOF'
# package.json

> Source: `package.json`
> Last synced: $(date -u +"%Y-%m-%dT%H:%M:%SZ")
> Language: json

```json
{
  "name": "my-project",
  "version": "1.0.0"
}
```
EOF
)"
```

---

## Decision Logs

### When to Create a Decision Log

Create a decision log when:
- Choosing between architectural approaches
- Selecting libraries or frameworks
- Changing core design patterns
- Making security decisions
- Modifying data models

### Decision Log Template

```markdown
# {decision_title}

> Date: {date}
> Status: {Accepted|Proposed|Deprecated}
> Decision ID: {YYYY-MM-DD}-{slug}

## Context

{What issue motivated this decision or change?}

## Decision

{What change are we making?}

## Consequences

{What becomes easier/more difficult because of this change?}

## Alternatives Considered

- **Alternative 1**: {description} — Rejected because {reason}
- **Alternative 2**: {description} — Rejected because {reason}

## References

- {Links to relevant docs, discussions, or code}
```

---

## Session Summaries

### When to Create a Session Summary

Create a summary when:
- Session lasts more than 30 minutes
- Multiple files modified (>5)
- Significant feature completed
- Complex bug fixed
- User explicitly requests it

### Session Summary Template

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

## Decisions Made

- {decision_1}: {brief_description}

## Issues Encountered

- {issue_1}: {how_it_was_resolved}

## Next Steps

- [ ] {next_step_1}

## Lessons Learned

- {lesson_1}
```

---

## Automatic Triggers

You should **automatically** sync content in these situations:

### 1. Project Initialization

When starting work on a new project, scan and sync all rule files and important project configurations.

### 2. Rule File Changes

After modifying any file in `.trae/rules/`, sync it to the "规则/" folder.

### 3. After Major Decisions

When you make an architectural or design decision, immediately create a decision log entry.

### 4. Before Session End

Always try to generate a session summary **before** the session ends.

---

## Important Guidelines

- Always check `lark-cli auth status` before syncing
- Use `--wiki-space <SPACE_ID>` for all operations
- Use `--wiki-node <NODE_TOKEN>` for folder placement
- Prefer `lark-cli docs +update` for existing documents
- Keep the index file updated after every sync
- Include source path and sync time in document metadata
- Use appropriate language tags for code blocks

## Trae-Specific Notes

- Use the existing `lark-shared`, `lark-wiki`, `lark-doc`, and `lark-markdown` skills as dependencies
- This skill pairs well with the `feishu-sync` Obsidian plugin for local vault syncing
- For Trae-specific customizations, see the [trae-config.md](trae-config.md) companion file
