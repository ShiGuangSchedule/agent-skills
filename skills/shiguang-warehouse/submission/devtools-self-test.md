# 提交规范：AI 借助 Chrome DevTools 实时抓包与自测（Pre-Alpha）

本模块用于 AI 在开发适配脚本期间，直接连接用户浏览器完成**实时接口/DOM 探测**与**端到端脚本自测**，无需依赖自研 MCP。

> **定位边界**：本流程仅用于 AI 快速排错（**Pre-Alpha**），**不能替代**官方浏览器扩展 `shiguang-extension`（Alpha 完整白名单校验）与拾光 App（Beta 实机验证），最终交付仍须遵循 [test-and-pr.md](./test-and-pr.md)。

---

## 一、三级探测与零重启按需接入（严禁污染业务仓库）

优先复用 Google 官方 [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)（同时提供 MCP Server 与 `chrome-devtools` 命令行 CLI，并自带官方 Skill）。按以下顺序探测，**零客户端重启优先**：

1. **第一级：当前会话已挂载 Chrome DevTools MCP**
   - 检查工具列表中是否已存在 `list_pages`、`evaluate_script`、`list_network_requests` 等工具；若已存在，**直接使用**（已安装官方 `chrome-devtools` Skill 时直接遵循其用法）。
2. **第二级：无 MCP 但具备终端权限 → 使用官方 `chrome-devtools` CLI（无需重启客户端）**
   - 先运行 `chrome-devtools status` 检查 CLI 是否可用；已安装则直接使用。
   - 若未安装，**先向用户简短说明用途并征得同意**后，再执行全局安装：
     ```bash
     npm i -g chrome-devtools-mcp@latest
     npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools-cli -g
     ```
   - **强制全局安装（`-g`）**：`npx skills add` 默认是项目级安装，会在当前工作目录生成 `.agents/skills/`（或 `.claude/skills/`）及 `skills-lock.json`。**严禁不带 `-g` 在 `shiguang_warehouse` 目录内安装**，以免污染适配仓库 Git 状态。
   - **当前会话免重启兜底**：部分 AI 客户端不会在当前会话热加载刚安装的新 Skill；安装完成后若尚未自动激活，直接读取刚落盘的全局 `chrome-devtools-cli/SKILL.md`（或运行 `chrome-devtools --help`）即可在当前会话立即投入使用。
3. **第三级：无终端权限 / 用户拒绝安装 / 明确偏好 MCP**
   - 若用户明确希望配置 MCP，提供最小配置并说明只需重启一次客户端：
     ```json
     {
       "mcpServers": {
         "chrome-devtools": {
           "command": "npx",
           "args": ["-y", "chrome-devtools-mcp@latest", "--autoConnect"]
         }
       }
     }
     ```
     并可按需全局安装官方 MCP Skill：`npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools -g`。
   - 若用户不便安装或当前环境无本地 Chrome，**立即平滑降级**回人工 F12 抓包 + `shiguang-extension` 测试，不要卡死流程。

> **单一真相源**：本模块不重复抄写 Chrome DevTools 通用命令手册，通用命令与参数均以官方 `chrome-devtools-cli` / `chrome-devtools` Skill 或 `--help` 为准。

---

## 二、安全接管登录态与隐私红线

高校教务普遍需要校园网/VPN、统一身份认证（SSO）、图形验证码或二次认证：

- **方式 A（推荐，Chrome 144+）**：请用户在日常 Chrome 中开启 `chrome://inspect/#remote-debugging` 并手动登录教务系统，AI 通过 `--autoConnect` 直连当前已登录会话（旧版 Chrome 可由用户带 `--remote-debugging-port=9222` 启动，AI 通过 `--browserUrl http://127.0.0.1:9222` 连接）。
- **方式 B（独立可见窗口接力）**：以 `--headless=false` 启动浏览器并打开学校 `import_url`，**AI 暂停等待用户在窗口中自行完成登录**，待用户确认已进入教务后再继续操作。
- **绝对红线**：
  - 严禁向用户索要教务账号密码，严禁尝试识别、破解或绕过验证码/人机校验。
  - DevTools 抓到的真实响应中包含用户学号、姓名、Cookie、Token 等隐私信息，**只提取接口路径与数据结构，严禁把真实个人数据写入脚本、注释、日志示例或 PR 描述**。

---

## 三、两阶段自测实践

### 阶段 A：实时接口与 DOM 探测
1. 请用户在教务页面触发一次课表查询（或切换学期）。
2. 调用 `list_network_requests` 与 `get_network_request` 直接检查真实课表/学期/校历请求的 URL、Method、请求头、请求体与响应结构（省去用户手工复制 HAR）。
3. 编写完整适配脚本前，可先用 `evaluate_script` 在真实登录 Cookie 下直接验证核心 `fetch()` 与字段解析结果。

### 阶段 B：内存临时注入 Bridge V2 Mock 跑通全流程
普通浏览器标签页默认没有挂载 `window.shiguangBridge` / `window.shiguangBridgePromise`。为了在不改动正式脚本的前提下跑通端到端执行，AI 可在 `evaluate_script` 中**临时注入内存 Mock 桩**再执行待测脚本，执行完毕后把捕获结果返回检查：

- **Mock 桩应覆盖的最小检查点**：
  1. 挂载 `window.shiguangBridge`（`showToast`、`notifyTaskCompletion`）与 `window.shiguangBridgePromise`（`showAlert`、`showPrompt`、`showSingleSelection`、`saveImportedCourses`、`savePresetTimeSlots`、`saveCourseConfig`、`saveComboSchedule`），**刻意不挂载已弃用的 V1 `AndroidBridge`**，确保误用 V1 时立即暴露。
  2. `showAlert` 记录弹窗文案并自动返回 `true`；`showSingleSelection` 校验 `JSON.parse(itemsJsonString)` 为合法字符串数组并返回 `defaultSelectedIndex >= 0 ? defaultSelectedIndex : 0`；`showPrompt` 检查 `window[validatorFnName]` 是否可访问并试调一次确认通过返回 `false`。
  3. 模拟运行时状态机：若尚未成功调用 `savePresetTimeSlots` 就调用 `saveComboSchedule`，或 `saveComboSchedule` 成功后又再次调用 `savePresetTimeSlots`，直接 `throw Error` 拦截。
  4. 等待 `notifyTaskCompletion()` 被调用（或超时/捕获异常）后，返回 `{ completed, toasts, alerts, selections, courses, timeSlots, config, comboSchedule, errors }`。
- **试跑后 AI 必须核对**：
  - 零未捕获异常且 `completed === true`；
  - 捕获到的 `courses` 非空且字段类型严格符合 [course-and-fields.md](../parsing/course-and-fields.md)；
  - 若脚本抓到了教务系统作息（`timeSlots`），**务必把抓到的完整作息表展示给用户，提醒对照学校官方作息文件核对**（见 [time-and-config.md](../schedule/time-and-config.md)）；
  - `config` 中未在拿不到开学日期时误传 `semesterStartDate: null`。
- **绝不残留在代码中**：Mock 桩仅在临时 `evaluate_script` 调试调用中使用，**严禁写入 `resources/<ID>/*.js` 文件**。
