# 数据获取：前置 Chrome DevTools 实探与同会话自测工作流

本模块贯穿适配的**最前置侦察（打开教务 → 登录 → 抓包识别厂商）**与**编码后的同会话快速自测（Pre-Alpha）**，直接复用 Google 官方 [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)，无需自研 MCP。

> **定位边界**：如当前环境支持本地浏览器调试，**优先在动工前接入本流程**以省去用户手工找 F12 抓包；不支持或用户拒绝安装时，平滑退回人工抓包，绝不阻塞。自测环节仅作 **Pre-Alpha** 快速排错，最终交付仍须经过官方扩展（Alpha）与 App（Beta）验证（见 [submission/test-and-pr.md](../submission/test-and-pr.md)）。

---

## 一、动工前：三级探测与零重启按需接入

按以下顺序探测，**零客户端重启优先**：

1. **第一级：当前会话已挂载 Chrome DevTools MCP（含 Code Mode / 命名空间封装）**
   - 只要当前会话已提供 Chrome DevTools 能力——**无论以顶层工具名**（`list_pages`、`evaluate_script`、`list_network_requests` 等）**还是以 Code Mode / 工具代理命名空间**（如 `chrome-devtools` 命名空间配合 `execute`）**形式暴露**——均视为已命中第一级，**直接使用**（已装官方 `chrome-devtools` Skill 时遵循其用法）。
   - **禁止多余终端折腾**：命中第一级后，**严禁再通过终端（`shell`）执行 `chrome-devtools status`、尝试安装 CLI、手动启动/重启本地 Chrome 进程或用 `curl` 探测教务地址**。
2. **第二级：无 MCP 但具备终端权限 → 官方 `chrome-devtools` CLI（无需重启客户端）**
   - 仅在确认第一级不存在时，才运行 `chrome-devtools status` 检查 CLI 是否可用；已安装则直接使用。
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

## 二、阶段一（编码前）：隔离打开教务、硬停等登录与真实抓包

1. **标签页隔离与安全接管登录态**：
   - **方式 A（推荐，Chrome 144+）**：请用户在日常 Chrome 开启 `chrome://inspect/#remote-debugging` 后，AI 用 `--autoConnect` 连接（旧版 Chrome 可由用户带 `--remote-debugging-port=9222` 启动后以 `--browserUrl http://127.0.0.1:9222` 连接）。
   - **方式 B（可见调试窗口接力）**：以 `--headless=false` 启动可见浏览器窗口并打开该校 `import_url`。
   - **标签页隔离与隐私护栏**：连接用户日常浏览器时，优先**新开独立标签页**导航至目标 `import_url`，仅在目标教务/校园认证域名标签页内操作；**严禁读取、搜索或引用用户其他无关标签页的标题、URL、账号名或正文内容**（防止隐私泄露与无关上下文污染）。
   - **安全红线**：严禁索要教务密码，严禁尝试识别、破解或绕过验证码/人机校验。
2. **登录页硬停止点（`HARD STOP` — 严禁未登录狂奔）**：
   - 导航至 `import_url` 后，**最多做 1 次页面状态检查**（判断是否已是登录后教务页面，还是登录/SSO/企微扫码/验证码页）。
   - 一旦确认停在登录页：**必须立刻停止一切工具调用并结束当前回复**，清晰请用户在浏览器窗口中完成登录并**点进「个人课表」页面**（必要时切一次学期），完成后回复继续。
   - **严禁**在未登录状态下连续调用浏览器工具翻查登录页 HTML/JS、盲点按钮、探接口或跑 `shell` 强行试探。
   - **区分「侦察抓包阶段」与「正式脚本运行时」**：虽然最终写出的接口脚本允许学生“登录后停在教务首页直接一键导入”，但**本侦察阶段仍必须让用户手动点进「个人课表」页面**以触发真实课表与校历请求；**绝不可因仓库已有旧脚本或正式脚本支持首页导入而跳过进课表页抓包**（学校可能已改版路径、增加参数或变动 DOM）。
3. **抓取真实接口与响应（No Capture, No Code）**：
   - 用户回复已进入课表页后，调用 `list_network_requests` 与 `get_network_request` 读取真实课表/学期/校历接口的 URL 路径、请求参数与返回 JSON/HTML（无独立接口时才检查课表页 DOM）。
   - **先汇报脱敏观测摘要再动笔**：拿到抓包后先列出本次实测确认的请求路径、参数、关键字段/表格结构与识别结论；**未拿到本次真实抓包（或用户脱敏抓包）前，严禁仅凭旧脚本或厂商指纹猜测编写解析代码**。
4. **对照指纹秒认教务厂商并查阅参考案例**：
   - 将抓到的**真实 URL 路径、请求参数与响应/DOM 字段**对照 [parsing/systems-catalog.md](../parsing/systems-catalog.md) 判断所属教务系统；
   - 命中后直接阅读 `shiguang_warehouse/resources/<参考目录>/` 复用成熟架构，**但只保留本校真实抓包中验证存在的路径、参数与字段**，不照搬参考案例里的冗余回退链，**且不复用参考案例的作息接口或硬编码作息**（作息必须按 [schedule/time-and-config.md](../schedule/time-and-config.md) 与用户对照学校官方文件核对）。
5. **隐私脱敏与零落盘残留红线**：
   - 抓包响应含用户真实学号、姓名、Cookie、Token 等个人数据，仅用于提取结构与调试，**严禁写入脚本、注释或 PR 描述**。
   - 尽量直接在内存或浏览器 `evaluate_script` 中完成结构提取与自测，避免将原始抓包落盘为临时文件；如确需写入系统临时目录辅助分析，**调试完成后必须立即删除所有含抓包/课表数据的临时文件**。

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
- **保持轻量、绝不残留 Mock 与临时文件**：Pre-Alpha 仅作快速排错，优先在单次 `evaluate_script` 内直接跑通主流程及 1~2 个核心分支（如取消、空课表）即可，**无需编写大量临时生成器批量构造变体测试脚本或反复刷新页面**（全量交互回归留给官方扩展 Alpha 阶段）；Mock 桩**严禁写入 `resources/<ID>/*.js`**，调试中产生的临时脚本亦须在自测完成后立即删除。
