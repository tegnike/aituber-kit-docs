# AI服务设置

## 概述

在AITuberKit中，您可以选择并使用各种AI服务（OpenAI、Anthropic、Google Gemini等）。这些设置允许您选择要使用的AI服务和模型，设置API密钥等。

## 支持的AI服务

AITuberKit支持以下AI服务：

![AI服务设置](/images/ai_settings_m4d8q.webp)

- OpenAI - 提供GPT-6.1、GPT-6、GPT-5.6、GPT-5.5、GPT-5.4等高性能模型
- Anthropic - 提供Claude Fable 5、Claude Opus 5、Claude Sonnet 5、Claude 4系列等
- Google Gemini - 提供Gemini 4、Gemini 3、Gemini 2.5系列等
- Azure OpenAI - Azure平台上的OpenAI模型
- xAI - 提供Grok模型
- Groq - 提供专注于快速推理的各种模型
- Cohere - 提供Command-R系列
- Mistral AI - 提供Mistral Large、Open Mistral等
- Perplexity - 提供Agent API的预设（fast〜xhigh）
- Fireworks - 提供Llama、Mixtral等的优化实现
- DeepSeek - 提供DeepSeek V4系列
- OpenRouter - 提供广泛的模型
- OrcaRouter - 提供广泛的模型（v2.79.0及以后）
- API Route - 通过OpenAI兼容API提供广泛的模型（v2.79.0及以后）
- LM Studio - 提供本地LLM执行环境
- Ollama - 提供本地LLM执行环境
- Dify - 自定义聊天机器人构建平台
- 自定义API - 使用自己的API

大多数AI服务都提供预定义的模型选择，但如果您想使用自定义模型，请启用"使用自定义模型"。

### 模型选择图标

在模型选择框中，模型名称旁边可能会显示表示支持功能的表情符号。

| 图标 | 含义 |
| --- | --- |
| 📷 | 支持图像输入 |
| 🔍 | 支持搜索。目前会显示在支持搜索接地的 Google Gemini 模型上 |
| 💡 | 支持推理。可能适用推理努力等级或推理 token 预算 |

## OpenAI

```bash
# OpenAI API密钥
OPENAI_API_KEY=sk-...
```

**支持的模型**:

- gpt-6.1-sol
- gpt-6.1-terra
- gpt-6-astra
- gpt-6-sol
- gpt-6-luna
- gpt-5.6
- gpt-5.6-sol
- gpt-5.6-terra
- gpt-5.6-luna
- gpt-5.5
- gpt-5.5-2026-04-23
- gpt-5.4-pro
- gpt-5.4-pro-2026-03-05
- gpt-5.4
- gpt-5.4-2026-03-05
- gpt-5.4-mini（默认）
- gpt-5.4-mini-2026-03-17
- gpt-5.4-nano
- gpt-5.4-nano-2026-03-17
- gpt-5.3-chat-latest
- gpt-5.3-codex
- gpt-5.2-pro
- gpt-5.2-pro-2025-12-11
- gpt-5.2-chat-latest
- gpt-5.2
- gpt-5.2-2025-12-11
- gpt-5.2-codex
- gpt-5.1-codex-mini
- gpt-5.1-codex
- gpt-5.1-codex-max
- gpt-5.1-chat-latest
- gpt-5.1
- gpt-5.1-2025-11-13
- gpt-5-pro
- gpt-5-pro-2025-10-06
- gpt-5
- gpt-5-2025-08-07
- gpt-5-mini
- gpt-5-mini-2025-08-07
- gpt-5-nano
- gpt-5-nano-2025-08-07
- gpt-5-codex
- gpt-5-chat-latest
- gpt-4.1
- gpt-4.1-2025-04-14
- gpt-4.1-mini
- gpt-4.1-mini-2025-04-14
- gpt-4.1-nano
- gpt-4.1-nano-2025-04-14
- gpt-4o
- gpt-4o-2024-05-13
- gpt-4o-2024-08-06
- gpt-4o-2024-11-20
- gpt-4o-mini
- gpt-4o-mini-2024-07-18
- gpt-3.5-turbo
- gpt-3.5-turbo-0125
- gpt-3.5-turbo-1106
- o4-mini
- o4-mini-2025-04-16
- o3
- o3-2025-04-16
- o3-mini
- o3-mini-2025-01-31
- o1
- o1-2024-12-17

