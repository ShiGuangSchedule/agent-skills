---
name: shiguang-warehouse
description: >-
  拾光课程表适配仓库（ShiGuangSchedule/shiguang_warehouse）教务系统适配与 PR 提交规范。当用户要求为高校或教务系统编写、调试、修复、升级拾光课程表适配脚本（JavaScript），配置 root_index.yaml 与 adapters.yaml，处理正方/树维/强智/金智/超星/URP/青果/乘方等教务导入、作息与组合作息，或提交适配 PR 时激活。Use when creating, fixing, migrating, or submitting school academic-system import adapters for ShiGuangSchedule/shiguang_warehouse.
license: Apache-2.0
compatibility: >-
  Universal Agent Skill (agentskills.io). Modular markdown-only specification; relies on official upstream tools in shiguang_warehouse and shiguang-extension for validation and testing.
metadata:
  target_repo: ShiGuangSchedule/shiguang_warehouse
  bridge_version: "v2"
  index_protocol_version: "2"
---

# 拾光课程表教务适配规范（`shiguang_warehouse`）

本 Skill 按业务领域拆分为 5 类目录、11 份独立模块文档。先严守下方红线与工程原则并确认输入材料，再按当前任务按需读取对应模块并自由组合实现。

---

## 一、绝对红线与核心工程原则

1. **只向适配仓库提交**：所有高校适配与配置均归属 `ShiGuangSchedule/shiguang_warehouse`，**严禁向主 App 仓库（`ShiGuangSchedule/shiguangschedule`）提交任何学校适配 PR**（详见 [submission/repo-and-manifest.md](./submission/repo-and-manifest.md)）。
2. **只向 `pending` 分支提 PR**：`shiguang_warehouse` 的 `main` 分支受保护且有 CI 来源拦截，**严禁直接向 `main` 提 PR**（详见 [submission/test-and-pr.md](./submission/test-and-pr.md)）。
3. **只用 V2 桥接 API**：禁止使用已弃用的 `AndroidBridge` / `AndroidBridgePromise`，统一使用 `window.shiguangBridgePromise` 与 `window.shiguangBridge`（详见 [bridge/bridge-v2.md](./bridge/bridge-v2.md)）。
4. **简洁直白、快速失败（Fail Fast）**：反对过度防御性编程——严格按本校真实抓包字段编写，禁止猜测性多字段回退链与层层 `try/catch` 吞错；关键结构变化应明确报错（详见 [parsing/course-and-fields.md](./parsing/course-and-fields.md)）。
5. **单校单一最优路径**：面向具体高校（`BACHELOR_AND_ASSOCIATE` / `POSTGRADUATE`）只选一条最稳的获取与解析路线，禁止堆砌“接口失败再爬 DOM”等多套路线（仅 `category: "GENERAL_TOOL"` 通用适配例外，详见 [acquisition/fetch-and-entry.md](./acquisition/fetch-and-entry.md)）。
6. **不编造、不泄密、不污染基础设施**：无真实抓包样本前不猜测接口和字段；严禁残留真实学号/密码/Cookie/Token；严禁提交 `resources/GLOBAL_TOOLS/test.js`、`school_index.pb` 或修改 `scripts/`、`proto/`、`.github/`、`tsconfig.json`、`.gitignore`。

---

## 二、动工前：先确认输入材料

编写代码前先核对以下信息，缺失项一次性向用户询问：

- **学校与登记查重**：中文全称、官方 `.edu.cn` 或官网主域名、类别（本科/专科、研究生、通用工具）、登录入口 URL、维护者署名；在 `index/root_index.yaml` 按校名和拟用 ID 双重查重。
- **真实数据样本**：浏览器 DevTools（Network）抓到的脱敏请求（URL、方法、请求体、响应 JSON/HTML）或页面 DOM 片段。
- **学校官方作息核对（勿盲信教务系统）**：提醒用户提供/对照**学校官网或教务处最新作息文件**，确认每节精确起止时间、是否存在**冬夏令切换、多校区差异或错峰上下课**；如从教务抓到了作息，必须先展示给用户核对后再定稿。

