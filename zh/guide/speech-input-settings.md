# 语音输入设置

## 概述

语音输入设置可用于配置将麦克风语音转换为文本的方式，以及判断发言开始和结束的行为。您可以从以下四种模式中选择。

1. **浏览器标准**：使用浏览器的 Web Speech API，在发言过程中进行转录。
2. **chibi-asr** 可在录音结束后直接在浏览器中将日语语音转写为文字。
3. **OpenAI 录音后转录**：录音结束后，将音频发送到 OpenAI 转录 API。
4. **OpenAI 发言中转录**：通过 WebRTC 连接到 `gpt-live-transcribe`，并在发言过程中显示部分转录结果。

::: info 关于 OpenAI 发言中转录
此模式仅用于将语音输入转换为文本。AI 回答生成和语音合成（TTS）仍使用 AI 设置和语音设置中选择的现有处理方式。它与通过 OpenAI Realtime API 处理从语音输入到回答语音全过程的“实时 API 模式”是不同的功能。
:::

**环境变量**：

```bash
# 语音识别模式（browser, chibi-asr, whisper, live-transcription）
NEXT_PUBLIC_SPEECH_RECOGNITION_MODE=browser

# 语音识别超时（秒）
NEXT_PUBLIC_INITIAL_SPEECH_TIMEOUT=5.0

# 静音检测超时（秒）
NEXT_PUBLIC_NO_SPEECH_TIMEOUT=2.0

# 显示静音进度条（true/false）
NEXT_PUBLIC_SHOW_SILENCE_PROGRESS_BAR=true

# 连续麦克风输入模式（true/false）
NEXT_PUBLIC_CONTINUOUS_MIC_LISTENING_MODE=false

# OpenAI API 密钥（用于 OpenAI 转录）
NEXT_PUBLIC_OPENAI_KEY=

# 录音后转录使用的模型
NEXT_PUBLIC_WHISPER_TRANSCRIPTION_MODEL=gpt-transcribe
```

## 麦克风输入方法

麦克风输入有以下方法。

1. **使用键盘快捷键**

   - 按住 Alt 键（Mac 上为 Option 键）期间接收语音输入。
   - 说完后松开按键即可发送请求。
   - 从v2.64.0起，可以通过“语音输入快捷键”设置更改所使用的按键（环境变量: `NEXT_PUBLIC_VOICE_INPUT_SHORTCUT`，例如 `Alt`、`Control+Space`）。在文本输入栏中，不带修饰键的字符键不会响应。

2. **使用麦克风按钮**
   - 点击屏幕底部的麦克风按钮开始语音输入。
   - 说完后再次点击按钮即可发送请求。
   - 在“浏览器标准”和“OpenAI 发言中转录”模式下，将静音检测超时设为大于 0 秒的值，即可在静音达到设定时长后自动发送。

## 语音识别模式

### 浏览器标准

使用浏览器内置的 Web Speech API。识别结果会在发言过程中显示，且不需要 OpenAI API 密钥。识别准确性、支持的语言和可用性因浏览器和操作系统而异。

### chibi-asr（v2.84.0 及以后） {#chibi-asr}

chibi-asr 可在浏览器中将简短的日语语音转写为文字，无需转录用的 API 密钥。请通过 HTTPS 或 localhost 打开应用，并允许浏览器使用麦克风。

1. 打开“语音输入设置”，在“语音识别模式”中选择 `chibi-asr`。
2. 点击麦克风按钮开始说话，再次点击即可停止录音。您也可以按住 Alt 键（Mac 上为 Option 键）说话，松开按键即可停止录音。
3. 录音结束后，AITuberKit 会将识别出的文字发送给当前选择的 AI。首次使用时需要从 Hugging Face 下载约 30 MB 的模型，因此识别所需的时间会稍长。请等待下载完成，期间不要重新录音。如果连续 10 分钟未检测到模型加载进度更新，或模型加载完成后经过 2 分钟仍未完成识别，AITuberKit 会显示错误提示。

![在语音输入设置中选择 chibi-asr](/images/speech_chibi_k4p8s.webp)

等待麦克风授权时，您可以再次点击麦克风按钮，或松开按住的 Alt 键（Mac 上为 Option 键），取消本次录音。即使随后允许使用麦克风，AITuberKit 也不会开始录音或发送消息。

