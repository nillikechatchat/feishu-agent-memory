# Rules Sync Guide

Sync agent rule files to the Feishu wiki "规则/" folder.

## What to Sync

| File Pattern | Description | Priority |
|---|---|---|
| `.trae/rules/*.md` | Trae agent rules | High |
| `.cursor/rules/*.md` | Cursor agent rules | High |
| `CLAUDE.md` | Claude Code instructions | High |
| `AGENTS.md` | Agent instructions | High |
| `.github/copilot-instructions.md` | GitHub Copilot instructions | Medium |
| `.editorconfig` | Editor configuration | Low |
| `.prettierrc*` | Prettier configuration | Low |
| `.eslintrc*` | ESLint configuration | Low |

## Sync Procedure

### 1. Scan for Rule Files

```bash
# Find all rule files in the project
find . -path "*/.trae/rules/*.md" -o -name "CLAUDE.md" -o -name "AGENTS.md" -o -path "*/.cursor/rules/*.md" 2>/dev/null
```

### 2. Read File Content

Read each file and prepare it for upload. Rule files are already in Markdown format, so they can be uploaded directly.

### 3. Upload to Feishu

For each rule file, create or update a document in the "规则/" folder:

```bash
# Create new rule document
lark-cli docs +create \
  --title "project-rules" \
  --wiki-node <规则_NODE_TOKEN> \
  --markdown "$(cat .trae/rules/project_rules.md)"

# Or update existing document
lark-cli docs +update \
  --doc-id <DOC_ID> \
  --markdown "$(cat .trae/rules/project_rules.md)"
```

### 4. Update Index

After syncing, update the index document:

```bash
lark-cli docs +update \
  --doc-id <索引_DOC_ID> \
  --markdown "$(cat <<'EOF'
# Agent 记忆索引

最后更新: $(date -u +"%Y-%m-%dT%H:%M:%SZ")

## 规则文件
| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|
| .trae/rules/project_rules.md | wikcnXXX1 | 2026-05-14T10:00:00Z |
EOF
)"
```

## Incremental Sync

To avoid re-uploading unchanged files:

1. Check the index document for the last sync time of each file
2. Compare with the file's modification time
3. Only upload files that have been modified since the last sync

```bash
# Check file modification time
stat -c %Y .trae/rules/project_rules.md
```

## File Naming Convention

- Use the original filename (without extension) as the document title
- Replace path separators with hyphens for nested paths
- Example: `.trae/rules/project_rules.md` → title: `project-rules`
- Example: `.cursor/rules/typescript.md` → title: `cursor-typescript`
