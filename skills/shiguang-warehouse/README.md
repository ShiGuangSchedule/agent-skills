# `shiguang-warehouse` Skill 详细说明

本目录是服务于 [ShiGuangSchedule/shiguang_warehouse](https://github.com/ShiGuangSchedule/shiguang_warehouse) 的教务适配规范 Skill 主目录。

## 设计与维护原则

1. **5 类业务目录 + 11 份聚焦模块**：严格保留 5 个独立业务域目录，内部仅将强耦合必读项收束、按需专项独立，既降低 AI 漏读风险，又保证修改任意规则只需改唯一文件。
2. **单一真相源（SSOT）**：[SKILL.md](./SKILL.md) 仅做总入口、红线提示与模块路由，不重复拷贝各模块细则。
3. **简洁直白、可自由组合**：反对过度防御与单校多路线堆砌，每个模块沉淀清晰的业务实践边界，由 AI 针对具体学校自由组合实现。
4. **复用官方工具链**：类型检查、YAML Schema 校验、索引试编与运行测试均直接复用 `shiguang_warehouse` 与 `shiguang-extension` 自带工具，不在 Skill 内手写重复校验脚本。

## 目录结构

```text
shiguang-warehouse/
├── SKILL.md                          # AI 总入口、绝对红线与模块路由
├── README.md                         # 本说明文件
├── bridge/                           # 桥接与运行时
│   └── bridge-v2.md
├── acquisition/                      # 数据获取
│   ├── fetch-and-entry.md
│   └── dom-fallback.md
├── parsing/                          # 数据解析
│   ├── course-and-fields.md
│   ├── merge-and-dedup.md
│   └── systems-catalog.md
├── schedule/                         # 作息规范
│   ├── time-and-config.md
│   └── combo-schedule.md
└── submission/                       # 提交规范
    ├── repo-and-manifest.md
    ├── test-and-pr.md
    └── devtools-self-test.md
```

## 各 AI 平台手动导入路径

将本文件夹（保持名称为 `shiguang-warehouse`，与 `SKILL.md` 中的 `name` 一致）复制到目标路径即可：

| AI 工具 / 平台 | 全局目录（推荐，不污染适配仓库 Git） | 项目级目录 |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/shiguang-warehouse/` | `<项目>/.agents/skills/shiguang-warehouse/` |
| **Claude Code** | `~/.claude/skills/shiguang-warehouse/` | `<项目>/.claude/skills/shiguang-warehouse/` |
| **Codex** | `~/.codex/skills/shiguang-warehouse/` 或 `~/.agents/skills/shiguang-warehouse/` | `<项目>/.agents/skills/shiguang-warehouse/` |
| **Cursor** | `~/.cursor/skills/shiguang-warehouse/` | `<项目>/.cursor/skills/shiguang-warehouse/` |
| **Gemini CLI** | `~/.gemini/skills/shiguang-warehouse/` | `<项目>/.gemini/skills/shiguang-warehouse/` |
| **GitHub Copilot** | `~/.copilot/skills/shiguang-warehouse/` | `<项目>/.github/skills/shiguang-warehouse/` |
| **网页对话 AI**（ChatGPT / DeepSeek / Claude 等） | 按需上传 `SKILL.md` 及本次任务涉及的模块 `.md` 文件作为附件 | — |

> 如使用项目级目录放在 `shiguang_warehouse` 本地副本中，提交 PR 前切勿将本地 Skill 目录加入 Git 提交。

## 相关官方链接

- 适配脚本仓库（**唯一提交适配 PR 的仓库，目标分支 `pending`**）：https://github.com/ShiGuangSchedule/shiguang_warehouse
- 拾光课程表主应用仓库（仅软件源码，**请勿提交学校适配 PR**）：https://github.com/ShiGuangSchedule/shiguangschedule
- 官方适配开发 Wiki：https://github.com/ShiGuangSchedule/shiguangschedule/wiki
- 官方浏览器测试扩展：https://github.com/ShiGuangSchedule/shiguang-extension
