# Codex 平台 · 待补充 🚧

> 本目录为 **OpenAI Codex** 平台的接入封装预留，内容待维护者补充。

## 背景

Codex 不识别 Claude 的 `SKILL.md` 格式，没有"扫描 description 自动触发"的机制。
但仓库根目录 [`../../prompts/`](../../prompts/) 下的提示词模板是纯文本，**任何模型都能直接用**。
本目录的目标，是把这些通用模板包装成 Codex 习惯的接入方式。

## 计划放什么（TODO）

- [ ] `AGENTS.md` —— 引导 Codex 在分析股票时使用 `prompts/` 模板的指令文件
- [ ] 接入示例 —— 展示如何在 Codex CLI / 配置中调用本框架
- [ ] 与 Claude skill 的差异说明

## 临时用法（在适配完成前）

直接把根目录模板内容喂给 Codex 即可：

1. 打开 [`../../prompts/zh/value-analysis.md`](../../prompts/zh/value-analysis.md)（或英文版）
2. 替换开头【投资标的】里的 `{{ }}` 占位符（参考 [`../../examples/`](../../examples/)）
3. 粘贴进 Codex 对话，或写入项目的 `AGENTS.md`

## 参考

- 通用模板：[`../../prompts/`](../../prompts/)
- 多市场指南：[`../../docs/multi-market-guide.md`](../../docs/multi-market-guide.md)
- Claude 封装（可对照参考）：[`../claude/`](../claude/)
