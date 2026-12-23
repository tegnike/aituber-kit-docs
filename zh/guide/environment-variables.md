# 环境变量列表

## 概述

本页面说明了AITuberKit可以使用的所有环境变量。这些环境变量可以在`.env`文件中设置，以自定义应用程序的行为。

::: tip
所有环境变量的示例都列在`.env.example`文件中。复制此文件以创建`.env`文件。
:::

## 基本设置

详情请参阅[基本设置](/guide/basic-settings)。

```bash
# 默认语言设置（指定以下值之一）
# ja: 日语, en: 英语, ko: 韩语, zh-CN: 中文(简体), zh-TW: 中文(繁体), vi: 越南语
# fr: 法语, es: 西班牙语, pt: 葡萄牙语, de: 德语
# ru: 俄语, it: 意大利语, ar: 阿拉伯语, hi: 印地语, pl: 波兰语
NEXT_PUBLIC_SELECT_LANGUAGE=en

# 站点URL（用于OGP和Twitter卡片图片URL）
NEXT_PUBLIC_SITE_URL="https://aituberkit.com"

# 用日语发音英语单词的设置（true/false）
NEXT_PUBLIC_CHANGE_ENGLISH_TO_JAPANESE=false

# 限制模式的启用/禁用（true/false）
# Cloudflare部署时设置为true
NEXT_PUBLIC_RESTRICTED_MODE="false"

# 演示模式的启用/禁用（true/false）
# 启用时禁用GPT-Live、实时API、音频模式和OpenAI TTS
NEXT_PUBLIC_DEMO_MODE="false"

# 部署到GitHub Pages等子路径时使用的基础路径
BASE_PATH=""

# Live2D功能的启用/禁用（true/false）
NEXT_PUBLIC_LIVE2D_ENABLED="false"

# 背景图片路径
NEXT_PUBLIC_BACKGROUND_IMAGE_PATH=/backgrounds/bg-c.png

# 助手文本显示设置（true/false）
NEXT_PUBLIC_SHOW_ASSISTANT_TEXT=true

# 回答框样式（bubble: 玻璃气泡, borderless: 无边框字幕风格）
NEXT_PUBLIC_ASSISTANT_TEXT_STYLE="borderless"

# 角色名称显示设置（true/false）
NEXT_PUBLIC_SHOW_CHARACTER_NAME=true

# 控制面板显示设置（true/false）
NEXT_PUBLIC_SHOW_CONTROL_PANEL=true

# 输入表单显示设置（true/false）
NEXT_PUBLIC_SHOW_INPUT_FORM=true

# 显示/隐藏设置界面的快捷键（Mod表示Ctrl或Cmd）
NEXT_PUBLIC_SETTINGS_TOGGLE_SHORTCUT=Mod+Period

# 颜色主题设置（default, cool, mono, ocean, forest, sunset）
NEXT_PUBLIC_COLOR_THEME=default
```

## 角色设置

详情请参阅[角色设置](/guide/character/common)。

### 通用设置

```bash
# 角色名称
NEXT_PUBLIC_CHARACTER_NAME=Nike-chan

# 使用的模型类型（vrm, live2d, pngtuber, livliv）
NEXT_PUBLIC_MODEL_TYPE=vrm

# 用户显示名
NEXT_PUBLIC_USER_DISPLAY_NAME=YOU

# 自定义预设名称
NEXT_PUBLIC_CUSTOM_PRESET_NAME1="预设1"
NEXT_PUBLIC_CUSTOM_PRESET_NAME2="预设2"
NEXT_PUBLIC_CUSTOM_PRESET_NAME3="预设3"
NEXT_PUBLIC_CUSTOM_PRESET_NAME4="预设4"
NEXT_PUBLIC_CUSTOM_PRESET_NAME5="预设5"

# 角色预设
NEXT_PUBLIC_SYSTEM_PROMPT=""
NEXT_PUBLIC_CHARACTER_PRESET1="你是一个名叫Nike的AI助手。"
NEXT_PUBLIC_CHARACTER_PRESET2="你是一个名叫Nike的AI助手。"
NEXT_PUBLIC_CHARACTER_PRESET3="你是一个名叫Nike的AI助手。"
NEXT_PUBLIC_CHARACTER_PRESET4="你是一个名叫Nike的AI助手。"
NEXT_PUBLIC_CHARACTER_PRESET5="你是一个名叫Nike的AI助手。"
```

