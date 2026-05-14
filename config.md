# Feishu Agent Memory - Multi-Platform Configuration Guide

## Platform-Specific Configuration

This document provides configuration and installation guidance for various AI assistant platforms.

---

## 1. Claude Code

### Installation

1. Install lark-cli:
```bash
npm install -g @larksuite/cli
```

2. Add the lark-suite skills:
```bash
npx skills add larksuite/cli -y -g
```

3. Install the Feishu Agent Memory skill:
```bash
# In your Claude Code skills directory
mkdir -p ~/.claude/skills
cp feishu-agent-memory/claude.md ~/.claude/skills/feishu-agent-memory.md
```

### Configuration

1. Authenticate with Feishu:
```bash
lark-cli config init
lark-cli auth login --recommend
```

2. Create an Agent Memory space:
```bash
lark-cli wiki +create-space --title "Agent记忆" --description "AI Agent专属记忆空间"
```

3. Initialize the wiki structure:
```bash
lark-cli wiki +create-node --space-id <SPACE_ID> --title "规则"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "配置"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "代码片段"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "决策日志"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "会话摘要"
```

---

## 2. Cursor

### Installation

1. Install lark-cli:
```bash
npm install -g @larksuite/cli
```

2. Add the lark-suite skills:
```bash
npx skills add larksuite/cli -y -g
```

3. Install the Feishu Agent Memory skill:
```bash
# In your Cursor rules directory
mkdir -p ~/.cursor/rules
cp feishu-agent-memory/claude.md ~/.cursor/rules/feishu-agent-memory.md
```

### Configuration

1. Authenticate with Feishu:
```bash
lark-cli config init
lark-cli auth login --recommend
```

2. Create an Agent Memory space:
```bash
lark-cli wiki +create-space --title "Agent记忆" --description "AI Agent专属记忆空间"
```

3. Initialize the wiki structure:
```bash
lark-cli wiki +create-node --space-id <SPACE_ID> --title "规则"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "配置"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "代码片段"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "决策日志"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "会话摘要"
```

---

## 3. Trae

### Installation

1. Install lark-cli:
```bash
npm install -g @larksuite/cli
```

2. Add the lark-suite skills:
```bash
npx skills add larksuite/cli -y -g
```

3. Install the Feishu Agent Memory skill:
```bash
# In your Trae rules directory
mkdir -p ~/.trae/rules
cp feishu-agent-memory/trae.md ~/.trae/rules/feishu-agent-memory.md
cp -r feishu-agent-memory/references ~/.trae/rules/
```

### Configuration

1. Authenticate with Feishu:
```bash
lark-cli config init
lark-cli auth login --recommend
```

2. Create an Agent Memory space:
```bash
lark-cli wiki +create-space --title "Agent记忆" --description "AI Agent专属记忆空间"
```

3. Initialize the wiki structure:
```bash
lark-cli wiki +create-node --space-id <SPACE_ID> --title "规则"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "配置"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "代码片段"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "决策日志"
lark-cli wiki +create-node --space-id <SPACE_ID> --title "会话摘要"
```

---

## 4. Other Platforms (Generic)

For other AI assistant platforms that support custom rules or skills:

1. Install lark-cli:
```bash
npm install -g @larksuite/cli
```

2. Copy the generic template:
```bash
cp feishu-agent-memory/generic.md <your-platform>/rules/feishu-agent-memory.md
```

3. Authenticate:
```bash
lark-cli config init
lark-cli auth login --recommend
```

---

## Common Troubleshooting

### Authentication Issues

If authentication fails:

1. Check your network connection
2. Verify you have the correct Feishu app credentials
3. Run `lark-cli auth status` for detailed diagnostics

### Permission Errors

If you see "access denied" errors:

1. Ensure your Feishu app has the `wiki:wiki` scope
2. Verify your user has edit permissions for the knowledge space
3. Check if the app has been added as a collaborator to the space

### Command Not Found

If you see "lark-cli: command not found":

1. Verify installation: `npm install -g @larksuite/cli`
2. Check your PATH environment variable
3. Restart your terminal or IDE

---

## Quick Reference

### Essential lark-cli Commands

| Command | Description |
|---------|-------------|
| `lark-cli auth status` | Check authentication status |
| `lark-cli auth login --recommend` | Login with recommended scopes |
| `lark-cli wiki +list-spaces --format json` | List all wiki spaces |
| `lark-cli wiki +create-space --title <TITLE>` | Create a new wiki space |
| `lark-cli wiki +list-nodes --space-id <SPACE_ID> --format json` | List nodes in a space |
| `lark-cli wiki +create-node --space-id <SPACE_ID> --title <TITLE>` | Create a new node |
| `lark-cli docs +create --title <TITLE> --markdown <CONTENT>` | Create a new document |
| `lark-cli docs +update --doc-id <DOC_ID> --markdown <CONTENT>` | Update a document |

### Project Structure

```
feishu-agent-memory/
├── claude.md          # Claude Code / Cursor version
├── trae.md            # Trae version
├── generic.md         # Generic template for other platforms
├── skill.md           # Legacy lark-cli skill format
├── config.md          # This file - multi-platform guide
└── references/        # Detailed references
    ├── sync-rules.md
    ├── sync-codebase.md
    ├── sync-conversation.md
    └── wiki-structure.md
```
