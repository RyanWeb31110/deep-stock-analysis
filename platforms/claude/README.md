# Claude 平台 · Value Investing Skill

面向 **Claude Code / Claude.ai / Claude Agent SDK** 的价值投资分析 Skill。

## 安装

把 skill 目录复制到你的 Claude skills 目录：

```bash
cp -r value-investing ~/.claude/skills/
```

## 使用

安装后，在对话中自然提出分析请求即可自动触发，例如：

- "用价值投资框架分析贵州茅台"
- "帮我分析一下苹果公司的投资价值"
- "Analyze Tencent with the Buffett-style framework"

Claude 会读取 `value-investing/SKILL.md`，按其指引加载 `references/` 下的模板，输出完整的十三章分析。

## 结构

```
value-investing/
├── SKILL.md                          # Skill 入口（含 frontmatter 触发描述）
└── references/
    ├── value-analysis-zh.md          # 中文分析模板
    ├── value-analysis-en.md          # 英文分析模板
    └── multi-market-guide.md         # 多市场口径指南
```

`references/` 下的模板与仓库根目录 [`../../prompts/`](../../prompts/) 内容一致，是 skill 的自包含副本，便于独立分发。

## 触发机制说明

Claude 通过扫描 `SKILL.md` 开头 YAML frontmatter 中的 `description` 字段进行语义匹配来决定何时自动加载本 skill。这是 Claude 系产品专有的约定，其他平台（如 Codex）不识别该格式——通用提示词请直接使用仓库根目录的 [`prompts/`](../../prompts/)。
