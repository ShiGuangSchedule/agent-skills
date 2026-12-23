# ShiGuangSchedule Agent Skills

> [!WARNING]
> **实验性仓库说明**：本仓库目前处于**实验性阶段**，目录结构、Skill 模块划分与规范内容仍在持续探索与迭代中，后续可能存在不兼容调整。欢迎社区试用并提交反馈，实际开发与提交请同时以 [shiguang_warehouse](https://github.com/ShiGuangSchedule/shiguang_warehouse) 与官方 Wiki 最新说明为准。

[拾光课程表（ShiGuangSchedule）](https://github.com/ShiGuangSchedule/shiguangschedule) 生态的官方 AI Skill 仓库，遵循 [Agent Skills 开放标准（`agentskills.io`）](https://agentskills.io)，可用于各类支持 Skill 的 AI 编程助手与对话工具。

## 主能力概述

本仓库采用**多 Skill 目录结构**，当前提供教务适配仓库规范，并为生态其他项目预留扩展位：

| Skill 目录 | 服务目标 | 主要能力 | 详细说明 |
| :--- | :--- | :--- | :--- |
| `skills/shiguang-warehouse/` | [shiguang_warehouse](https://github.com/ShiGuangSchedule/shiguang_warehouse) | 规范 AI 编写高校教务适配脚本（数据获取、数据解析、作息与组合作息、V2 桥接 API）以及仓库登记、测试与 `pending` 分支 PR 提交 | [查看详情](./skills/shiguang-warehouse/README.md) · [SKILL.md](./skills/shiguang-warehouse/SKILL.md) |
| *（预留扩展）* | 主应用 / 浏览器扩展等 | 未来按同级目录 `skills/<name>/` 独立扩展，互不干扰 | — |

## 如何拉取与安装

### 1. CLI 一键安装（推荐）

支持 Agent Skills 标准的工具（Claude Code、Cursor、Codex、Antigravity、Gemini CLI、GitHub Copilot、OpenCode 等）可直接拉取安装：

```bash
# 全局安装本仓库全部 Skill（推荐加 -g，避免写入当前业务仓库工作区）
npx skills add ShiGuangSchedule/agent-skills -g

# 或仅全局安装教务适配 Skill
npx skills add ShiGuangSchedule/agent-skills --skill shiguang-warehouse -g
```

### 2. Git 克隆后按需复制

```bash
git clone https://github.com/ShiGuangSchedule/agent-skills.git
```

克隆后将 `skills/<skill-name>/` 文件夹复制到对应 AI 工具的全局或项目级 `skills/` 目录即可。各平台具体路径、模块构成与维护约定请查看对应 Skill 子目录内的 `README.md`。
