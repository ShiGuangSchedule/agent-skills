# 提交规范：仓库边界、ID 命名与清单配置

本模块定义仓库归属边界、目录结构、学校 ID 命名与冲突裁定，以及 `index/root_index.yaml` 和 `resources/<ID>/adapters.yaml` 的配置规范。

---

## 一、仓库边界与目录结构（严禁向主 App 提适配 PR）

| 仓库 | 定位 | 是否接受学校适配 PR |
| :--- | :--- | :--- |
| **`ShiGuangSchedule/shiguang_warehouse`** | 高校教务适配脚本与索引仓库 | **唯一合法目标仓库**（目标分支必须为 `pending`） |
| `ShiGuangSchedule/shiguangschedule` | 拾光主 App 源码（Kotlin / Compose Multiplatform） | **严禁提交学校适配 PR！** 仅接受软件本体与通用组件改进 |
| `ShiGuangSchedule/shiguang-extension` | 浏览器调试扩展（WXT / Vue / TypeScript） | 仅接受扩展本体改进，不存放学校脚本 |

**动手前防呆**：确认当前工作区存在 `index/root_index.yaml` 与 `resources/`，且 `git remote -v` 指向 `shiguang_warehouse`（或其 Fork）。若出现 `composeApp/`、`build.gradle.kts` 等工程文件，说明进错了主 App 仓库，立即停止。**适配开发与测试的任何环节都不需要编译主 App，也绝不要往主 App 中塞入所谓“内置适配”或构建脚本。**

### `shiguang_warehouse` 目录分工与禁止触碰区
```text
shiguang_warehouse/
├── index/root_index.yaml        # 【可改】仅新增学校/工具或修正 ID 冲突时修改
├── resources/
│   ├── GLOBAL_TOOLS/test.js     # [.gitignore 已忽略] 本地免编译测试占位，严禁提交
│   └── <SCHOOL_ID>/             # 【可改】与 root_index.yaml 的 resource_folder 一致
│       ├── adapters.yaml        # 【可改】该校适配器清单
│       └── <adapter>.js         # 【可改】该校适配脚本
├── proto/                       # 【禁止改动】Protobuf 协议定义（当前协议 v2）
├── scripts/                     # 【禁止改动】索引构建脚本、JSON Schema、d.ts 类型声明
├── .github/                     # 【禁止改动】CI 索引发布与分支校验工作流
├── tsconfig.json / .gitignore   # 【禁止改动】
```

- **索引发布机制**：合并后由官方 GitHub Actions（`build-index.yml`）自动编译 `school_index.pb` 并发布到孤立分支 `index-pb-release`。适配 PR **严禁提交 `school_index.pb` 或触碰 `index-pb-release`**。

---

## 二、学校 ID 命名、冲突裁定与 `index/root_index.yaml`

未在 `index/root_index.yaml` 登记的学校无法被索引收录。

### 1. 登记前先查重（命中已有条目即触发硬停止确认）
同时检索**中文校名**、**拟用 `id`** 与**目标 `import_url`**：
- **已存在（`HARD STOP`）**：**严禁擅自决定“修正还是重写”，也严禁在未确认前直接开浏览器或动工！** 必须先停止工具调用，向用户汇报已有条目详情（`id`、`adapter_id`、当前 `import_url`、`maintainer` 及现有脚本客观概况——仅陈述请求路径、路线、作息现状与注释等事实，**切勿在尚未读取对应规范模块前臆测评价写法是否合规**），明确询问本次诉求：
  1. 修复 / 升级重构既有脚本（并确认是否为原维护者或须保留原署名）；
  2. 在同校目录下追加新入口（如研究生教务、WebVPN、多校区或换代新系统）；
  3. 仅核对现状。
  获得用户明确答复后，再复用原有 `id` 与 `resource_folder` 执行更新或追加；**禁止重复登记学校或擅自更改既有 `id`**。
- **不存在**：向用户确认学校全称、类别与署名后，按下方规则确定 `id` 并追加登记。

