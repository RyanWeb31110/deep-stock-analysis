# Codex 平台 · Value Investing Prompt 接入说明

本目录说明如何在 **OpenAI Codex / Codex CLI / Codex App** 中使用本项目的价值投资分析框架。

## 背景

本项目的核心不是某个平台专有的插件，而是仓库根目录 [`../../prompts/`](../../prompts/) 下的纯文本提示词模板：

- 中文模板：[`../../prompts/zh/value-analysis.md`](../../prompts/zh/value-analysis.md)
- 英文模板：[`../../prompts/en/value-analysis.md`](../../prompts/en/value-analysis.md)
- 多市场口径：[`../../docs/multi-market-guide.md`](../../docs/multi-market-guide.md)

Claude 版本通过 [`../claude/value-investing/SKILL.md`](../claude/value-investing/SKILL.md) 的 frontmatter description 触发；Codex 不识别 Claude 的 `SKILL.md` 格式，也不会自动扫描 `description` 决定是否加载某个目录。

因此，Codex 的最佳接入方式是：

1. **临时使用**：把完整提示词模板粘贴进 Codex 对话。
2. **项目内使用**：在目标项目中写入 `AGENTS.md`，让 Codex 在遇到股票/公司分析请求时加载本框架。
3. **后续封装**：补充 Codex CLI / App 的固定工作流示例，减少每次手动复制模板的成本。

## 推荐工作流

当用户要求 Codex 分析某只股票或公司时，按下面流程执行：

1. **确认标的信息**：提取标的名称/代码、市场/交易所、投资期限、风险偏好。缺失时先用合理默认值，必要时向用户追问。
2. **补全市场口径**：参考 [`../../docs/multi-market-guide.md`](../../docs/multi-market-guide.md)，补齐会计准则、披露来源、比较基准和市场特有风险。
3. **加载完整模板**：中文请求优先使用 [`../../prompts/zh/value-analysis.md`](../../prompts/zh/value-analysis.md)，英文请求使用 [`../../prompts/en/value-analysis.md`](../../prompts/en/value-analysis.md)。
4. **核验最新数据**：价格、估值、财报、监管公告等时效性信息必须联网或基于用户提供资料核验；无法确认的数据标注"未知"或"需要补充资料"。
5. **按十三章输出**：保持模板要求的 13 个章节，包含 Owner Earnings、内在价值、安全边际、风险反方观点和最终评级。
6. **保留投资边界**：结论必须包含"不买的理由"，并明确说明分析仅供学习研究，不构成投资建议。

## 临时用法

在正式 `AGENTS.md` 封装完成前，直接把通用模板喂给 Codex 即可：

1. 打开中文模板 [`../../prompts/zh/value-analysis.md`](../../prompts/zh/value-analysis.md) 或英文模板 [`../../prompts/en/value-analysis.md`](../../prompts/en/value-analysis.md)。
2. 替换开头【投资标的】里的 `{{ }}` 占位符，可参考 [`../../examples/`](../../examples/)。
3. 把完整模板粘贴进 Codex 对话，并要求 Codex 按模板输出完整分析。

示例投资标的块：

```text
【投资标的】
标的名称/代码：贵州茅台 (600519.SH)
市场/交易所：上交所
会计准则：中国企业会计准则（CAS）
披露/监管来源：巨潮资讯网、上交所互动平台
当前价格/估值：请自行查找最新数据
我的投资期限：10年以上
我的目标：分析标的价值
我的风险偏好：平衡偏保守
```

## 建议的 AGENTS.md 草稿

如果希望 Codex 在某个项目里自动遵循本框架，可以在目标项目根目录创建 `AGENTS.md`，并根据模板实际路径调整引用：

```md
# Value Investing Analysis Instructions

当用户要求分析股票、公司投资价值、内在价值、护城河、安全边际、长期持有价值、估值或价值投资相关问题时，使用 value-investing-prompts 框架。

## 工作方式

- 先确认标的名称/代码、市场/交易所、投资期限、风险偏好；缺失时使用合理默认值或向用户追问。
- 根据市场读取 `docs/multi-market-guide.md`，补齐会计准则、披露/监管来源、比较基准和市场特有风险。
- 中文输出读取 `prompts/zh/value-analysis.md`，英文输出读取 `prompts/en/value-analysis.md`，并严格保留十三章结构。
- 对最新价格、估值、财报、公告、监管信息和新闻进行实时核验；无法确认的数据标注"未知"或"需要补充资料"。
- 区分事实、假设、推断和观点；关键财务数据注明来源、年份和口径。
- 不给确定性收益承诺，不把分析包装成投资建议；最终结论必须包含"不买的理由"。
```

> 说明：上面的 `AGENTS.md` 是建议草稿，不是本目录当前已发布的封装文件。若要正式纳入仓库，建议单独创建并测试路径引用。

## 与 Claude Skill 的差异

| 项目 | Claude Skill | Codex |
|---|---|---|
| 触发机制 | 通过 `SKILL.md` frontmatter description 自动匹配 | 通过用户指令、项目 `AGENTS.md` 或手动粘贴模板触发 |
| 模板位置 | `value-investing/references/` 自包含副本 | 直接引用仓库根目录 `prompts/` 和 `docs/` |
| 适合场景 | 安装后自然语言触发 | 在代码仓库、研究项目或 Codex 工作流中显式调用 |
| 维护重点 | 保持 skill 自包含 | 保持路径清晰、指令可复制、输出结构稳定 |

## TODO 清单

- [x] 说明 Codex 与 Claude Skill 的触发机制差异
- [x] 补充临时手动使用方式
- [x] 提供可复制的 `AGENTS.md` 草稿
- [ ] 创建正式 `AGENTS.md` 封装文件
- [ ] 补充 Codex CLI / Codex App 的端到端使用示例
- [ ] 增加英文版 Codex 接入说明
- [ ] 建立与 `prompts/` 模板变更同步的检查清单

## 数据与安全边界

- 本框架仅用于投资分析方法学习与研究，不构成投资建议。
- 不要编造财务数据、估值倍数、价格或新闻；时效性信息必须核验。
- 如果分析需要调用付费金融数据、付费 API 或其他可能产生费用的服务，必须先本地检查参数、路径和输出，再获得用户明确二次确认。
- 如果无法联网或无法访问权威来源，应说明限制，并把相关结论降级为假设或待核验事项。

## 参考

- 通用模板：[`../../prompts/`](../../prompts/)
- 多市场指南：[`../../docs/multi-market-guide.md`](../../docs/multi-market-guide.md)
- Claude 封装（可对照参考）：[`../claude/`](../claude/)
