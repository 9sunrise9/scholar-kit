# scholar-kit

面向学术写作与科研生产力的 AI 技能包，覆盖：

* 学术文稿格式转换（Markdown → docx / LaTeX）
* 论文风格蒸馏（从高质量论文提炼可仿写风格资产）
* 风格驱动写作（基于蒸馏画像生成/改写学术文本）
* 学术图表绘制（TikZ / matplotlib）
* 学术写作风格检查（规则化检测与报告）
* 草稿占位符填充（【...】语义补全与术语规范化）
* PowerPoint 配图（按模板制作可编辑 SVG）
* PPT 样页速查（按用途检索、语义选页与复用判定）

兼容 **Claude Code**、**OpenCode**、**GitHub Copilot**、**Codex** 等主流 AI 编程助手。

---

## 技能列表

| 技能 | 说明 | 触发关键词示例 |
|------|------|----------------|
| `academic-writing-project-builder` | 学术写作项目初始化与 Markdown → docx / LaTeX 转换 | "初始化学术写作项目"、"帮我把 md 转成 docx" |
| `paper-style-distiller` | 从论文样本蒸馏语言习惯、句型、逻辑结构与时态偏好 | "蒸馏论文风格"、"提取写作风格" |
| `style-guided-academic-writer` | 基于蒸馏结果执行风格对齐写作/改写 | "按蒸馏风格写作"、"风格仿写" |
| `scientific-drawing` | TikZ / matplotlib 学术图表生成 | "画图"、"生成架构图"、"绘制流程图" |
| `writing-style-check` | 学术正文风格检查，输出可执行修改建议 | "检查写作规范"、"润色论文"、"风格检查" |
| `draft-placeholder-filler` | 识别并填充正文草稿中的【...】占位符，按提示语义改写 | "填充占位符"、"处理【】"、"补全草稿" |
| `ppt-svg-designer` | 按 PowerPoint 模板批量制作可编辑 SVG 配图 | "按模板画 PPT 配图"、"制作可编辑 SVG" |
| `ppt-page-selector` | 从 PPT/SVG 资源库按论述目的选页，给出复用/改造/重做与材料缺口 | "找一页讲风险兜底"、"选个模板页"、"结题验收页" |

---

## 安装

### For Humans

**选项一：交给 LLM agent 安装（推荐）**

把下面这段话复制粘贴给你的 LLM agent（Claude Code、OpenCode、Copilot 等）：

```
请按照以下指南帮我安装 scholar-kit：
https://raw.githubusercontent.com/sunyue/scholar-kit/main/install.md
```

**选项二：自己跑一键安装脚本**

```bash
curl -fsSL https://raw.githubusercontent.com/sunyue/scholar-kit/main/install.sh | bash
```

---

### For LLM Agents

拉取安装指南并照着执行：

```bash
curl -s https://raw.githubusercontent.com/sunyue/scholar-kit/main/install.md
```

---

## 最近更新（writing-style-check）

`writing-style-check` 已完成一次面向通用学术写作的能力升级，主要新增如下功能：

- 通用规范化：规则文档从单一教材场景升级为通用学术写作约束体系（保持 MUST/SHOULD/MAY 约束分级）。
- 词汇映射外置：新增结构化映射文件 `lexicon-substitutions.zh-CN.json`，用于维护口语到学术表达的替换建议。
- pep8 风格报告：检查结果采用 `<path>:<line>:<col>: <code>` 格式，支持错误/警告代码分级。
- JSON 输出：新增 `--format json`，输出 `summary/fix/violations` 结构，便于自动化流程接入。
- 自动修复：新增 `--fix`（低风险自动修复并写回文件）。
- 预览修复：新增 `--fix-dry-run`（执行修复计算但不写回文件）。
- 测试覆盖：新增 CLI 级测试，覆盖 JSON 输出、`--fix` 写回、`--fix-dry-run` 不写回三条主路径。

常用命令示例：

```bash
python3 writing-style-check/scripts/writingstylecheck.py your.md
python3 writing-style-check/scripts/writingstylecheck.py your.md --format json
python3 writing-style-check/scripts/writingstylecheck.py your.md --fix
python3 writing-style-check/scripts/writingstylecheck.py your.md --fix-dry-run
python3 -m unittest writing-style-check/tests/test_writingstylecheck.py -v
```

---

## 仓库结构

```
scholar-kit/
├── README.md
├── install.sh                  # 交互式安装脚本（终端）
├── install.md                  # AI 向导安装提示词
├── academic-writing-project-builder/
│   ├── SKILL.md                # 技能入口（AI 自动加载）
│   ├── README.md
│   └── scripts/                # pandoc 转换辅助脚本
├── draft-placeholder-filler/
│   ├── SKILL.md
│   └── README.md
├── paper-style-distiller/
│   ├── SKILL.md
│   ├── README.md
│   └── references/            # 蒸馏治理、schema、核心5维执行模板
├── style-guided-academic-writer/
│   ├── SKILL.md
│   └── README.md
├── scientific-drawing/
│   ├── SKILL.md
│   ├── README.md
│   └── references/             # 配色规范、TikZ/matplotlib 规则
├── writing-style-check/
│   ├── SKILL.md
│   ├── README.md
│   └── references/             # 写作风格规则库
├── ppt-svg-designer/
│   ├── SKILL.md
│   ├── agents/
│   ├── assets/                 # 可复制的 SVG 版式
│   ├── scripts/                # SVG 结构校验
│   └── tests/
└── ppt-page-selector/
    ├── SKILL.md
    └── agents/
```

