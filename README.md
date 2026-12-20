# JZM 的 Codex 技能集

两个技能可以独立安装，也可以配合使用。例如，先把实验讨论整理成笔记，再结合代码、数据和截图撰写课程报告。

| 技能 | 适合的任务 | 输出 |
| --- | --- | --- |
| [jzm-document-skill](./jzm-document-skill/) | 根据题目、代码、图表和实验数据撰写或修改中文报告 | Word、PDF、PDF + Word 或自选格式 |
| [obsidian-notes](./obsidian-notes/) | 转换单条回答、整理多轮讨论或课件，保留公式、推导和例子 | 可一次复制的 Markdown 源码或 `.md` 文件 |

## 安装

在 Codex 对话中发送下面的请求。只安装一个技能时，保留对应的目录名即可。

```text
$skill-installer 请从 vibrant700/jzmskill4convenience 的 codex/initial-skill 分支安装 jzm-document-skill 和 obsidian-notes。
```

也可以下载并解压仓库，把需要的技能文件夹完整复制到 `~/.codex/skills/`。如果设置了 `CODEX_HOME`，则复制到该目录下的 `skills/`。安装后的目录结构如下。

```text
skills/
├── jzm-document-skill/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/examples/
└── obsidian-notes/
    ├── SKILL.md
    └── agents/openai.yaml
```

**旧版用户**如果曾将整个仓库放进 `skills/jzm-document-skill/`，更新时请按上图分别放置两个子目录，确保每个技能目录下都能直接看到 `SKILL.md`。

## jzm-document-skill · 中文报告与课程作业

这个技能只在你显式输入 `$jzm-document-skill` 时启用。请附上题目和已有材料。技能会按所选模式读取对应的[内置范文](./jzm-document-skill/references/examples/)，参考其结构、措辞和排版。数据、分析和结论以本次材料为准。

| 模式 | 适用场景 | 写作方式 |
| --- | --- | --- |
| 流程梳理式 | 实验报告、算法实现 | 按步骤说明做了什么、为什么这样做、结果如何，可选是否加入关键函数说明 |
| 全问答式 | 分题作业、习题解答 | 按题号和子问题逐项作答，给出推导或证据 |
| 融合式 | 综合实验、课程项目 | 围绕任务或实验主题串联方法、结果、原理与局部问答 |

可以在一句话里指定模式和输出格式。下面三条示例分别对应三种模式，任选一条使用。

```text
$jzm-document-skill 根据我上传的代码和实验截图写报告，采用流程梳理式，加入关键函数说明，输出 Word。
```

```text
$jzm-document-skill 按全问答式完成这份作业，保留题号和公式推导，输出 PDF。
```

```text
$jzm-document-skill 用融合式整理这次对比实验，结合训练曲线解释结果，同时输出 PDF 和 Word。
```

没有指定的选项会按需询问。只有流程梳理式会额外询问是否加入函数说明。也可以指定 Markdown、LaTeX 或 HTML 等格式。运行环境需能读取 DOCX 范文、检查版面并生成所选格式。详见[报告技能说明](./jzm-document-skill/SKILL.md)。

## obsidian-notes · 对话与课件笔记

在已有讲解、讨论或课件的对话中发送以下任一指令。`md` 不区分大小写，`转 MD` 和 `转md` 效果相同。单独输入 `$obsidian-notes` 默认执行 `整理md`。

| 指令 | 处理范围 | 交付方式 |
| --- | --- | --- |
| `转md` | 只转换上一条回答，保留原有顺序和细节 | 一个可直接复制的代码块 |
| `整理md` | 汇总当前主题，合并重复内容，保留关键推导、例子和更正后的结论 | 一个按标题分节的代码块 |
| `存md` | 优先保存上一条完整笔记，否则先整理当前主题 | 一个 UTF-8 编码的 `.md` 文件和文件链接 |

例如，想把几轮讨论整理成一份笔记，可以这样指定范围和文件名。

```text
$obsidian-notes 整理本次关于 PPO 的讨论，保留优势函数的推导和裁剪示例，存为 PPO.md。
```

只想保存上一条回答时，可以直接发送下面这句。

```text
把上一条转md，存为 PPO.md
```

笔记使用 `$...$` 和 `$$...$$` 表示公式，使用原生 Markdown 表格和 Mermaid 流程图。复制时点击代码块的复制按钮，把正文粘贴到 Obsidian。保存文件时默认写入当前工作区的交付目录，如需直接写入某个 Obsidian 仓库，请明确指定目标目录。详见[笔记技能说明](./obsidian-notes/SKILL.md)。

## 其他资料

[代码规范.txt](./代码规范.txt) 汇总了目录组织、命名、函数设计、注释、排版和 Git 协作约定。
