# AI Settings

## Overview

AITuberKit works with multiple AI services to enable character conversation capabilities. This page explains the basic content of AI settings and the supported AI services.

**Environment Variables**:

```bash
# AI service selection
# openai, anthropic, google, azure, xai, groq, cohere,
# mistralai, perplexity, fireworks, deepseek, openrouter, orcarouter, apiroute,
# lmstudio, ollama, dify, custom-api
NEXT_PUBLIC_SELECT_AI_SERVICE=openai

# Selected AI model name
NEXT_PUBLIC_SELECT_AI_MODEL="gpt-6-luna"

# Whether to use custom model
NEXT_PUBLIC_CUSTOM_MODEL="false"

# Number of past messages to retain
NEXT_PUBLIC_MAX_PAST_MESSAGES=10

# Temperature controls response randomness (0.0–2.0). This setting does not apply to OpenAI GPT-6 models.
NEXT_PUBLIC_TEMPERATURE=0.7

# Maximum number of tokens
NEXT_PUBLIC_MAX_TOKENS=4096
```

## Supported AI Services

AITuberKit supports the following AI services:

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
- Custom API

Using each service requires the corresponding API key.

::: tip
API keys may incur usage fees. Please check the pricing structure of each service before using.
:::

## Conversation Settings

In AITuberKit, the following settings are available for conversations with AI:

- **Number of Past Messages to Retain**: Sets the number of messages to retain as conversation history. More messages provide better context understanding but increase API usage costs.
- **Temperature Setting**: Adjusts the randomness of responses. Higher values produce more varied responses, while lower values make responses more predictable. AITuberKit omits temperature for OpenAI GPT-6 models even when reasoning effort is set to `none`. AITuberKit uses your saved value again when you switch back to a model that supports temperature.
- **Maximum Number of Tokens**: Sets the maximum number of tokens for responses. This value varies depending on the AI model being used.

## Reasoning Mode

Some AI models support Reasoning Mode, which enables the AI to generate responses through a deeper thinking process.

```bash
# Enable reasoning mode (true/false)
NEXT_PUBLIC_REASONING_MODE=false

# Reasoning level (none/minimal/low/medium/high/xhigh/max, depending on the provider and model)
NEXT_PUBLIC_REASONING_EFFORT=none

# Reasoning token budget (for Anthropic, Cohere, Google)
NEXT_PUBLIC_REASONING_TOKEN_BUDGET=8192

# Always show thinking process (true/false)
NEXT_PUBLIC_SHOW_THINKING_TEXT=false
```

### Reasoning Level

The default OpenAI model is `gpt-6-luna`. When Reasoning Mode is off, AITuberKit explicitly sends `none` to this model. To enable reasoning, turn on Reasoning Mode and select a level such as `low`.

In YouTube mode, Luna uses `none` when deciding whether to continue a conversation, selecting comments, and generating topics. Luna also uses `none` when generating slide scripts from PDFs. Changing the reasoning level for chat does not affect these tasks.

The available reasoning levels vary depending on the model. For example, Groq’s `openai/gpt-oss-20b` and `openai/gpt-oss-120b` do not support `none`. If your environment variable or saved settings specify `none`, AITuberKit switches to `medium` at startup for these two models.

- **none**: Explicitly disable reasoning
- **minimal**: Minimal reasoning (supported models only)
- **low**: Light reasoning (fast)
- **medium**: Standard reasoning
- **high**: Deep reasoning (high accuracy but slower)
- **xhigh**: Extra-deep reasoning (supported models only)
- **max**: Maximum reasoning (supported models only, v2.81.0 and later)

When reasoning mode is on and the selected model does not accept the saved reasoning level, a value that the model supports (`medium`, otherwise `high`, and so on) is sent instead.

For Ollama, reasoning-capable models and custom models can use `none` / `low` / `medium` / `high`.

### Thinking Text Display

Enabling "Always show thinking text" allows you to display the AI's thinking process in the conversation log.
