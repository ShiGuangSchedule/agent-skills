# 数据获取：接口优先、WebView 绕过与多入口实践

本模块定义教务数据获取的首选方案（`fetch` 接口直连）、WebView 显示异常的纯脚本绕过以及校园网/WebVPN/SSO 多入口适配实践。

---

## 一、核心工程原则：单校单一最优路线 + 简洁快速失败

1. **单校只选一条最优路线（仅 `GENERAL_TOOL` 例外）**：
   - 面向具体高校的适配（`BACHELOR_AND_ASSOCIATE` / `POSTGRADUATE`），确定该校最稳定的一条获取路线并专注写好它即可。
   - **禁止在单校脚本里堆砌多路线兜底**（例如“先调接口，失败后再退回爬 HTML DOM”或同时探测多套猜测的 URL），这只会产生难以维护的死代码。
   - 仅当编写面向多校多版本的**通用适配**（`category: "GENERAL_TOOL"`）时，才允许按常见版本/视图差异提供多路线。
2. **严禁盲猜接口**：
   - 同厂商教务在不同高校的上下文路径（`/jwglxt`、`/jsxsd`、`/eams`）、参数名与隐藏字段（`gnmkdm`、`__VIEWSTATE`、`bizTypeId`）各有差异，必须严格基于用户提供的 DevTools Network 真实抓包编写；缺少样本时先指导用户抓包。
3. **快速失败（Fail Fast）**：
   - 保留必要的网络与登录态守卫；一旦核心接口返回异常结构或变更，应直接明确报错并中断，便于用户反馈 Issue，不要静默吞错。

---

## 二、接口优先策略（Fetch API）

只要教务系统提供课表后端接口（返回 JSON 或干净 HTML 片段），优先用 `fetch()` 直接请求，不依赖用户手工点进深层“个人课表”菜单，也不受前端样式改版影响。

### 健壮请求封装要点
1. **携带登录态**：显式设置 `credentials: "include"`（同域可配合 `mode: "same-origin"`），确保携带完整 Session Cookie。
2. **超时保护**：使用 `AbortController` + `setTimeout`（建议 15~20 秒），在 `finally` 中 `clearTimeout`；捕获 `AbortError` 并提示用户检查校园网或 VPN。
3. **识别登录态失效**：
   - 检查 `res.status === 401 || res.status === 403`；
   - **HTTP 200 登录页重定向陷阱**：许多教务未登录时会 302 重定向到登录页并返回 HTTP 200 的 HTML。务必检查 `res.url` 是否落入登录路由（如 `/login`、`/sso`、`/authserver`），并先 `const text = await res.text()` 再 `JSON.parse(text)`，解析失败时记录前 200 字符日志并提示“登录已失效，请重新登录”。
4. **动态获取学年学期**：优先从接口或查询页 `<select>`（用 `DOMParser` 解析）动态提取学年/学期选项与默认项交给 `showSingleSelection`，避免写死某一年份导致下学年失效。
5. **独立请求并行**：课表接口与已核实可用的校历/开学日期等独立接口可用 `Promise.all` 并行拉取；附属可选接口内部独立捕获异常，失败不阻断主课表拉取。

---

## 三、WebView 页面显示异常的纯脚本绕过实践

### 根因（绝不向主 App 提 PR）
Android System WebView 会在所有请求头中自动附带 `X-Requested-With: <应用包名>`（Google 已取消移除计划，旧白名单 API 已弃用）。部分教务系统（最典型为**树维教务**）检测到该标头后会出现白屏、错位或空白页面。**主应用 `shiguangschedule` 不处理此类单校页面兼容，严禁为此向主 App 提 PR。**

### 纯脚本绕过做法
- 页面虽显示异常，但用户登录后的 **Session Cookie 通常是完整的**。
- 放弃读取当前页面 DOM，直接用 `fetch(apiUrl, { credentials: "include" })` 调课表接口（JSON 或 HTML 片段）。
- 前置校验仅判断 `window.location.hostname` 是否已进入教务域，不要依赖可能未渲染出的页面按钮或表格。
- 在 `adapters.yaml` 的 `description` 与初始 `showAlert` 中明确告知用户：“登录后如页面显示异常/空白可无视，直接点击「执行导入」即可”。
- 仓库参考目录（`shiguang_warehouse/resources/`）：`NEUQ`、`YANGTZEU`、`TJAU`。

---

## 四、校园网 / WebVPN / 零信任与 SSO 多入口实践

1. **多入口共享同一脚本**：校内直连、WebVPN、SSO 入口共用相同后端逻辑时，在 `resources/<ID>/adapters.yaml` 中配多个条目（不同 `adapter_id` / `adapter_name` / `import_url`），`asset_js_path` 指向**同一个 `.js` 文件**。
2. **动态推导基地址（避免硬编码域名导致 WebVPN 跨域）**：
   - 首选**相对路径**（如 `fetch("/student/...")`）；
   - WebVPN 把目标域嵌入路径前缀时，结合 `window.location.origin` 与 `window.location.pathname` 动态提取前缀；
   - 域名不同但路径一致时，按 `window.location.hostname` 映射到对应基地址（参考 `JSEI/jsei_01.js`）。
3. **SSO 深链与落点校验**：
   - 支持 `?service=<教务URL>` 或 `/sso.jsp` 直达教务时，优先设为 `import_url`；
   - 信息门户与教务异域时，先校验 `window.location.hostname` 是否在允许的教务域名白名单内，未进入教务域则弹窗指引用户先从门户进入教务首页后再点导入；
   - 需要校园 VPN（如 aTrust）或“电脑模式”的入口，务必在 `description` 与初始弹窗中写清前提。
