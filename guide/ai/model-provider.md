# AIサービス設定

## 概要

AITuberKitでは、様々なAIサービス（OpenAI、Anthropic、Google Geminiなど）を選択して利用することができます。この設定では、利用するAIサービスとモデルの選択、APIキーの設定などを行います。

## サポートされているAIサービス

![AI設定](/images/ai_settings_m4d8q.webp)

AITuberKitは以下のAIサービスをサポートしています：

- OpenAI - GPT-6.1、GPT-6、GPT-5.6、GPT-5.5、GPT-5.4などの高性能モデルを提供
- Anthropic - Claude Fable 5、Claude Opus 5、Claude Sonnet 5、Claude 4シリーズなどを提供
- Google Gemini - Gemini 4、Gemini 3、Gemini 2.5シリーズなどを提供
- Azure OpenAI - Azureプラットフォーム上のOpenAIモデル
- xAI - Grokモデルを提供
- Groq - 高速推論に特化した様々なモデルを提供
- Cohere - Command-Rシリーズを提供
- Mistral AI - Mistral Large、Open Mistralなどを提供
- Perplexity - Agent APIのプリセット（fast〜xhigh）を提供
- Fireworks - Llama、Mixtralなどの最適化実装を提供
- DeepSeek - DeepSeek V4シリーズを提供
- OpenRouter - 幅広いモデルを提供
- OrcaRouter - 幅広いモデルを提供（v2.79.0以降）
- API Route - OpenAI互換APIで幅広いモデルを提供（v2.79.0以降）
- LM Studio - ローカルLLMを提供
- Ollama - ローカルLLMを提供
- Dify - カスタムチャットボット構築プラットフォーム
- カスタムAPI - カスタムAPIを提供

ほとんどのAIサービスでは、あらかじめモデルを選択肢から選べるようになっていますが、任意のモデルを使用したい場合は「カスタムモデルを使用」を有効にしてください。

### モデル選択のアイコン

モデル選択欄では、モデル名の横に対応機能を示す絵文字が表示される場合があります。

| アイコン | 意味 |
| --- | --- |
| 📷 | 画像入力に対応しています |
| 🔍 | 検索対応モデルです。現在は Google Gemini のサーチグラウンディング対応モデルに表示されます |
| 💡 | 推論対応モデルです。推論努力レベルや推論トークン予算の対象になる場合があります |

## OpenAI

```bash
# OpenAI API キー
OPENAI_API_KEY=sk-...
```

**対応モデル**:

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
- gpt-5.4-mini（デフォルト）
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

