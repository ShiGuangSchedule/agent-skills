# 桥接 API（V2）与运行时约束

本模块定义适配脚本与宿主（App WebView / 官方浏览器测试扩展 `shiguang-extension`）交互的唯一合法 API 以及脚本注入执行时的硬性约束。

---

## 一、V2 桥接 API（严禁 V1，强制显式 `window.` 前缀）

| 已弃用 V1（禁止） | 当前标准 V2（必须） | 性质 |
| :--- | :--- | :--- |
| `window.AndroidBridgePromise` | `window.shiguangBridgePromise` | 异步，全部返回 `Promise`，必须配合 `await` |
| `AndroidBridge` | `window.shiguangBridge` | 同步，不阻塞 JS 流程 |

- 拾光 2.x 已迁移至 Compose Multiplatform 多平台框架，移除了平台特定前缀。
- 官方浏览器测试扩展 `shiguang-extension` **仅挂载 V2 对象**，使用 V1 会直接报错。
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

## 二、运行时注入约束与安全边界

1. **禁止使用 ES Module 语法**：脚本会被直接注入目标页面的主世界（Main World）执行，在 `shiguang-extension` 中还会被包在外层 `(function() { ... })()` 内，**严禁出现 `import` / `export` 语句**。可用 ES2020 + 标准 DOM/Web API（`fetch`、`DOMParser`、`URLSearchParams`、`AbortController` 等）。
2. **重复执行幂等与全局隔离**：用户在单次会话中可能多次点击「执行导入」。若在脚本顶层声明 `const`/`let`，部分 WebView 二次注入会报重声明错误。推荐用 IIFE `(function () { "use strict"; ... })();` 包裹主体逻辑与常量。
3. **`showPrompt` 校验函数的特殊位置约束**：
   - App WebView 通过全局作用域按名称查找校验函数；`shiguang-extension` 注入引擎会正则扫描具名 `function <name>(` 并暴露进校验池。
   - 因此若使用 `showPrompt` 的第 4 参数 `validatorJsFunction`，该校验函数**必须用标准具名 `function myValidator(input) { ... }` 声明在脚本最顶层（IIFE 外部）**，不可放在 IIFE 内，也不可写成箭头函数，并建议同步挂载 `window.myValidator = myValidator;`。
4. **流程编排、快速失败与 `notifyTaskCompletion()` 红线**：
   - 用清晰的主函数 `async function runImportFlow()` 按顺序编排交互、获取、解析与保存；任意弹窗取消即立即 `return`。
   - **仅在核心课程保存成功且整个流程顺利完成后的最后一步调用 `notifyTaskCompletion()`**；用户取消、未登录、超时、0 门课程或关键步骤报错时**严禁调用**。
   - 对主流程做顶层统一错误捕获：遇到异常直接通过 `showAlert` 或 `showToast` 给出清晰原因并在 `console.error` 打印带学校前缀的日志，**不要用层层 `try/catch` 静默吞掉结构错误**（仅对明确允许降级的可选步骤如组合作息/动态校历做局部捕错）。
5. **隐私与安全红线**：
   - 严禁将开发调试时的真实学号、姓名、密码、Cookie（如 `JSESSIONID`、`CASTGC`）、Token 或个人原始抓包留在代码或注释中。
   - 禁止向目标教务系统及学校官方认证域之外的第三方服务器传输用户数据。
