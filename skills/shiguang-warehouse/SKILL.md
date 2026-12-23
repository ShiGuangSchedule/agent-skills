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

本 Skill 按业务领域拆分为 5 类目录、11 份独立模块文档。先严守下方红线与工程原则，优先在动工前通过 DevTools 实探教务并按指纹复用同类案例，再按需组合对应模块完成实现与测试。

---

## 一、绝对红线与核心工程原则

1. **只向适配仓库提交**：所有高校适配与配置均归属 `ShiGuangSchedule/shiguang_warehouse`，**严禁向主 App 仓库（`ShiGuangSchedule/shiguangschedule`）提交任何学校适配 PR**，测试适配无需编译主 App（详见 [submission/repo-and-manifest.md](./submission/repo-and-manifest.md)）。
2. **只向 `pending` 分支提 PR（一 PR 一校）**：`shiguang_warehouse` 的 `main` 分支受保护且有 CI 来源拦截，**严禁向 `main` 提 PR**；多所学校须拆开提交；修改 `root_index.yaml` 严禁格式化无关行（详见 [submission/test-and-pr.md](./submission/test-and-pr.md)）。
3. **只用 V2 桥接 API，不手包多余 IIFE**：严禁任何 V1（`AndroidBridge`）代码；宿主与插件外层已自动包 IIFE，无需手动再套；严禁往脚本塞入调试钩子、自造 Bridge 降级桩或 `module.exports`（详见 [bridge/bridge-v2.md](./bridge/bridge-v2.md)）。
4. **简洁直白、快速失败（Fail Fast）**：反对过度防御性编程——严格按本校真实抓包字段编写，禁止猜测性多字段回退链、单校多结构双保险、对 JSON 套用 HTML 清洗、无意义时区换算与层层 `try/catch` 吞错（详见 [parsing/course-and-fields.md](./parsing/course-and-fields.md)）。
5. **路线纯粹、单校单一最优路径**：走网络请求就严禁混入依赖当前页面 `document` 的逻辑，让用户进教务即可通过原生组件交互导入；禁止堆砌“接口失败再爬 DOM”多套路线（仅 `GENERAL_TOOL` 例外，详见 [acquisition/fetch-and-entry.md](./acquisition/fetch-and-entry.md)）。
6. **真机实测、不编造、不泄密、不交垃圾文件**：禁止编造 `jsdom` 假用例替代真网页/插件实测；严禁提交 `tests/` 测试文件、`resources/GLOBAL_TOOLS/test.js`、`school_index.pb` 或修改基础设施文件；严禁残留真实学号/密码/Cookie/Token；贡献者提交前须人工审阅 diff，**勿用 AI 生成回复直接应付 PR 评审**。

---

## 二、动工前：先查重并前置实探

1. **最小登记信息与查重**：向用户确认学校中文全称、官方 `.edu.cn` 或官网主域名、类别（本科/专科、研究生、通用工具）、登录入口 URL 与维护者署名，并在 `index/root_index.yaml` 按校名和拟用 ID 双重查重。
2. **优先前置接入 Chrome DevTools 实探（省去手工抓包）**：
   - 具备本地浏览器条件时，先按 [acquisition/devtools-workflow.md](./acquisition/devtools-workflow.md) 探测/按需接入官方 DevTools（优先官方 CLI 零重启），打开登录页由用户自行登录并进入课表页，AI 直接读取真实请求路径、参数与响应，并立刻对照 [parsing/systems-catalog.md](./parsing/systems-catalog.md) 的抓包指纹识别教务厂商、查阅同厂参考案例；
   - 若环境无浏览器或用户不便安装，平滑回退为请用户提供脱敏的 F12 Network 抓包或页面 HTML。
3. **核对学校官方作息文件（勿盲信教务系统）**：作息时间不可复用他校案例，也不盲信教务接口；须请用户对照**学校官网或教务处最新作息文件**核实每节时间、**冬夏令切换、多校区差异与错峰上下课**。

---

## 三、模块导航（5 类目录 · 11 份独立模块）

