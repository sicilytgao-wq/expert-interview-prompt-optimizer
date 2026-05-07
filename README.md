# Expert Interview Prompt Optimizer

将专家访谈逐字稿整理为结构化、高保真、可追溯的访谈纪要的 Claude Code 插件。

## 功能

- 中文访谈逐字稿 → 结构化纪要
- 英文访谈逐字稿 → 中英双语纪要 + 中文翻译逐字稿
- 基于人工修改反馈持续优化提示词

## 安装

### 方式一：Claude Code Plugin（推荐）

```bash
claude plugins install <本仓库地址>
```

安装后，在 Claude Code 对话中提及"整理访谈纪要"或提供逐字稿路径即可自动触发。

### 方式二：仅使用提示词（无需 Claude Code）

打开 `docs/访谈纪要提示词模板.docx` 或 `docs/访谈纪要提示词模板.md`，将提示词全文复制粘贴到任意 AI 工具（ChatGPT / Claude / DeepSeek / Kimi 等）中，附上逐字稿即可。

## 目录结构

```
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── expert-interview-prompt-optimizer/
│       ├── SKILL.md          # Skill 定义
│       ├── prompt.md         # 当前基线提示词
│       └── history/          # 提示词版本归档
├── docs/
│   ├── 访谈纪要提示词模板.md
│   └── 访谈纪要提示词模板.docx
└── README.md
```

## 更新提示词

提示词支持持续自优化：当用户对 AI 生成的纪要提出修改意见后，Skill 会自动分析差异、归因、并更新 prompt.md（旧版本自动归档到 history/）。

## 适用场景

- 管理咨询访谈整理
- 行业专家访谈纪要
- 尽职调查访谈记录
- 用户研究访谈整理
