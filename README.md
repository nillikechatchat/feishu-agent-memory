# Feishu Agent Memory

> 让 AI Agent 在飞书知识库中建立专属记忆，跨会话保持知识持久化

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Feishu CLI](https://img.shields.io/badge/powered%20by-lark--cli-blue.svg)](https://github.com/larksuite/cli)

## 📖 简介

Feishu Agent Memory 是一套完整的 AI Agent 记忆同步系统，支持将 Agent 的重要知识（规则、配置、代码、决策、对话摘要）持久化到飞书知识库，创建跨会话可搜索的"Agent 记忆"系统。

**支持的 Agent 平台**：
- ✅ Claude Code
- ✅ Cursor
- ✅ Trae
- ✅ 任何支持自定义规则/技能的通用平台

## 📁 项目结构

```
feishu-agent-memory/
├── skill.md              # 主 skill 文件（lark-cli 格式）
├── claude.md             # Claude Code / Cursor 专用版本
├── trae.md               # Trae 专用版本
├── generic.md            # 通用模板（适用于其他平台）
├── config.md             # 多平台配置指南
├── migration.md          # 从现有系统迁移指南
├── README.md             # 本文件
└── references/           # 详细参考文档
    ├── sync-rules.md
    ├── sync-codebase.md
    ├── sync-conversation.md
    └── wiki-structure.md
```

## 🚀 快速开始

### 1. 安装 lark-cli

```bash
# 安装 lark-cli
npm install -g @larksuite/cli

# 安装 lark-suite skills（如果需要）
npx skills add larksuite/cli -y -g
```

### 2. 选择适合你的版本

| 你的平台 | 使用文件 |
|----------|---------|
| Claude Code | `claude.md` |
| Cursor | `claude.md` |
| Trae | `trae.md` |
| 其他平台 | `generic.md` |

### 3. 安装到你的 Agent 环境

```bash
# Claude Code / Cursor
mkdir -p ~/.claude/skills
cp feishu-agent-memory/claude.md ~/.claude/skills/feishu-agent-memory.md

# Trae
mkdir -p ~/.trae/rules
cp feishu-agent-memory/trae.md ~/.trae/rules/feishu-agent-memory.md
cp -r feishu-agent-memory/references ~/.trae/rules/
```

### 4. 认证与初始化

```bash
# 配置认证（交互式）
lark-cli config init

# 登录（推荐范围）
lark-cli auth login --recommend

# 创建知识空间
lark-cli wiki +create-space --title "Agent记忆" --description "AI Agent专属记忆空间"
```

详细安装步骤请参考 [config.md](config.md)。

## 📝 功能特性

### 核心功能

- ✅ **规则同步**：自动同步 Agent 规则文件（`.trae/rules/`、`.cursor/rules/`、`CLAUDE.md` 等）
- ✅ **配置同步**：同步项目配置（`package.json`、`tsconfig.json` 等）
- ✅ **代码片段同步**：将重要代码片段保存到知识库
- ✅ **决策日志**：自动记录架构和设计决策
- ✅ **会话摘要**：生成结构化的会话总结
- ✅ **双向同步**：配合 [feishu-sync](../feishu-sync/) 插件实现本地与云端的双向同步

### 知识库结构

```
Agent记忆/
├── 索引.md              # 全局索引，记录所有已同步内容
├── 规则/               # Agent 规则文件
├── 配置/               # 项目配置文件
├── 代码片段/           # 重要代码片段
├── 决策日志/           # 架构和设计决策
└── 会话摘要/           # 会话总结
```

## 💡 使用场景

### 1. 项目初始化

在开始新项目时，自动扫描并同步所有规则文件和项目配置。

### 2. 决策记录

Agent 在进行架构决策或技术选型时，自动创建决策日志。

### 3. 知识复用

跨会话重用之前的决策，避免重复讨论同样的问题。

### 4. 团队协作

团队成员可以查看 Agent 的决策历史，了解技术选型的上下文。

## 📚 文档导航

- [skill.md](skill.md) - 主技能文件（lark-cli 格式）
- [claude.md](claude.md) - Claude Code / Cursor 版本
- [trae.md](trae.md) - Trae 版本
- [generic.md](generic.md) - 通用模板
- [config.md](config.md) - 多平台配置指南
- [migration.md](migration.md) - 迁移指南
- [references/](references/) - 详细参考文档

## 🤝 与 Obsidian 插件配合使用

这个技能可以与配套的 Obsidian 插件 [feishu-sync](../feishu-sync/) 配合使用：

- Skill 负责将 Agent 记忆同步到飞书知识库
- Obsidian 插件负责将知识库内容同步到本地 Obsidian Vault
- 两者结合，实现完整的 Agent 记忆管理系统

## 🔧 技术栈

- [lark-cli](https://github.com/larksuite/cli) - 飞书官方 CLI 工具
- Feishu OpenAPI - 飞书开放平台 API
- Markdown - 统一的文档格式

## 📄 许可证

MIT License - 详见 LICENSE 文件

---

**Have fun syncing!** 🎉
