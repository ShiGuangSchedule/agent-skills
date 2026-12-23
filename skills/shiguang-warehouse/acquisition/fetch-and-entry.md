# 数据获取：接口优先、WebView 绕过与多入口实践

本模块定义教务数据获取的首选方案（`fetch` 接口直连）、WebView 显示异常的纯脚本绕过以及校园网/WebVPN/SSO 多入口适配实践。

---

## 一、核心工程原则：路线纯粹 + 简洁快速失败

1. **单校只选一条最优路线，严禁混用“网络请求”与“当前页面 DOM”路线（仅 `GENERAL_TOOL` 例外）**：
   - 面向具体高校的适配（`BACHELOR_AND_ASSOCIATE` / `POSTGRADUATE`），**只要采用了网络请求方案，就严禁在脚本里掺杂任何依赖当前页面源码（`document`）的逻辑**（例如读取当前页面课表、从当前页面 DOM 抓下拉框、要求用户先手动点进“个人课表”页面再点导入）。
   - 网络请求方案的核心体验是：**用户登录进入同源教务首页即可直接一键导入**，通过原生桥接组件（`showSingleSelection` 等）交互选学期，避免用户在手机窄屏上翻找桌面端课表页面。
   - 同样**禁止**写“先调接口失败后再退回爬 DOM”的双路线兜底，也不要同时探测多套猜测 URL。仅面向多校多版本的**通用适配**（`category: "GENERAL_TOOL"`）允许兼容多视图或不同版本。
2. **严禁盲猜接口、严禁按日期推算学年学期**：
   - 必须严格基于真实抓包编写请求 URL、Method、Content-Type 与参数；
   - **不要写 `getDefaultAcademicYear()` 按当前月份猜测学年/学期**！直接用 `fetch()` 请求教务系统的学期列表接口或课表查询页 HTML（用 `DOMParser` 提取 `<option>`），将教务返回的真实选项列表交给 `showSingleSelection`。
3. **快速失败（Fail Fast）**：
   - 保留必要的网络超时与登录态守卫；一旦核心接口结构异常或缺失，直接明确报错并中断，不要静默吞错。

---

## 二、接口优先策略（Fetch API）与 WebView 跨域边界

### 健壮请求封装要点
1. **携带登录态**：显式设置 `credentials: "include"`（同域可配合 `mode: "same-origin"`），确保携带完整 Session Cookie。
2. **超时保护**：使用 `AbortController` + `setTimeout`（建议 15~20 秒），在 `finally` 中 `clearTimeout`；捕获 `AbortError` 并提示用户检查校园网或 VPN。
3. **识别登录态失效**：
   - 检查 `res.status === 401 || res.status === 403`；
   - **HTTP 200 登录页重定向陷阱**：许多教务未登录时会 302 重定向到登录页并返回 HTTP 200 的 HTML。务必检查 `res.url` 是否落入登录路由（如 `/login`、`/sso`、`/authserver`），并先 `const text = await res.text()` 再 `JSON.parse(text)`，解析失败时明确提示“登录已失效，请重新登录（如有 MFA/扫码认证请人工完成后重试）”。
4. **独立请求并行**：课表接口与已核实可用的校历/开学日期等独立接口可用 `Promise.all` 并行拉取；附属可选接口内部独立捕获异常（登录失效继续抛），不阻断主课表拉取。
5. **Android WebView 跨域限制**：Android WebView 对跨域（CORS）限制极严且无稳定绕过手段。**脚本只能请求与当前教务页同源的接口**（例如校历在信息门户域、课表在教务域时，不能在教务页跨域拉门户校历，应寻找教务同域内的校历接口）。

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
3. **SSO 直达深链与落点校验**：
   - **优先把直达教务的 CAS / SSO 登录链接设为 `import_url`**（例如在门户点“师生登录”后自动跳转的 `https://cas.xxx.edu.cn/.../login?service=...` 或 `/sso.jsp`），避免用户每次多点一步中转门户；
   - 若信息门户与教务异域且无法 SSO 直达，先校验 `window.location.hostname` 是否在允许的教务域名白名单内，未进入教务域则弹窗指引用户先从门户进入教务首页后再点导入；
   - 需要校园 VPN（如 aTrust）或“电脑模式”的入口，务必在 `description` 与初始弹窗中写清前提。
