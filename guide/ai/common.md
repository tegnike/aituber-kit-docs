# AI設定

## 概要

AITuberKitでは、複数のAIサービスと連携して、キャラクターの会話能力を実現します。このページでは、AI設定の基本的な内容と、サポートされているAIサービスについて説明します。

**環境変数**:

```bash
# AIサービスの選択
# openai, anthropic, google, azure, xai, groq, cohere,
# mistralai, perplexity, fireworks, deepseek, openrouter, orcarouter, apiroute,
# lmstudio, ollama, dify, custom-api
NEXT_PUBLIC_SELECT_AI_SERVICE=openai

# 選択するAIモデル名
NEXT_PUBLIC_SELECT_AI_MODEL="gpt-6-luna"

# カスタムモデルを利用の有無
NEXT_PUBLIC_CUSTOM_MODEL="false"

# 過去のメッセージ保持数
NEXT_PUBLIC_MAX_PAST_MESSAGES=10

# 会話のランダム性を調整する温度パラメータ（0.0～2.0、OpenAIのGPT-6系には適用されません）
NEXT_PUBLIC_TEMPERATURE=0.7

# 最大トークン数
NEXT_PUBLIC_MAX_TOKENS=4096
```

## サポートされているAIサービス

AITuberKitは以下のAIサービスをサポートしています：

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
- カスタムAPI

各サービスの利用には、対応するAPIキーが必要です。

::: tip
APIキーには利用料金が発生する場合があります。各サービスの料金体系を確認してから利用してください。
:::

## 会話設定

AITuberKitでは、AIとの会話に関する以下の設定が可能です：

- **過去のメッセージ保持数**: 会話の履歴として保持するメッセージの数を設定します。数が多いほど文脈を理解した応答が得られますが、APIの利用コストが増加します。
- **温度設定**: 応答のランダム性を調整できます。値が高いほど多様な応答になり、低いほど決定的な応答になります。OpenAIのGPT-6系では、推論レベルが `none` でも温度は適用されません。温度設定に対応するモデルに戻すと、保存していた値が再び使われます。
- **最大トークン数**: 応答の最大トークン数を設定します。この値は利用中のAIモデルによって異なります。

## 推論モード

一部のAIモデルでは、推論モード（Reasoning Mode）を有効にすることで、AIがより深い思考プロセスを経て回答を生成します。

![推論モードの思考テキスト表示](/images/ai_t8h2k.webp)

```bash
# 推論モードの有効化（true/false）
NEXT_PUBLIC_REASONING_MODE=false

# 推論レベル（none/minimal/low/medium/high/xhigh/max、対応値はプロバイダー・モデルにより異なる）
NEXT_PUBLIC_REASONING_EFFORT=none

# 推論トークンバジェット（Anthropic, Cohere, Google用）
NEXT_PUBLIC_REASONING_TOKEN_BUDGET=8192

# 思考プロセスの常時表示（true/false）
NEXT_PUBLIC_SHOW_THINKING_TEXT=false
```

### 推論レベル

OpenAIの標準モデルは `gpt-6-luna` です。推論モードがオフのときは、AITuberKitが `none` を明示的に送信します。推論を使うには、推論モードをオンにして `low` などのレベルを選んでください。

YouTubeの会話継続判定・コメント選択・話題生成と、PDFからスライド台本を作成する処理では、Lunaの推論レベルは `none` です。会話用の推論レベルを変更しても、これらの処理には反映されません。

モデルによって選択可能な推論レベルが異なります。たとえば、Groqの `openai/gpt-oss-20b` と `openai/gpt-oss-120b` は `none` に対応していません。環境変数や保存した設定が `none` の場合、この2つのモデルでは起動時に `medium` に切り替わります。

- **none**: 推論を明示的に無効化
- **minimal**: 最小限の推論（対応モデルのみ）
- **low**: 軽い推論（高速）
- **medium**: 標準的な推論
- **high**: 深い推論（高精度だが低速）
- **xhigh**: さらに深い推論（対応モデルのみ）
- **max**: 最大限の推論（対応モデルのみ、v2.81.0以降）

推論モードをオンにしたとき、保存されている推論レベルを選択中のモデルが受け付けない場合は、そのモデルで使える値（`medium`、なければ `high` など）に置き換えて送信します。

Ollamaでは、推論対応モデルやカスタムモデルで `none` / `low` / `medium` / `high` を選択できます。

### 思考テキストの表示

「思考テキストを常に表示」を有効にすると、AIの思考プロセスを会話ログに表示できます。
