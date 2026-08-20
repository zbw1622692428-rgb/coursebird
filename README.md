# CourseBird

> 面向 UBC Manufacturing Engineering 学生的本地课程规划、教授信息与智能排课工具。

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-43-47848F?logo=electron&logoColor=white)
![Tesseract.js](https://img.shields.io/badge/OCR-Tesseract.js-2F80ED)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?logo=windows)

CourseBird 把培养方案、Workday 开课数据、section 时间、座位状态和教授信息整理到一个界面中。你可以按年级和学期查看课程，也可以上传课程单图片，让本地 OCR 提取课程代码，再根据“不要早八”“教授评分至少 4”“尽量周五没课”等要求生成无时间冲突的课表。

整个桌面版可以离线运行，不需要打开私有网页，也不需要登录 ChatGPT。

## 功能

### 课程路线

- 按大二 Term 1、Term 2，大三 Term 1、Term 2，大四 Term 1、Term 2 分类展示课程。
- 官方未明确指定学期的课程保留为“未标注”，并单独显示建议学期。
- 支持按课程代码、课程名称和年级筛选。
- 课程详情包含学分、课程说明、先修关系和 UBC 官方页面入口。

### 教授与 section 信息

- 在课程详情中显示对应教授卡片。
- 教授卡片显示其教授的具体 section，例如 `101`、`102`、tutorial 或 laboratory。
- 显示每个 section 的上课日期、星期、时间、地点和状态。
- 展示已有的 Rate My Professors 评分快照；点击卡片可跳转至对应 RMP 页面或搜索页。

### AI 选课

- 第一个输入框用于粘贴课程代码或整份课程列表。
- 支持上传中英文课程单图片，通过本地 OCR 提取文字。
- 第二个输入框用于输入自然语言要求，例如：

  ```text
  帮我选 5 门大三课程，不要早八，教授评分至少 4，尽量周五没课，只排 Term 1。
  ```

- 自动检查不同 lecture、tutorial、discussion 和 laboratory 的时间冲突。
- `Closed` 或无座且没有 waitlist 的 section 不会被选入。
- waitlist section 可以加入方案，并会明确标注 `WAITLIST`。
- 如果一门课只有违反用户要求的方案，会先弹窗征求同意。
- 结果同时显示周课表、已选课程、具体小课和未选原因。

> 当前版本中的“AI”是本地自然语言规则解析器和确定性排课算法，不是云端大语言模型。冲突、容量和 waitlist 判断由程序直接计算，因此结果可复查、可重复，也不需要 API Key。

## 当前数据快照

当前仓库内置的是 UBC Vancouver `2026–27` Workday 数据快照：

| 项目 | 数量 |
| --- | ---: |
| 课程 | 31 |
| section / component | 142 |
| 有效教师 | 23 |

Workday 的默认学年标签不会被当作培养方案规定学期。课程路线中的年级与学期安排来自培养方案或 CourseBird 的单独建议字段。

## Windows 直接运行

1. 打开 GitHub 仓库的 **Releases** 页面。
2. 下载最新的 `CourseBird-*-Portable.exe`。
3. 双击运行，不需要安装 Node.js，也不需要启动网页服务器。

当前版本未购买 Windows 代码签名证书。如果 SmartScreen 出现提示，请先核对文件来源和文件名，再选择“更多信息”→“仍要运行”。

## 从源码运行

### 环境要求

- Node.js 20.9 或更高版本
- npm
- Windows 10/11（构建桌面版时需要）

### 安装与开发

```bash
git clone <your-repository-url>
cd coursebird
npm install
npm run dev
```

然后打开 [http://localhost:3000](http://localhost:3000)。

### 构建静态页面

```bash
npm run build
```

构建结果位于 `out/`。

### 构建 Windows 便携版

```bash
npm run build:desktop
```

构建结果位于 `release/`，文件名格式为：

```text
CourseBird-<version>-Portable.exe
```

## 更新 Workday JSON 数据

CourseBird 保留了数据同步入口。取得结构兼容的最新 Workday 爬虫 JSON 后运行：

```bash
npm run sync:data -- "C:/path/to/my-courses-2026-27-all.json"
```

同步程序会生成：

```text
data/workday-schedule.json
```

重新构建项目后，新课程、section、教师、时间、座位和 waitlist 状态就会进入桌面版。

同步器还会清理 Workday 页面解析中常见的伪教师值，例如 `Show Weekends` 和 `(No instructor)`。

## 排课规则

CourseBird 按以下顺序处理选课请求：

1. 从手动输入、OCR 文本和要求中提取课程代码。
2. 读取每门课在 Term 1 / Term 2 的所有可用 section。
3. 组合 lecture 与必要的 laboratory、tutorial 或 discussion。
4. 排除 Closed、无座且无 waitlist、内部时间冲突的组合。
5. 检查不同课程之间的时间冲突。
6. 按早八、RMP 最低评分、周五空闲、学期和课程数量等偏好评分。
7. 输出最合适的可行方案，并解释未选课程的原因。

容量与状态属于硬约束；“不要早八”和教授评分等属于用户偏好。如果只能违反偏好才能加入课程，程序不会静默放宽条件，而会先请求确认。

## OCR 与隐私

- OCR 使用 `Tesseract.js`、英语模型和简体中文模型。
- OCR worker、WASM 核心和语言模型均随桌面版一起分发。
- 图片只在本机内存中识别，不会上传到 CourseBird、ChatGPT 或第三方 OCR 服务。
- 识别出的文字会先放入输入框，用户可以在排课前核对和修改。

## 可选 Supabase 功能

仓库保留了早期课程评价模块的 Supabase 支持。没有配置 Supabase 时，核心课程路线、教授信息、OCR 和排课功能仍可本地运行。

如需启用评价和登录功能：

1. 创建 Supabase 项目。
2. 在 SQL Editor 中运行 `supabase/schema.sql`。
3. 将 `.env.example` 复制为 `.env.local`。
4. 填入：

   ```env
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=...
   ```

5. 重新启动开发服务器。

## 技术栈

| 模块 | 技术 |
| --- | --- |
| Web UI | Next.js、React、TypeScript、Tailwind CSS |
| 桌面应用 | Electron、electron-builder |
| OCR | Tesseract.js、英文/简中本地模型 |
| 排课 | 本地规则解析、组合搜索、时间冲突检测 |
| 可选后端 | Supabase |
| 数据同步 | Node.js Workday JSON 转换脚本 |

## 项目结构

```text
coursebird/
├─ app/                     # Next.js 页面
│  ├─ ai-planner/           # AI 选课页面
│  └─ courses/[slug]/       # 课程详情页
├─ components/              # 课程、教授和排课 UI
├─ data/
│  └─ workday-schedule.json # 标准化后的开课数据
├─ desktop/
│  └─ main.cjs              # Electron 主进程和本地静态服务器
├─ lib/
│  ├─ scheduler.ts          # 排课、冲突、容量与偏好算法
│  └─ schedule-data.ts      # Workday 数据类型与格式化
├─ public/ocr/              # OCR worker、核心和语言模型
├─ scripts/
│  └─ sync-course-data.mjs  # Workday JSON 同步入口
└─ supabase/                # 可选评价数据库结构
```

## 常用命令

| 命令 | 用途 |
| --- | --- |
| `npm run dev` | 启动开发服务器 |
| `npm run build` | 生成静态生产构建 |
| `npm run desktop` | 用 Electron 打开本地构建 |
| `npm run build:desktop` | 构建 Windows 便携 EXE |
| `npm run sync:data -- <json>` | 同步新的 Workday JSON |

## 已知限制

- CourseBird 不会登录 Workday，也不会代替用户正式提交注册。
- 座位、waitlist、教师和时间可能随时变化，正式选课前必须重新同步并在 Workday 核对。
- OCR 结果受图片清晰度、倾斜、字体和裁切影响，生成课表前应检查识别文字。
- RMP 评分不是 UBC 官方数据，也不应作为选择课程或教师的唯一依据。
- 当前自然语言解析支持常用规则，但还不具备通用大模型的开放式推理能力。

## Roadmap

- [ ] 默认启用 GPU 渲染，并在异常时自动切换软件渲染模式
- [ ] 接入可选的 OpenAI、DeepSeek 或豆包 API，增强开放式选课对话
- [ ] 在应用内直接导入并验证新版 Workday JSON
- [ ] 支持更多专业和校区
- [ ] 增加可视化拖拽调课与方案对比
- [ ] 导出日历、图片和 PDF 课表
- [ ] 增加自动化测试和 GitHub Actions 构建

## 贡献

欢迎提交 Issue 和 Pull Request。提交数据相关改动时，请注明数据来源、学年、校区和抓取日期；提交排课规则改动时，请附上能复现冲突或容量判断的最小示例。

## 免责声明

CourseBird 是独立学生项目，与 The University of British Columbia、Workday 或 Rate My Professors 无官方隶属或背书关系。

本工具仅用于课程信息整理和选课规划。课程要求、先修条件、教师安排、上课时间和座位状态均应以 UBC Calendar 与 Workday 的实时信息为准。

## License

仓库目前尚未包含开源许可证。在添加明确的 `LICENSE` 文件之前，代码默认保留所有权利。如计划公开接受复用或贡献，建议在发布前选择合适的开源许可证。