### 角色位置设置

```bash
# VRM/Live2D角色位置设置
NEXT_PUBLIC_CHARACTER_POSITION="0,0,0,1"
NEXT_PUBLIC_CHARACTER_ROTATION="0,0,0"
NEXT_PUBLIC_FIXED_CHARACTER_POSITION="false"
```

### VRM设置

```bash
# 所选VRM模型的路径
NEXT_PUBLIC_SELECTED_VRM_PATH=/vrm/nikechan_v2.vrm

# VRM角色的照明强度（0.1-3.0）
NEXT_PUBLIC_LIGHTING_INTENSITY=1.0

# 画面融合光照的反映强度（0.0-2.0）
NEXT_PUBLIC_SCREEN_LIGHTING_STRENGTH="1.0"

# 启用/禁用思考中姿势（true/false）
NEXT_PUBLIC_THINKING_POSE_ENABLED=false

# 思考中显示的姿势ID
NEXT_PUBLIC_THINKING_POSE_ID=think
```

### PNGTuber设置

```bash
# PNGTuber模型的路径
NEXT_PUBLIC_SELECTED_PNGTUBER_PATH=/pngtuber/nike01

# PNGTuber口型同步灵敏度（0-100）
NEXT_PUBLIC_PNGTUBER_SENSITIVITY=50

# PNGTuber色度键设置
NEXT_PUBLIC_PNGTUBER_CHROMA_KEY_ENABLED=false
NEXT_PUBLIC_PNGTUBER_CHROMA_KEY_COLOR=#00FF00
NEXT_PUBLIC_PNGTUBER_CHROMA_KEY_TOLERANCE=50

# PNGTuber位置和大小设置
NEXT_PUBLIC_PNGTUBER_SCALE=1.0
NEXT_PUBLIC_PNGTUBER_OFFSET_X=0
NEXT_PUBLIC_PNGTUBER_OFFSET_Y=0
```

### LivLiv设置

```bash
# LivLiv模型（.livliv）的路径。为空表示未选择
NEXT_PUBLIC_SELECTED_LIVLIV_PATH=""

# LivLiv位置和大小设置（位置为相对于画面宽度/高度的比例）
NEXT_PUBLIC_LIVLIV_SCALE="1.0"
NEXT_PUBLIC_LIVLIV_OFFSET_X="0"
NEXT_PUBLIC_LIVLIV_OFFSET_Y="0"
```

### 记忆设置

```bash
# 记忆功能的启用/禁用
NEXT_PUBLIC_MEMORY_ENABLED=false

# 相似度阈值（0.1-0.95）
NEXT_PUBLIC_MEMORY_SIMILARITY_THRESHOLD=0.7

# 搜索结果上限（1-10）
NEXT_PUBLIC_MEMORY_SEARCH_LIMIT=5

# 上下文最大令牌数
NEXT_PUBLIC_MEMORY_MAX_CONTEXT_TOKENS=1000
```

### Live2D设置

```bash
# 所选Live2D模型的模型文件路径
NEXT_PUBLIC_SELECTED_LIVE2D_PATH=/live2d/nike01/nike01.model3.json

# 情绪设置（可以用逗号指定多个）
NEXT_PUBLIC_NEUTRAL_EMOTIONS=Neutral
NEXT_PUBLIC_HAPPY_EMOTIONS=Happy,Happy2
NEXT_PUBLIC_SAD_EMOTIONS=Sad,Sad2,Troubled
NEXT_PUBLIC_ANGRY_EMOTIONS=Angry,Focus
NEXT_PUBLIC_RELAXED_EMOTIONS=Relaxed
NEXT_PUBLIC_SURPRISED_EMOTIONS=Neutral

# 动作组设置
NEXT_PUBLIC_IDLE_MOTION_GROUP=Idle
NEXT_PUBLIC_NEUTRAL_MOTION_GROUP=Neutral
NEXT_PUBLIC_HAPPY_MOTION_GROUP=Happy
NEXT_PUBLIC_SAD_MOTION_GROUP=Sad
NEXT_PUBLIC_ANGRY_MOTION_GROUP=Angry
NEXT_PUBLIC_RELAXED_MOTION_GROUP=Relaxed
NEXT_PUBLIC_SURPRISED_MOTION_GROUP=Neutral
```

