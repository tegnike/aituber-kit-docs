# AI Service Settings

## Overview

In AITuberKit, you can select and use various AI services (OpenAI, Anthropic, Google Gemini, etc.). These settings allow you to select the AI service and model to use, set API keys, and more.

## Supported AI Services

AITuberKit supports the following AI services:

![AI Settings](/images/ai_settings_m4d8q.webp)

- OpenAI - Provides high-performance models such as GPT-6.1, GPT-6, GPT-5.6, GPT-5.5, GPT-5.4
- Anthropic - Provides Claude Fable 5, Claude Opus 5, Claude Sonnet 5, the Claude 4 series, etc.
- Google Gemini - Provides Gemini 4, Gemini 3, Gemini 2.5 series, etc.
- Azure OpenAI - OpenAI models on the Azure platform
- xAI - Provides Grok models
- Groq - Provides various models specialized for fast inference
- Cohere - Provides Command-R series
- Mistral AI - Provides Mistral Large, Open Mistral, etc.
- Perplexity - Provides Agent API presets (fast to xhigh)
- Fireworks - Provides optimized implementations of Llama, Mixtral, etc.
- DeepSeek - Provides the DeepSeek V4 series
- OpenRouter - Provides a wide range of models
- OrcaRouter - Provides a wide range of models (v2.79.0 and later)
- API Route - Provides a wide range of models through an OpenAI-compatible API (v2.79.0 and later)
- LM Studio - Provides a local LLM execution environment
- Ollama - Provides a local LLM execution environment
- Dify - Custom chatbot building platform
- Custom API - Use your own API

Most AI services allow you to select models from predefined choices, but if you want to use a custom model, please enable "Use Custom Model".

### Model Selection Icons

In model selectors, emoji may appear next to model names to indicate supported capabilities.

| Icon | Meaning |
| --- | --- |
| 📷 | Supports image input |
| 🔍 | Supports search. Currently shown for Google Gemini models that support Search Grounding |
| 💡 | Supports reasoning. Reasoning effort levels or reasoning token budgets may apply |

## OpenAI

