# AI设置

## 概述

AITuberKit与多个AI服务合作，实现角色的对话能力。本页介绍AI设置的基本内容和支持的AI服务。

**环境变量**:

```bash
# AI服务选择
# openai, anthropic, google, azure, groq, xai, cohere,
# mistralai, perplexity, fireworks, deepseek, openrouter, orcarouter, apiroute,
# lmstudio, ollama, dify, custom-api
NEXT_PUBLIC_SELECT_AI_SERVICE=openai

# 选择的AI模型名称
NEXT_PUBLIC_SELECT_AI_MODEL="gpt-6-luna"

# 是否使用自定义模型
NEXT_PUBLIC_CUSTOM_MODEL="false"

# 保留的过去消息数量
NEXT_PUBLIC_MAX_PAST_MESSAGES=10

# 调整对话随机性的温度参数（0.0-2.0，不适用于 OpenAI 的 GPT-6 系列模型）
NEXT_PUBLIC_TEMPERATURE=0.7

# 最大令牌数
NEXT_PUBLIC_MAX_TOKENS=4096
```

## 支持的AI服务

AITuberKit支持以下AI服务：

- OpenAI GPT
- Anthropic Claude
- Google Gemini
- Azure OpenAI
- xAI
- Groq
- Cohere
- Mistral AI
- Perplexity
- Fireworks
- DeepSeek
- OpenRouter
- OrcaRouter
- API Route
- LM Studio
- Ollama
- Dify
- 自定义API

使用每项服务都需要相应的API密钥。

::: tip
API密钥可能会产生使用费用。使用前请检查各服务的价格结构。
:::

## 对话设置

在AITuberKit中，与AI对话可以进行以下设置：

- **保留的过去消息数量**：设置作为对话历史保留的消息数量。消息越多，对上下文的理解越好，但API使用成本也会增加。
- **温度设置**：调整回复的随机性。值越高，回复越多样化，值越低，回复越稳定。使用 OpenAI 的 GPT-6 系列模型时，即使将推理级别设为 `none`，温度设置也不会生效。切换回支持温度设置的模型后，AITuberKit 会再次使用之前保存的值。
- **最大令牌数**：设置响应的最大令牌数。此值因使用的AI模型而异。

## 推理模式

部分AI模型可以启用推理模式（Reasoning Mode），使AI通过更深层的思考过程来生成回答。

```bash
# 启用推理模式（true/false）
NEXT_PUBLIC_REASONING_MODE=false

# 推理级别（none/minimal/low/medium/high/xhigh/max，支持的值因提供商/模型而异）
NEXT_PUBLIC_REASONING_EFFORT=none

# 推理令牌预算（用于Anthropic, Cohere, Google）
NEXT_PUBLIC_REASONING_TOKEN_BUDGET=8192

# 始终显示思考过程（true/false）
NEXT_PUBLIC_SHOW_THINKING_TEXT=false
```

### 推理级别

OpenAI 的默认模型是 `gpt-6-luna`。使用该模型时，如果关闭推理模式，AITuberKit 会明确将推理级别设为 `none` 并发送给 OpenAI。要使用推理功能，请开启推理模式，再选择 `low` 等推理级别。

在 YouTube 模式下判断是否继续对话、选择评论或生成话题时，以及从 PDF 生成幻灯片讲稿时，Luna 的推理级别固定为 `none`。更改对话的推理级别不会影响这些操作。

可选择的推理级别因模型而异。例如，Groq 的 `openai/gpt-oss-20b` 和 `openai/gpt-oss-120b` 不支持 `none`。使用这两个模型时，如果环境变量或已保存的设置将推理级别指定为 `none`，AITuberKit 会在启动时自动将其调整为 `medium`。

- **none**: 明确禁用推理
- **minimal**: 最小推理（仅限支持的模型）
- **low**: 轻度推理（高速）
- **medium**: 标准推理
- **high**: 深度推理（高精度但较慢）
- **xhigh**: 更深度推理（仅限支持的模型）
- **max**: 最大程度的推理（仅限支持的模型，v2.81.0及以后）

开启推理模式时，如果所选模型不接受已保存的推理级别，则会替换为该模型支持的值（`medium`，没有则为 `high` 等）后发送。

Ollama 的推理模型和自定义模型可选择 `none` / `low` / `medium` / `high`。

### 思考文本显示

启用"始终显示思考文本"后，可以在对话日志中显示AI的思考过程。
