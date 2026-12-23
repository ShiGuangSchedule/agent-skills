# 提交规范：官方工具校验、两阶段测试与 PR 流程

本模块坚持**直接复用官方仓库与测试扩展的既有工具链**完成校验与实测，不依赖外部手搓脚本。

---

## 1. 本地静态检查（全部复用 `shiguang_warehouse` 自带设施）

在向仓库提交代码前，直接利用 `shiguang_warehouse` 仓库已有配置做 3 项本地体检：

1. **JS 语法与 Bridge V2 类型检查**：
   - 仓库根目录已配置 `tsconfig.json`（`checkJs: true`, `target: "ES2020"`, `lib: ["ES2020", "DOM"]`）并引入了 `scripts/types/shiguang-bridge.d.ts`。
   - 在 VSCode / JetBrains 中直接查看编辑器的 JS/TS 诊断告警，或在终端执行 TypeScript 检查（如 `npx tsc --noEmit`），确认没有误用废弃 V1 API、错误参数类型或非法语法。
2. **YAML Schema 校验**：
   - 仓库的 `.vscode/settings.json` 与 `.idea/jsonSchemas.xml` 已自动绑定 `scripts/schemas/root_index.schema.json` 与 `scripts/schemas/adapters.schema.json`，打开对应 YAML 确认无 Schema 报错。
3. **索引构建试跑（Dry-Run）**：
   - 若本地具备 Python（含 `pyyaml` 与 `protobuf`），在 `shiguang_warehouse` 根目录运行：
     ```bash
     python scripts/build_data.py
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

### 目标仓库与目标分支
- **目标仓库**：`ShiGuangSchedule/shiguang_warehouse`（绝不是主 App `shiguangschedule`）。
- **目标分支**：**`pending`**（绝不是 `main`！仓库 `.github/workflows/check-pr-source.yml` 会自动拦截一切发往 `main` 的 Fork PR）。

### 推荐提交信息格式
- 新增学校/入口：`feat(SCHOOL_ID): 新增 XX 大学本科教务适配`
- 修复问题：`fix(SCHOOL_ID): 修复 XX 大学开学日期解析异常`
- ID 冲突修正：`fix: 修正 XX 与 YY 的 ID 冲突`

### PR 提交前最终核对清单
- [ ] 目标仓库为 `ShiGuangSchedule/shiguang_warehouse`，目标分支为 **`pending`**
- [ ] `git status` / `git diff` 仅包含本次适配所需的 `index/root_index.yaml`（如有新增）、`resources/<ID>/adapters.yaml` 与 `resources/<ID>/*.js`
- [ ] **不含** `resources/GLOBAL_TOOLS/test.js`、`school_index.pb`、本地 Skill 目录或任何基础设施文件改动
- [ ] 已如实勾选 `.github/PULL_REQUEST_TEMPLATE.md` 确认清单，且代码中无真实学号/密码/Cookie 泄露
- [ ] 已保留原贡献者 Git 历史与 `maintainer` 署名（若是二次开发/修复）
