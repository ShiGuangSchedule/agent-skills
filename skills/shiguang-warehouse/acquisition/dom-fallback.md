# 数据获取：无接口时的 DOM / HTML 获取实践

仅当目标教务系统**确实没有可用数据接口**，或课表数据只能从 HTML 页面/DOM 中提取时，才选用本模块。

> **单校单一路径原则**：面向具体高校的适配（`BACHELOR_AND_ASSOCIATE` / `POSTGRADUATE`），**严禁把 DOM 爬取写成“接口请求失败后的第二套兜底路线”**——能走接口就只写接口（见 [fetch-and-entry.md](./fetch-and-entry.md)），确实无接口才只写本路线。仅面向多校多版本的**通用适配**（`category: "GENERAL_TOOL"`）允许按不同页面视图或版本并存多套 DOM 解析器。

## 1. 优先 `fetch` + `DOMParser`，其次才读当前 `document`

- 如果存在可请求的课表页面 URL（含表单提交切换学期，如 ASP.NET `FormData` + `__VIEWSTATE`），优先 `fetch()` 拉回 HTML 字符串后用 `new DOMParser().parseFromString(html, "text/html")` 离线解析，依然可以弹窗选学期而无需用户手动切页面。
- 仅在强依赖前端 JS 动态渲染且无法复现请求时，才直接读取当前页面的 `document`（或同源 `iframe.contentDocument`）。

## 2. 页面状态前置校验

直接解析 `document` 时，必须先校验页面是否处于可解析状态，避免用户在登录页或空页面误触：

1. **校验目标容器存在**：按本校真实表格/容器选择器（如 `#kbgrid_table_0`、`#kbtable`、`#timetable`）查找；缺失时弹出清晰的分步操作指引（登录 → 进入课表页 → 选择学期查询 → 待课表显示后再导入）并立即 `return`。
2. **视图判定**：单校脚本只写该校实际展示的视图解析逻辑；若该校页面真实支持双视图切换，或编写 `GENERAL_TOOL` 通用适配（如正方 `#shcPDF` 的 `dataset.type`），先判定当前视图再进入对应解析分支。
3. **同源 `iframe` 嵌套**：若该校课表确实嵌套在同源 `iframe` 内，遍历 `document.querySelectorAll("iframe")` 读取 `contentDocument`（跨域 `iframe` 在 `try/catch` 中跳过）。

## 3. DOM 文本提取避坑

- **按 `<br>` 或块级节点切分**：单元格内课程名、周次、地点、教师常由 `<br>` 或独立标签分隔，直接拼 `textContent` 容易粘连文本，按节点或 `<br>` 拆行后再清洗。
- **表头列定位**：解析列表型表格时，先读表头行按本校真实列名确定列索引，避免写死魔数下标。
- **未排课/异常行显式反馈**：遇到本校真实存在的“未排课 / 待定 / 时段不完整”行时记入 `skipped` 列表并在确认弹窗中提示用户；若整张表结构剧变导致无法识别表头或课程，应直接报错而非静默输出空表。
