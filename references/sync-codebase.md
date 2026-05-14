# Codebase Sync Guide

Sync important code files and project configurations to the Feishu wiki.

## What to Sync

### Project Configuration Files

| File | Description | Sync Method |
|---|---|---|
| `package.json` | Node.js project config | Wrap in JSON code block |
| `tsconfig.json` | TypeScript config | Wrap in JSON code block |
| `Cargo.toml` | Rust project config | Wrap in TOML code block |
| `go.mod` | Go module config | Wrap in Go code block |
| `pyproject.toml` | Python project config | Wrap in TOML code block |
| `Makefile` | Build config | Wrap in Makefile code block |
| `docker-compose.yml` | Docker config | Wrap in YAML code block |
| `.env.example` | Environment template | Wrap in shell code block |

### Important Code Files

Code files should be explicitly marked for syncing. Criteria:
- Core module entry points (e.g., `src/main.ts`, `src/app.py`)
- API route definitions
- Database schema/migration files
- Authentication/authorization modules
- Configuration loaders
- Key utility functions

## Sync Procedure

### 1. Wrap Code as Markdown

Convert code files to Markdown format before uploading:

````markdown
# {filename}

> Source: `{original_path}`
> Last synced: {timestamp}
> Language: {language}

```{language}
{file_content}
```
````

### 2. Upload to Feishu

```bash
# For configuration files - upload to 配置/ folder
lark-cli docs +create \
  --title "package-json" \
  --wiki-node <配置_NODE_TOKEN> \
  --markdown "$(cat <<'EOF'
# package.json

> Source: `package.json`
> Last synced: 2026-05-14T10:00:00Z
> Language: json

```json
{
  "name": "my-project",
  "version": "1.0.0"
}
```
EOF
)"

# For code files - upload to 代码片段/ folder
lark-cli docs +create \
  --title "auth-module" \
  --wiki-node <代码片段_NODE_TOKEN> \
  --markdown "$(cat <<'EOF'
# auth.ts

> Source: `src/auth.ts`
> Last synced: 2026-05-14T10:00:00Z
> Language: typescript

```typescript
export async function authenticate(token: string): Promise<User> {
  // ...
}
```
EOF
)"
```

### 3. Handle Large Files

For files larger than 1000 lines, consider:

1. **Split by section**: Upload each major section as a separate document
2. **Summary mode**: Upload a summary with key functions/classes, not the full code
3. **Truncate**: Include only the first 500 lines with a note about truncation

```bash
# Create a summary document
lark-cli docs +create \
  --title "large-module-summary" \
  --wiki-node <代码片段_NODE_TOKEN> \
  --markdown "$(head -50 src/large-module.ts)"
```

## File Naming Convention

- Replace dots with hyphens: `package.json` → `package-json`
- Replace path separators with hyphens: `src/auth.ts` → `auth-module`
- Add suffix for summaries: `large-module-summary`
