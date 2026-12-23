# 数据解析：主流教务系统指纹识别与案例复用库

本模块基于 `shiguang_warehouse` 现有 300+ 高校适配脚本提炼出常见教务系统的**真实抓包指纹（URL 路径、请求参数、响应/DOM 字段）**，便于 AI 在拿到实探抓包后快速判断教务厂商，并直接打开对应参考目录缩短适配时间。

> **两条使用边界**：
> 1. **指纹只用于加速定位与复用架构，严禁盲目照搬**：各校常有二次定制，最终代码必须严格按**本校真实抓包里的路径、参数与字段**编写，禁止把参考学校里本校不存在的字段回退链或分支带入单校脚本。
> 2. **不包含、也不复用作息接口**：教务系统的作息接口普遍不准确或未随冬夏令/错峰更新，**切勿复用参考案例里的作息接口或硬编码作息**；本校作息一律按 [schedule/time-and-config.md](../schedule/time-and-config.md) 对照学校官方文件核对。

---

## 主流教务系统抓包指纹对照表

| 教务系统 | URL 路径指纹 | 典型请求参数 | 响应 JSON / DOM 字段指纹 | 仓库参考目录（`resources/`） | 核心避坑点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **正方 v9** | `/jwglxt/`<br>页：`/kbcx/xskbcx_cxXskbcxIndex.html`<br>课表：`/kbcx/xskbcx_cxXsgrkb.html`<br>校历：`/kbcx/xskbcxZccx_cxZcByXnxq.html` | `xnm`（学年）<br>`xqm`（学期代码）<br>`gnmkdm`（如 `N2151`） | JSON：`kbList[]`（`kcmc` / `xm` / `cdmc` / `xqj` / `jcs` / `zcd`）<br>DOM：`#xnm`、`#xqm`、`#kbgrid_table_0` / `#kblist_table` | `JSEI`（API 版）<br>`zhengfang_jiaowu`（HTML 通用） | • 需兼容校内与 WebVPN 前缀<br>• `zcd` 常含单双周与多段逗号，须合并拆节记录 |
| **强智**（2020 前 / 后 / 特例） | `/jsxsd/xskb/xskb_list.do`<br>周历：`/jsxsd/jxzl/jxzl_query` | `xnxq01id`（学期）<br>`zc`（周次，查全学期置空） | HTML 表格：<br>• 2020 前：`#kbtable`（`div.kbcontent`）<br>• 2020 后：`#timetable`<br>• 特例：`.qz-weeklyTable` | `YSSDUFE`（2020 前）<br>`XJIE`（2020 后）<br>`HNU`（特例）<br>`JUWP` | • **版本魔改差异极大，单校只写本校实际表格，严禁共存两套结构**<br>• **大节陷阱**：左侧大节列是干扰项，只信课程内部小节号；无小节的属未排课干扰数据；注意跳过隐藏副本 `.kbcontent1`<br>• **周历开学日期**：按本校 `/jsxsd/jxzl/jxzl_query` 实际 HTML 解析（多数版本首格 `td[title]` 直接含 `YYYY年MM月DD`，少数新版需按表内日期反推），**严禁两套逻辑双保险共存** |
| **金智（旧版）** | `/jwapp/sys/wdkb/modules/xskcb/cxxszhxqkb.do`<br>学期：`.../jshkcb/xnxqcx.do`、`dqxnxq.do`<br>实验：`.../syjxkcb/cxsyjxxskb.do`<br>调停课：`.../xskcb/xsdkkc.do` | `XNXQDM`（学年学期代码） | JSON：`datas.cxxszhxqkb.rows[]`<br>字段：`KCM` / `SKJS` / `JASMC` / `SKXQ` / `KSJC` / `JSJC` / `SKZC`（0/1 周次位图） | `SYIST` | • 注意是否另存在实验课接口与调停课记录（需按本校真实抓包确认） |
| **金智（新版）** | `/jwapp/sys/homeapp/api/home/currentUser.do`<br>课表：`/jwapp/sys/kbapp/api/wdkbcx/getMyScheduleDetail.do`<br>校历：`/jwapp/sys/homeapp/api/home/getTermWeeks.do` | `XNXQDM`、`XQDM` | JSON：`datas.getMyScheduleDetail.arrangedList[]`<br>字段：`courseName` / `placeName` / `dayOfWeek` / `beginSection` / `endSection` / `beginTime` / `endTime` | `CAPU`<br>`YZPC` | • 区分新旧金智路径与大小写字段差异 |
| **旧树维（EAMS）** | `/eams/courseTableForStd.action`<br>`/eams/courseTableForStd!courseTable.action` | `setting.kind=std`<br>`semester.id`<br>`ids`（页内 `bg.form.addInput(form,"ids","...")`） | 响应 HTML 内嵌 JS 块：`new TaskActivity(...)` | `TJAU`<br>`NEUQ`<br>`YANGTZEU` | • **高频触发 WebView `X-Requested-With` 显示异常**，务必走 `fetch()` 接口 |
| **新树维（EAMS）** | `/student/for-std/course-table`<br>`.../course-table/get-data`<br>`POST /student/ws/schedule-table/datum`（或 `/semester/{id}/print-data`） | `bizTypeId`、`semesterId`<br>`lessonIds`、`stdPersonId` | JSON：`result.lessonList[]` + `result.scheduleList[]`（`weekday` / `weekIndex` / `startTime` / `endTime`）及 `lessonId2Flag` | `CUP`（`cup_01.js`）<br>`CWNU` | • 同上 WebView 显示异常<br>• 时间可能为 `"08:00"` 或整数 `800`，须规范为 `"HH:mm"`<br>• 过滤 `lessonId2Flag` 中非 `"publish"` 的未发布排课 |
| **乘方 / 联奕** | `/new/student/xsgrkb/getCalendarWeekDatas`（或 `xsgrkb!`）<br>校历：`/new/student/xlxx/xlxxlist.page`、`/new/xlxx/data` | `xnxqdm`（学年学期代码） | JSON：`kcmc` / `teaxms` / `jxcdmc`（或 `jxcdmc2`） / `xq` / `ps` / `pe` / `zc`<br>DOM：`#xnxqdm` | `SMU` | • `jxcdmc2` 可能携带多段逗号分隔地点，按本校样本确认 |
| **超星教务** | `*.jw.chaoxing.com`<br>`/admin/pkgl/xskb/sdpkkbList` | `xnxq`、`xhid` | JSON：`kcmc` / `tmc` / `croommc` / `xingqi` / `djc` / `zcstr` | `SXGCXY`<br>`chaoxing_jiaowu` | • 字段值常嵌套 `<a>` HTML 标签，需剥离标签取纯文本 |
| **URP 教务** | `/student/courseSelect/thisSemesterCurriculum/.../callback`<br>`/student/courseSelect/calendarSemesterCurriculum/index`<br>（旧版：`xkAction.do`） | `planCode` | JSON：`dateList[].selectCourseList[].timeAndPlaceList[]`<br>字段：`courseName` / `classDay` / `classSessions` / `continuingSession` / `classWeek`（0/1 位图） | `AUFE`<br>`urp_jiaowu` | • `classWeek` 为 0/1 位图（0 基索引对应第 `i+1` 周）<br>• 结束节次为 `classSessions + continuingSession - 1` |
| **青果教务** | `/frame/desk/showLessonScheduleInfos*.action`<br>`/student/wsxk.xskcb*.jsp`<br>`/znpk/Pri_StuSel_rpt.aspx`、`cas/login.action` | `xn`、`xq`、`jxz` 或 Base64 编码 `params` | HTML 表格或 JSON 课表项 | `WZZY`<br>`qingguo_jiaowu` | • 版本形态跨度大，须以本校实际抓包结构为准 |
| **常见研究生教务** | `/gmis/`（如 `/gmis/default/bindterm`）<br>`/yjsapp/`、`/gsapp/` | 依具体校内接口参数 | 如 GMIS 返回 `rows[]`；金智研究生与金智旧/新结构相近 | `CUP`（`cup_02.js`）<br>`NEU`（`neuyjs.js`）<br>`USTC` | • 研究生教务入口常与本科完全独立，在同校 `adapters.yaml` 中配 `category: "POSTGRADUATE"` |

---

## 识别与复用步骤

1. 从 DevTools `list_network_requests`（或用户抓包）中核对**请求 URL 路径 → 请求参数 → 响应 JSON 顶层键 / HTML 表格选择器**。
2. 命中上表某一行后，**最多挑选 1~2 个标杆参考目录中的脚本查阅即可**，复用其**请求编排与解析思路**，同时对照本校真实抓包删去无关逻辑、修正差异字段；**切勿遍历翻阅大量无关学校脚本**，以免撑爆上下文并带入多余分支。
3. 未命中任何常见指纹（如学校自研系统或老旧 `.aspx` 系统）时，直接基于本校真实抓包按 [acquisition/fetch-and-entry.md](../acquisition/fetch-and-entry.md) 或 [acquisition/dom-fallback.md](../acquisition/dom-fallback.md) 从零简洁实现。
