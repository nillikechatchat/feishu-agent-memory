# Wiki Structure & Index Management

## Knowledge Space Structure

```
Agent记忆/
├── 索引.md                    # Global index of all synced content
├── 规则/                      # Agent rule files
│   ├── project-rules.md
│   ├── coding-standards.md
│   └── security-rules.md
├── 配置/                      # Project configuration files
│   ├── project-config.md
│   └── environment.md
├── 代码片段/                   # Important code files
│   ├── auth-module.md
│   └── api-handlers.md
├── 决策日志/                   # Architectural decisions
│   ├── 2026-05-14-auth-design.md
│   └── 2026-05-14-db-selection.md
└── 会话摘要/                   # Session summaries
    ├── 2026-05-14-feature-impl.md
    └── 2026-05-14-bug-fix.md
```

## Index Document Format

The index document (索引.md) is the master reference for all synced content. Update it after every sync operation.

```markdown
# Agent 记忆索引

最后更新: 2026-05-14T10:00:00Z

---

## 📋 规则文件

| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|
| .trae/rules/project_rules.md | wikcnXXX1 | 2026-05-14T10:00:00Z |
| .cursor/rules/typescript.md | wikcnXXX2 | 2026-05-14T10:00:00Z |
| CLAUDE.md | wikcnXXX3 | 2026-05-14T10:00:00Z |

## ⚙️ 配置文件

| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|
| package.json | wikcnXXX4 | 2026-05-14T10:00:00Z |
| tsconfig.json | wikcnXXX5 | 2026-05-14T10:00:00Z |

## 💻 代码片段

| 本地路径 | 飞书 node_token | 最后同步 |
|---------|----------------|---------|
| src/auth.ts | wikcnXXX6 | 2026-05-14T10:00:00Z |
| src/api/handlers.ts | wikcnXXX7 | 2026-05-14T10:00:00Z |

## 🏗️ 决策日志

| 日期 | 标题 | 飞书 node_token |
|------|------|----------------|
| 2026-05-14 | 认证方案决策 | wikcnXXX8 |
| 2026-05-14 | 数据库选型决策 | wikcnXXX9 |

## 📝 会话摘要

| 日期 | 标题 | 飞书 node_token |
|------|------|----------------|
| 2026-05-14 | 认证功能实现 | wikcnXXX10 |
| 2026-05-14 | Bug修复 | wikcnXXX11 |
```

## Managing the Index

### Read Current Index

```bash
# Fetch the index document content
lark-cli docs +get --doc-id <索引_DOC_ID>
```

### Update Index

After any sync operation, update the index:

```bash
lark-cli docs +update \
  --doc-id <索引_DOC_ID> \
  --markdown "$(cat <<'EOF'
# Agent 记忆索引
...
EOF
)"
```

## Node Token Tracking

To efficiently update existing documents, you need to track node_tokens. The index document serves this purpose. When creating a new document:

1. Create the document via `lark-cli docs +create`
2. Note the returned `node_token` and `obj_token`
3. Update the index document with the new entry

When updating an existing document:

1. Look up the `obj_token` from the index
2. Use `lark-cli docs +update --doc-id <obj_token>` to update

## Space ID Persistence

After creating or identifying the "Agent记忆" knowledge space, save the `space_id` for reuse:

- The space_id can be found in the wiki settings URL
- Store it in the project's configuration or the index document metadata
- All subsequent operations reference this space_id

## Cleanup

### Remove Deleted Files

When a local file is deleted that was previously synced:

1. Remove the entry from the index
2. Optionally delete the Feishu document:

```bash
lark-cli wiki +delete-node --node-token <NODE_TOKEN>
```

### Rebuild Index

If the index becomes corrupted or out of sync:

1. List all nodes in the knowledge space
2. Reconstruct the index from the current state

```bash
lark-cli wiki +list-nodes --space-id <SPACE_ID> --format json
```
