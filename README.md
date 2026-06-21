# 股票价值深度分析 · Deep Stock Analysis

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

一套**巴菲特式价值投资**的结构化分析提示词模板，帮助你用"长期企业所有者"的视角，对一家公司做深入、严谨、可验证的价值分析——重在看懂生意、护城河与安全边际，而非预测短期股价。支持 **A股、港股、美股**，并附带可直接安装的 **Claude Skill**。

> 中文 | [English](#english)

## 这是什么

把一只股票丢给 AI，常常得到一堆吹捧多头逻辑、缺乏数据来源、回避风险的"分析"。本项目提供一份经过打磨的提示词，强制 AI：

- 像**收购整家企业**一样思考，而非预测短期股价
- 区分**事实、假设、推断、观点**，不编造数据
- 覆盖**生意理解、护城河、管理层、财务质量、Owner Earnings、内在价值、安全边际、风险反方观点**等 13 个章节
- 结论必须包含**"不买的理由"**，重点关注**永久性资本损失**

## 目录结构

```
deep-stock-analysis/

├── prompts/                      # 通用内核（纯文本，任何模型可用）
│   ├── zh/value-analysis.md      # 中文完整模板
│   └── en/value-analysis.md      # 英文完整模板
├── examples/                     # A股/港股/美股 填参示例
├── docs/
│   └── multi-market-guide.md     # 多市场差异指南
├── platforms/                    # 各平台接入封装
│   ├── claude/value-investing/   # Claude Skill（可直接安装）
│   └── codex/                    # Codex 接入说明
├── LICENSE
└── README.md
```

> `prompts/` 是与平台无关的通用内核；`platforms/` 下按平台分别维护封装方式。

## 快速开始

### 方式一：直接用提示词

1. 打开 [`prompts/zh/value-analysis.md`](./prompts/zh/value-analysis.md)
2. 替换开头【投资标的】里的 `{{ }}` 占位符（参考 [`examples/`](./examples/)）
3. 把完整内容发给任意支持联网的大模型（Claude、GPT、Gemini 等）

### 方式二：作为 Claude Skill 安装

把 Claude skill 目录复制到你的 Claude skills 目录：

```bash
cp -r platforms/claude/value-investing ~/.claude/skills/
```

之后在对话中说"用价值投资框架分析贵州茅台"即可自动触发。详见 [`platforms/claude/`](./platforms/claude/)。

## 平台兼容性

| 平台 | 接入方式 | 状态 |
|---|---|---|
| Claude（Code / claude.ai / Agent SDK） | 安装 [`platforms/claude/`](./platforms/claude/) 下的 Skill，自动触发 | ✅ 可用 |
| Codex / GPT / Gemini 等 | 直接使用 [`prompts/`](./prompts/) 模板；Codex 可参考 [`platforms/codex/`](./platforms/codex/) | 📝 接入说明已补充 |

> Skill 的自动触发依赖 Claude 专有的 `SKILL.md` 格式，其他平台不识别。但 `prompts/` 下的模板是纯文本，任何模型都能直接使用。

## 多市场支持

模板的分析框架与市场无关，但披露规则、会计准则、比较基准不同。详见 [多市场使用指南](./docs/multi-market-guide.md)：

| 市场 | 会计准则 | 披露来源 | 比较基准 |
|---|---|---|---|
| 美股 | US GAAP | SEC EDGAR | 标普500 |
| 港股 | IFRS/HKFRS | 披露易 | 恒生指数 |
| A股 | 中国企业会计准则 | 巨潮资讯网 | 沪深300 |

## 免责声明

本项目仅用于投资分析**方法**的学习与研究，**不构成任何投资建议**。AI 生成内容可能包含错误或过时数据，请务必自行核实并独立决策。投资有风险，决策需谨慎。

## 贡献

欢迎提交 Issue 和 PR：补充其他市场的差异说明、优化模板章节、翻译成更多语言。

## 社区交流

欢迎扫码加入「AI 工具交流」群，一起讨论 AI 投研工具与提示词工程：

<img src="./docs/resource/wechat-group-qr.png" alt="AI 工具交流微信群二维码" width="240" />

> 群二维码可能定期更新，若已过期请提交 Issue 提醒维护者刷新。

## 许可证

[MIT](./LICENSE)

---

<a name="english"></a>

# Deep Stock Analysis (English)

A structured **Buffett-style value investing** prompt template that helps you analyze a company as a long-term business owner — rigorously, verifiably, and without hype. Works for **A-share, Hong Kong, and US markets**, and ships with an installable **Claude Skill**.

## What it does

Hand a stock to an AI and you often get hype-filled, source-less "analysis" that dodges risk. This prompt forces the AI to:

- Think like **acquiring the whole business**, not predicting short-term price
- Separate **facts, assumptions, inferences, and opinions**; never fabricate data
- Cover 13 sections: business understanding, moat, management, financial quality, owner earnings, intrinsic value, margin of safety, and the bear case
- Always include **reasons NOT to buy**, focusing on **permanent loss of capital**

## Quick Start

**Use the prompt directly:** open [`prompts/en/value-analysis.md`](./prompts/en/value-analysis.md), replace the `{{ }}` placeholders in the Investment Target block (see [`examples/`](./examples/)), and send it to any web-enabled LLM.

**Install as a Claude Skill:**

```bash
cp -r platforms/claude/value-investing ~/.claude/skills/
```

Then say "analyze Apple with the value investing framework" to trigger it. Other platforms (Codex, GPT, Gemini) can use the plain-text templates in [`prompts/`](./prompts/) directly — see [`platforms/codex/`](./platforms/codex/).

## Disclaimer

This project is for **educational and research purposes only** and does **NOT constitute investment advice**. AI-generated content may contain errors or stale data — always verify independently. Invest at your own risk.

## License

[MIT](./LICENSE)
