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

本 Skill 按业务领域拆分为 5 类目录、11 份独立模块文档。**严禁开局一次性通读多份模块文档**——必须严格按下方「分阶段工作流与硬停止门禁」逐阶段按需读取、遇门禁即停并等待用户回复，避免上下文过载与越权脑补。

---

## 一、绝对红线与核心工程原则

1. **只向适配仓库提交**：所有高校适配与配置均归属 `ShiGuangSchedule/shiguang_warehouse`，**严禁向主 App 仓库（`ShiGuangSchedule/shiguangschedule`）提交任何学校适配 PR**，测试适配无需编译主 App（详见 [submission/repo-and-manifest.md](./submission/repo-and-manifest.md)）。
2. **只向 `pending` 分支提 PR（一 PR 一校）**：`shiguang_warehouse` 的 `main` 分支受保护且有 CI 来源拦截，**严禁向 `main` 提 PR**；多所学校须拆开提交；修改 `root_index.yaml` 严禁格式化无关行（详见 [submission/test-and-pr.md](./submission/test-and-pr.md)）。
3. **只用 V2 桥接 API 与原生 UI，不手包多余 IIFE**：严禁任何 V1（`AndroidBridge`）代码；所有交互 UI 只能由原生层 Bridge 提供，**严禁自建 DOM UI 组件**（自绘弹窗/遮罩/下拉框/悬浮按钮等）或用浏览器 `alert`/`confirm`/`prompt` 替代；宿主与插件外层已自动包 IIFE，无需手动再套；严禁往脚本塞入调试钩子、自造 Bridge 降级桩或 `module.exports`（详见 [bridge/bridge-v2.md](./bridge/bridge-v2.md)）。
4. **简洁直白、快速失败（Fail Fast）**：反对过度防御性编程——严格按本校真实抓包字段编写，禁止猜测性多字段回退链、单校多结构双保险、对 JSON 套用 HTML 清洗、无意义时区换算与层层 `try/catch` 吞错（详见 [parsing/course-and-fields.md](./parsing/course-and-fields.md)）。
5. **路线纯粹、单校单一最优路径**：正式脚本走网络请求时严禁混入依赖当前页面 `document` 的逻辑，让用户进教务即可通过原生组件交互导入；禁止堆砌“接口失败再爬 DOM”多套路线（仅 `GENERAL_TOOL` 例外，详见 [acquisition/fetch-and-entry.md](./acquisition/fetch-and-entry.md)）。
6. **事实优先、不越权决策、不脑补**：严格区分**本次实测观测事实**与**旧脚本/猜测**；未在本次真实抓包或用户明确答复中证实的 URL、字段、作息时间与冬夏令切换日期一律标为“待确认”。**无真实抓包不写解析代码，未经用户核对不定稿作息，发现已有适配器先问用户再动手。**
7. **真机实测、不泄密、不交垃圾文件**：禁止编造 `jsdom` 假用例替代真网页/插件实测；严禁提交 `tests/` 测试文件、`resources/GLOBAL_TOOLS/test.js`、`school_index.pb` 或修改基础设施文件；严禁残留真实学号/密码/Cookie/Token；贡献者提交前须人工审阅 diff，**勿用 AI 生成回复直接应付 PR 评审**。

---

## 二、分阶段工作流与硬停止门禁（严禁跳步或提前通读）

> **执行纪律**：每个阶段**只读取该阶段指定的 1~2 份文档**；触发 `【HARD STOP】` 时，**必须立刻停止所有工具调用并结束当前回复**，把控制权交还给用户，绝不在同一回合自行往下跑。

### Phase 1：定位仓库与查重定界（仅读 `submission/repo-and-manifest.md`）
1. 确认目标工作区存在 `index/root_index.yaml` 与 `resources/`（绝非主 App 仓库）。
2. 按**中文校名、拟用 ID 与目标 `import_url`** 在 `index/root_index.yaml` 及已有学校目录中查重。
3. **`【HARD STOP 1】`**：若查重**命中已有学校或同 URL 适配器**，或尚未确认学校全称、类别（本科/研究生/通用）、本次诉求（修复升级既有脚本 vs 新增入口）与维护者署名——**立即停止工具调用**，向用户汇报现有条目概况并等待明确答复；严禁替用户拍板，也严禁提前启动浏览器或联网搜索。

### Phase 2：前置 DevTools 接入与打开登录页（仅读 `acquisition/devtools-workflow.md`）
1. 用户确认需求后，再接入 DevTools（会话已挂载 MCP 或 Code Mode 命名空间时直接使用，勿切终端乱试 CLI 或强起 Chrome）；优先**新开独立标签页**打开 `import_url`，严禁翻看用户其他无关标签页；无本地浏览器条件时平滑降级为请用户提供脱敏抓包。
2. **`【HARD STOP 2】`**：打开目标地址后最多检查 1 次登录状态；只要处于登录/SSO/企微扫码/验证码页，**立即停止一切工具调用**，请用户在浏览器中自行登录并**点进「个人课表」页面**后回复（切勿因正式脚本支持首页导入或已有旧脚本而跳过进课表页抓包，严禁在未登录态反复探测）。

