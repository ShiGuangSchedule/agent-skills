# 桥接 API（V2）与运行时约束

本模块定义适配脚本与宿主（App WebView / 官方浏览器测试扩展 `shiguang-extension`）交互的唯一合法 API 以及脚本运行时与代码整洁度约束。

---

## 一、V2 桥接 API（严禁 V1，强制显式 `window.` 前缀）

| 已弃用 V1（禁止） | 当前标准 V2（必须） | 性质 |
| :--- | :--- | :--- |
| `window.AndroidBridgePromise` | `window.shiguangBridgePromise` | 异步，全部返回 `Promise`，必须配合 `await` |
| `AndroidBridge` | `window.shiguangBridge` | 同步，不阻塞 JS 流程 |

- 拾光 2.x 已迁移至 Compose Multiplatform 多平台框架，移除了平台特定前缀。
- 官方浏览器测试扩展 `shiguang-extension` **仅挂载 V2 对象**，使用 V1 会直接报错；**仓库不接受任何 V1 兼容代码或参数**。
- 始终显式携带 `window.` 前缀以确保在各类 WebView 与扩展注入环境中均可稳定访问。

### 1. 异步交互与保存 API（`window.shiguangBridgePromise`）

所有接收集合/对象的参数均须传入 **`JSON.stringify(...)` 后的 JSON 字符串**。

- **`showAlert(title, content, confirmText): Promise<boolean>`**
  显示公告/确认弹窗；确认返回 `true`，取消/关闭返回 `false`（取消时应立即提示并 `return`）。
- **`showPrompt(title, tip, defaultText, validatorJsFunction?): Promise<string | null>`**
  显示输入框弹窗；取消返回 `null`。`validatorJsFunction` 传入校验函数的**函数名字符串**（非函数引用）。校验函数接收单个参数 `input`，**通过必须返回 `false`**，**失败返回非空错误提示字符串**（切勿通过时返回 `true`）。
- **`showSingleSelection(title, itemsJsonString, defaultSelectedIndex?): Promise<number | null>`**
  显示单选列表弹窗；`itemsJsonString` 必须是字符串数组序列化后的 JSON；`defaultSelectedIndex` 为 0 基索引，`-1` 表示不默认选中；取消返回 `null`。使用前校验 `Number.isInteger(idx) && idx >= 0 && idx < list.length`。
- **数据保存方法**（同一会话重复调用会直接覆盖前值；失败均 reject `Error`）：

| 方法 | 入参（JSON 字符串） | 契约归属模块 |
| :--- | :--- | :--- |
| `saveImportedCourses(json)` | 课程数组 | [parsing/course-and-fields.md](../parsing/course-and-fields.md) |
| `savePresetTimeSlots(json)` | 基础时间段数组 | [schedule/time-and-config.md](../schedule/time-and-config.md) |
| `saveCourseConfig(json)` | 课表配置对象 | [schedule/time-and-config.md](../schedule/time-and-config.md) |
| `saveComboSchedule(json)` | 组合作息方案对象 | [schedule/combo-schedule.md](../schedule/combo-schedule.md) |

> `saveComboSchedule` 与 `savePresetTimeSlots` 存在严格的先后顺序状态机拦截，详见 [schedule/combo-schedule.md](../schedule/combo-schedule.md)。

### 2. 同步辅助 API（`window.shiguangBridge`）

- **`window.shiguangBridge.showToast(message: string): void`**：底部短暂展示进度或反馈文本。
- **`window.shiguangBridge.notifyTaskCompletion(): void`**：生命周期结束信号，通知宿主本次导入已**完全成功**并执行收尾（关闭 WebView 或触发导出）。

### 3. 类型声明对齐

`shiguang_warehouse` 仓库已内置 `scripts/types/shiguang-bridge.d.ts` 与 `tsconfig.json`（`checkJs: true`, `target: "ES2020"`, `lib: ["ES2020", "DOM"]`），开发时直接依托仓库配置检查类型，无需手写类型声明。

---

## 二、运行时注入约束、原生 UI 红线与代码整洁度

1. **所有交互 UI 只能由原生层提供，严禁自建 DOM UI 组件**：
   - 提示、确认、文本输入、单选列表等一切用户交互 UI **必须且只能调用原生 V2 Bridge API**（`showAlert`、`showPrompt`、`showSingleSelection`、`showToast`）。
   - **严禁**操作页面 DOM 自行创建或注入任何 UI 组件（包括但不限于自绘弹窗/模态框、遮罩层、自定义下拉/多选表单、悬浮按钮、自定义进度条/Toast 或注入 `<style>` 样式），亦**严禁**调用浏览器原生 `window.alert` / `confirm` / `prompt` 替代原生桥接组件。
   - 若交互流程较复杂，应拆解为多步原生 Bridge 调用组合完成，不得在适配脚本中自研前端 UI。
2. **无需手动套 IIFE**：无论是拾光主软件还是官方浏览器测试插件，运行时外层都已经为适配脚本包裹了一层 IIFE。直接编写顶层函数并以具名异步主函数（如 `async function runImportFlow()` + 末尾 `runImportFlow();`）作为入口即可，无需多此一举再包一层 `(function(){ ... })()`。
3. **禁止使用 ES Module 语法**：脚本会被注入页面主世界函数体执行，**严禁出现 `import` / `export` 或 `module.exports` 语句**。可用 ES2020 + 标准 DOM/Web API。
4. **`showPrompt` 校验函数声明要求**：若使用 `showPrompt` 第 4 参数 `validatorJsFunction`，必须使用顶层具名函数声明 `function myValidator(input) { ... }`（不可写成箭头函数），以便 WebView 与 `shiguang-extension` 都能按函数名查找到。
5. **严禁在正式脚本中塞入调试/测试代码与自造 Bridge 桩**：
   - **禁止**手写“无 `shiguangBridge` 时打印到 `console` 的降级/Mock 桩”（官方已提供浏览器插件作为运行环境，勿重复造轮子）；
   - **禁止**在正式脚本中残留 `window.__xxxDebug`、`diagnose()`、大量过程日志 `log()` 包装、`module.exports` 测试导出块；
   - **禁止**AI 风格噪音注释：不写大段装饰分节线（`/* ==== 1. 常量 ==== */`）、不写复述函数名的废话 JSDoc、不照抄他校脚本的 `// 非该大学开发者适配` 注释（按实际身份如实署名）；注释只写“看代码猜不到的业务原因”。
6. **流程编排、快速失败与 `notifyTaskCompletion()` 红线**：
   - 任意交互弹窗取消即立即 `return`。
   - **仅在核心课程保存成功且整个流程顺利完成后的最后一步调用 `notifyTaskCompletion()`**；用户取消、未登录、超时、0 门课程或关键步骤报错时**严禁调用**。
   - 顶层统一捕错并通过 `showAlert` / `showToast` 给出清晰提示，不要用层层 `try/catch` 吞掉结构错误。
7. **隐私与安全红线**：
   - 严禁将调试时的真实学号、姓名、密码、Cookie（如 `JSESSIONID`、`CASTGC`）、Token 或个人原始抓包留在代码或注释中。
   - 禁止向目标教务系统及学校官方认证域之外的第三方服务器传输用户数据。
