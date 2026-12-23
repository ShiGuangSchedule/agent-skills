# 作息规范：基础时间段（`timeSlots`）与课表配置（`config`）

本模块定义基础时间段（`savePresetTimeSlots`）、作息真实性核对原则以及课表全局配置（`saveCourseConfig`）的完整规范。

---

## 一、基础时间段（`timeSlots`）数据结构与强校验

传给 `window.shiguangBridgePromise.savePresetTimeSlots(JSON.stringify(timeSlots))`：

```json
[
  { "number": 1, "startTime": "08:00", "endTime": "08:45" },
  { "number": 2, "startTime": "08:55", "endTime": "09:40" }
]
```

| 字段名 | JS 类型 | 必填性 | 说明 |
| :--- | :--- | :--- | :--- |
| `number` | `number` | **必填** | 节次编号（正整数） |
| `startTime` | `string` | **必填** | 开始时间，严格 `"HH:mm"` |
| `endTime` | `string` | **必填** | 结束时间，严格 `"HH:mm"` |
| ~~`alias`~~ | — | **勿传** | 应用内部字段，教务导入无效并会被丢弃 |

### 运行时强制校验规则（按 `number` 升序逐项检查，违背即抛错）
1. **连续编号**：`number` 必须从 `1` 开始严格连续递增（`1, 2, 3, ..., N`），不允许空洞或重复。
2. **格式严格**：`startTime` 与 `endTime` 均须匹配 `/^(0[0-9]|1[0-9]|2[0-3]):[0-5][0-9]$/`（小时必须两位补零，如 `"08:00"` 而非 `"8:00"`）。
3. **起止有序**：每节必须满足 `startTime < endTime`。
4. **互不重叠**：下一节的 `startTime` 不得早于上一节的 `endTime`（`slot[i].startTime >= slot[i-1].endTime`）。

---

## 二、作息来源核心原则：不盲信教务系统，以学校官方文件为准

**核心现实**：大量高校教务系统里存储的作息时间**可信度偏低**，甚至并非当前真实作息，典型失效场景包括：
- **冬夏令时切换**：学校常通过教务处/学校官网单独发通知调整冬夏令时间，而教务系统内配置长期未更新（完全失效）；
- **多校区差异与错峰上下课**：按校区、教学楼或年级执行错峰作息的高校，教务系统往往只维护了一套主校区默认作息，真实作息必须对照学校官方作息文件。

### 强制执行实践
1. **先展示核对，再定稿**：适配过程中若从教务接口抓到了作息时间，AI **必须先把抓到的完整作息表清晰展示给用户（适配者）核对**，并主动提醒对照学校官网/教务处最新作息文件，确认是否存在冬夏令、多校区差异或错峰上下课。
2. **以学校官方文件 / 用户核实结果为准**：
   - 最终写入脚本的作息应以**学校官方文件或用户确认后的真实作息**为准，**不要为了追求“动态获取”而盲目信任教务接口里的默认假时间**；
   - 仅当明确核实该校教务接口返回的作息长期真实准确时，才直接采用动态接口；
   - 严禁在未经核实的情况下凭空编造学校作息表。
3. **多校区 / 错峰 / 令时处理方式**：
   - **多校区或错峰作息**：能从学生/教学楼数据明确区分时按规则匹配，否则通过 `window.shiguangBridgePromise.showSingleSelection` 让用户选择对应校区或作息方案；
   - **冬夏令切换**：按学校官方生效日期使用组合作息方案（见 [combo-schedule.md](./combo-schedule.md)）。
4. **无法完全核实时的显式提示**：如由非本校开发者远程适配，或存在未能穷举的局部错峰教学楼，必须在导入确认弹窗或 `adapters.yaml` 的 `description` 中向最终用户展示/提示核对作息时间。
5. **保存容错边界**：不含组合作息时，`savePresetTimeSlots` 失败可局部捕获提示而不阻断课程保存；若包含组合作息，则 `savePresetTimeSlots` 失败时必须跳过 `saveComboSchedule`。

---

## 三、课表全局配置（`config`）

传给 `window.shiguangBridgePromise.saveCourseConfig(JSON.stringify(config))`。整个调用可选，对象内只需传入想修改的字段：

| 字段名 | JS 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `semesterStartDate` | `string \| null` | `null` | 学期第一周开始日期，格式 `"YYYY-MM-DD"` |
| `semesterTotalWeeks` | `number` | `20` | 本学期总周数（正整数） |
| `defaultClassDuration` | `number` | `45` | 默认单节课时长（分钟） |
| `defaultBreakDuration` | `number` | `10` | 默认课间休息时长（分钟） |
| `firstDayOfWeek` | `number` | `1` | 每周第一天：`1`=周一，`7`=周日 |

### 关键语义与实践
1. **`semesterStartDate` 省略与传 `null` 语义截然不同（高频坑）**：
   - **省略该键**：沿用用户当前课表已有的开学日期；
   - **显式传 `null`**：**清空**用户当前课表的开学日期！
   - 只有在拿到真实合法的 `"YYYY-MM-DD"` 时才写入 `semesterStartDate`；拿不到时直接**省略该键**，并提醒用户按校历核对第一周。
2. **`semesterTotalWeeks` 动态校准**：若课程最大周次超过 20（或校历周数超过 20），同步调高 `semesterTotalWeeks`，避免后几周课程不可见。
3. **`firstDayOfWeek` 与时长**：`firstDayOfWeek` 仅允许 `1` 或 `7`（仅当教务明确以周日起始时传 `7`）；默认课时/课间时长应与本校核实后的作息一致。
