# 数据解析：课程合并与去重（切片容错算法）

教务系统原始数据常见以下碎片问题：
- 同一门课的 `1-2 节` 与 `3-4 节` 被拆成两条记录；
- 同一节次的单周 `[1, 3, 5]` 与双周 `[2, 4, 6]` 被拆成两条记录；
- 因调课/补课导致部分周次跨节重叠（如 `1-2节 1-8周` + `3-4节 8-16周` → 第 8 周应独立合并为 `1-4节 第8周`）；
- 返回完全重复的冗余记录。

## 推荐参考实现

基于官方 Wiki《课程合并与去重函数》的按周拆解切片算法，额外支持保留 `isCustomTime: true` 自定义时间课程与 `credit` 学分字段。AI 可按学校需求直接引用或微调分组键：

```javascript
/**
 * 节次与周次合并去重函数（支持切片容错、自定义时间课程与学分保留）
 * @param {Array<Object>} courses 原始解析课程数组
 * @returns {Array<Object>} 合并去重并稳定排序后的课程数组
 */
function mergeAndDistinctCourses(courses) {
    if (!Array.isArray(courses) || courses.length === 0) return [];

    const sectionGroups = new Map();
    const customGroups = new Map();

    for (const c of courses) {
        const name = String(c.name || "").trim();
        if (!name) continue;
        const teacher = String(c.teacher || "").trim();
        const position = String(c.position || "").trim();
        const day = Number(c.day);
        if (!Number.isInteger(day) || day < 1 || day > 7) continue;

        const weeksArr = Array.isArray(c.weeks)
            ? [...new Set(c.weeks.map(Number).filter((w) => Number.isInteger(w) && w >= 1))]
            : [];
        if (weeksArr.length === 0) continue;

        const credit = typeof c.credit === "number" && Number.isFinite(c.credit) ? c.credit : undefined;

        if (c.isCustomTime === true) {
            const st = String(c.customStartTime || "").trim();
            const et = String(c.customEndTime || "").trim();
            if (!st || !et) continue;
            const key = `${day}|${name}|${teacher}|${position}|${st}|${et}`;
            if (!customGroups.has(key)) {
                customGroups.set(key, {
                    name, teacher, position, day,
                    isCustomTime: true, customStartTime: st, customEndTime: et,
                    weeks: new Set(), credit,
                });
            }
            const g = customGroups.get(key);
            weeksArr.forEach((w) => g.weeks.add(w));
            if (g.credit === undefined && credit !== undefined) g.credit = credit;
            continue;
        }

        const start = Number(c.startSection);
        const end = Number(c.endSection);
        if (!Number.isInteger(start) || !Number.isInteger(end) || start < 1 || start > end) continue;

        const key = `${day}|${name}|${teacher}|${position}`;
        if (!sectionGroups.has(key)) {
            sectionGroups.set(key, { name, teacher, position, day, weeksMap: new Map(), credit });
        }
        const g = sectionGroups.get(key);
        if (g.credit === undefined && credit !== undefined) g.credit = credit;
        for (const w of weeksArr) {
            if (!g.weeksMap.has(w)) g.weeksMap.set(w, []);
            g.weeksMap.get(w).push({ start, end });
        }
    }

    const result = [];

    for (const group of sectionGroups.values()) {
        const sortedWeeks = [...group.weeksMap.keys()].sort((a, b) => a - b);
        const sectionsMap = new Map();

        for (const w of sortedWeeks) {
            const parts = group.weeksMap.get(w).sort((a, b) => a.start - b.start || a.end - b.end);
            const mergedParts = [];
            let cur = { ...parts[0] };
            for (let i = 1; i < parts.length; i++) {
                if (cur.end + 1 >= parts[i].start) {
                    cur.end = Math.max(cur.end, parts[i].end);
                } else {
                    mergedParts.push(cur);
                    cur = { ...parts[i] };
                }
            }
            mergedParts.push(cur);

            const sig = mergedParts.map((p) => `${p.start}-${p.end}`).join("|");
            if (!sectionsMap.has(sig)) sectionsMap.set(sig, { sections: mergedParts, weeks: [] });
            sectionsMap.get(sig).weeks.push(w);
        }

        for (const secGroup of sectionsMap.values()) {
            for (const sec of secGroup.sections) {
                const item = {
                    name: group.name, teacher: group.teacher, position: group.position,
                    day: group.day, startSection: sec.start, endSection: sec.end,
                    weeks: secGroup.weeks,
                };
                if (group.credit !== undefined) item.credit = group.credit;
                result.push(item);
            }
        }
    }

    for (const g of customGroups.values()) {
        const item = {
            name: g.name, teacher: g.teacher, position: g.position, day: g.day,
            isCustomTime: true, customStartTime: g.customStartTime, customEndTime: g.customEndTime,
            weeks: [...g.weeks].sort((a, b) => a - b),
        };
        if (g.credit !== undefined) item.credit = g.credit;
        result.push(item);
    }

    return result.sort(
        (a, b) =>
            a.day - b.day ||
            (a.startSection || 0) - (b.startSection || 0) ||
            (a.customStartTime || "").localeCompare(b.customStartTime || "") ||
            a.name.localeCompare(b.name) ||
            (a.weeks[0] || 0) - (b.weeks[0] || 0)
    );
}
```

> **何时无需合并跨午休节次**：如果学校中午或傍晚连堂逻辑特殊、不希望把上午第 4 节和下午第 5 节自动合并，可在判断 `cur.end + 1 >= parts[i].start` 时额外排除跨时段边界（如禁止 `cur.end === 4 && parts[i].start === 5` 合并）。
