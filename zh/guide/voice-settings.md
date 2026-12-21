# 语音合成设置

## 概述

语音合成设置允许您配置与AI角色语音合成相关的设置。您可以选择各种语音合成引擎，并调整声音质量和参数。

```bash
# 使用的语音合成引擎
# chibi-tts,
# voicevox, koeiromap, google, stylebertvits2, aivis_speech, aivis_cloud_api, gsvitts,
# elevenlabs, openai, azure, cartesia, waffle
NEXT_PUBLIC_SELECT_VOICE="voicevox"
```

::: warning 注意
当启用实时API模式或音频模式时，不使用语音合成设置。
:::

## 选择语音合成引擎

选择您的AI角色将使用的语音合成引擎。支持以下引擎：

- VOICEVOX：专为日语设计的高质量语音合成引擎
- [Chibi TTS](#chibi-tts)：在浏览器中运行的日语专用语音合成引擎（v2.83.0及以后）
- Koeiromap：情感表达丰富的日语语音合成引擎
- Google Text-to-Speech：支持多种语言的Google Cloud Text-to-Speech服务
- Style-Bert-VITS2：可控制风格的高质量语音合成引擎（支持日语、英语和中文）
- AivisSpeech：使Style-Bert-VITS2模型易于使用的日语语音合成引擎
- Aivis Cloud API：AivisSpeech的云版本
- GSVI TTS：可定制的语音合成引擎
- ElevenLabs：支持多种语言的高质量语音合成服务
- Cartesia：高质量语音合成服务
- Waffle (Aniwaffle)：专注于日语、情感丰富的语音合成服务（v2.82.0及以后）
- OpenAI TTS：OpenAI提供的支持多种语言的语音合成服务
- Azure TTS：Microsoft Azure提供的多语言语音合成服务
## 语音测试

语音测试允许您播放所选语音合成引擎的声音。

### 执行语音测试

1. 选择语音合成引擎。
2. 在语音测试中输入您想要播放的文本。
3. 点击"播放"按钮。
4. 语音将会播放。

## Chibi TTS（v2.83.0及以后） {#chibi-tts}

Chibi TTS 可直接在浏览器中朗读日语文本，无需申请语音合成服务的 API 密钥或搭建语音合成服务器。用于对话的 AI 服务仍需单独配置。

1. 通过 HTTPS 或 `localhost` 打开 AITuberKit，在[基本设置](/zh/guide/basic-settings)中将语言设为日语。
2. 在「简易设置」的「语音」部分或「语音合成设置」中选择「使用 chibi-tts」。
3. 选择语音模型 `int4`（默认）或 `int8`，再选择说话人 `mio`（默认）或 `yamato`。
4. 在「语音合成设置」的「语音测试」中输入日语文本，点击「播放」。

![选择 Chibi TTS 语音模型和说话人的界面](/images/voice_chibi_f7m2k.webp)

首次使用时，浏览器需要从 Hugging Face 下载读音词典和模型，因此要稍等片刻才能听到声音。切换到日语以外的语言时，语音合成引擎会自动切换为 Google Text-to-Speech。切回日语后，请重新选择 Chibi TTS。

VRM 角色会随说话时的音量变化张嘴和闭嘴。即使角色面带微笑，也能在停顿时更自然地合上嘴。

### 通过环境变量设置初始值

```bash
NEXT_PUBLIC_SELECT_VOICE="chibi-tts"
# chibi-tts（在浏览器中合成日语语音）
# 语音模型：int4、int8
NEXT_PUBLIC_CHIBI_TTS_MODEL="int4"
# 说话人：mio、yamato
NEXT_PUBLIC_CHIBI_TTS_VOICE="mio"
```

## VOICEVOX

```bash
# 服务器URL
VOICEVOX_SERVER_URL=http://localhost:50021
# 说话者ID
NEXT_PUBLIC_VOICEVOX_SPEAKER=46
# 速度
NEXT_PUBLIC_VOICEVOX_SPEED=1.0
# 音高
NEXT_PUBLIC_VOICEVOX_PITCH=0.0
# 语调
NEXT_PUBLIC_VOICEVOX_INTONATION=1.0
```

[VOICEVOX](https://voicevox.hiroshiba.jp/)是专为日语设计的高质量语音合成引擎。

### 服务器URL

设置访问VOICEVOX Engine API的URL。本地运行VOICEVOX的标准URL是`http://localhost:50021`。

在公开部署中将 `VOICEVOX_SERVER_URL` 设置为服务器端环境变量时，使用该URL的TTS API会受到 `AITUBERKIT_SERVER_SECRET_ACCESS_MODE` 控制。公开演示环境请使用 `demo`，外部应用或管理用途请使用 `protected`。

### 说话者选择

从VOICEVOX中可用的说话者中选择。您可以使用"更新说话者列表"按钮获取最新的说话者列表。您可以使用"测试语音"按钮测试所选说话者的声音。

当AITuberKit与VOICEVOX运行在同一台机器上时，可以在默认的 `disabled` 模式下更新说话者列表。使用另一台主机上的VOICEVOX时，请将其Origin添加到 `AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS`。公开URL请根据需要使用 `protected` 或 `demo`。

### 语音参数调整

- **速度**：可在0.5至2.0范围内调整（值越大，说话越快）
- **音高**：可在-0.15至0.15范围内调整（值越大，声音越高）
- **语调**：可在0.0至2.0范围内调整（值越大，语调越强）

## Koeiromap

```bash
# API密钥
NEXT_PUBLIC_KOEIROMAP_KEY=
```

[Koeiromap](https://koemotion.rinna.co.jp)是一种情感表达丰富的日语语音合成引擎。现已更名为Koemotion。

### API密钥

设置使用Koeiromap API的API密钥。API密钥可从[Koemotion](https://koemotion.rinna.co.jp)获取。

### 预设和调整

- **预设**：您可以从"可爱"、"有活力"、"酷"和"深沉"等预设中选择
- **X轴**：在-10至10范围内调整声音质量
- **Y轴**：在-10至10范围内调整声音质量

## Google Text-to-Speech

```bash
# 认证JSON文件的路径
GOOGLE_APPLICATION_CREDENTIALS="./credentials.json"
# API密钥
GOOGLE_TTS_KEY=""
# 语言/模型设置
NEXT_PUBLIC_GOOGLE_TTS_TYPE=
```

Google Cloud Text-to-Speech是支持多种语言的语音合成服务。

### 设置

- **语言选择**：设置要使用的语言/语音模型
- **认证**：需要API密钥或认证JSON文件（credentials.json）

有关详细的语音模型，请参阅[Google Cloud官方文档](https://cloud.google.com/text-to-speech/docs/voices)。

## Style-Bert-VITS2

```bash
# 服务器URL
STYLEBERTVITS2_SERVER_URL=""
# API密钥
STYLEBERTVITS2_API_KEY=""
# 模型ID
NEXT_PUBLIC_STYLEBERTVITS2_MODEL_ID=0
# 风格
NEXT_PUBLIC_STYLEBERTVITS2_STYLE=Neutral
# SDP/DP混合比例
NEXT_PUBLIC_STYLEBERTVITS2_SDP_RATIO=0.2
# 说话速度
NEXT_PUBLIC_STYLEBERTVITS2_LENGTH=1.0
```

[Style-Bert-VITS2](https://github.com/litagin02/Style-Bert-VITS2)是一种可控制风格的高质量语音合成引擎。它支持日语、英语和中文。

### 服务器URL

设置Style-Bert-VITS2服务器的URL。

### API密钥

使用RunPod启动时需要此项。通常不需要设置。

### 语音参数调整

- **模型ID**：指定要使用的模型ID
- **风格**：指定语音风格（例如，Neutral）
- **SDP/DP混合比例**：可在0.0至1.0范围内调整
- **说话速度**：可在0.0至2.0范围内调整

## AivisSpeech

```bash
# 服务器URL
AIVIS_SPEECH_SERVER_URL=http://localhost:10101
# 说话者ID
NEXT_PUBLIC_AIVIS_SPEECH_SPEAKER=888753760
# 速度
NEXT_PUBLIC_AIVIS_SPEECH_SPEED=1.0
# 音高
NEXT_PUBLIC_AIVIS_SPEECH_PITCH=0.0
# 节拍动态
NEXT_PUBLIC_AIVIS_SPEECH_TEMPO_DYNAMICS="1.0"
# 风格强度
NEXT_PUBLIC_AIVIS_SPEECH_INTONATION_SCALE="1.0"
# 语音前静音时间
NEXT_PUBLIC_AIVIS_SPEECH_PRE_PHONEME_LENGTH="0.1"
# 语音后静音时间
NEXT_PUBLIC_AIVIS_SPEECH_POST_PHONEME_LENGTH="0.1"
```

[AivisSpeech](https://aivis-project.com/)是一种日语语音合成引擎。

### 服务器URL

设置AivisSpeech服务器的URL。本地运行AivisSpeech的标准URL是`http://localhost:10101`。

在公开部署中将 `AIVIS_SPEECH_SERVER_URL` 设置为服务器端环境变量时，使用该URL的TTS API会受到 `AITUBERKIT_SERVER_SECRET_ACCESS_MODE` 控制。公开演示环境请使用 `demo`，外部应用或管理用途请使用 `protected`。

### 说话者选择

从AivisSpeech中可用的说话者中选择。您可以使用"更新说话者列表"按钮更新说话者列表。

当AITuberKit与AivisSpeech运行在同一台机器上时，可以在默认的 `disabled` 模式下更新说话者列表。使用另一台主机上的AivisSpeech时，请将其Origin添加到 `AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS`。公开URL请根据需要使用 `protected` 或 `demo`。

### 语音参数调整

- **速度**：可在0.5至2.0范围内调整（值越大，说话越快）
- **说话者选择**：从可用的说话者中选择
- **音高**：可在-0.15至0.15范围内调整
- **节拍动态**：可在0.5至2.0范围内调整
- **风格强度**：可在0.0至2.0范围内调整（受风格影响）
- **语音前静音时间**：可在0.0至1.0范围内调整
- **语音后静音时间**：可在0.0至1.0范围内调整

## Aivis Cloud API

```bash
# API密钥
AIVIS_CLOUD_API_KEY=""
# 模型UUID
NEXT_PUBLIC_AIVIS_CLOUD_MODEL_UUID=""
# 风格ID
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_ID="0"
# 风格名称
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_NAME=""
# 是否使用风格名称（true/false）
NEXT_PUBLIC_AIVIS_CLOUD_USE_STYLE_NAME="false"
# 速度
NEXT_PUBLIC_AIVIS_CLOUD_SPEED="1.0"
# 音高
NEXT_PUBLIC_AIVIS_CLOUD_PITCH="0.0"
# 节拍动态
NEXT_PUBLIC_AIVIS_CLOUD_TEMPO_DYNAMICS="1.0"
# 情感表达强度
NEXT_PUBLIC_AIVIS_CLOUD_INTONATION_SCALE="1.0"
# 语音前静音时间
NEXT_PUBLIC_AIVIS_CLOUD_PRE_PHONEME_LENGTH="0.1"
# 语音后静音时间
NEXT_PUBLIC_AIVIS_CLOUD_POST_PHONEME_LENGTH="0.1"
```

[Aivis Cloud API](https://hub.aivis-project.com/cloud-api/)是AivisSpeech的云版本。

### API密钥
设置使用Aivis Cloud API的API密钥。您可以从[Aivis Cloud](https://hub.aivis-project.com/cloud-api/)获取API密钥。

### 模型UUID
设置要使用的模型的UUID。您可以在[AivisHub](https://hub.aivis-project.com/)找到模型列表。

### 风格ID / 风格名称
设置要使用的风格的ID或名称。您可以从模型详细页面查看。默认为`0`或`Normal`。

### 语音参数调整
- **速度**：可在0.5至2.0范围内调整（值越大，说话越快）
- **音高**：可在-0.15至0.15范围内调整（值越大，声音越高）
- **节拍动态**：可在0.5至2.0范围内调整
- **情感表达强度**：可在0.0至2.0范围内调整（受风格影响）
- **语音前静音时间**：可在0.0至1.0范围内调整
- **语音后静音时间**：可在0.0至1.0范围内调整

## GSVI TTS

```bash
# 服务器URL
GSVI_TTS_URL=http://127.0.0.1:5000/tts
# 旧客户端公开设置（用于兼容）
NEXT_PUBLIC_GSVI_TTS_URL=""
# 模型ID
NEXT_PUBLIC_GSVI_TTS_MODEL_ID=0
# 批处理大小
NEXT_PUBLIC_GSVI_TTS_BATCH_SIZE=2
# 说话速率
NEXT_PUBLIC_GSVI_TTS_SPEECH_RATE=1.0
```

GSVI TTS是一种可定制的语音合成引擎。界面语言为日语、中文（简体・繁体）、英语、韩语时可以使用。选择其他语言时，会自动切换为Google Text-to-Speech。

### 服务器URL

设置GSVI TTS服务器的URL。新设置使用服务器端的 `GSVI_TTS_URL`，并通过AITuberKit的 `/api/tts-gsvi` 获取语音。同一台机器上的环回URL可在默认的 `disabled` 模式下使用。`NEXT_PUBLIC_GSVI_TTS_URL` 用于兼容旧设置。

### 语音参数调整

- **模型ID**：指定要使用的模型ID
- **批处理大小**：影响推理速度（1-100，越大越快但内存使用量也越大）
- **说话速率**：可在0.5至2.0范围内调整

## ElevenLabs

```bash
# API密钥
ELEVENLABS_API_KEY=""
# 语音ID
NEXT_PUBLIC_ELEVENLABS_VOICE_ID=""
```

[ElevenLabs](https://elevenlabs.io/api)是支持多种语言的高质量语音合成服务。

### API密钥

设置使用ElevenLabs API的API密钥。

### 语音ID

设置要使用的语音ID（可从[ElevenLabs API](https://api.elevenlabs.io/v1/voices)查看）

## Cartesia

```bash
# API密钥
CARTESIA_API_KEY=""
# 模型ID
NEXT_PUBLIC_CARTESIA_VOICE_ID=""
```

[Cartesia](https://cartesia.ai/)是高质量语音合成服务。

### API密钥

设置使用Cartesia API的API密钥。您可以从[Cartesia](https://cartesia.ai/)获取API密钥。免费可用。

### 模型ID
设置要使用的语音模型ID。您可以从[这里](https://docs.cartesia.ai/api-reference/voices/list)查看模型。

## Waffle (Aniwaffle)（v2.82.0及以后）

```bash
# API密钥
ANIWAFFLE_API_KEY=""
# 语音ID（为空时使用 ANIWAFFLE_VOICE_ID，仍未设置则使用内置语音“凪”）
NEXT_PUBLIC_ANIWAFFLE_VOICE_ID=""
# 服务器端的语音ID（设置界面的语音ID为空时使用）
ANIWAFFLE_VOICE_ID=""
```

[Waffle](https://aniwaffle.com)是Aniwaffle提供的专注于日语、情感丰富的语音合成API。

### API密钥

设置使用Waffle API的API密钥。您可以从[Aniwaffle](https://aniwaffle.com)获取API密钥。如果未在设置界面中输入，则使用服务器端的 `ANIWAFFLE_API_KEY`。

### 选择语音类型

输入API密钥并点击“更新说话者列表”后，会从Waffle获取该API密钥可用的语音列表，并可从下拉菜单中选择。如果已输入API密钥，打开设置界面时也会获取列表。

### 语音ID

也可以直接输入语音ID。留空时使用服务器端环境变量 `ANIWAFFLE_VOICE_ID`，如果该变量也未设置，则使用内置语音“凪”（`builtin_voice_062`）。

要使用其他语音，请在Aniwaffle的Studio中打开语音，通过“More actions › Copy ID”复制ID。详情请参阅[Waffle语音文档](https://aniwaffle.com/docs/voices)。

### 情感表达与声音标签

角色的情感会自动反映到语音表演中。`happy` / `angry` / `sad` / `surprised` 会作为Waffle的情感标签发送，`neutral` / `relaxed` 则不带标签朗读。

对话文本中包含的以下声音标签会原样传递给Waffle。其他 `[...]` 或 `<...>` 形式的标签会在发送前移除。

`[sighing]` `[gasping]` `[panting]` `[sniffing]` `[laughing]` `[groaning]` `[crying]` `[coughing]`

::: tip
使用服务器端 `ANIWAFFLE_API_KEY` / `ANIWAFFLE_VOICE_ID` 的请求会受到[服务器端保密环境变量](/zh/guide/ai/model-provider#服务器端保密环境变量)的访问控制。在设置界面中输入了自己的API密钥时不受此限制。
:::

## OpenAI TTS

```bash
# API密钥
OPENAI_TTS_KEY=""
# 语音类型
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# 模型
NEXT_PUBLIC_OPENAI_TTS_MODEL=tts-1
# 说话速度
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0
```

OpenAI提供的多语言语音合成服务。

### API密钥

设置使用OpenAI API的API密钥。

### 语音参数调整

- **语音类型**：从alloy、echo、fable、onyx、nova、shimmer中选择
- **模型**：从tts-1（标准）、tts-1-hd（高质量）或gpt-4o-mini-tts中选择
- **说话速度**：可在0.25至4.0范围内调整

## Azure OpenAPI TTS

```bash
# API密钥
AZURE_TTS_KEY=""
# 端点
AZURE_TTS_ENDPOINT=""
# 语音类型
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# 说话速度
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0
```

Microsoft Azure提供的多语言语音合成服务。

### API密钥

设置Azure TTS API密钥。

### 端点

设置Azure TTS端点URL。

### 语音参数调整

- **语音类型**：选择要使用的语音类型
- **说话速度**：可在0.25至4.0范围内调整