### 2. ID 命名规则
1. **大小写**：学校全大写（如 `UCASS`、`CWNU`、`JSEI`）；通用工具/通用教务全小写（如 `zhengfang_jiaowu`、`chaoxing_jiaowu`）。一所学校只用**一个 `id`**。
2. **域名主体提取**：去掉协议、`www.` 与公共后缀（`.edu.cn`、`.com.cn`、`.cn`、`.com`）后转大写（例：`cqht.edu.cn` → `CQHT`）。
3. **优先级**：**教育域名（`.edu.cn`） > 官网主域名 > 教务系统域名 > 拼音缩写**。
4. `id` 只需有上述域名依据，**不要求与 `import_url` 同域**（使用超星/零信任/WebVPN 登录时仍以学校 `.edu.cn` 为准）。

### 3. ID 冲突处理
1. 按上述优先级判定归属，高优先级方保留原 `id`，另一方改用自身下一顺位依据重新命名。
2. 需变更既有学校时，同步修改 `id`、`resource_folder`、`adapter_id` 前缀三处。
3. 单独提交 `fix:` PR，写清原 `id` 归属、依据域名与新 `id` 依据；已合并且无冲突的 `id` 不得随意更改。

### 4. `index/root_index.yaml` 契约（Schema: `scripts/schemas/root_index.schema.json`）
每条记录严格包含 4 个必填字段，不可增删：
```yaml
schools:
  - id: "UCASS"                # string：唯一标识
    name: "中国社会科学院大学"   # string：中文全称（须与适用范围一致，避免主校与独立学院混挂）
    initial: "Z"               # string：正则 ^[A-Z]$，中文首字拼音大写首字母
    resource_folder: "UCASS"   # string：resources/ 下目录名，须与 id 一致
```

> **最小 Diff 红线**：修改 `index/root_index.yaml` 时**只追加或修改目标学校那几行**，**严禁对整个文件执行自动格式化、排序、改动缩进或批量改换行符**，避免破坏仓库历史导致维护者无法评审差异。

---

## 三、`resources/<resource_folder>/adapters.yaml` 清单规范

对应 Schema：`scripts/schemas/adapters.schema.json`。每条记录**严格包含以下 7 个字段，不可增删**：

```yaml
adapters:
  - adapter_id: "UCASS_01"                        # 必填：全局唯一，推荐 <SCHOOL_ID>_01 / _02
    adapter_name: "中国社会科学院大学（本科教务）"   # 必填：软件内展示名称
    category: "BACHELOR_AND_ASSOCIATE"            # 必填：枚举见下方
    asset_js_path: "ucass_01.js"                  # 必填：相对当前学校目录的 JS 相对路径
    import_url: "https://info.ucass.edu.cn/"      # 教务类必填登录页/SSO 入口；通用工具可为 ""
    maintainer: "你的GitHub用户名或昵称"            # 必填：维护者署名
    description: "登录校园门户进入教务后点击导入，内置作息表。" # 必填：使用步骤、前提与特性说明
```

### 允许的 `category` 枚举（区分大小写）
- `BACHELOR_AND_ASSOCIATE`（本科 / 专科）
- `POSTGRADUATE`（研究生）
- `GENERAL_TOOL`（通用工具 / 通用教务，仅此类别允许 `import_url: ""`）

### 配置避坑清单
1. **`asset_js_path` 必须是相对路径**：如 `"school.js"`，严禁写成 `"resources/UCASS/school.js"` 或绝对路径。
2. **`import_url` 必须是登录入口**：填写教务登录页、直达 CAS/SSO 深链或信息门户，勿填未登录会报错的内页接口。
3. **同校多入口合并在一个目录**：本科/研究生、校内/WebVPN、多校区等均写入同一 `resources/<ID>/adapters.yaml` 下不同条目，逻辑一致时共用同一 `.js` 文件；注意 `adapter_name` 与学校注册名及适用校区范围保持对应。
4. **`description` 是给最终学生用户看的，不是给开发者看的**：简明写清登录前提（VPN / 电脑模式 / 显示异常可无视 / 核对作息）与操作步骤；**严禁在 `description` 里写接口 URL、JSON 字段名、代码实现细节或 AI 腔技术摘要**。
5. **YAML 语法安全与署名认领**：字符串值建议用双引号包裹（防 URL 冒号解析出错），多行用 `\n` 或标准块语法 `|`；二次修改他人适配时保留原始贡献者署名与 Git 历史；若原适配由“星河欲转”等非本校开发者代维护，本校开发者正式接手完善后可在 `maintainer` 中认领并移除“非本校开发者”字样。