## AI设置

详情请参阅[AI设置](/guide/ai/common)。

### 通用设置

```bash
# AI服务选择
# openai, anthropic, google, azure, xai, groq, cohere,
# mistralai, perplexity, fireworks, deepseek, openrouter, orcarouter, apiroute,
# lmstudio, ollama, dify, custom-api
NEXT_PUBLIC_SELECT_AI_SERVICE=openai

# 所选AI模型名称
NEXT_PUBLIC_SELECT_AI_MODEL="gpt-6-luna"

# 是否使用自定义模型
NEXT_PUBLIC_CUSTOM_MODEL="false"

# 保留的过去消息数量
NEXT_PUBLIC_MAX_PAST_MESSAGES=10

# 调整对话随机性的温度参数（0.0-2.0，不适用于 OpenAI 的 GPT-6 系列模型）
NEXT_PUBLIC_TEMPERATURE=0.7

# 最大令牌数
NEXT_PUBLIC_MAX_TOKENS=4096

# 启用推理模式（true/false）
NEXT_PUBLIC_REASONING_MODE=false

# 推理级别（none/minimal/low/medium/high/xhigh/max，支持的值因提供商/模型而异）
NEXT_PUBLIC_REASONING_EFFORT=none

# 推理令牌预算
NEXT_PUBLIC_REASONING_TOKEN_BUDGET=8192

# 始终显示思考过程（true/false）
NEXT_PUBLIC_SHOW_THINKING_TEXT=false
```

### AI服务设置

```bash
# OpenAI API密钥
OPENAI_API_KEY=sk-...

# Anthropic API密钥
ANTHROPIC_API_KEY=sk-ant-...

# Google Gemini API密钥
GOOGLE_API_KEY=...

# 启用搜索接地功能
NEXT_PUBLIC_USE_SEARCH_GROUNDING=true

# 搜索接地功能的动态阈值
NEXT_PUBLIC_DYNAMIC_RETRIEVAL_THRESHOLD=""

# Azure OpenAI API密钥
AZURE_API_KEY=...
# Azure OpenAI端点
AZURE_ENDPOINT="https://RESOURCE_NAME.openai.azure.com/openai/deployments/DEPLOYMENT_NAME/chat/completions?api-version=API_VERSION"

# xAI API密钥
XAI_API_KEY=...

# Groq API密钥
GROQ_API_KEY=...

# Cohere API密钥
COHERE_API_KEY=...

# Mistral AI API密钥
MISTRALAI_API_KEY=...

# Perplexity API密钥
PERPLEXITY_API_KEY=...

# Fireworks API密钥
FIREWORKS_API_KEY=...

# DeepSeek API密钥
DEEPSEEK_API_KEY=...

# OpenRouter API密钥
OPENROUTER_API_KEY=...

# OrcaRouter API密钥
ORCAROUTER_API_KEY=...

# API Route API密钥（仅服务器端）
APIROUTE_API_KEY=...

# 本地LLM URL
# 例如 Ollama: http://localhost:11434/v1/chat/completions
# 例如 LM Studio: http://localhost:1234/v1/chat/completions
NEXT_PUBLIC_LOCAL_LLM_URL=""

# Dify API密钥
DIFY_API_KEY=""
# Dify API URL
DIFY_URL=""

# 自定义API URL
NEXT_PUBLIC_CUSTOM_API_URL=""
# 自定义API头
NEXT_PUBLIC_CUSTOM_API_HEADERS=""
# 自定义API主体
NEXT_PUBLIC_CUSTOM_API_BODY=""
# 在自定义API中启用系统消息（true/false）
NEXT_PUBLIC_INCLUDE_SYSTEM_MESSAGES_IN_CUSTOM_API=true
# 在图像对象中包含MIME类型（true/false）
NEXT_PUBLIC_CUSTOM_API_INCLUDE_MIME_TYPE=""

# 自定义API URL（服务器端保密用，设置时优先于NEXT_PUBLIC版本）
CUSTOM_API_URL=""
# 自定义API头（服务器端保密用，覆盖合并到前端设置）
CUSTOM_API_HEADERS=""
# 自定义API主体（服务器端保密用，覆盖合并到前端设置）
CUSTOM_API_BODY=""
```

