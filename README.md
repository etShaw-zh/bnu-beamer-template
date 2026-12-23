# BNU Academic Beamer Template

北京师范大学（BNU）16:9 中文学术答辩与汇报 Beamer 模板项目（支持开题报告、中期考核、预答辩、学位答辩与学术会议汇报）。将校级视觉主题（`BNU.sty`）与通用学术卡片版式宏包（`academic-cards.sty`）解耦，便于跨学校、跨汇报场景复用。

## 目录结构

```text
bnu-beamer-template/
├── README.md            # 使用说明与宏速查
├── .gitignore
├── .latexmkrc           # 默认使用 XeLaTeX 输出至 build/
├── BNU.sty              # 北京师范大学 Beamer 主题（校色、页眉导航、页脚与水印）
├── academic-cards.sty   # 通用学术卡片与版式宏包（可脱离 BNU.sty 独立复用）
├── main.tex             # 11 页脱敏骨架示例（覆盖常用学术汇报版式与文内嵌标引文）
└── pic/                 # 校徽与三色校名矢量 PDF
    ├── bnu_emblem.pdf
    ├── BNU_name_blue.pdf
    ├── BNU_name_red.pdf
    └── BNU_name_white.pdf
```

## 编译与使用

### 本地编译（推荐 `latexmk`）

```bash
latexmk main.tex        # 输出 build/main.pdf
latexmk -C              # 清理构建产物
```

也可直接调用 `xelatex main.tex`（建议编译两遍以更新页码与导航条）。

### Overleaf 使用

1. 将整个模板目录打包上传或导入为 Overleaf 新项目；
2. 在 **Menu → Settings → Compiler** 中选择 **`XeLaTeX`**；
3. 主文档设置为 `main.tex`。

## `BNU.sty` 主题选项

| 选项 / 命令 | 说明 |
|---|---|
| `\usepackage[nosectionpage]{BNU}` | 关闭每节开头自动插入的章节过渡页 |
| `\usepackage[nowatermark]{BNU}` | 关闭正文页右下角的校徽水印 |
| `\BNUname[<width>]` | 插入师大蓝矢量校名（默认宽 `6.4cm`） |
| `\BNUemblem[<width>]` | 插入矢量校徽（默认宽 `1.6cm`） |

## `academic-cards.sty` 常用宏速查

| 命令 | 说明 |
|---|---|
| `\key{文本}` | 主色加粗强调 |
| `\tagbadge[色名]{文本}` | 圆角小徽章标签（**请勿嵌套在 TikZ `\node` 内**） |
| `\card[底色]{宽度}{内容}` | 圆角填充卡片（默认底色 `softblue`） |
| `\topcard[色名]{宽度}{标题}{正文}` | 顶边色条白底卡片（默认色 `teal`） |
| `\step{01}{标题}{说明}` | 大号序号步骤条目（说明文字默认使用 `subtext` 深灰） |
| `\takeaway{结论}` | 底部左侧竖条核心结论（建议控制为单行防折行溢出） |
| `\source{来源}` | 底部小字文献与口径来源说明（使用 `muted` 浅灰） |
| `\items{...}` | 宽松 `itemize` 列表 |

> **复用与对比度提示**：`academic-cards.sty` 对 `bnublue` / `bnulight` 使用 `\providecolor` 兜底，更换其他高校主题或普通 Beamer 主题时可直接拷贝使用。灰度采用三层语义：`navy`（`black!90`，主标题与正文）、`subtext`（`black!80`，卡片说明与应对措施）、`muted`（`black!58`，仅限 `\source` 底注、图注与辅助小字）；正式答辩推荐在对应要点或图题处就地标注核心文献，无需单设末尾参考文献罗列页。

## 示例页目录（`main.tex` 共 11 页）

| 页码 | 版式类型 |
|---|---|
| P1 | 封面页（`plain`） |
| P2 | 2×2 汇报路径卡片 |
| P3 | 研究背景（左大标题钩子 + 右双堆叠卡片） |
| P4 | 研究问题与总体目标（顶横条 + 三栏 `topcard`） |
| P5 | 核心概念界定（概念谱系横条 + 左文右图） |
| P6 | 文献综述（一）：双栏图文 1-to-1 对齐 |
| P7 | 文献综述（二）：显式 `(x,y)` 坐标 TikZ 流程图 |
| P8 | 总体研究架构与技术路线（双轨 TikZ 框图） |
| P9 | 研究方法：公式 + 四栏嵌套模型卡片（$M_0$–$M_3$） |
| P10 | 研究重难点与应对策略（三栏内分隔卡片） |
| P11 | 结束致谢页（`plain`） |
