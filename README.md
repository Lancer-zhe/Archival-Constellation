# 🌌 Archival Constellation (史料星丛)
## ⬇️ 下载桌面版（零依赖 · 纯离线运行）

[[https://img.shields.io/badge/下载-Windows%20版%20(.exe]-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Lancer-zhe/Archival-Constellation/releases/latest)
[[https://img.shields.io/badge/下载-macOS%20版%20(.app%20Beta]-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Lancer-zhe/Archival-Constellation/releases/latest)

> - **Windows 用户**：下载 `Windows` 压缩包并完整解压，双击 **`ArchivalConstellation.exe`** 即可使用（独立窗口，自动保存数据至 `data/LiveProfile`）。
> - **macOS 用户**：下载 `macOS` 压缩包（支持 Apple Silicon 与 Intel）并解压，**右键**点击 **`[invalid URL]` → 打开**放行一次即可使用；若系统拦截，直接用 Safari / Chrome 打开包内 `app/archival-constellation.html` 也能完整使用。

> **面向历史学与人文社科研究者的本地离线嵌套式知识星图、PDF 高亮摘抄审核与学术脚注工作台**  
> *A 100% Offline, Nested Knowledge Constellation & PDF Highlight-to-Footnote Workbench for Historians and Humanities Researchers.*

![License: MIT](https://img.shields.io/badge/License-MIT-amber.svg)
![Platform: Windows / macOS / Web](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Browser-teal.svg)
![Offline: 100% Self-Contained](https://img.shields.io/badge/Offline-100%25%20Zero--CDN-emerald.svg)

---

## ✨ 为什么做这个项目？（核心亮点与解决的痛点）

现有的双链笔记与文献工具（如 Obsidian、Logseq、Zotero、Cosma、Tropy）在服务**历史学与人文学科的长篇论文写作**时，往往存在三个断层：
1. **全局图谱“毛线球化”**：当读书摘抄与一手报刊卡片超过 500 条后，传统的单层全局力导向图会挤成一团无法阅读的“毛线球”。
2. **PDF 荧光笔高亮到《历史研究》体例脚注的断层**：用 PDF 阅读器划完高亮后，往往需要借助外部工具转写，且难以自动生成符合中文史学规范的**首引完整出处 + 后续“同上，第 X 页”脚注链**，更缺乏对**PDF 物理页码 vs. 原书印刷正码偏移量**的自动校准。
3. **一手档案与二手专著混杂**：缺乏专门针对「🟧 一手历史史料/报刊档案」与「🟦 二手学术专著/学者观点」的同屏并排对照视图。

**「史料星丛 (Archival Constellation)」** 将上述工作流整合在一个 **零外部依赖、100% 纯离线本地运行** 的轻量桌面工作台中：

### 🚀 六大核心特性

1. **🪐 三层嵌套下钻式知识星图（告别“毛线球”过载）**
   - **第 1 层（宏观总星系）**：仅展示核心研究主题枢纽与主干关联，清爽直观。
   - **第 2 层（内部子星图）**：点击任意主题节点，下钻展开该主题内部关联的**一手史料档案、二手研究专著与关键历史人物**。
   - **第 3 层（摘抄与批注微观星丛）**：继续下钻至两节点交集，直达带批注的精华摘抄星点与跨主题连接。

2. **✨ PDF 高亮自动识别 ➔「先审后入库」审核台 ➔ 印刷正码偏移校准**
   - 内置 **PDF.js 标注层几何坐标匹配 + Canvas 荧光笔像素色彩扫描 + 离线 PDF 流解析**引擎，自动识别黄/红/绿高亮语句、下划线与弹窗批注。
   - **安全入库审核工作台**：所有上传的 PDF 高亮或文件夹扫描结果均**先进入待审核草稿列表**，支持逐条勾选去留、修改正文/页码/批注、一键合并跨段高亮、增删 `#主题` 与 `@人物` 标签，确认无误后再写入星图。
   - **原书正码偏移量校准**：例如 PDF 含封面目录共 14 页（偏移填 `-14`），系统在生成规范脚注时自动记为**原书第 35 页**，而点击卡片上的「打开原书 PDF」仍精准直跳 **PDF 物理第 49 页（`#page=49`）**。

3. **📂 本地多文件夹原位零拷贝直连（0 字节原书冗余）**
   - 支持自由新增并关联任意多个本地 PDF 书库文件夹，采用原位文件句柄与流指针引用（**绝不复制或搬运你的 PDF 原书文件**）。
   - 所有新增书目、高亮摘抄与批注均通过本地 `IndexedDB` 与 `data/` 目录增量 JSON **实时自动落盘保存**。

4. **⚖️「一手史料 vs. 二手研究」同屏对照 + 🕰️ 历史时期编年过滤**
   - 按需开启右侧详情抽屉，一键切换**「🟧 一手历史史料原文」与「🟦 二手专著学者论述」双栏并排对照**，并支持按历史纪年分期过滤与 Tropy 风格的**老报刊扫描件去黄高对比度增强**。

5. **📜 论文论证暂存篮 + 一键导出《读书摘抄.docx》同款带页底脚注 Word 文档**
   - 在跨书目浏览时将关联卡片加入「论文论证篮」，支持 `↑ 上移 / ↓ 下移` 编排论证大纲顺序，一键导出包含**Word 原生页面底部编号脚注（`mso-element:footnote`）**的 `.doc` 文档或双链 Markdown 卡片库。

6. **🎨 内置 3 款东方史学与星图主题高清图标（支持一键生成桌面快捷方式）**
   - 内置「浑仪星丛 · 古籍星图」「朱印史册 · 档案泥金」「青玉罗盘 · 思想经纬」3 款多尺寸（`256×256` 至 `16×16`）高清图标，支持在应用内选中后一键生成到桌面。

---

## 📁 仓库目录结构

```text
Archival-Constellation/
├── ArchivalConstellation_Setup.exe     # Windows 可视化安装向导（可选安装路径与桌面主题图标）
├── ArchivalConstellation.exe           # Windows 64位独立桌面运行程序（内嵌高清图标，纯离线运行）
├── app/
│   └── archival-constellation.html     # 100% 离线自包含核心引擎（亦可直接跨平台在 macOS/Linux 打开）
├── data/
│   └── sample_demo_data.json           # 公有领域示例数据集（应用内支持「一键清空示例数据」）
├── config/
│   └── mounted_folders.json            # 本地 PDF 书库多目录映射配置模板
├── assets/
│   └── icons/                          # 3 款多尺寸高清项目主题图标 (.ico)
├── exports/                            # 导出的带页底脚注 Word (.doc) 与 Markdown 默认输出目录
├── .gitignore                          # 自动忽略用户私人 data/ 增量库与本地 PDF/DOCX 文件，防止隐私上传
├── LICENSE                             # MIT 开源许可证
└── README.md                           # 项目说明文档
```

---

## 🛠️ 快速开始 (Quick Start)

1. **Windows 桌面端运行**：
   - 下载 Release 压缩包并解压，双击 **`ArchivalConstellation.exe`**（或运行 `ArchivalConstellation_Setup.exe` 安装并生成桌面快捷方式），即可以无地址栏的独立桌面软件窗口启动。
2. **清空演示数据并开始你的个人研究库**：
   - 首次打开内置了 4 条公有领域史料演示卡片；点击右上角 **「资料入库与连接 ▾ ➔ 🗑️ 一键清空示例数据（初始化空白库）」** 即可一键清空。
   - 点击 **「资料入库与连接 ▾ ➔ ✨ 识别 PDF 高亮入库」** 拖入你划好高亮的 PDF 书籍，在审核台确认修改后即可点亮属于你自己的学术星图！

---

## 🙏 致谢与灵感汲取 (Acknowledgments)

本项目在设计与迭代过程中汲取了以下优秀开源项目的思想与长处：
- [Cosma (`graphlab-fr/cosma`)](https://github.com/graphlab-fr/cosma)：时间元数据过滤与上下文双向链接卡片网络。
- [Obsidian PDF++ (`ryotaushio/obsidian-pdf-plus`)](https://github.com/ryotaushio/obsidian-pdf-plus) & [pdfannots (`0xabu/pdfannots`)](https://github.com/0xabu/pdfannots)：PDF 标注色彩语义分类与引文模板复制。
- [Tropy (`tropy/tropy`)](https://github.com/tropy/tropy)：历史档案照片与老报刊影印件的高对比度阅读增强。
- [Zotero Better Notes (`windingwind/zotero-better-notes`)](https://github.com/windingwind/zotero-better-notes) & [Zettlr (`Zettlr-App/Zettlr`)](https://github.com/Zettlr-App/Zettlr)：一手材料、二手文献与个人手稿的三层区分及大纲导出。

## 📄 开源协议 (License)

本项目采用 [MIT License](./LICENSE) 开源。
## 📝 更新日志 (Changelog)

### v1.1.0 (2026-12-14)
- **AI 导读归类增强**：支持导入 AI 导读时留空一级主题或在弹窗内即时新建一级研究主题。
- **节点编辑与原子合并**：新增全图谱右键菜单与节点编辑/多节点合并工作台，支持重分类与去重合并。
- **AI 导读与精读双向直合并**：支持将独立 AI 导读节点与精读摘抄节点直接合并升级为 `🤖+精读` 复合节点。
- **书评折叠挂载**：专著节点内置多书评与外链管理面板，支持将独立书评节点一键折叠至所属书目。
- **宽屏星图与侧栏排版优化**：升级宽屏椭圆多环布局与「舒展 / 宽松 / 紧凑」间距切换，并修复长书名在右侧抽屉中被挤压换行的问题。

## 🎉 重磅更新（2026-12-23）

### 🍎 全新登场：macOS 离线独立版（Beta）
史料星丛正式迈入 **Windows + macOS 双平台时代**！现在 Mac 学者也能开箱即用这套 100% 离线、零外部依赖的史学知识星图工作台：
- **双架构通吃**：原生 `.app` 应用包（`ArchivalConstellation.app`），同时兼容 **Apple Silicon（M1–M4）** 与 **Intel Mac**，内嵌 6 档高清苹果 `.icns`「浑仪星丛」主题图标。
- **自动独立窗口启动**：智能识别本机 Chrome / Edge / Brave 等浏览器并以无地址栏独立桌面窗口运行（未安装时自动回退至 Safari）；同步附赠备用双击脚本 `启动史料星丛_macOS.command`。
- **便携与安装双模式**：在解压目录运行自动保存数据至 `data/LiveProfile`，拖入「应用程序 (`/Applications`)」则自动切换至 `~/Library/Application Support/ArchivalConstellation/LiveProfile`。
- **首次打开小贴士**：因开源项目暂未进行苹果商业签名，首次打开请**右键点击 `.app` → 选择「打开」**放行一次即可（详见包内 `README_macOS.md`）；若系统仍拦截，直接用 Safari / Chrome 打开 `app/archival-constellation.html` 同样完整可用。*（当前 macOS 版为 Beta 首发，欢迎通过 Issue 反馈真机体验！）*

---

### ⚡ 核心性能与桌面端升级
- **修复「主题 × 书目史料」大书库卡死问题**：用 $O(C + N^2)$ 倒排索引替换原有的嵌套遍历逻辑，优化为「核心研究母题 + Top 24 高频书目史料」精简星图（补全 AI 导读节点到母题的连线）并启用自适应碰撞降档，500+ 节点书库下点击可瞬间出图。
- **清理冗余脚本片段**：移除旧版实验性补丁残留，确保离线单文件 0 报错纯净运行。
- **Windows 启动器便携化升级**：`ArchivalConstellation.exe` 改为优先读取与创建同目录 `data\LiveProfile`（防系统磁盘清理误删），并通过纯 ASCII UTF-8 百分比编码 URI 稳定支持中文路径独立窗口启动。

---

### 📦 下载指引
请在下方 **Assets** 中按系统选择下载对应压缩包并**完整解压**后运行：
- **Windows 用户**：下载 Windows 版压缩包，双击 `ArchivalConstellation.exe`
- **macOS 用户**：下载 macOS 版压缩包，右键打开 `ArchivalConstellation.app`