### 服务器端密钥和资源 API 访问控制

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
```

使用服务器端密钥或资源的API会受到这些设置控制，例如 `CUSTOM_API_*`、服务器端API密钥、聊天日志保存、VOICEVOX/AivisSpeech 服务器URL以及说话人列表更新等。部署到公开URL时，请至少明确选择 `disabled`、`protected` 或 `demo` 之一。如果用户在浏览器设置中使用自己的API密钥，通常不需要为此设置进行额外操作。

### 多模态设置

```bash
# 多模态功能启用设置（true/false）
# 在Azure、OpenRouter、OrcaRouter、API Route、本地LLM、自定义API以及其他模型的自定义模型选择时使用
NEXT_PUBLIC_ENABLE_MULTIMODAL="true"

# 用于让AI判断是否需要使用多模态功能的提示词
NEXT_PUBLIC_MULTIMODAL_AI_DECISION_PROMPT=""

# 图像显示位置设置
# input: 输入区域, side: 侧边栏, icon: 图标
NEXT_PUBLIC_IMAGE_DISPLAY_POSITION="input"
```

### 实时API设置

```bash
# 启用实时API模式
NEXT_PUBLIC_REALTIME_API_MODE=false

# 使用Realtime API时在前端环境变量中设置
NEXT_PUBLIC_OPENAI_API_KEY=sk-...
NEXT_PUBLIC_AZURE_API_KEY=...
# NEXT_PUBLIC_AZURE_API_KEY的旧名称（用于向后兼容）
NEXT_PUBLIC_AZURE_KEY=...
NEXT_PUBLIC_AZURE_ENDPOINT=...

# 实时API模式内容类型（input_text或input_audio）
NEXT_PUBLIC_REALTIME_API_MODE_CONTENT_TYPE=input_text

# 实时API模式语音
# OpenAI: alloy, coral, echo, verse, ballad, ash, shimmer, sage
# Azure: alloy, amuch, breeze, cove, dan, echo, elan, ember, jupiter, marilyn, shimmer
NEXT_PUBLIC_REALTIME_API_MODE_VOICE=alloy
```

### 音频模式设置

```bash
# 启用音频模式
NEXT_PUBLIC_AUDIO_MODE=false

# 使用Audio API时在前端环境变量中设置
NEXT_PUBLIC_OPENAI_API_KEY=sk-...

# 音频模式输入类型（input_text或input_audio）
NEXT_PUBLIC_AUDIO_MODE_INPUT_TYPE=input_text

# 音频模式语音（alloy, coral, echo, verse, ballad, ash, shimmer, sage）
NEXT_PUBLIC_AUDIO_MODE_VOICE=alloy
```

### 外部链接模式设置

```bash
# 启用外部链接模式
NEXT_PUBLIC_EXTERNAL_LINKAGE_MODE=true

# 外部连接 WebSocket URL
NEXT_PUBLIC_EXTERNAL_LINKAGE_URL="ws://localhost:8000/ws"
```

## 语音合成设置

详情请参阅[语音合成设置](/guide/voice-settings)。

```bash
# 使用的语音合成引擎
# chibi-tts,
# voicevox, koeiromap, google, stylebertvits2, aivis_speech, aivis_cloud_api, gsvitts,
# elevenlabs, openai, azure, cartesia, waffle
NEXT_PUBLIC_SELECT_VOICE="voicevox"

# chibi-tts（在浏览器中合成日语语音）
# 语音模型：int4、int8
NEXT_PUBLIC_CHIBI_TTS_MODEL="int4"
# 说话人：mio、yamato
NEXT_PUBLIC_CHIBI_TTS_VOICE="mio"

