# 提示词写法的依据

2026-12-17 查阅。以下是编写规则的依据，日常生成无需逐项引用。模型指南用于调整表达，不决定目标项目的事实或权限。

## OpenAI 官方资料

| 资料 | 在这里怎样用 |
| --- | --- |
| [Using GPT-6.3 · Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra#prompting-best-practices) | 以现有输入为起点，保留依赖的规范和格式。给接收者判断空间，允许依据证据修正假设。遇到局部阻断时，可要求继续完成独立部分并交代缺口。 |
| [Prompt engineering · Prompting current models](https://developers.openai.com/api/docs/guides/prompt-engineering) | 用目标、可验证的结果和自主决策范围组织信息。只加入当前任务确实需要的上下文。 |
| [Prompt generation](https://developers.openai.com/api/docs/guides/prompt-generation) | 借鉴用一组指令将任务描述整理成提示词的做法。已有复杂提示词尽可能保留有效结构、条件和示例。 |
| [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | 利用 Codex 在启动时发现项目指令的机制，让使用者在这个目录开新会话即可工作。 |

## 开源项目对照

- [linshenkx/prompt-optimizer · Context Mode](https://github.com/linshenkx/prompt-optimizer/blob/develop/docs/user/context-mode_en.md) 将历史消息、变量等放入优化上下文。这里借鉴区分背景与本次改写对象的做法，按需从目标项目核实情况。
- [Samuel-Shek/prompt-optimizer-skill](https://github.com/Samuel-Shek/prompt-optimizer-skill) 示范如何把口语化需求整理成可复制的提示词并处理缺失信息。这里把生成提示词设为固定职责，输入已经清楚时也不转入执行。

## 本项目的选择

生成提示词时只读收集、只返回提示词、区分设计与实施权限以及保留工作区现状，来自本项目用途。直接审查或维护 zane-prompt 本身的请求按 [项目规则](AGENTS.md) 处理。没有安装上述开源项目，也没有将它们的说明当作模型官方要求。

如需适配新版本，从 [OpenAI 模型指南](https://developers.openai.com/api/docs/guides/latest-model) 核实具体型号和适用场景。评估写法变化时，沿用同一模型和推理设置，对照 [README 中的场景](README.md#检查输出) 看是否更准确地保留了意图、事实和边界。一次示例不能证明长期效果。
