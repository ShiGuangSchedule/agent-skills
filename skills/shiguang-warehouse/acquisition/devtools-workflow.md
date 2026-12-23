# 数据获取：前置 Chrome DevTools 实探与同会话自测工作流

本模块贯穿适配的**最前置侦察（打开教务 → 登录 → 抓包识别厂商）**与**编码后的同会话快速自测（Pre-Alpha）**，直接复用 Google 官方 [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)，无需自研 MCP。

> **定位边界**：如当前环境支持本地浏览器调试，**优先在动工前接入本流程**以省去用户手工找 F12 抓包；不支持或用户拒绝安装时，平滑退回人工抓包，绝不阻塞。自测环节仅作 **Pre-Alpha** 快速排错，最终交付仍须经过官方扩展（Alpha）与 App（Beta）验证（见 [submission/test-and-pr.md](../submission/test-and-pr.md)）。

---

## 一、动工前：三级探测与零重启按需接入

按以下顺序探测，**零客户端重启优先**：

1. **第一级：当前会话已挂载 Chrome DevTools MCP**
   - 若工具列表已存在 `list_pages`、`evaluate_script`、`list_network_requests` 等工具，**直接使用**（已装官方 `chrome-devtools` Skill 时遵循其用法）。
2. **第二级：无 MCP 但具备终端权限 → 官方 `chrome-devtools` CLI（无需重启客户端）**
   - 运行 `chrome-devtools status` 检查 CLI 是否可用；已安装则直接使用。
   - 未安装时，**先向用户简短说明用途并征得同意**后，执行全局安装：
     ```bash
     npm i -g chrome-devtools-mcp@latest
     npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools-cli -g
     ```
   - **强制全局安装（`-g`）**：`npx skills add` 默认为项目级安装，会在当前目录写入 `.agents/skills/`（或 `.claude/skills/`）及 `skills-lock.json`。**严禁不带 `-g` 在 `shiguang_warehouse` 目录内执行**，防止污染适配仓库 Git 状态。
   - **免重启即时生效**：若当前客户端未热加载刚装好的官方 Skill，直接读取落盘的全局 `chrome-devtools-cli/SKILL.md`（或运行 `chrome-devtools --help`）即可在当前会话立即投入使用。
3. **第三级：无终端权限 / 用户拒绝 / 明确偏好 MCP**
   - 若用户明确要配 MCP，提供最小配置并说明重启一次客户端即可：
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
     可按需全局安装官方 MCP Skill：`npx skills add ChromeDevTools/chrome-devtools-mcp --skill chrome-devtools -g`。
   - 若用户不便安装或无本地浏览器，**立即平滑降级**为请用户手工提供 F12 Network 抓包或页面 HTML。

> **单一真相源**：不在此重复维护 Chrome DevTools 通用命令手册，命令与参数细节以官方 `chrome-devtools-cli` / `chrome-devtools` Skill 或 `--help` 为准。

---

## 二、阶段一（编码前）：打开教务、安全登录与指纹秒认厂商

1. **安全接管登录态**：
   - **方式 A（推荐，Chrome 144+）**：请用户在日常 Chrome 开启 `chrome://inspect/#remote-debugging` 并手动登录教务，AI 用 `--autoConnect` 直连当前会话（旧版 Chrome 可由用户带 `--remote-debugging-port=9222` 启动后以 `--browserUrl http://127.0.0.1:9222` 连接）。
   - **方式 B（可见调试窗口接力）**：以 `--headless=false` 启动浏览器并打开该校 `import_url`，**AI 暂停等待用户在窗口内自行完成校园网/VPN/SSO/验证码/2FA 登录，并点击进入个人课表页**。
   - **安全红线**：严禁索要教务密码，严禁尝试识别、破解或绕过验证码/人机校验。
2. **抓取真实接口与响应**：
   - 用户进入课表页（或切换一次学期点击查询）后，AI 调用 `list_pages`、`list_network_requests` 与 `get_network_request` 直接拿到真实课表/学期接口的 URL 路径、请求参数与返回 JSON/HTML（无独立接口时用 `take_snapshot` / `evaluate_script` 检查页面 DOM）。
3. **对照指纹秒认教务厂商并查阅参考案例**：
   - 将抓到的**真实 URL 路径、请求参数与响应/DOM 字段**对照 [parsing/systems-catalog.md](../parsing/systems-catalog.md) 判断所属教务系统；
   - 命中后直接阅读 `shiguang_warehouse/resources/<参考目录>/` 复用成熟架构，**但只保留本校真实抓包中验证存在的路径、参数与字段**，不照搬参考案例里的冗余回退链，**且不复用参考案例的作息接口或硬编码作息**（作息必须按 [schedule/time-and-config.md](../schedule/time-and-config.md) 与用户对照学校官方文件核对）。
4. **隐私脱敏红线**：
   - 抓包响应含用户真实学号、姓名、Cookie、Token 等个人数据，仅用于提取结构与调试，**严禁写入脚本、注释或 PR 描述**。

---

## 三、阶段二（编码后）：同会话内存 Bridge V2 Mock 自测（Pre-Alpha）

写完适配脚本后，趁浏览器仍保持登录态，在同一页面通过 `evaluate_script` **临时注入内存 V2 Bridge Mock** 直接试跑整份脚本（普通页面没有 `shiguangBridge` 对象）：

- **Mock 桩最小检查点**：
  1. 只挂载 V2 `window.shiguangBridge` 与 `window.shiguangBridgePromise`，**刻意不挂已弃用的 V1 `AndroidBridge`**，确保误用 V1 时立刻报错。
  2. `showAlert` 记录文案并返回 `true`；`showSingleSelection` 校验 `JSON.parse(itemsJsonString)` 为合法字符串数组并返回 `defaultSelectedIndex >= 0 ? defaultSelectedIndex : 0`；`showPrompt` 校验 `typeof window[validatorFnName] === "function"` 并试调确认通过返回 `false`。
  3. 模拟严格顺序状态机：未先成功 `savePresetTimeSlots` 就调 `saveComboSchedule`，或 `saveComboSchedule` 成功后又调 `savePresetTimeSlots` 时直接 `throw Error`。
  4. 等待 `notifyTaskCompletion()` 触发（或超时/捕错）后，返回 `{ completed, toasts, alerts, selections, courses, timeSlots, config, comboSchedule, errors }`。
- **试跑后 AI 必须核对**：
  - 零未捕获异常且 `completed === true`；
  - 捕获到的 `courses` 非空且字段类型严格符合 [parsing/course-and-fields.md](../parsing/course-and-fields.md)；
  - `timeSlots` 与用户核实过的学校官方作息表一致，`config` 未在拿不到开学日期时误传 `semesterStartDate: null`。
- **绝不残留 Mock 代码**：Mock 桩只用于临时 `evaluate_script` 调试，**严禁写入 `resources/<ID>/*.js`**。