# VOICEVOX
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

# Koeiromap
# API密钥
NEXT_PUBLIC_KOEIROMAP_KEY=

# Google Text-to-Speech
# 认证JSON文件的路径
GOOGLE_APPLICATION_CREDENTIALS="./credentials.json"
# API密钥
GOOGLE_TTS_KEY=""
# 语言/模型设置
NEXT_PUBLIC_GOOGLE_TTS_TYPE=

# Style-Bert-VITS2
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

# AivisSpeech
# 服务器URL
AIVIS_SPEECH_SERVER_URL=http://localhost:10101
# 说话者ID
NEXT_PUBLIC_AIVIS_SPEECH_SPEAKER=888753760
# 速度
NEXT_PUBLIC_AIVIS_SPEECH_SPEED=1.0
# 音高
NEXT_PUBLIC_AIVIS_SPEECH_PITCH=0.0# 风格强度 / Intonation Scale
NEXT_PUBLIC_AIVIS_SPEECH_INTONATION_SCALE="1.0"
# 节拍动态 / Tempo Dynamics
NEXT_PUBLIC_AIVIS_SPEECH_TEMPO_DYNAMICS="1.0"
# 语音前静音时间 / Pre Phoneme Length (seconds)
NEXT_PUBLIC_AIVIS_SPEECH_PRE_PHONEME_LENGTH="0.1"
# 语音后静音时间 / Post Phoneme Length (seconds)
NEXT_PUBLIC_AIVIS_SPEECH_POST_PHONEME_LENGTH="0.1"

# Aivis Cloud API
# API密钥 / API Key
AIVIS_CLOUD_API_KEY=""
# 模型UUID / Model UUID
NEXT_PUBLIC_AIVIS_CLOUD_MODEL_UUID=""
# 风格ID / Style ID
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_ID="0"
# 风格名称 / Style Name
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_NAME=""
# 是否使用风格名称（true/false）/ Use style name or not (true/false)
NEXT_PUBLIC_AIVIS_CLOUD_USE_STYLE_NAME="false"
# 速度 / Speed
NEXT_PUBLIC_AIVIS_CLOUD_SPEED="1.0"
# 音高 / Pitch
NEXT_PUBLIC_AIVIS_CLOUD_PITCH="0.0"
# 情感表达强度 / Emotional intensity
NEXT_PUBLIC_AIVIS_CLOUD_INTONATION_SCALE="1.0"
# 节拍动态 / Tempo Dynamics
NEXT_PUBLIC_AIVIS_CLOUD_TEMPO_DYNAMICS="1.0"
# 语音前静音时间 / Pre Phoneme Length (seconds)
NEXT_PUBLIC_AIVIS_CLOUD_PRE_PHONEME_LENGTH="0.1"
# 语音后静音时间 / Post Phoneme Length (seconds)
NEXT_PUBLIC_AIVIS_CLOUD_POST_PHONEME_LENGTH="0.1"

# GSVI TTS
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

# ElevenLabs
# API密钥
ELEVENLABS_API_KEY=""
# 语音ID
NEXT_PUBLIC_ELEVENLABS_VOICE_ID=""

# Cartesia
# API密钥 / API key
CARTESIA_API_KEY=""
# 模型ID / model ID
NEXT_PUBLIC_CARTESIA_VOICE_ID=""

# Waffle (Aniwaffle)
# API密钥
ANIWAFFLE_API_KEY=""
# 语音ID（为空时使用 ANIWAFFLE_VOICE_ID，仍未设置则使用内置语音“凪”）
NEXT_PUBLIC_ANIWAFFLE_VOICE_ID=""
# 服务器端的语音ID（设置界面的语音ID为空时使用）
ANIWAFFLE_VOICE_ID=""

# OpenAI TTS
# API密钥
OPENAI_TTS_KEY=""
# 语音类型
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# 模型
NEXT_PUBLIC_OPENAI_TTS_MODEL=tts-1
# 说话速度
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0

