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

- 不要把年份写死为某一年（如写死 `"2025-05-01"` 导致次年过期）。
- 推荐根据当前日期（`new Date()`）或所选学期的实际起止年份，动态生成覆盖当前与下一季节的生效区间（例如夏令 `05-01 ~ 09-30`，冬令 `10-01 ~ 次年 04-30`），参考 `shiguang_warehouse/resources/CWNU/cwnu.js`。