每条规则只在唯一归属模块维护，按当前任务按需读取：

### 1. 数据获取（`acquisition/`）
- [acquisition/devtools-workflow.md](./acquisition/devtools-workflow.md) — **前置优先 / 按需**：Chrome DevTools（优先官方 CLI 零重启，强制 `-g` 装官方 Skill）打开教务实探抓包，以及编码后同会话内存 Bridge V2 Mock 自测（Pre-Alpha）。
- [acquisition/fetch-and-entry.md](./acquisition/fetch-and-entry.md) — 单校单一路径原则、接口优先 `fetch`（超时与登录态失效）、WebView `X-Requested-With` 纯脚本绕过、校园网/WebVPN/SSO 多入口实践。
- [acquisition/dom-fallback.md](./acquisition/dom-fallback.md) — *按需查阅*：仅当学校无可用数据接口时的 `DOMParser` / DOM 抓取实践。

### 2. 数据解析（`parsing/`）
- [parsing/systems-catalog.md](./parsing/systems-catalog.md) — **抓包指纹识别与案例复用库**：按真实请求路径、参数与响应/DOM 字段秒认正方/强智/金智/树维/乘方/超星/URP/青果/研究生教务并定位仓库参考目录（不含作息）。
- [parsing/course-and-fields.md](./parsing/course-and-fields.md) — 反对过度防御与快速失败原则、`courses` 数据契约（含 `isCustomTime`/`credit`）以及周次/星期/节次/时间解析实践。
- [parsing/merge-and-dedup.md](./parsing/merge-and-dedup.md) — *按需查阅*：连续节次与拆分周次的切片容错合并去重参考实现。

### 3. 作息规范（`schedule/`）
- [schedule/time-and-config.md](./schedule/time-and-config.md) — 基础时间段（`timeSlots`）强校验、**作息以学校官方文件核对为准**（多校区/错峰/令时实践）以及课表全局配置（`config` 与 `semesterStartDate` 省略 vs `null`）。
- [schedule/combo-schedule.md](./schedule/combo-schedule.md) — *按需查阅*：冬夏令/多阶段组合作息（`comboSchedule`）、差量合并机制与严格调用顺序拦截。

### 4. 桥接与运行时（`bridge/`）
- [bridge/bridge-v2.md](./bridge/bridge-v2.md) — V2 桥接 API 方法签名、运行时注入约束（禁 ESM、顶层校验函数、幂等、`notifyTaskCompletion` 时机与隐私边界）。

### 5. 提交规范（`submission/`）
- [submission/repo-and-manifest.md](./submission/repo-and-manifest.md) — 仓库边界、目录分工、ID 命名与冲突裁定、`root_index.yaml` 与 `adapters.yaml` 配置规范。
- [submission/test-and-pr.md](./submission/test-and-pr.md) — 官方工具校验（`tsconfig.json` / Schema / `build_data.py` 试编）、Alpha/Beta 实测流程与 `pending` 分支 PR 清单。

---

## 四、推荐组合路径参考

- **全新单校适配（推荐闭环）**：`submission/repo-and-manifest`（查重登记）→ `acquisition/devtools-workflow`（前置接入浏览器让用户登录进课表页抓真实请求）→ `parsing/systems-catalog`（对照路径/参数/字段指纹秒认厂商并查阅参考案例）→ `acquisition/fetch-and-entry`（或无接口换 `acquisition/dom-fallback`）+ `parsing/course-and-fields`（按需加 `merge-and-dedup`）→ `schedule/time-and-config`（核对官方作息，冬夏令加 `combo-schedule`）→ `bridge/bridge-v2` → 回同一浏览器会话跑 `devtools-workflow` 内存 Mock 自测 → `submission/test-and-pr`（官方工具校验 + Alpha/Beta + `pending` PR）。
- **老脚本 V1 升级或 Bug 修复**：`bridge/bridge-v2` + 问题归属的单一模块 → `submission/test-and-pr`。
- **PR 审查 / ID 冲突处理**：仅读 `submission/repo-and-manifest` + `submission/test-and-pr`。