Starting with v2.84.0, the default chat model is `gpt-6-luna` with [reasoning effort](/en/guide/ai/common#reasoning-level) set to `none`. If you previously selected a GPT-4 model such as GPT-4o or GPT-4.1 from the list, AITuberKit switches to these defaults the next time it starts. This change leaves custom models, Azure deployment names, and dedicated speech recognition and synthesis models unchanged.

```bash
# OpenAI API Key
OPENAI_API_KEY=sk-...
```

**Supported Models**:

- gpt-6.1-sol
- gpt-6.1-terra
- gpt-6-astra
- gpt-6-sol
- gpt-6-luna (default)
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
- gpt-5.4-mini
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

**Getting an API Key**:
API keys can be obtained from [OpenAI's API keys page](https://platform.openai.com/account/api-keys).

## Anthropic

```bash
# Anthropic API Key
ANTHROPIC_API_KEY=sk-ant-...
```

**Supported Models**:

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
- claude-sonnet-4-6 (default)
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

::: tip Reasoning mode (v2.81.0 and later)
Models from claude-sonnet-4-6 / claude-opus-4-6 onward adjust the amount of thinking with the reasoning level instead of the reasoning token budget. The claude-fable-5 series, claude-opus-5-5, and claude-sonnet-5-5 always think, so turning reasoning mode off does not disable thinking. claude-opus-5, claude-sonnet-5, and claude-haiku-5-5 think by default, and turning reasoning mode off disables thinking.
:::

**Getting an API Key**:
API keys can be obtained from the [Anthropic Console](https://console.anthropic.com).

## Google Gemini

```bash
# Google Gemini API Key
GOOGLE_API_KEY=...
```

**Supported Models**:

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
- gemini-2.5-flash (default)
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

**Getting an API Key**:
API keys can be obtained from [Google AI Studio](https://aistudio.google.com/app/apikey?hl=en).

#### Google Search Grounding Feature

With Google Gemini, you can use the "Search Grounding" feature, which utilizes real-time web searches when generating AI responses.
Search is passed to the model as a Google Search tool, and the model decides whether to actually search.
The dynamic threshold (`NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD`) is a setting for Gemini 1.5. It has no effect on the currently supported models, and from v2.79.0 it is no longer sent to the server.

```bash
# Enable Search Grounding feature
NEXT_PUBLIC_USE_SEARCH_GROUNDING=true
# Dynamic threshold for Search Grounding feature (for Gemini 1.5; not used by the currently supported models)
NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD=0.3
```

::: tip
The Search Grounding feature is available with the Google Gemini 4 series, Gemini 3 series (3 to 3.8), Gemini 2.5 series, and Gemini 2.0 Flash models.
:::

## Azure OpenAI

```bash
# Azure OpenAI API Key
AZURE_API_KEY=...
# Azure OpenAI Endpoint
AZURE_ENDPOINT="https://RESOURCE_NAME.openai.azure.com/openai/deployments/DEPLOYMENT_NAME/chat/completions?api-version=API_VERSION"
```

**Getting an API Key**:
API keys can be obtained from the [Azure Portal](https://portal.azure.com/#view/Microsoft_Azure_AI/AzureOpenAI/keys).

## xAI

```bash
# xAI API Key
XAI_API_KEY=...
```

**Supported Models**:

- grok-4.7
- grok-4.6
- grok-4.5
- grok-4.3
- grok-4.20-0309-reasoning
- grok-4.20-0309-non-reasoning (default)
- grok-4.20-multi-agent-0309
- grok-build-0.1

::: tip Model migration (v2.81.0 and later)
grok-4, the grok-4-fast series, the grok-4-1-fast series, the grok-3 series, and grok-code-fast-1 were removed from the model list. Settings that had one of these selected switch to the default model automatically (unless the name was entered manually as a custom model).
:::

**Getting an API Key**:
API keys can be obtained from the [xAI Dashboard](https://x.ai/api).

## Groq

```bash
# Groq API Key
GROQ_API_KEY=...
```

**Supported Models**:

- llama-3.1-8b-instant
- llama-3.3-70b-versatile (default)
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

**Getting an API Key**:
API keys can be obtained from the [Groq Dashboard](https://console.groq.com/keys).

## Cohere

```bash
# Cohere API Key
COHERE_API_KEY=...
```

**Supported Models**:

- command-a-03-2025 (default)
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

**Getting an API Key**:
API keys can be obtained from the [Cohere Dashboard](https://dashboard.cohere.com/api-keys).

## Mistral AI

```bash
# Mistral AI API Key
MISTRALAI_API_KEY=...
```

**Supported Models**:

- ministral-3b-latest
- ministral-8b-latest
- ministral-14b-latest
- mistral-large-latest (default)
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

::: tip Reasoning mode (v2.81.0 and later)
mistral-small-latest / mistral-small-2603 accept the reasoning levels `none` / `high`, and the zai-glm series accepts `low` / `high` / `max`. The magistral series always reasons, so no reasoning level is sent.
:::

**Getting an API Key**:
API keys can be obtained from the [Mistral AI Dashboard](https://console.mistral.ai/api-keys/).

## Perplexity

```bash
# Perplexity API Key
PERPLEXITY_API_KEY=...
```

**Supported Models**:

- fast
- low (default)
- medium
- high
- xhigh
- perplexity/sonar

::: tip Migration to the Agent API (v2.81.0 and later)
The Sonar API ended on September 27, 2026, so you now select an Agent API preset (`fast` / `low` / `medium` / `high` / `xhigh`) as the model. Settings that had a Sonar model selected are migrated automatically as follows.

| Previous model | Migrated to |
| --- | --- |
| sonar | fast |
| sonar-pro | low |
| sonar-reasoning / sonar-reasoning-pro | medium |
| sonar-deep-research | high |
:::

**Getting an API Key**:
API keys can be obtained from the [Perplexity Dashboard](https://www.perplexity.ai/settings/api).

## Fireworks

```bash
# Fireworks API Key
FIREWORKS_API_KEY=...
```

**Supported Models**:

- accounts/fireworks/models/deepseek-v4p1-flash (default)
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

::: tip Model migration (v2.81.0 and later)
Settings that had `accounts/fireworks/models/kimi-k2p5` selected are migrated automatically to `accounts/fireworks/models/kimi-k2p6`.
:::

**Getting an API Key**:
API keys can be obtained from the [Fireworks Dashboard](https://fireworks.ai/account/api-keys).

## DeepSeek

```bash
# DeepSeek API Key
DEEPSEEK_API_KEY=...
```

**Supported Models**:

- deepseek-flash (default)
- deepseek-v4-flash
- deepseek-v4-pro
- deepseek-v4-flash-vision-exp

::: tip Models and reasoning mode (v2.80.0 and later)
`deepseek-chat` and `deepseek-reasoner` were retired, so settings that had them selected are migrated automatically to `deepseek-flash`. When migrating from `deepseek-reasoner`, reasoning mode is turned on.

The current models think by default. Turning reasoning mode off disables thinking, and turning it on lets you choose the reasoning level from `high` / `max`.
:::

**Getting an API Key**:
API keys can be obtained from the [DeepSeek Platform](https://platform.deepseek.com/api_keys).

## OpenRouter

```bash
# OpenRouter API Key
OPENROUTER_API_KEY=...
```

**Supported Models**:

See [OpenRouter Models](https://openrouter.ai/models).

**Getting an API Key**:
API keys can be obtained from the [OpenRouter Dashboard](https://openrouter.ai/keys).

## OrcaRouter (v2.79.0 and later)

```bash
# OrcaRouter API Key
ORCAROUTER_API_KEY=...
```

OrcaRouter is registered as an OpenAI-compatible provider and communicates through the Chat Completions API (`/v1/chat/completions`).

**Supported Models**:

Enter a model ID directly (e.g. `openai/gpt-4o-mini`, `anthropic/claude-sonnet-4`). See the models page on [OrcaRouter](https://www.orcarouter.ai) for available models.

To send images, specify a model that supports images and enable the "Use multimodal" setting.

**Getting an API Key**:
API keys can be obtained from [OrcaRouter](https://www.orcarouter.ai).

## API Route (v2.79.0 and later)

```bash
# API Route API Key (server only)
APIROUTE_API_KEY=...
```

API Route is registered as an OpenAI-compatible provider and communicates with `https://global.api-route.com/v1`.

**Supported Models**:

Enter a model ID available to your API key directly (e.g. `gpt-6.1-sol`). You can check the IDs with an authenticated `GET https://global.api-route.com/v1/models` request. Use the returned ID as is, without adding a provider prefix.

To send images, specify a model that supports images and enable the "Use multimodal" setting.

**Getting an API Key**:
API keys can be obtained from the [API Route Dashboard](https://www.api-route.com/api-keys).

::: tip
`APIROUTE_API_KEY` is a server-only environment variable. It is used when no API key is entered in the settings screen, and in that case the access control described in [Server-Side Secret Environment Variables](#server-side-secret-environment-variables) applies.
:::

## LM Studio, Ollama

```bash
# Local LLM URL
# ex. LM Studio: http://localhost:1234/v1/chat/completions
# ex. Ollama: http://localhost:11434/v1/chat/completions
NEXT_PUBLIC_LOCAL_LLM_URL=""

# Origins for local LLMs hosted on other machines (comma-separated)
AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS=""
```

To use a local LLM, you need to set up and start a separate server. Loopback URLs on the same machine are available even in the default `disabled` mode. To connect to LM Studio or Ollama on another host, add its origin to `AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS`.

Ollama supports reasoning mode when using reasoning-capable models or custom models. The available reasoning levels are `none` / `low` / `medium` / `high`.

**Setup Example**: [How to Set Up Ollama](https://note.com/schroneko/n/n8b1a5bbc740b)

## Dify

Dify is a platform that allows you to easily build custom chatbots.

```bash
# Dify API Key
DIFY_API_KEY=""
# Dify API URL
DIFY_URL=""
```

::: warning Note
Dify only supports "Chatbot" or "Agent" type applications.<br>
Also, when using Dify, the number of past messages to retain and system prompts need to be configured on the Dify side.<br>
If you're not getting satisfactory responses, try deleting the conversation history before asking again.
:::

## Custom API

To use a custom API, set the following environment variables:

```bash
# Custom API URL
NEXT_PUBLIC_CUSTOM_API_URL=""
# Custom API Headers
NEXT_PUBLIC_CUSTOM_API_HEADERS=""
# Custom API Body
NEXT_PUBLIC_CUSTOM_API_BODY=""
# Enable system messages in custom API (true/false)
NEXT_PUBLIC_INCLUDE_SYSTEM_MESSAGES_IN_CUSTOM_API=true
# Include MIME type in image objects (true/false)
NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE=true
```

### Server-Side Secret Environment Variables

If you don't want to expose API keys or endpoints to the browser, you can use server-side only environment variables. These take priority over their `NEXT_PUBLIC_` counterparts.

```bash
# Controls whether anonymous API routes may use server-side API keys, CUSTOM_API_*, write APIs, or server resources
# disabled: default. Allow request-provided API keys only; reject server secrets and protected server resources
#           Local TTS/LLM loopback connections on the same machine remain available
# protected: require Authorization: Bearer AITUBERKIT_SERVER_SECRET_TOKEN
# demo: allow browser requests from allowed origins / same-origin only. Also require a demo token when AITUBERKIT_DEMO_ACCESS_TOKEN is set; pair with rate limits
# unprotected: legacy compatibility. Not recommended for public URLs
AITUBERKIT_SERVER_SECRET_ACCESS_MODE="disabled"

# Bearer token used in protected mode
AITUBERKIT_SERVER_SECRET_TOKEN=""

# Comma-separated origins allowed in demo mode. When omitted, only same-host origin is allowed
AITUBERKIT_ALLOWED_ORIGINS=""

# Optional demo-only token required as X-AITuberKit-Demo-Token in demo mode when set
AITUBERKIT_DEMO_ACCESS_TOKEN=""

# Simple demo-mode rate limit per IP and feature per minute. Pair with WAF/rate limits in production
AITUBERKIT_DEMO_RATE_LIMIT_PER_MINUTE="20"

# Set to true only when running behind a trusted proxy. Forwarded client IP headers are used for rate limiting only when true
AITUBERKIT_TRUST_PROXY_HEADERS="false"

# Origins for client-specified local TTS servers hosted on other machines (comma-separated)
AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS=""

# Origins for client-specified LM Studio/Ollama servers hosted on other machines (comma-separated)
AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS=""

# Forward Custom API reasoning/provider metadata to clients (false is recommended)
AITUBERKIT_FORWARD_CUSTOM_API_METADATA="false"

# Custom API URL (server-side secret, takes priority over NEXT_PUBLIC version)
CUSTOM_API_URL=""
# Custom API headers (server-side secret, merged over frontend settings)
CUSTOM_API_HEADERS=""
# Custom API body (server-side secret, merged over frontend settings)
CUSTOM_API_BODY=""
```

::: tip Priority
- **URL**: When `CUSTOM_API_URL` is set, it takes priority over `NEXT_PUBLIC_CUSTOM_API_URL`
- **Headers/Body**: Server-side environment variable values are merged over the frontend settings
:::

::: warning Public URLs
APIs that use server-side secrets such as `CUSTOM_API_*` or `OPENAI_API_KEY` are rejected by default with `AITUBERKIT_SERVER_SECRET_ACCESS_MODE="disabled"`. Local TTS/LLM loopback connections on the same machine remain available as an exception. For public demos, configure `demo` with `AITUBERKIT_ALLOWED_ORIGINS`. For external apps or administrative use, configure `protected` with `AITUBERKIT_SERVER_SECRET_TOKEN`. `unprotected` exists for legacy compatibility and is not recommended for public URLs.
:::

### Session ID (threadId) Auto-Send

When using the custom API, a unique session ID (UUID v4) is automatically generated per browser and sent as the `threadId` field in the request body.

- The session ID is stored in `localStorage` and persists until cookies/site data are cleared
- **When conversation history is reset, the session ID is also automatically reset** (a new ID is generated)
- It can be used by the external API for thread management or conversation continuity
- If not needed, simply ignore it on the external API side

Example request body:

```json
{
  "threadId": "550e8400-e29b-41d4-a716-446655440000",
  "messages": [...],
  ...
}
```

### Supported Formats

The custom API's SSE streaming responses are automatically normalized to Vercel AI SDK format from the following formats:

- **OpenAI-compatible format**: Responses containing `choices[0].delta.content`
- **`payload.text` format**: Some LLM-specific formats
- **Vercel AI SDK format**: Passed through as-is

Additionally, `choices[0].delta.reasoning_content` in OpenAI-compatible format is converted to reasoning process data. You can display the thinking process from custom APIs by enabling "Show thinking process" in the settings.

### Sending Image MIME Types

When multimodal input is enabled, `NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE` controls whether the `mimeType` property is included in image objects. Enable this when the external API expects image input with a MIME type.

::: warning Note
Streaming mode is always enabled for this API. Please pay attention to the response format.<br>
While we have tested with OpenAI-compatible APIs and some other APIs, we cannot guarantee operation with all APIs.
:::

## GPT-Live-1 (v2.77.0 and Later)

Enable GPT-Live-1 in the OpenAI settings to use bidirectional voice conversations with separate voice and reasoning models. For voices, reasoning models, web search, system prompts, and history behavior, see [GPT-Live-1 Voice Conversations](/en/guide/ai/gpt-live).