### Phase 3：真实抓包回显、厂商识别与作息核对（仅读 `parsing/systems-catalog.md` + `schedule/time-and-config.md`）
1. 用户登录进入课表页后，提取真实网络请求与响应（或页面 DOM），对照指纹识别教务厂商并按需查阅同厂参考目录（仅复用架构，不复用多余回退链与作息）。
2. **`【HARD STOP 3】`**：向用户输出精炼的**脱敏抓包观测摘要**（实际请求路径、参数、关键字段/表格结构与识别结论），同时**请用户提供或对照学校官方文件核实每节作息时间、冬夏令切换、多校区与错峰规则**（严禁 AI 擅自联网搜索作息直接定稿，也严禁凭旧脚本注释或残缺文字推算完整节次表）。等待用户确认作息与异常项后再动笔。

### Phase 4：编码实现、同会话自测与校验交付（按实际需要逐个读取）
1. 按本校实际路线只读所需模块：
   - 数据获取：接口方案读 `acquisition/fetch-and-entry.md`（仅无可用接口时才读 `acquisition/dom-fallback.md`）；
   - 数据解析：读 `parsing/course-and-fields.md`（仅需切片合并去重时才读 `parsing/merge-and-dedup.md`）；
   - 作息与桥接：冬夏令/多阶段才读 `schedule/combo-schedule.md`，编码交互读 `bridge/bridge-v2.md`。
2. 编码后趁登录态仍在，按 `acquisition/devtools-workflow.md` 跑同会话内存 Bridge V2 Mock 自测（Pre-Alpha）。
3. 最后读 `submission/test-and-pr.md`，完成仓库静态校验（`tsconfig.json` / Schema / `build_data.py` Dry-Run）并指引用户走 Alpha/Beta 实测与 `pending` 分支 PR。

---

## 三、模块导航（5 类目录 · 11 份独立模块）

每条规则只在唯一归属模块维护，严格按所属阶段按需读取：

### 1. 数据获取（`acquisition/`）
- [acquisition/devtools-workflow.md](./acquisition/devtools-workflow.md) — **Phase 2 / Phase 4**：Chrome DevTools（兼容直接 MCP、Code Mode 与官方 CLI 零重启）隔离标签页实探抓包、登录页硬停止点，以及编码后同会话内存 Bridge V2 Mock 自测。
- [acquisition/fetch-and-entry.md](./acquisition/fetch-and-entry.md) — **Phase 4**：单校单一路径原则、接口优先 `fetch`（超时与登录态失效）、WebView `X-Requested-With` 纯脚本绕过、校园网/WebVPN/SSO 多入口实践。
- [acquisition/dom-fallback.md](./acquisition/dom-fallback.md) — **Phase 4（按需）**：仅当学校无可用数据接口时的 `DOMParser` / DOM 抓取实践。

### 2. 数据解析（`parsing/`）
- [parsing/systems-catalog.md](./parsing/systems-catalog.md) — **Phase 3**：抓包指纹识别与案例复用库，按真实请求路径、参数与响应/DOM 字段识别主流教务并定位仓库参考目录（不含作息）。
- [parsing/course-and-fields.md](./parsing/course-and-fields.md) — **Phase 4**：反对过度防御与快速失败原则、`courses` 数据契约（含 `isCustomTime`/`credit`）以及周次/星期/节次/时间解析实践。
- [parsing/merge-and-dedup.md](./parsing/merge-and-dedup.md) — **Phase 4（按需）**：连续节次与拆分周次的切片容错合并去重参考实现。

### 3. 作息规范（`schedule/`）
- [schedule/time-and-config.md](./schedule/time-and-config.md) — **Phase 3 / Phase 4**：基础时间段（`timeSlots`）强校验、**作息须由用户对照学校官方文件核实（禁 AI 擅自网搜定稿）**以及课表全局配置（`config` 与 `semesterStartDate` 省略 vs `null`）。
- [schedule/combo-schedule.md](./schedule/combo-schedule.md) — **Phase 4（按需）**：冬夏令/多阶段组合作息（`comboSchedule`）、差量合并机制与严格调用顺序拦截。

### 4. 桥接与运行时（`bridge/`）
- [bridge/bridge-v2.md](./bridge/bridge-v2.md) — **Phase 4**：V2 桥接 API 方法签名、原生 UI 红线（禁自建 DOM UI 组件）、运行时注入约束（禁 ESM、禁手包多余 IIFE、顶层校验函数、`notifyTaskCompletion` 时机与隐私边界）。

### 5. 提交规范（`submission/`）
- [submission/repo-and-manifest.md](./submission/repo-and-manifest.md) — **Phase 1 / Phase 4**：仓库边界、目录分工、查重确认门禁、ID 命名与冲突裁定、`root_index.yaml` 与 `adapters.yaml` 配置规范。
- [submission/test-and-pr.md](./submission/test-and-pr.md) — **Phase 4**：官方工具校验（`tsconfig.json` / Schema / `build_data.py` 试编）、Alpha/Beta 实测流程与 `pending` 分支 PR 清单。

---

## 四、非全新适配场景的最小读取范围

- **已知单点 Bug 修复 / 老脚本 V1 升级**：先经 Phase 1 确认范围，随后仅读 `bridge/bridge-v2.md` + 问题归属的单一模块 → `submission/test-and-pr.md`（若需重抓接口或核对现网行为，仍须走 Phase 2/3）。
- **PR 审查 / ID 冲突处理**：仅读 `submission/repo-and-manifest.md` + `submission/test-and-pr.md`。