# Azure OpenAPI TTS
# API密钥
AZURE_TTS_KEY=""
# 端点
AZURE_TTS_ENDPOINT=""
# 语音类型
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# 说话速度
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0

```

## 语音输入设置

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

# 语音输入快捷键（例如: Alt, Control+Space）
NEXT_PUBLIC_VOICE_INPUT_SHORTCUT=Alt

# OpenAI API密钥（用于OpenAI转录）
NEXT_PUBLIC_OPENAI_KEY=

# 录音后转录使用的模型
NEXT_PUBLIC_WHISPER_TRANSCRIPTION_MODEL=gpt-transcribe
```

## YouTube设置

详情请参阅[YouTube设置](/guide/youtube-settings)。

```bash
# 是否启用YouTube模式（true/false）
NEXT_PUBLIC_YOUTUBE_MODE=false

# YouTube API密钥
NEXT_PUBLIC_YOUTUBE_API_KEY=

# YouTube直播ID
NEXT_PUBLIC_YOUTUBE_LIVE_ID=

# 评论来源选择（youtube-api or onecomme）
NEXT_PUBLIC_YOUTUBE_COMMENT_SOURCE=youtube-api

# YouTube评论获取间隔（秒）
NEXT_PUBLIC_YOUTUBE_COMMENT_INTERVAL=10

# 会话继续模式设置
NEXT_PUBLIC_CONVERSATION_CONTINUITY_NEW_TOPIC_THRESHOLD=3
NEXT_PUBLIC_CONVERSATION_CONTINUITY_SLEEP_THRESHOLD=6

# 会话继续模式: 提示自定义（留空使用默认值）
NEXT_PUBLIC_CONVERSATION_CONTINUITY_PROMPT_EVALUATE=""
NEXT_PUBLIC_CONVERSATION_CONTINUITY_PROMPT_CONTINUATION=""
NEXT_PUBLIC_CONVERSATION_CONTINUITY_PROMPT_SELECT_COMMENT=""
NEXT_PUBLIC_CONVERSATION_CONTINUITY_PROMPT_NEW_TOPIC=""
NEXT_PUBLIC_CONVERSATION_CONTINUITY_PROMPT_SLEEP=""

# わんコメ端口号
NEXT_PUBLIC_ONECOMME_PORT=11180
```

## 幻灯片设置

详情请参阅[幻灯片设置](/guide/slide-settings)。

```bash
# 设置幻灯片模式的初始状态（true/false）
NEXT_PUBLIC_SLIDE_MODE=false
```

## 人感检测设置

详情请参阅[人感检测设置](/zh/guide/presence-settings)。

```bash
# 人感检测模式的启用/禁用（true/false）
NEXT_PUBLIC_PRESENCE_DETECTION_ENABLED="false"

# 问候消息
NEXT_PUBLIC_PRESENCE_GREETING_MESSAGE="いらっしゃいませ！何かお手伝いできることはありますか？"

# 离开时消息（留空则禁用）
NEXT_PUBLIC_PRESENCE_DEPARTURE_MESSAGE=""

# 离开时清除对话历史（true/false）
NEXT_PUBLIC_PRESENCE_CLEAR_CHAT_ON_DEPARTURE="true"

# 离开判定时间（秒）
NEXT_PUBLIC_PRESENCE_DEPARTURE_TIMEOUT="3"

# 冷却时间（秒）
NEXT_PUBLIC_PRESENCE_COOLDOWN_TIME="5"

# 检测灵敏度（low/medium/high）
NEXT_PUBLIC_PRESENCE_DETECTION_SENSITIVITY="medium"

# 检测确认时间（秒）
NEXT_PUBLIC_PRESENCE_DETECTION_THRESHOLD="0"

# 调试模式（true/false）
NEXT_PUBLIC_PRESENCE_DEBUG_MODE="false"

# 使用的摄像头设备ID（留空则使用默认摄像头）
NEXT_PUBLIC_PRESENCE_SELECTED_CAMERA_ID=""
```

## 待机模式设置

详情请参阅[待机模式设置](/zh/guide/idle-settings)。