---

## 三、模块导航（5 类目录 · 11 份独立模块）

每条规则只在唯一归属模块维护，按当前任务需要挑选读取即可：

### 1. 桥接与运行时（`bridge/`）
- [bridge/bridge-v2.md](./bridge/bridge-v2.md) — V2 桥接 API 方法签名、运行时注入约束（禁 ESM、顶层校验函数、幂等、`notifyTaskCompletion` 时机与隐私边界）。

### 2. 数据获取（`acquisition/`）
- [acquisition/fetch-and-entry.md](./acquisition/fetch-and-entry.md) — 单校单一路径原则、接口优先 `fetch`（超时与登录态失效）、WebView `X-Requested-With` 纯脚本绕过、校园网/WebVPN/SSO 多入口实践。
- [acquisition/dom-fallback.md](./acquisition/dom-fallback.md) — *按需查阅*：仅当学校无可用数据接口时的 `DOMParser` / DOM 抓取实践。

### 3. 数据解析（`parsing/`）
- [parsing/course-and-fields.md](./parsing/course-and-fields.md) — 反对过度防御与快速失败原则、`courses` 数据契约（含 `isCustomTime`/`credit`）以及周次/星期/节次/时间解析实践。
- [parsing/merge-and-dedup.md](./parsing/merge-and-dedup.md) — *按需查阅*：连续节次与拆分周次的切片容错合并去重参考实现。
- [parsing/systems-catalog.md](./parsing/systems-catalog.md) — *按需查阅*：正方、树维、强智（大节陷阱）、金智、超星、URP、青果、乘方特征与仓库参考目录。

### 4. 作息规范（`schedule/`）
- [schedule/time-and-config.md](./schedule/time-and-config.md) — 基础时间段（`timeSlots`）强校验、**作息以学校官方文件核对为准**（多校区/错峰/令时实践）以及课表全局配置（`config` 与 `semesterStartDate` 省略 vs `null`）。
- [schedule/combo-schedule.md](./schedule/combo-schedule.md) — *按需查阅*：冬夏令/多阶段组合作息（`comboSchedule`）、差量合并机制与严格调用顺序拦截。

### 5. 提交规范（`submission/`）
- [submission/repo-and-manifest.md](./submission/repo-and-manifest.md) — 仓库边界、目录分工、ID 命名与冲突裁定、`root_index.yaml` 与 `adapters.yaml` 配置规范。
- [submission/test-and-pr.md](./submission/test-and-pr.md) — 官方工具校验（`tsconfig.json` / Schema / `build_data.py` 试编）、Alpha/Beta 实测流程与 `pending` 分支 PR 清单。
- [submission/devtools-self-test.md](./submission/devtools-self-test.md) — *按需查阅*：AI 通过官方 Chrome DevTools（优先 CLI 零重启，按需 `-g` 安装官方 Skill）在真实浏览器抓包与内存 Mock 自测脚本。

---

## 四、推荐组合路径参考

- **全新单校适配（接口型）**：`submission/repo-and-manifest` → `acquisition/fetch-and-entry` → `parsing/course-and-fields`（按需加 `merge-and-dedup` / `systems-catalog`）→ `schedule/time-and-config`（冬夏令加 `combo-schedule`）→ `bridge/bridge-v2` → `submission/devtools-self-test`（可选 Pre-Alpha 自测）→ `submission/test-and-pr`。
- **全新单校适配（无接口 DOM 型）**：将上行中的 `acquisition/fetch-and-entry` 替换为 `acquisition/dom-fallback`（不双路线堆叠）。
- **老脚本 V1 升级或 Bug 修复**：`bridge/bridge-v2` + 问题归属的单一模块 → `submission/test-and-pr`。
- **PR 审查 / ID 冲突处理**：仅读 `submission/repo-and-manifest` + `submission/test-and-pr`。
