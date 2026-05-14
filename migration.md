# Feishu Agent Memory - Multi-Platform Migration Guide

## Migration from Existing Systems

If you have existing agent memory or project documentation, use this guide to migrate it to the Feishu Agent Memory system.

---

## 1. From GitHub / GitLab Issues

### Step 1: Export Issues

Use the GitHub API or GitLab API to export issues:

```bash
# GitHub example
gh issue list --repo <owner>/<repo> --state all --limit 1000 --json number,title,body,createdAt,updatedAt > issues.json
```

### Step 2: Migrate to Feishu

Process the exported issues and upload them to the "决策日志" or "会话摘要" folder using lark-cli:

```bash
# For each issue, create a document in Feishu
lark-cli docs +create \
  --title "Issue #${number}: ${title}" \
  --wiki-space <SPACE_ID> \
  --wiki-node <决策日志_NODE_TOKEN> \
  --markdown "${body}"
```

---

## 2. From Notion

### Step 1: Export Notion Content

Use Notion's export feature to export pages as Markdown.

### Step 2: Convert and Upload

```bash
# For each exported file
lark-cli docs +create \
  --title "${filename}" \
  --wiki-space <SPACE_ID> \
  --wiki-node <规则_NODE_TOKEN> \
  --markdown "${content}"
```

---

## 3. From Local File System

### Step 1: Identify Important Files

Create a list of important files to sync:

```bash
# Find relevant files
find . -name "*.md" -o -name "*.json" -o -name "*.ts" | grep -E "(README|rules|config|package)" > files_to_sync.txt
```

### Step 2: Bulk Upload

Write a script to upload multiple files:

```bash
#!/bin/bash
while read -r file; do
  title=$(basename "$file" | sed 's/\.[^.]*$//' | tr ' ' '-')
  content=$(cat "$file")
  
  lark-cli docs +create \
    --title "$title" \
    --wiki-space <SPACE_ID> \
    --wiki-node <配置_NODE_TOKEN> \
    --markdown "$content"
done < files_to_sync.txt
```

---

## From Other Knowledge Bases

### General Approach

1. **Export Data**: Use your existing knowledge base's export functionality
2. **Transform to Markdown**: Convert exported content to Markdown format
3. **Upload to Feishu**: Use lark-cli to upload the content
4. **Maintain Structure**: Replicate the folder structure as wiki nodes

---

## Data Structure Mapping

### Legacy Data to Feishu Wiki Nodes

| Legacy Content | Feishu Wiki Node | Notes |
|---------------|------------------|-------|
| Issues / Bug Reports | 决策日志 | Or create a separate "问题记录" node |
| Design Documents | 规则 | Or create "设计文档" folder |
| Meeting Notes | 会话摘要 | Or create "会议纪要" folder |
| Code Snippets | 代码片段 | Preserve language tags |
| Project Configs | 配置 | Package.json, tsconfig.json, etc. |

---

## Migration Checklist

Use this checklist to ensure a smooth migration:

- [ ] Back up existing data before starting
- [ ] Test migration with a small subset first
- [ ] Verify file content after upload
- [ ] Update internal links to point to Feishu
- [ ] Archive old system once migration is complete
- [ ] Train team members on the new workflow
- [ ] Update documentation to reflect the new process

---

## Advanced Migration Script

Here's a more comprehensive script for automated migration:

```bash
#!/bin/bash
# migrate.sh - Automated migration script

set -e

# Configuration
SPACE_ID="<your-space-id>"
RULES_NODE="<rules-node-id>"
CONFIG_NODE="<config-node-id>"
CODE_NODE="<code-node-id>"
DECISIONS_NODE="<decisions-node-id>"
SUMMARY_NODE="<summary-node-id>"

echo "Starting Feishu Agent Memory migration..."

# Function to upload a file
upload_file() {
    local file_path="$1"
    local node_id="$2"
    
    echo "Uploading $file_path..."
    
    local title=$(basename "$file_path" | sed 's/\.[^.]*$//')
    local content=$(cat "$file_path")
    local markdown_content="# ${title}
> Source: ${file_path}
> Last synced: $(date -u +"%Y-%m-%dT%H:%M:%SZ")

${content}"
    
    lark-cli docs +create \
        --title "${title}" \
        --wiki-space "${SPACE_ID}" \
        --wiki-node "${node_id}" \
        --markdown "${markdown_content}"
}

# Upload rule files
echo "Uploading rule files..."
for file in .trae/rules/*.md .cursor/rules/*.md CLAUDE.md AGENTS.md README.md; do
    if [ -f "$file" ]; then
        upload_file "$file" "$RULES_NODE"
    fi
done

# Upload config files
echo "Uploading config files..."
for file in package.json tsconfig.json *.config.js; do
    if [ -f "$file" ]; then
        upload_file "$file" "$CONFIG_NODE"
    fi
done

echo "Migration complete!"
```

---

## Post-Migration Verification

After migration, verify the following:

1. **All files are present**:
```bash
lark-cli wiki +list-nodes --space-id <SPACE_ID> --format json
```

2. **Content is readable**:
```bash
# Test downloading a document
lark-cli markdown +fetch --doc-id <DOC_ID>
```

3. **Structure is correct**:
- Verify folder hierarchy matches your expectations
- Check that files are in the correct categories
- Confirm the index file is up-to-date