---

## 依赖库

各技能所需的外部工具与库汇总如下。

### 安装通用依赖（所有技能均需）

| 工具 | 说明 | macOS | Ubuntu / Debian | Windows |
|------|------|-------|-----------------|---------|
| `curl` | 下载安装包 | `brew install curl` | `sudo apt install curl` | Windows 10 build 17063+ 内置 |
| `tar` | 解压安装包 | 系统自带 | 系统自带 | Windows 10 build 17063+ 内置 |
| `python3` | 运行辅助脚本 | `brew install python` | `sudo apt install python3` | `winget install Python.Python.3` 或 [python.org](https://www.python.org/downloads/) |

---

### academic-writing-project-builder

**必需**

| 工具 | 版本要求 | macOS | Ubuntu / Debian | Windows |
|------|---------|-------|-----------------|---------|
| `pandoc` | ≥ 3.0 | `brew install pandoc` | `sudo apt install pandoc` | `winget install JohnMacFarlane.Pandoc` 或 [pandoc.org](https://pandoc.org/installing.html) |
| `python3` | ≥ 3.9 | `brew install python` | `sudo apt install python3` | `winget install Python.Python.3` 或 [python.org](https://www.python.org/downloads/) |

**可选**

| 工具 | 用途 | 安装方式 |
|------|------|---------|
| `watchdog` | 自动监控 md 文件变化 | `pip install watchdog` |
| `python-docx` | 辅助分析 docx 样式 | `pip install python-docx` |
| `fswatch` | macOS 文件监控 | `brew install fswatch` |
| `inotify-tools` | Linux 文件监控 | `sudo apt install inotify-tools` |

---

### paper-style-distiller

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| `python3` | ≥ 3.9 | 用于风格统计和结构化输出（默认可仅依赖标准库） |

---

### style-guided-academic-writer

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| `python3` | ≥ 3.9 | 用于风格约束读取与写作流程脚本（默认可仅依赖标准库） |

---

### scientific-drawing

**TikZ 绘图**

| 工具 | 版本要求 | macOS | Ubuntu / Debian | Windows |
|------|---------|-------|-----------------|---------|
| LaTeX 发行版（xelatex） | TeX Live 2020+ / MacTeX 2020+ | `brew install --cask mactex` | `sudo apt install texlive-xetex texlive-latex-extra` | `winget install MiKTeX.MiKTeX` 或 [miktex.org](https://miktex.org/download) |
| `poppler-utils` | 最新版 | `brew install poppler` | `sudo apt install poppler-utils` | `winget install oschwartz10612.poppler` 或 [poppler releases](https://github.com/oschwartz10612/poppler-windows/releases) |

**Python matplotlib 绘图**

| 工具 | 版本要求 | 安装方式 |
|------|---------|---------|
| `python3` | ≥ 3.8 | 系统自带或 `brew install python` / `winget install Python.Python.3` |
| `matplotlib` | ≥ 3.5 | `pip install matplotlib` |
| `numpy` | ≥ 1.20（可选） | `pip install numpy` |
| `pandas` | ≥ 1.3（可选） | `pip install pandas` |

**中文字体**

| 字体 | macOS | Ubuntu / Debian | Windows |
|------|-------|-----------------|---------|
| PingFang SC | 系统自带 | — | — |
| Microsoft YaHei（微软雅黑） | — | — | 系统自带（Windows Vista+） |
| SimHei（黑体） | — | — | 系统自带 |
| Source Han Sans CN（思源黑体） | `brew install --cask font-source-han-sans` | `sudo apt install fonts-noto-cjk` | [手动下载](https://github.com/adobe-fonts/source-han-sans/releases) |

**可选工具**

| 工具 | 用途 | 安装方式 |
|------|------|---------|
| `latexmk` | 自动 LaTeX 编译 | TeX Live 自带 |
| `ImageMagick` | 图片格式转换 | `brew install imagemagick` |
| `Ghostscript` | PDF 处理 | `brew install ghostscript` |

---

### writing-style-check

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| `python3` | ≥ 3.9 | 仅使用标准库，无需额外安装第三方包 |

---

### draft-placeholder-filler

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| 无额外依赖 | - | 仅依赖通用工具 `curl` 与 `tar` 进行安装 |

---

### ppt-svg-designer

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| `python3` | ≥ 3.9 | 校验脚本仅使用标准库 |
| `inkscape` | 1.x（可选） | 生成 PNG 预览；未安装时仍可完成结构校验 |


---

### ppt-page-selector

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| 无额外依赖 | - | 只读本地资源库清单与 SVG；绘制与验收由 `ppt-svg-designer` 承担 |

---

## License

MIT
