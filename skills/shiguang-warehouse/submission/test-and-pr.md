# 提交规范：官方工具校验、两阶段测试与 PR 流程

本模块坚持**直接复用官方仓库与测试扩展的既有工具链**完成校验与实测，不依赖外部手搓脚本。

---

## 1. 本地静态检查（全部复用 `shiguang_warehouse` 自带设施）

在向仓库提交代码前，直接利用 `shiguang_warehouse` 仓库已有配置做 3 项本地体检：

1. **JS 语法与 Bridge V2 类型检查**：
   - 仓库根目录已配置 `tsconfig.json`（`checkJs: true`, `target: "ES2020"`, `lib: ["ES2020", "DOM"]`）并引入了 `scripts/types/shiguang-bridge.d.ts`。
   - 在 VSCode / JetBrains 中查看编辑器的 JS/TS 诊断告警，或在终端运行 `node --check resources/<ID>/<adapter>.js` 与 `npx tsc --noEmit`，确认没有误用废弃 V1 API、错误参数类型或非法语法。
   - **历史报错过滤避坑**：仓库内其他历史老脚本可能存在既有 TS 告警，`npx tsc --noEmit` 全仓运行时只需过滤并确认输出中**不含本次改动的 `resources/<ID>/` 路径**即可；**切勿单独传文件路径或加 `--ignoreConfig` 脱离 `tsconfig.json` 单检**（会触发 `TS5112` 或 `TS7006` 隐式 `any` 误报）。
2. **YAML Schema 校验**：
   - 仓库的 `.vscode/settings.json` 与 `.idea/jsonSchemas.xml` 已自动绑定 `scripts/schemas/root_index.schema.json` 与 `scripts/schemas/adapters.schema.json`，打开对应 YAML 确认无 Schema 报错。
3. **索引构建试跑（Dry-Run）**：
   - 若本地具备 Python（含 `pyyaml` 与 `protobuf`），在 `shiguang_warehouse` 根目录运行（加 `-B` 避免生成 `scripts/__pycache__`）：
     ```bash
     python -B scripts/build_data.py
     ```
   - 确认输出中无「未找到适配器配置」警告且构建成功；**验证完成后务必立即删除生成的 `school_index.pb`，严禁将其加入 Git 提交！**

---

## 2. 实测验证流程（可选 Pre-Alpha → Alpha → Beta）

> **Pre-Alpha（可选，AI 前置抓包与同会话快速自测）**：若开发环境中接入了 Chrome DevTools（优先官方 CLI 零重启，或已有 MCP），AI 可按 [acquisition/devtools-workflow.md](../acquisition/devtools-workflow.md) 在已登录浏览器中先实探接口并完成内存 Bridge Mock 试跑；但最终交付仍须完成下方的 Alpha 与 Beta 验证。

### Alpha 阶段：官方浏览器扩展调试
1. 安装官方浏览器测试扩展 [ShiGuangSchedule/shiguang-extension](https://github.com/ShiGuangSchedule/shiguang-extension)（Chrome 135+ / Firefox 153+）。
2. 在扩展开发者模式中加载本地 `shiguang_warehouse` 目录，在已登录的真实教务页注入运行脚本。
3. 扩展内置与主 App 完全一致的白名单提取与严格运行时校验：检查所有交互弹窗（含取消分支）、时间段、配置、组合作息与导出 JSON 是否零报错且课程内容完全准确。

### Beta 阶段：拾光 App 实机验证
1. Fork `ShiGuangSchedule/shiguang_warehouse`，**在自己的 Fork 上新建特性分支**（避免在 `main` 分支堆砌大量试错提交）。
2. **免编译索引快速测试技巧**：
   - 由于 App 只识别已编译的 `school_index.pb`，在不编译索引的情况下测试新脚本，可将脚本临时放到 `resources/GLOBAL_TOOLS/test.js`（对应内置入口「通用工具与服务 -> 适配代码测试 `GENERAL_TOOL_02`」）；
   - 如需推到自己的临时测试分支供手机拉取，**最终提交 PR 的干净分支中绝不可包含 `resources/GLOBAL_TOOLS/test.js`**（`.gitignore` 默认已忽略该文件，切勿 `git add -f`）。
3. 在拾光 App（2.x 正式版已内置开发者模式）：
   - 进入 **「更多」** 页面，**连续点击应用图标 5 次** 开启开发者功能；
   - 进入 **「我的 -> 更多 -> 更新仓库」** 选择自定义仓库/私有仓库指向你的测试分支拉取更新；
   - 实机跑完整个导入流程，核对周课表、单双周、时间槽、开学日期与冬夏令切换。

---

## 3. 提交 Pull Request 规范

### 目标仓库、单校单 PR 与评审沟通规范
- **目标仓库**：`ShiGuangSchedule/shiguang_warehouse`（绝不是主 App `shiguangschedule`）。
- **目标分支**：**`pending`**（绝不是 `main`！仓库 `.github/workflows/check-pr-source.yml` 会自动拦截一切发往 `main` 的 Fork PR）。
- **一个 PR 只提交一所学校**：如需新增或修改多所学校，必须拆分为多个独立 PR 分别提交。
- **严禁提交测试文件与假用例**：绝不向仓库提交 `tests/*.test.cjs`、`fixtures/`、测试加载器或文档草稿，也不得以 `jsdom` 编造假用例替代真实教务网页与官方插件实测；如需附验证截图或脱敏记录，请放在 PR 讨论区中。
- **人工审查与真实沟通**：仓库欢迎使用 AI 辅助开发，但**贡献者提交前必须人工逐行审核代码 diff 并用真实教务账号实测**（杜绝未实测的 AI 盲猜适配）；收到维护者评审意见时由本人阅读理解后回复，**严禁直接粘贴 AI 自动生成的模板回复与维护者对话**。

### 推荐提交信息格式
- 新增学校/入口：`feat(SCHOOL_ID): 新增 XX 大学本科教务适配`
- 修复问题：`fix(SCHOOL_ID): 修复 XX 大学开学日期解析异常`
- ID 冲突修正：`fix: 修正 XX 与 YY 的 ID 冲突`

### PR 提交前最终核对清单
- [ ] 目标仓库为 `ShiGuangSchedule/shiguang_warehouse`，目标分支为 **`pending`**，且**一个 PR 仅涉及一所学校**
- [ ] `git status` / `git diff` 仅包含本次适配所需的 `index/root_index.yaml`（仅增改目标行，未格式化无关行）、`resources/<ID>/adapters.yaml` 与 `resources/<ID>/*.js`
- [ ] **不含** `resources/GLOBAL_TOOLS/test.js`、`school_index.pb`、`tests/` 测试文件、本地 Skill 目录或任何基础设施文件改动
- [ ] 正式脚本中无 V1 API、无手包多余 IIFE、无调试钩子/自造 Bridge 降级桩/废话注释，且无真实学号/密码/Cookie 泄露
- [ ] `adapters.yaml` 的 `description` 面向学生用户编写，已通过真实教务账号实测并如实勾选 `.github/PULL_REQUEST_TEMPLATE.md` 清单
- [ ] 已保留原贡献者 Git 历史与 `maintainer` 署名（若是二次开发/修复）