**APIキーの取得**:
APIキーは[OpenAIのAPI keysページ](https://platform.openai.com/account/api-keys)から取得できます。

## Anthropic

```bash
# Anthropic API キー
ANTHROPIC_API_KEY=sk-ant-...
```

**対応モデル**:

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
- claude-sonnet-4-6（デフォルト）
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

::: tip 推論モード（v2.81.0以降）
claude-sonnet-4-6 / claude-opus-4-6 以降のモデルは、推論トークンバジェットではなく推論レベルで思考量を調整します。claude-fable-5系、claude-opus-5-5、claude-sonnet-5-5 は常に思考するため、推論モードをオフにしても思考は無効になりません。claude-opus-5、claude-sonnet-5、claude-haiku-5-5 は既定で思考しますが、推論モードをオフにすると思考を無効にします。
:::

**APIキーの取得**:
APIキーは[Anthropicコンソール](https://console.anthropic.com)から取得できます。

## Google Gemini

```bash
# Google Gemini API キー
GOOGLE_API_KEY=...
```

**対応モデル**:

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
- gemini-2.5-flash（デフォルト）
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

**APIキーの取得**:
APIキーは[Google AI Studio](https://aistudio.google.com/app/apikey?hl=ja)から取得できます。

#### Googleサーチグラウンディング機能

Google Geminiでは、AIの回答生成時にリアルタイムでウェブ検索を活用する「サーチグラウンディング」機能が利用できます。
検索はGoogle検索ツールとしてモデルに渡され、実際に検索するかどうかはモデルが判断します。
動的しきい値（`NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD`）はGemini 1.5向けの設定です。現在の対応モデルでは効果がなく、v2.79.0以降はサーバーに送信しません。

```bash
# サーチグラウンディング機能の有効化
NEXT_PUBLIC_USE_SEARCH_GROUNDING=true
# サーチグラウンディング機能の動的しきい値（Gemini 1.5向け。現在の対応モデルでは使用されません）
NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD=0.3
```

::: tip
サーチグラウンディング機能は、Google Gemini 4シリーズ、Gemini 3シリーズ（3〜3.8）、Gemini 2.5シリーズ、Gemini 2.0 Flashで利用可能です。
:::

## Azure OpenAI

```bash
# Azure OpenAI API キー
AZURE_API_KEY=...
# Azure OpenAI エンドポイント
AZURE_ENDPOINT="https://RESOURCE_NAME.openai.azure.com/openai/deployments/DEPLOYMENT_NAME/chat/completions?api-version=API_VERSION"
```

**APIキーの取得**:
APIキーは[Azureポータル](https://portal.azure.com/#view/Microsoft_Azure_AI/AzureOpenAI/keys)から取得できます。

## xAI

```bash
# xAI API Key
XAI_API_KEY=...
```

**対応モデル**:

- grok-4.7
- grok-4.6
- grok-4.5
- grok-4.3
- grok-4.20-0309-reasoning
- grok-4.20-0309-non-reasoning（デフォルト）
- grok-4.20-multi-agent-0309
- grok-build-0.1

::: tip モデルの移行（v2.81.0以降）
grok-4、grok-4-fast系、grok-4-1-fast系、grok-3系、grok-code-fast-1 はモデル一覧から外れました。これらを選択していた設定は、デフォルトモデルへ自動で切り替わります（カスタムモデルとして手入力した場合を除く）。
:::

**APIキーの取得**:
APIキーは[xAIダッシュボード](https://x.ai/api)から取得できます。

## Groq

```bash
# Groq API キー
GROQ_API_KEY=...
```

**対応モデル**:

- llama-3.1-8b-instant
- llama-3.3-70b-versatile（デフォルト）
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

**APIキーの取得**:
APIキーは[Groqダッシュボード](https://console.groq.com/keys)から取得できます。

## Cohere

```bash
# Cohere API キー
COHERE_API_KEY=...
```

**対応モデル**:

- command-a-03-2025（デフォルト）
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

**APIキーの取得**:
APIキーは[Cohereダッシュボード](https://dashboard.cohere.com/api-keys)から取得できます。

## Mistral AI

```bash
# Mistral AI API キー
MISTRALAI_API_KEY=...
```

**対応モデル**:

- ministral-3b-latest
- ministral-8b-latest
- ministral-14b-latest
- mistral-large-latest（デフォルト）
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

::: tip 推論モード（v2.81.0以降）
mistral-small-latest / mistral-small-2603 は `none` / `high`、zai-glm系は `low` / `high` / `max` の推論レベルを選択できます。magistral系は常に推論するため、推論レベルは送信しません。
:::

**APIキーの取得**:
APIキーは[Mistral AIダッシュボード](https://console.mistral.ai/api-keys/)から取得できます。

## Perplexity

```bash
# Perplexity API キー
PERPLEXITY_API_KEY=...
```

**対応モデル**:

- fast
- low（デフォルト）
- medium
- high
- xhigh
- perplexity/sonar

::: tip Agent APIへの移行（v2.81.0以降）
Sonar APIは2026年9月27日に終了したため、Agent APIのプリセット（`fast` / `low` / `medium` / `high` / `xhigh`）をモデルとして選択します。以前のSonarモデルを選択していた設定は、次のとおり自動で移行されます。

| 以前のモデル | 移行先 |
| --- | --- |
| sonar | fast |
| sonar-pro | low |
| sonar-reasoning / sonar-reasoning-pro | medium |
| sonar-deep-research | high |
:::

**APIキーの取得**:
APIキーは[Perplexityダッシュボード](https://www.perplexity.ai/settings/api)から取得できます。

## Fireworks

```bash
# Fireworks API キー
FIREWORKS_API_KEY=...
```

**対応モデル**:

- accounts/fireworks/models/deepseek-v4p1-flash（デフォルト）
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

::: tip モデルの移行（v2.81.0以降）
`accounts/fireworks/models/kimi-k2p5` を選択していた設定は、`accounts/fireworks/models/kimi-k2p6` へ自動で移行されます。
:::

**APIキーの取得**:
APIキーは[Fireworksダッシュボード](https://fireworks.ai/account/api-keys)から取得できます。

## DeepSeek

```bash
# DeepSeek API キー
DEEPSEEK_API_KEY=...
```

**対応モデル**:

- deepseek-flash（デフォルト）
- deepseek-v4-flash
- deepseek-v4-pro
- deepseek-v4-flash-vision-exp

::: tip モデルと推論モード（v2.80.0以降）
`deepseek-chat` と `deepseek-reasoner` は廃止されたため、これらを選択していた設定は `deepseek-flash` へ自動で移行されます。`deepseek-reasoner` から移行した場合は、推論モードが有効になります。

現行モデルは既定で思考します。推論モードをオフにすると思考を無効にし、オンにすると推論レベルを `high` / `max` から選択できます。
:::

**APIキーの取得**:
APIキーは[DeepSeekプラットフォーム](https://platform.deepseek.com/api_keys)から取得できます。

## OpenRouter

```bash
# OpenRouter API Key
OPENROUTER_API_KEY=...
```

**対応モデル**:

[OpenRouter Models](https://openrouter.ai/models)を参照してください。

**APIキーの取得**:
APIキーは[OpenRouterダッシュボード](https://openrouter.ai/keys)から取得できます。

## OrcaRouter（v2.79.0以降）

```bash
# OrcaRouter API キー
ORCAROUTER_API_KEY=...
```

OrcaRouterはOpenAI互換のプロバイダーとして、Chat Completions API（`/v1/chat/completions`）で通信します。

**対応モデル**:

モデル識別子を直接入力します（例：`openai/gpt-4o-mini`、`anthropic/claude-sonnet-4`）。利用できるモデルは[OrcaRouter](https://www.orcarouter.ai)のモデルページを参照してください。

画像を送信する場合は、画像に対応したモデルを指定したうえで「画像送信」設定を有効にしてください。

**APIキーの取得**:
APIキーは[OrcaRouter](https://www.orcarouter.ai)から取得できます。

## API Route（v2.79.0以降）

```bash
# API Route API キー（サーバー専用）
APIROUTE_API_KEY=...
```

API RouteはOpenAI互換のプロバイダーとして、`https://global.api-route.com/v1` と通信します。

**対応モデル**:

APIキーで利用可能なモデル識別子を直接入力します（例：`gpt-6.1-sol`）。識別子は、APIキーを付けた `GET https://global.api-route.com/v1/models` で確認できます。返された識別子をそのまま使用し、プロバイダーの接頭辞は付けません。

画像を送信する場合は、画像に対応したモデルを指定したうえで「画像送信」設定を有効にしてください。

**APIキーの取得**:
APIキーは[API Routeダッシュボード](https://www.api-route.com/api-keys)から取得できます。

::: tip
`APIROUTE_API_KEY` はサーバー専用の環境変数です。設定画面でAPIキーを入力しない場合に使用され、その際は[サーバーサイド秘匿環境変数](#サーバーサイド秘匿環境変数)のアクセス制御が適用されます。
:::

## LM Studio, Ollama

```bash
# ローカルLLM URL
# ex. Ollama: http://localhost:11434/v1/chat/completions
# ex. LM Studio: http://localhost:1234/v1/chat/completions
NEXT_PUBLIC_LOCAL_LLM_URL=""

# 外部ホストのローカルLLMを許可するOrigin（カンマ区切り）
AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS=""
```

ローカルLLMを利用する場合は、別途サーバーの設定と起動が必要です。同一マシンのループバックURLは既定の `disabled` モードでも利用できます。別ホストのLM Studio/Ollamaへ接続する場合は、そのOriginを `AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS` に追加してください。

Ollamaでは、推論対応モデルまたはカスタムモデルを使用する場合に推論モードを利用できます。推論レベルは `none` / `low` / `medium` / `high` から選択できます。

**設定例**: [Ollamaの設定方法](https://note.com/schroneko/n/n8b1a5bbc740b)

## Dify

Difyはカスタムチャットボットを簡単に構築できるプラットフォームです。

```bash
# Dify API キー
DIFY_API_KEY=""
# Dify API URL
DIFY_URL=""
```

::: warning 注意
Difyでは、「チャットボット」または「エージェント」タイプのアプリケーションのみ対応しています。<br>
また、Dify使用時は過去のメッセージの保持数やシステムプロンプトは、Dify側で設定する必要があります。<br>
上手く回答が得られない場合は、会話履歴を削除してから改めて質問してください。
:::

## カスタムAPI

カスタムAPIを利用する場合は、以下の環境変数を設定してください。

```bash
# カスタムAPI URL
NEXT_PUBLIC_CUSTOM_API_URL=""
# カスタムAPIヘッダー
NEXT_PUBLIC_CUSTOM_API_HEADERS=""
# カスタムAPIボディ
NEXT_PUBLIC_CUSTOM_API_BODY=""
# カスタムAPIでシステムメッセージを含めるかどうか（true/false）
NEXT_PUBLIC_INCLUDE_SYSTEM_MESSAGES_IN_CUSTOM_API=true
# 画像オブジェクトにMIMEタイプを含めるかどうか（true/false）
NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE=true
```

### サーバーサイド秘匿環境変数

APIキーやエンドポイントをブラウザに公開したくない場合は、サーバーサイド専用の環境変数を使用できます。これらの環境変数は`NEXT_PUBLIC_`版より優先されます。

```bash
# サーバー側のAPIキー、CUSTOM_API_*、書き込み/サーバーリソースAPIを匿名APIから使うかどうか
# disabled: デフォルト。リクエスト側APIキーのみ許可し、サーバー側秘匿値や保護対象リソースは拒否
#           ただし同一マシンのローカルTTS/LLMループバック接続は許可
# protected: Authorization: Bearer AITUBERKIT_SERVER_SECRET_TOKEN が必要
# demo: allowed origins / same-origin のブラウザリクエストのみ許可。AITUBERKIT_DEMO_ACCESS_TOKEN設定時はdemoトークンも要求（レート制限併用推奨）
# unprotected: 従来互換。公開URLでは非推奨
AITUBERKIT_SERVER_SECRET_ACCESS_MODE="disabled"

# protectedモードで使用するBearerトークン
AITUBERKIT_SERVER_SECRET_TOKEN=""

# demoモードで許可するOrigin（カンマ区切り）。未指定時はHostと同一Originのみ許可
AITUBERKIT_ALLOWED_ORIGINS=""

# demoモードで X-AITuberKit-Demo-Token として要求する任意の専用トークン
AITUBERKIT_DEMO_ACCESS_TOKEN=""

# demoモードの簡易レート制限（IP・機能ごとの1分あたり回数、本番ではWAF等も併用）
AITUBERKIT_DEMO_RATE_LIMIT_PER_MINUTE="20"

# 信頼済みプロキシ配下でのみtrue。trueの場合だけ転送元IPヘッダーをレート制限に使用
AITUBERKIT_TRUST_PROXY_HEADERS="false"

# クライアント指定の外部ローカルTTSサーバーOrigin（カンマ区切り）
AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS=""

# クライアント指定の外部LM Studio/OllamaサーバーOrigin（カンマ区切り）
AITUBERKIT_ALLOWED_LLM_SERVER_ORIGINS=""

# Custom APIのreasoningやprovider metadataをクライアントへ転送する（通常はfalse推奨）
AITUBERKIT_FORWARD_CUSTOM_API_METADATA="false"

# カスタムAPI URL（サーバーサイド秘匿用、設定時はNEXT_PUBLIC版より優先）
CUSTOM_API_URL=""
# カスタムAPIヘッダー（サーバーサイド秘匿用、フロントエンド設定に上書きマージ）
CUSTOM_API_HEADERS=""
# カスタムAPIボディ（サーバーサイド秘匿用、フロントエンド設定に上書きマージ）
CUSTOM_API_BODY=""
```

::: tip 優先順位
- **URL**: `CUSTOM_API_URL` が設定されている場合、`NEXT_PUBLIC_CUSTOM_API_URL` より優先されます
- **ヘッダー・ボディ**: フロントエンド設定をベースに、サーバーサイド環境変数の値で上書きマージされます
:::

::: warning 公開URLでの利用
`CUSTOM_API_*` や `OPENAI_API_KEY` などのサーバー側秘匿値を使うAPIは、デフォルトでは `AITUBERKIT_SERVER_SECRET_ACCESS_MODE="disabled"` により拒否されます。同一マシンのローカルTTS/LLMループバック接続は例外として利用できます。公開デモでは `demo` と `AITUBERKIT_ALLOWED_ORIGINS` を設定し、外部アプリや管理用途から呼ぶ場合は `protected` と `AITUBERKIT_SERVER_SECRET_TOKEN` を使用してください。`unprotected` は従来互換用で、公開URLでは推奨されません。
:::

### セッションID（threadId）の自動送信

カスタムAPI利用時、ブラウザごとに一意のセッションID（UUID v4）が自動生成され、リクエストボディの `threadId` フィールドとして送信されます。

- セッションIDは `localStorage` に保存され、クッキー/サイトデータを削除しない限り永続的に保持されます
- **会話履歴をリセットすると、セッションIDも自動的にリセットされます**（新しいIDが生成されます）
- 外部API側でスレッド管理や会話の継続に利用できます
- 不要な場合は外部API側で無視してください

送信されるボディの例：

```json
{
  "threadId": "550e8400-e29b-41d4-a716-446655440000",
  "messages": [...],
  ...
}
```

### 対応フォーマット

カスタムAPIのSSEストリーミングレスポンスは、以下の形式を自動的にVercel AI SDK形式に正規化します：

- **OpenAI互換形式**: `choices[0].delta.content` を含むレスポンス
- **`payload.text`形式**: 一部のLLM独自形式
- **Vercel AI SDK形式**: そのまま通過

また、OpenAI互換形式の `choices[0].delta.reasoning_content` を思考プロセス（`reasoning`）として変換する機能にも対応しています。設定画面で「思考プロセスを表示」をONにすると、カスタムAPIからの思考プロセスを表示できます。

### 画像のMIMEタイプ送信

マルチモーダルを有効にしている場合、`NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE` で画像オブジェクトに `mimeType` プロパティを含めるかどうかを切り替えられます。外部APIがMIMEタイプ付きの画像入力を要求する場合は有効にしてください。

::: warning 注意
このAPIではストリーミングモードが常に有効になっています。返却形式にご注意ください。<br>
なお、OpenAI互換のAPIや一部のAPIでは動作確認を行っていますが、全てのAPIでの動作を保証するものではありません。
:::

## GPT-Live-1（v2.77.0以降）

OpenAI設定からGPT-Live-1を有効にすると、音声と推論モデルを分けた双方向音声会話を利用できます。声・推論モデル・Web検索・システムプロンプト・履歴の扱いは[GPT-Live-1 音声会話](/guide/ai/gpt-live)を参照してください。