```bash
# 待机模式的启用/禁用（true/false）
NEXT_PUBLIC_IDLE_MODE_ENABLED="false"

# 播放模式（sequential/random）
NEXT_PUBLIC_IDLE_PLAYBACK_MODE="sequential"

# 发言间隔（秒）
NEXT_PUBLIC_IDLE_INTERVAL="30"

# 默认情感
NEXT_PUBLIC_IDLE_DEFAULT_EMOTION="neutral"

# 时段问候的启用/禁用
NEXT_PUBLIC_IDLE_TIME_PERIOD_ENABLED="false"

# 早上的问候短语
NEXT_PUBLIC_IDLE_TIME_PERIOD_MORNING=""

# 中午的问候短语
NEXT_PUBLIC_IDLE_TIME_PERIOD_AFTERNOON=""

# 傍晚的问候短语
NEXT_PUBLIC_IDLE_TIME_PERIOD_EVENING=""

# AI自动生成发言的启用/禁用
NEXT_PUBLIC_IDLE_AI_GENERATION_ENABLED="false"

# AI自动生成提示模板
NEXT_PUBLIC_IDLE_AI_PROMPT_TEMPLATE=""
```

## 游戏解说模式设置

详情请参阅[游戏解说模式设置](/zh/guide/game-commentary-settings)。

```bash
# 游戏解说模式的启用/禁用（true/false）
NEXT_PUBLIC_GAME_COMMENTARY_ENABLED="false"

# 捕获间隔（秒，0-20）
NEXT_PUBLIC_GAME_COMMENTARY_CAPTURE_INTERVAL="5"

# 参考上下文数（0-20，0=禁用）
NEXT_PUBLIC_GAME_COMMENTARY_CONTEXT_COUNT="5"

# 解说提示模板
NEXT_PUBLIC_GAME_COMMENTARY_PROMPT_TEMPLATE=""

# 捕获图像质量（0.3-1.0）
NEXT_PUBLIC_GAME_COMMENTARY_IMAGE_QUALITY="0.7"

# 调整宽度（px，0=不调整）
NEXT_PUBLIC_GAME_COMMENTARY_RESIZE_WIDTH="1024"

# 保存到聊天记录（true/false）
NEXT_PUBLIC_GAME_COMMENTARY_SAVE_TO_CHAT="true"

# 发话中辅助图像解析的启用/禁用（true/false）
NEXT_PUBLIC_GAME_COMMENTARY_BACKGROUND_ANALYSIS_ENABLED="false"

# 辅助图像解析提示模板
NEXT_PUBLIC_GAME_COMMENTARY_BACKGROUND_ANALYSIS_PROMPT_TEMPLATE=""

# 辅助图像解析的间隔（秒，1-10）
NEXT_PUBLIC_GAME_COMMENTARY_BACKGROUND_ANALYSIS_INTERVAL="2"
```

## 展示终端模式设置

详情请参阅[展示终端模式设置](/zh/guide/kiosk-settings)。

```bash
# 展示终端模式的启用/禁用（true/false）
NEXT_PUBLIC_KIOSK_MODE_ENABLED="false"

# 密码
NEXT_PUBLIC_KIOSK_PASSCODE=""

# 输入字数限制
NEXT_PUBLIC_KIOSK_MAX_INPUT_LENGTH="200"

# NG词过滤的启用/禁用（true/false）
NEXT_PUBLIC_KIOSK_NG_WORD_ENABLED="false"

# NG词（逗号分隔）
NEXT_PUBLIC_KIOSK_NG_WORDS=""

# 引导消息
NEXT_PUBLIC_KIOSK_GUIDANCE_MESSAGE=""

# 引导消息显示时间（秒）
NEXT_PUBLIC_KIOSK_GUIDANCE_TIMEOUT="60"
```

## 其他设置

### 高级设置

详情请参阅[高级设置](/zh/guide/other/advanced-settings)。