**每次最多录音 15 秒。** 达到上限后，AITuberKit 会自动停止录音并发送识别出的文字。此模式不支持在说话时显示中间结果、检测到静音后自动发送或连续麦克风输入。

音频在本地设备上处理。如果希望浏览器也能在本地朗读回答，请将语言设为日语并选择 [Chibi TTS](/zh/guide/voice-settings#chibi-tts)。识别出的文字仍会发送给对话 AI，因此使用云端 AI 时可能会产生网络流量和服务费用。

如需将 chibi-asr 设为默认语音识别模式，请设置以下环境变量。

```bash
NEXT_PUBLIC_SPEECH_RECOGNITION_MODE=chibi-asr
```

### OpenAI 录音后转录

录音结束后，将音频数据发送到 OpenAI 转录 API。需要 OpenAI API 密钥并选择模型。发言过程中不会显示中间结果。

### OpenAI 发言中转录

使用 OpenAI 的 `gpt-live-transcribe`。按下麦克风按钮后，应用会获取短期客户端密钥并开始建立 WebRTC 连接；连接完成后，发言过程中的转录结果会依次显示在输入框中。

建立连接所需的等待时间会因网络环境而异。转录会在连接完成后开始，因此请等麦克风按钮显示为已启用状态后再开始说话。模型固定为 `gpt-live-transcribe`，设置页面中不提供模型选择。

::: warning 注意
使用实时 API 模式或音频模式时，语音识别模式会固定为浏览器标准。
:::

## 发言结束设置

以下设置适用于浏览器标准和 OpenAI 发言中转录。

### 语音识别超时

设置语音识别开始后，等待检测到首次发言的时间。如果在此时间内未检测到发言，语音识别将自动停止。设置为 0 秒时，等待时间不受限制。

您可以使用滑块在 0 到 60 秒的范围内调整。

### 静音检测超时

设置语音输入过程中检测到静音后，自动完成语音识别并发送前的等待时间。设置为 0 秒时，不会因静音而自动结束，需要再次按下麦克风按钮进行发送。

您可以使用滑块在 0 到 10 秒的范围内调整。

### 显示静音进度条

设置在语音输入过程中检测到静音时是否显示进度条。启用后，会显示静音超时前的剩余时间。

### 连续麦克风输入

此设置仅适用于浏览器标准。AI 发言结束后会自动重新开始麦克风输入，并在达到设定的静音时间后发送。

如果在未识别到语音的情况下超过语音识别超时，连续麦克风输入会自动关闭。如果希望始终保持等待状态，请将语音识别超时设置为 0 秒。

::: warning 注意
在实时 API 模式下，语音识别超时、静音检测超时、静音进度条显示和连续麦克风输入设置将被禁用。
:::

## OpenAI API 设置

选择 OpenAI 录音后转录或 OpenAI 发言中转录时，需要 OpenAI API 密钥。您可以从 OpenAI 控制面板获取 API 密钥。

### 录音后转录的模型选择

模型选择仅在使用 OpenAI 录音后转录时显示。可以选择以下模型。

- **gpt-transcribe**：推荐用于新转录设置的默认模型
- **whisper-1**：需要单词级时间戳、SRT/VTT 字幕、将语音翻译为英语等功能时使用的模型
- **gpt-4o-transcribe**：基于 GPT-4o 的现有转录模型
- **gpt-4o-transcribe-diarize**：支持说话人识别的模型
- **gpt-4o-mini-transcribe**：基于 GPT-4o mini 的现有转录模型
- **gpt-4o-mini-transcribe-2025-12-15**：`gpt-4o-mini-transcribe` 的固定快照

不同模型的准确性、速度、功能和费用各不相同。通常建议从 `gpt-transcribe` 开始；仅在需要字幕、时间戳、翻译或说话人识别等特定功能时选择其他模型。

## 注意事项

- 浏览器标准语音识别的准确性和支持的语言因浏览器和操作系统而异。
- 使用 OpenAI API 的模式会产生 API 使用费用。
- OpenAI 发言中转录需要能够使用麦克风的 HTTPS 环境或 localhost。