**获取API密钥**:
可以从[OpenAI的API keys页面](https://platform.openai.com/account/api-keys)获取API密钥。

## Anthropic

```bash
# Anthropic API密钥
ANTHROPIC_API_KEY=sk-ant-...
```

**支持的模型**:

- claude-fable-5-2
- claude-fable-5-1
- claude-fable-5
- claude-opus-5-5
- claude-opus-5
- claude-sonnet-5-5
- claude-sonnet-5
- claude-haiku-5-5
- claude-opus-4-8
- claude-opus-4-7
- claude-opus-4-6
- claude-sonnet-4-6（默认）
- claude-opus-4-5
- claude-opus-4-5-20251101
- claude-opus-4-1
- claude-opus-4-1-20250805
- claude-opus-4-0
- claude-opus-4-20250514
- claude-sonnet-4-5
- claude-sonnet-4-5-20250929
- claude-sonnet-4-0
- claude-sonnet-4-20250514
- claude-haiku-4-5
- claude-haiku-4-5-20251001
- claude-3-haiku-20240307

::: tip 推理模式（v2.81.0及以后）
claude-sonnet-4-6 / claude-opus-4-6 及之后的模型通过推理级别而不是推理令牌预算来调整思考量。claude-fable-5系列、claude-opus-5-5、claude-sonnet-5-5 始终会思考，即使关闭推理模式也无法禁用思考。claude-opus-5、claude-sonnet-5、claude-haiku-5-5 默认会思考，关闭推理模式后会禁用思考。
:::

**获取API密钥**:
可以从[Anthropic控制台](https://console.anthropic.com)获取API密钥。

## Google Gemini

```bash
# Google Gemini API密钥
GOOGLE_API_KEY=...
```

**支持的模型**:

- gemini-4-hydrogen
- gemini-4-argon
- gemini-4-carbon
- gemini-3.8-flash
- gemini-3.7-flash
- gemini-3.6-flash
- gemini-3.5-flash
- gemini-3.5-flash-lite
- gemini-3.1-pro-preview
- gemini-3.1-pro-preview-customtools
- gemini-3.1-flash-image-preview
- gemini-3.1-flash-lite-preview
- gemini-3.1-flash-tts-preview
- gemini-3-pro-preview
- gemini-3-pro-image-preview
- gemini-3-flash-preview
- gemini-2.5-pro
- gemini-2.5-flash（默认）
- gemini-2.5-flash-image
- gemini-2.5-flash-lite
- gemini-2.5-flash-preview-tts
- gemini-2.5-pro-preview-tts
- gemini-2.5-flash-native-audio-latest
- gemini-2.5-flash-native-audio-preview-09-2025
- gemini-2.5-flash-native-audio-preview-12-2025
- gemini-2.5-computer-use-preview-10-2025
- gemini-2.0-flash
- gemini-2.0-flash-001
- gemini-2.0-flash-lite
- gemini-2.0-flash-lite-001
- gemini-pro-latest
- gemini-flash-latest
- gemini-flash-lite-latest
- deep-research-pro-preview-12-2025
- nano-banana-pro-preview
- gemini-nano-banana-2.1
- aqa
- gemini-robotics-er-1.5-preview
- gemma-3-1b-it
- gemma-3-4b-it
- gemma-3n-e4b-it
- gemma-3n-e2b-it
- gemma-3-12b-it
- gemma-3-27b-it

**获取API密钥**:
可以从[Google AI Studio](https://aistudio.google.com/app/apikey?hl=zh)获取API密钥。

#### Google搜索接地功能

使用Google Gemini，您可以使用"搜索接地"功能，该功能在生成AI响应时利用实时网络搜索。
搜索会作为Google搜索工具传递给模型，是否实际执行搜索由模型判断。
动态阈值（`NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD`）是面向Gemini 1.5的设置。它对当前支持的模型无效，从v2.79.0起不再发送到服务器。

```bash
# 启用搜索接地功能
NEXT_PUBLIC_USE_SEARCH_GROUNDING=true
# 搜索接地功能的动态阈值（面向Gemini 1.5，当前支持的模型不使用）
NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD=0.3
```

::: tip
搜索接地功能适用于Google Gemini 4系列、Gemini 3系列（3〜3.8）、Gemini 2.5系列和Gemini 2.0 Flash模型。
:::

## Azure OpenAI

```bash
# Azure OpenAI API密钥
AZURE_API_KEY=...
# Azure OpenAI端点
AZURE_ENDPOINT="https://RESOURCE_NAME.openai.azure.com/openai/deployments/DEPLOYMENT_NAME/chat/completions?api-version=API_VERSION"
```

**获取API密钥**:
可以从[Azure门户](https://portal.azure.com/#view/Microsoft_Azure_AI/AzureOpenAI/keys)获取API密钥。

## xAI

```bash
# xAI API Key
XAI_API_KEY=...
```

**支持的模型**:

- grok-4.7
- grok-4.6
- grok-4.5
- grok-4.3
- grok-4.20-0309-reasoning
- grok-4.20-0309-non-reasoning（默认）
- grok-4.20-multi-agent-0309
- grok-build-0.1

::: tip 模型迁移（v2.81.0及以后）
grok-4、grok-4-fast系列、grok-4-1-fast系列、grok-3系列和 grok-code-fast-1 已从模型列表中移除。之前选择了这些模型的设置会自动切换到默认模型（作为自定义模型手动输入的情况除外）。
:::

**获取API密钥**:
可以从[xAI仪表板](https://x.ai/api)获取API密钥。

## Groq

```bash
# Groq API密钥
GROQ_API_KEY=...
```

**支持的模型**:

- llama-3.1-8b-instant
- llama-3.3-70b-versatile（默认）
- openai/gpt-oss-120b
- openai/gpt-oss-20b
- groq/compound
- groq/compound-mini
- meta-llama/llama-4-scout-17b-16e-instruct
- meta-llama/llama-prompt-guard-2-22m
- meta-llama/llama-prompt-guard-2-86m
- openai/gpt-oss-safeguard-20b
- qwen/qwen3-32b
- qwen/qwen3.6-27b

**获取API密钥**:
可以从[Groq仪表板](https://console.groq.com/keys)获取API密钥。

## Cohere

```bash
# Cohere API密钥
COHERE_API_KEY=...
```

**支持的模型**:

- command-a-03-2025（默认）
- command-a-reasoning-08-2025
- command-a-vision-07-2025
- command-r7b-12-2024
- command-r-plus-04-2024
- command-r-plus
- command-r-08-2024
- command-r-03-2024
- command-r
- command
- command-nightly
- command-light
- command-light-nightly

**获取API密钥**:
可以从[Cohere仪表板](https://dashboard.cohere.com/api-keys)获取API密钥。

## Mistral AI

```bash
# Mistral AI API密钥
MISTRALAI_API_KEY=...
```

**支持的模型**:

- ministral-3b-latest
- ministral-8b-latest
- ministral-14b-latest
- mistral-large-latest（默认）
- mistral-medium-latest
- mistral-medium-3
- mistral-large-2512
- mistral-medium-2508
- mistral-medium-2505
- mistral-small-2506
- pixtral-large-latest
- mistral-medium-3.5
- mistral-small-latest
- mistral-small-2603
- magistral-medium-latest
- magistral-small-latest
- magistral-medium-2509
- magistral-small-2509
- zai-glm-latest
- zai-glm-5-3
- zai-glm-5-3-flash
- zai-glm-5

::: tip 推理模式（v2.81.0及以后）
mistral-small-latest / mistral-small-2603 可选择 `none` / `high` 推理级别，zai-glm系列可选择 `low` / `high` / `max`。magistral系列始终会推理，因此不会发送推理级别。
:::

**获取API密钥**:
可以从[Mistral AI仪表板](https://console.mistral.ai/api-keys/)获取API密钥。

## Perplexity

```bash
# Perplexity API密钥
PERPLEXITY_API_KEY=...
```

**支持的模型**:

- fast
- low（默认）
- medium
- high
- xhigh
- perplexity/sonar

::: tip 迁移到Agent API（v2.81.0及以后）
Sonar API已于2026年9月27日终止，因此现在将Agent API的预设（`fast` / `low` / `medium` / `high` / `xhigh`）作为模型来选择。之前选择了Sonar模型的设置会按下表自动迁移。

| 之前的模型 | 迁移目标 |
| --- | --- |
| sonar | fast |
| sonar-pro | low |
| sonar-reasoning / sonar-reasoning-pro | medium |
| sonar-deep-research | high |
:::

**获取API密钥**:
可以从[Perplexity仪表板](https://www.perplexity.ai/settings/api)获取API密钥。

## Fireworks

```bash
# Fireworks API密钥
FIREWORKS_API_KEY=...
```

**支持的模型**:

- accounts/fireworks/models/deepseek-v4p1-flash（默认）
- accounts/fireworks/models/deepseek-v3
- accounts/fireworks/models/llama-v3p3-70b-instruct
- accounts/fireworks/models/llama-v3p2-3b-instruct
- accounts/fireworks/models/llama-v3p1-405b-instruct
- accounts/fireworks/models/llama-v3p1-8b-instruct
- accounts/fireworks/models/mixtral-8x7b-instruct
- accounts/fireworks/models/mixtral-8x22b-instruct
- accounts/fireworks/models/mixtral-8x7b-instruct-hf
- accounts/fireworks/models/qwen2p5-coder-32b-instruct
- accounts/fireworks/models/qwen2p5-72b-instruct
- accounts/fireworks/models/qwen-qwq-32b-preview
- accounts/fireworks/models/qwen2-vl-72b-instruct
- accounts/fireworks/models/llama-v3p2-11b-vision-instruct
- accounts/fireworks/models/qwq-32b
- accounts/fireworks/models/yi-large
- accounts/fireworks/models/kimi-k2-instruct
- accounts/fireworks/models/kimi-k2-thinking
- accounts/fireworks/models/kimi-k2p6
- accounts/fireworks/models/minimax-m2

::: tip 模型迁移（v2.81.0及以后）
之前选择了 `accounts/fireworks/models/kimi-k2p5` 的设置会自动迁移到 `accounts/fireworks/models/kimi-k2p6`。
:::

**获取API密钥**:
可以从[Fireworks仪表板](https://fireworks.ai/account/api-keys)获取API密钥。

## DeepSeek

```bash
# DeepSeek API密钥
DEEPSEEK_API_KEY=...
```

**支持的模型**:

- deepseek-flash（默认）
- deepseek-v4-flash
- deepseek-v4-pro
- deepseek-v4-flash-vision-exp

::: tip 模型与推理模式（v2.80.0及以后）
`deepseek-chat` 和 `deepseek-reasoner` 已停用，之前选择了它们的设置会自动迁移到 `deepseek-flash`。从 `deepseek-reasoner` 迁移时会启用推理模式。

当前的模型默认会思考。关闭推理模式会禁用思考，开启后可从 `high` / `max` 中选择推理级别。
:::

**获取API密钥**:
可以从[DeepSeek平台](https://platform.deepseek.com/api_keys)获取API密钥。

## OpenRouter

```bash
# OpenRouter API Key
OPENROUTER_API_KEY=...
```

**支持的模型**:

请参阅[OpenRouter Models](https://openrouter.ai/models)。

**获取API密钥**:
可以从[OpenRouter仪表板](https://openrouter.ai/keys)获取API密钥。

## OrcaRouter（v2.79.0及以后）

```bash
# OrcaRouter API密钥
ORCAROUTER_API_KEY=...
```

OrcaRouter作为OpenAI兼容的提供商注册，通过Chat Completions API（`/v1/chat/completions`）通信。

**支持的模型**:

请直接输入模型标识符（例如：`openai/gpt-4o-mini`、`anthropic/claude-sonnet-4`）。可用模型请参阅[OrcaRouter](https://www.orcarouter.ai)的模型页面。

发送图像时，请指定支持图像的模型，并启用“使用多模态”设置。

**获取API密钥**:
可以从[OrcaRouter](https://www.orcarouter.ai)获取API密钥。

## API Route（v2.79.0及以后）

```bash
# API Route API密钥（仅服务器端）
APIROUTE_API_KEY=...
```

API Route作为OpenAI兼容的提供商注册，与 `https://global.api-route.com/v1` 通信。

**支持的模型**:

请直接输入API密钥可用的模型标识符（例如：`gpt-6.1-sol`）。标识符可以通过带API密钥的 `GET https://global.api-route.com/v1/models` 请求确认。请直接使用返回的标识符，不要添加提供商前缀。

发送图像时，请指定支持图像的模型，并启用“使用多模态”设置。

**获取API密钥**:
可以从[API Route控制台](https://www.api-route.com/api-keys)获取API密钥。

::: tip
`APIROUTE_API_KEY` 是仅服务器端使用的环境变量。在设置界面未输入API密钥时使用，此时适用[服务器端保密环境变量](#服务器端保密环境变量)的访问控制。
:::

## LM Studio, Ollama

```bash
# 本地LLM URL
# 例如 Ollama: http://localhost:11434/v1/chat/completions
# 例如 LM Studio: http://localhost:1234/v1/chat/completions
NEXT_PUBLIC_LOCAL_LLM_URL=""

# 允许访问外部主机本地LLM的Origin（逗号分隔）
AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS=""
```

要使用本地LLM，您需要设置并启动单独的服务器。在默认的 `disabled` 模式下，同一台机器的环回URL也可以使用。连接另一台主机上的LM Studio/Ollama时，请将其Origin添加到 `AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS`。

使用 Ollama 的推理模型或自定义模型时，可以启用推理模式。可选择的推理级别为 `none` / `low` / `medium` / `high`。

**设置示例**: [如何设置Ollama](https://note.com/schroneko/n/n8b1a5bbc740b)

## Dify

Dify是一个允许您轻松构建自定义聊天机器人的平台。

```bash
# Dify API密钥
DIFY_API_KEY=""
# Dify API URL
DIFY_URL=""
```

::: warning 注意
Dify仅支持"聊天机器人"或"代理"类型的应用程序。<br>
此外，使用Dify时，过去消息的保留数量和系统提示需要在Dify端进行设置。<br>
如果无法获得良好的回答，请删除对话历史记录后再次提问。
:::

## 自定义API

要使用自定义API，请设置以下环境变量：

```bash
# 自定义API URL
NEXT_PUBLIC_CUSTOM_API_URL=""
# 自定义API Headers
NEXT_PUBLIC_CUSTOM_API_HEADERS=""
# 自定义API Body
NEXT_PUBLIC_CUSTOM_API_BODY=""
# 在自定义API中启用系统消息（true/false）
NEXT_PUBLIC_INCLUDE_SYSTEM_MESSAGES_IN_CUSTOM_API=true
# 在图像对象中包含MIME类型（true/false）
NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE=true
```

### 服务器端保密环境变量

如果您不希望将API密钥或端点暴露给浏览器，可以使用服务器端专用环境变量。这些变量优先于 `NEXT_PUBLIC_` 版本。

```bash
# 控制匿名API路由是否可以使用服务器端API密钥、CUSTOM_API_*、写入API或服务器资源
# disabled: 默认值。仅允许请求侧提供的API密钥，拒绝服务器端密钥和受保护的服务器资源
#           但允许连接同一台机器上的本地TTS/LLM环回地址
# protected: 需要 Authorization: Bearer AITUBERKIT_SERVER_SECRET_TOKEN
# demo: 仅允许来自 allowed origins / same-origin 的浏览器请求。设置 AITUBERKIT_DEMO_ACCESS_TOKEN 时还需要demo令牌（建议配合速率限制）
# unprotected: 旧版兼容。公开URL不推荐使用
AITUBERKIT_SERVER_SECRET_ACCESS_MODE="disabled"

# protected模式使用的Bearer令牌
AITUBERKIT_SERVER_SECRET_TOKEN=""

# demo模式允许的Origin（逗号分隔）。未指定时仅允许与Host相同的Origin
AITUBERKIT_ALLOWED_ORIGINS=""

# demo模式中作为 X-AITuberKit-Demo-Token 要求的可选专用令牌
AITUBERKIT_DEMO_ACCESS_TOKEN=""

# demo模式的简单速率限制（每个IP和功能每分钟次数，生产环境建议配合WAF等）
AITUBERKIT_DEMO_RATE_LIMIT_PER_MINUTE="20"

# 仅在受信任代理之后设置为true。只有为true时才使用转发来源IP请求头进行速率限制
AITUBERKIT_TRUST_PROXY_HEADERS="false"

# 客户端指定的外部本地TTS服务器Origin（逗号分隔）
AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS=""

# 客户端指定的外部LM Studio/Ollama服务器Origin（逗号分隔）
AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS=""

# 将Custom API的reasoning或provider metadata转发给客户端（通常建议false）
AITUBERKIT_FORWARD_CUSTOM_API_METADATA="false"

# 自定义API URL（服务器端保密用，设置时优先于NEXT_PUBLIC版本）
CUSTOM_API_URL=""
# 自定义API头（服务器端保密用，覆盖合并到前端设置）
CUSTOM_API_HEADERS=""
# 自定义API主体（服务器端保密用，覆盖合并到前端设置）
CUSTOM_API_BODY=""
```

::: tip 优先级
- **URL**：设置 `CUSTOM_API_URL` 后，将优先于 `NEXT_PUBLIC_CUSTOM_API_URL`
- **头/主体**：服务器端环境变量的值将覆盖合并到前端设置
:::

::: warning 公开URL
使用 `CUSTOM_API_*` 或 `OPENAI_API_KEY` 等服务器端密钥的API，默认会通过 `AITUBERKIT_SERVER_SECRET_ACCESS_MODE="disabled"` 被拒绝。连接同一台机器上的本地TTS/LLM环回地址属于例外，可以继续使用。公开演示环境请设置 `demo` 和 `AITUBERKIT_ALLOWED_ORIGINS`，外部应用或管理用途请设置 `protected` 和 `AITUBERKIT_SERVER_SECRET_TOKEN`。`unprotected` 仅用于旧版兼容，不推荐在公开URL中使用。
:::

### 会话ID（threadId）自动发送

使用自定义API时，每个浏览器会自动生成一个唯一的会话ID（UUID v4），并作为请求体中的 `threadId` 字段发送。

- 会话ID保存在 `localStorage` 中，在清除Cookie/站点数据之前会持续保留
- **重置对话历史时，会话ID也会自动重置**（生成新的ID）
- 外部API可以使用它进行线程管理或对话连续性控制
- 如果不需要，可以在外部API端忽略

发送的请求体示例：

```json
{
  "threadId": "550e8400-e29b-41d4-a716-446655440000",
  "messages": [...],
  ...
}
```

### 支持的格式

自定义API的SSE流式响应会自动从以下格式标准化为Vercel AI SDK格式：

- **OpenAI兼容格式**：包含 `choices[0].delta.content` 的响应
- **`payload.text`格式**：部分LLM特有格式
- **Vercel AI SDK格式**：直接通过

此外，还支持将OpenAI兼容格式的 `choices[0].delta.reasoning_content` 转换为思考过程数据。在设置中启用"显示思考过程"后，可以显示来自自定义API的思考过程。

### 发送图像MIME类型

启用多模态输入时，`NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE` 会控制图像对象中是否包含 `mimeType` 属性。当外部API要求带MIME类型的图像输入时，请启用此项。

::: warning 注意
此API始终启用流式模式。请注意返回格式。<br>
虽然我们测试了OpenAI兼容的API和一些其他API，但我们不能保证所有API都能正常运行。
:::

## GPT-Live-1（v2.77.0及以后）

在OpenAI设置中启用GPT-Live-1后，即可使用将语音和推理模型分开的双向语音对话。有关声音、推理模型、Web搜索、系统提示词和历史记录的处理，请参阅[GPT-Live-1语音对话](/zh/guide/ai/gpt-live)。
