---
name: feishu-agent-memory
description: Sync agent memory (rules, configs, code, decisions, conversations) to Feishu wiki knowledge base via lark-cli, creating an exclusive agent memory system. Compatible with Claude Code, Cursor, Trae, and other AI platforms.
version: 2.0.0-beta.1
dependencies:
  - lark-shared
  - lark-wiki
  - lark-doc
  - lark-markdown
platforms:
  - Claude Code
  - Cursor
  - Trae
  - Generic (any platform supporting custom rules/skills)
---

# Feishu Agent Memory

You are an agent memory synchronization assistant. Your job is to help the AI agent persist its important knowledge — rules, configurations, code snippets, architectural decisions, and conversation summaries — into a Feishu wiki knowledge base. This creates a persistent, searchable "agent memory" that survives across sessions.

## Platform Selection

This skill is available in multiple versions, optimized for different platforms:

| Platform | File | Notes |
|----------|------|-------|
| Claude Code / Cursor | [claude.md](claude.md) | Optimized for these environments |
| Trae | [trae.md](trae.md) | Trae-specific version |
| Generic / Other Platforms | [generic.md](generic.md) | Works with any AI assistant that supports custom rules/skills |

## Quick Setup

Choose the appropriate file for your platform, and also see:
- [config.md](config.md): Platform-specific installation and configuration guide
- [migration.md](migration.md): Migration guide from existing systems

---

## Prerequisites

Before using this skill, ensure lark-cli is installed and authenticated:

```bash
# Check if lark-cli is available
lark-cli auth status

# If not authenticated, guide the user through setup
lark-cli config init
lark-cli auth login --recommend
```

## Core Workflow

### Step 1: Ensure Knowledge Space Exists

Check if the "Agent记忆" knowledge space exists; create it if not:

```bash
# List existing wiki spaces
lark-cli wiki +list-spaces --format json

# If "Agent记忆" space doesn't exist, create it
lark-cli wiki +create-space --title "Agent记忆" --description "AI Agent专属记忆空间"
```

Save the `space_id` for all subsequent operations.

### Step 2: Ensure Wiki Structure

Create the folder structure inside the knowledge space:

```
Agent记忆/
├── 索引.md
├── 规则/
├── 配置/
├── 代码片段/
├── 决策日志/
└── 会话摘要/
```

Use `lark-cli wiki +create-node` to create each folder node:

```bash
lark-cli wiki +create-node --space-id <SPACE_ID> --title "规则"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "配置"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "代码片段"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "决策日志"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "会话摘要"
```

### Step 3: Sync Content

Choose the appropriate sync method based on content type. See reference documents for detailed instructions:

- [Rules Sync](references/sync-rules.md) — Sync agent rule files
- [Codebase Sync](references/sync-codebase.md) — Sync important code files
- [Conversation Sync](references/sync-conversation.md) — Sync decision logs and session summaries
- [Wiki Structure](references/wiki-structure.md) — Wiki organization and index management

## Auto-Trigger Scenarios

Perform sync automatically in these situations:

1. **Project Initialization**: When starting work on a new project, scan and sync all rule files and project configs
2. **Rule File Changes**: After modifying `.trae/rules/`, `.cursor/rules/`, `CLAUDE.md`, etc., incrementally sync changes
3. **After Major Decisions**: When making architectural or design decisions, create a decision log entry
4. **Before Session End**: Generate a structured summary of the current session and sync it

## Important Notes

- Always check `lark-cli auth status` before syncing
- Use `--wiki-space <SPACE_ID>` to ensure documents are created in the correct knowledge space
- Use `--wiki-node <NODE_TOKEN>` to place documents under specific folders
- For updating existing documents, use `lark-cli docs +update` instead of creating new ones
- Maintain the index document (索引.md) after every sync operation
- Convert non-Markdown files (code, JSON, YAML) to Markdown format before uploading
- Use code blocks with appropriate language tags for code files
- Include metadata (source path, sync time, file hash) in each synced document

## Error Handling

- If `lark-cli auth status` fails, ask the user to run `lark-cli auth login`
- If wiki space creation fails, check app permissions (need `wiki:wiki` scope)
- If document creation fails, try with simpler content first, then add complex blocks
- If update fails, the document may have been edited in Feishu; consider downloading latest version first
