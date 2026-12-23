# 数据解析：常见高校教务系统特征与参考目录

本模块汇总官方 Wiki 与 `shiguang_warehouse/resources/` 中各大主流教务系统的接口特征、易错点与最新参考案例。**注意：各校常做二次魔改，参考案例仅用于加速定位，严禁不看本校真实抓包直接照搬！**

| 教务系统 | 常见接口 / 页面特征 | 核心避坑点 | 仓库参考目录（`resources/`） |
| :--- | :--- | :--- | :--- |
| **正方教务（v9）** | 查询页 `.../kbcx/xskbcx_cxXskbcxIndex.html`（`#xnm`/`#xqm`）；课表 JSON `.../kbcx/xskbcx_cxXsgrkb.html`（`kbList`：`kcmc`/`xm`/`cdmc`/`xqj`/`jcs`/`zcd`）；校历周次 `xskbcxZccx_cxZcByXnxq.html`；移动端作息 `skxxMobile_cxRsdjc.html` | • 兼容校内与 WebVPN 前缀<br>• `zcd` 常含单双周与多段逗号<br>• 需用合并去重处理拆节记录 | `JSEI`（API 优先标杆）、`zhengfang_jiaowu`（HTML 通用） |
| **树维教务（旧 / 新 EAMS）** | 旧版：`/eams/courseTableForStd!courseTable.action` 与 `ids`；新版：`/student/for-std/course-table` + `get-data` + `POST /student/ws/schedule-table/datum` | • **高频触发 WebView `X-Requested-With` 显示异常**，务必走 `fetch()` 接口<br>• 新树维时间可能是 `"08:00"` 或整数 `800`，须统一为 `"HH:mm"`<br>• 注意过滤 `lessonId2Flag` 中非 `"publish"` 的未发布排课 | 旧树维：`TJAU`、`NEUQ`、`YANGTZEU`<br>新树维：`CUP`、`CWNU` |
| **强智教务（2020 前 / 后 / 特例）** | 常见路径 `/jsxsd/...`；特征容器 `#kbtable`（2020 前）、`#timetable`（2020 后）、`.qz-weeklyTable`（部分特例） | • **版本魔改差异极大，无可靠通用适配**<br>• **大节排版陷阱（必看！）**：强智表格常按“大节”排版，但常有占 3 小节的跨大节课程。**严禁用表格行号/大节索引充当节次！** 必须提取课程内容内部标注的真实小节号，并按小节编排学校作息时间 | `YSSDUFE`（2020 前）、`XJIE`（2020 后）、`HNU`（特例）、`JUWP` |
| **金智教务（旧版 / 新教务）** | 常见 `/jwapp/sys/wdkb/...`、`/jwapp/sys/emaphome/...`、`/jwapp/sys/homeapp/...`，多为 JSON 接口 | • 区分旧金智与金智新教务的路径和字段结构<br>• 通常可直接接口拿到学年学期、开学日期与节次时间 | `SYIST`（金智）、`CAPU`（金智新教务）、`YZPC` |
| **超星教务** | 常见 `*.jw.chaoxing.com`，支持接口获取课表、开学日期与节次时间 | • 注意区分学校多校区作息选择 | `SXGCXY`、`chaoxing_jiaowu` |
| **URP 教务** | 接口多返回 JSON，周次常以 0/1 位图字符串表示 | • 0/1 位图索引从第 1 周开始映射<br>• 注意校内与 WebVPN 双入口 | `AUFE`、`urp_jiaowu` |
| **青果教务** | 常见 `cas/login.action` 与课表接口 | • 注意字符编码、单双周及合并去重 | `WZZY`、`qingguo_jiaowu` |
| **乘方教务** | 提供 JSON 课表与校历接口 | • 注意多校区作息与开学日期提取 | `SMU` |

> 若适配目标为上述系统，在动手前可直接打开 `shiguang_warehouse/resources/<参考目录>/` 阅读现成代码，对比用户提供的本校真实抓包差异后再编写。