```bash
# 客户端生产构建的调试日志（true/false）
NEXT_PUBLIC_DEBUG_LOG="false"

# 背景视频使用设置（true/false）
NEXT_PUBLIC_USE_VIDEO_AS_BACKGROUND="false"

# 视频显示隐藏设置（true/false）
NEXT_PUBLIC_HIDE_VIDEO_DISPLAY="false"

# 快捷菜单显示设置（true/false）
NEXT_PUBLIC_SHOW_QUICK_MENU=true

# 时间戳包含设置（true/false）
NEXT_PUBLIC_INCLUDE_TIMESTAMP_IN_USER_MESSAGE=false

# 预设问题显示设置（true/false）
NEXT_PUBLIC_SHOW_PRESET_QUESTIONS=false

# 预设问题（可以用逗号指定多个）
NEXT_PUBLIC_PRESET_QUESTIONS=

```

### API设置

详情请参阅[API设置](/guide/other/message-receiver)。

```bash
# 启用外部指令接收（true/false）
NEXT_PUBLIC_MESSAGE_RECEIVER_ENABLED=false

# 客户端ID
NEXT_PUBLIC_CLIENT_ID=""

# 用于 /api/v1 Bearer 认证的 API 密钥
AITUBERKIT_API_KEY=""

# 浏览器端MessageReceiver调用 /api/v1 时使用的API密钥
NEXT_PUBLIC_AITUBERKIT_API_KEY=""

# 外部Presentation Manifest和Assignment的持久化存储位置
# 未指定时: .aituber-kit/presentations
AITUBERKIT_PRESENTATION_STORAGE_DIR=""
```

### 嵌入小组件

详情请参阅[嵌入小组件](/zh/guide/other/embed-widget)。

```bash
# 默认嵌入ID
NEXT_PUBLIC_AITUBERKIT_DEFAULT_EMBED_ID="default"

# 按嵌入ID划分的公开设置（JSON）
# 如果省略 allowedOrigins，则任意网站都可以显示该嵌入。
NEXT_PUBLIC_AITUBERKIT_EMBEDS='{"default":{"characterName":"Nike-chan","modelType":"vrm","selectedVrmPath":"/vrm/nikechan_v2.vrm","showAssistantText":true,"showCharacterName":true}}'
```

### 其他

```bash
# 介绍屏幕显示设置（true/false）
NEXT_PUBLIC_SHOW_INTRODUCTION="true"

# 聊天日志宽度
NEXT_PUBLIC_CHAT_LOG_WIDTH=400

# 对话日志显示状态（assistant: 回答框, chat-log: 对话日志, hidden: 隐藏）
NEXT_PUBLIC_CHAT_LOG_MODE="assistant"

# 聊天日志显示位置（left/right）
NEXT_PUBLIC_CHAT_LOG_POSITION="right"

# 聊天日志样式（glass/classic）
NEXT_PUBLIC_CHAT_LOG_STYLE="classic"

# 聊天日志与屏幕边缘的距离（px，留空则使用样式默认值）
NEXT_PUBLIC_CHAT_LOG_EDGE_OFFSET=

# 页面重新加载时始终优先使用环境变量的设置
NEXT_PUBLIC_ALWAYS_OVERRIDE_WITH_ENV_VARIABLES="false"
```

### 官方网站专用页面（v2.72.0及以后）

```bash
# 启用官方网站专用的SEO页面（非官方部署请保持false）
NEXT_PUBLIC_OFFICIAL_SITE=false
```

自行托管时请使用默认值 `false`。官方网站专用的SEO页面仅在官方部署中启用。

### GPT-Live-1（v2.77.0及以后）

```bash
# GPT-Live全双工语音（需要OpenAI API密钥；后端另行计费）
NEXT_PUBLIC_LIVE_MODE=false
NEXT_PUBLIC_LIVE_VOICE=marin
NEXT_PUBLIC_LIVE_BACKEND_MODEL=gpt-5.6-terra
NEXT_PUBLIC_LIVE_WEB_SEARCH=false
```

历史记录的初始保留条数使用 `NEXT_PUBLIC_MAX_PAST_MESSAGES=10`。GPT-Live模式下最多为128条、合计8,192个令牌。使用服务器端API密钥时，还需要配置 `AITUBERKIT_SERVER_SECRET_ACCESS_MODE`。请参阅[设置与使用方法](/zh/guide/ai/gpt-live)。
