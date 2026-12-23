# 作息规范：组合作息方案（`comboSchedule`）

当同一所学校在不同日期区间执行不同作息（最典型场景：**夏季作息 / 冬季作息**切换）时，使用 `window.shiguangBridgePromise.saveComboSchedule(JSON.stringify(comboSchedule))`。

> **来源核对提醒**：现实中高校冬夏令切换通常由学校/教务处单独发布通知文件，教务系统后台往往不会同步更新。组合作息的**切换日期与各节时间必须以学校官方最新作息通知/用户核实结果为准**，切勿盲信教务系统里的默认时间（详见 [time-and-config.md](./time-and-config.md)）。

## 1. 数据结构契约

```json
{
  "name": "2026 学年作息方案",
  "publicSchedules": [
    {
      "name": "夏季作息",
      "startDate": "2026-05-01",
      "endDate": "2026-09-30",
      "defaultClassDuration": 45,
      "defaultBreakDuration": 10,
      "timeSlots": [
        { "number": 6, "startTime": "14:30", "endTime": "15:15" }
      ]
    }
  ]
}
```

- 顶层 `name`（`string | null`，可选）：为空或省略时回退为当前课表名。
- 顶层 `publicSchedules`（`Array`，**必填**）：公共作息模板列表，每项包含：
  - `name`（`string`，必填）：作息模板名称；
  - `startDate` / `endDate`（`string`，必填）：生效区间 `"YYYY-MM-DD"`，须满足 `startDate <= endDate`；
  - `defaultClassDuration` / `defaultBreakDuration`（`number`，可选）：默认 `45` / `10`；
  - `timeSlots`（`Array`，必填）：节次时间点数组（可为空数组 `[]` 或仅提供差异节次）。

## 2. 严格调用顺序拦截（绝对红线！）

宿主运行时存在显式状态机拦截，违背即抛出顺序错误：

1. **前置依赖**：调用 `saveComboSchedule` 之前，**必须先调用 `savePresetTimeSlots` 且执行成功**。未先保存基础时间段就调用 `saveComboSchedule` 会被直接拒绝。
2. **事后锁定**：`saveComboSchedule` 一旦成功，本次导入任务**禁止再调用 `savePresetTimeSlots`**（防止覆盖已绑定的方案状态）。
3. **容错降级**：
   - 若 `savePresetTimeSlots` 失败，直接跳过 `saveComboSchedule`；
   - `saveComboSchedule` 建议包在独立 `try/catch` 中，万一保存失败仅记日志并提示，不阻断课程数据完成导入。

## 3. 差量合并机制（Delta Merge）

应用会以先前 `savePresetTimeSlots` 提交的基础时间段作为「骨架」，对每个模板的 `timeSlots` 做自动对齐：
- 骨架中已有的 `number`：模板提供了则覆盖 `startTime`/`endTime`，未提供则用基础骨架补齐；
- 模板中多出骨架范围的 `number`：自动丢弃；
- **合并后的完整时间段会再次执行 [time-and-config.md](./time-and-config.md) 的全部 4 条校验**！因此只提交差异节次时，必须确认覆盖后的时间不会与相邻未修改节次重叠。

## 4. 冬夏令跨年日期实践

- **禁止写死单一年份**（如写死 `"2025-05-01"` 导致次年过期）。
- **优先以所选学期的开学日期或学年起止年份为锚点，勿盲目按当前系统日期（`new Date()`）推算**：
  - 典型踩坑：若仅用 `new Date()` 生成“当前季节 + 下一季节”，学生在 12 月导入 9 月开学的秋季学期（或导入历史学期）时，会漏掉开学前期的夏季区间（如 `09-01 ~ 10-07`）导致前几周落回默认作息。
  - **推荐做法**：优先读取已获取的 `semesterStartDate`（其次解析所选学期代码如 `2026-2027-1` 对应的学年起止月份，最后都拿不到时才兜底 `new Date()`），生成完整覆盖该学期起止跨度的冬/夏两段生效区间（例如 9 月开学的秋季学期覆盖当年夏令 + 当年冬令；3 月开学的春季学期覆盖上年冬令 + 当年夏令）。参考 `shiguang_warehouse/resources/CWNU/cwnu.js` 的跨年结构。
