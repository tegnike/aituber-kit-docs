# Voice Synthesis Settings

## Overview

Voice synthesis settings allow you to configure settings related to AI character voice synthesis. You can select various voice synthesis engines and adjust voice quality and parameters.

```bash
# Voice synthesis engine to use
# chibi-tts,
# voicevox, koeiromap, google, stylebertvits2, aivis_speech, aivis_cloud_api, gsvitts,
# elevenlabs, openai, azure, cartesia, waffle
NEXT_PUBLIC_SELECT_VOICE="voicevox"
```

::: warning Note
Voice synthesis settings are not used when Realtime API mode or Audio mode is enabled.
:::

## Selecting a Voice Synthesis Engine

Select the voice synthesis engine that your AI character will use. The following engines are supported:

- VOICEVOX: High-quality voice synthesis engine specialized for Japanese
- [Chibi TTS](#chibi-tts): Japanese-only speech synthesis in your browser (v2.83.0 and later)
- Koeiromap: Voice synthesis engine for Japanese with rich emotional expression
- Google Text-to-Speech: Google Cloud Text-to-Speech service supporting multiple languages
- Style-Bert-VITS2: High-quality voice synthesis engine with style control (supports Japanese, English, and Chinese)
- AivisSpeech: Japanese voice synthesis engine that makes Style-Bert-VITS2 models easy to use
- Aivis Cloud API: Cloud version of AivisSpeech
- GSVI TTS: Customizable voice synthesis engine
- ElevenLabs: High-quality voice synthesis service supporting multiple languages
- Cartesia: High-quality voice synthesis service
- Waffle (Aniwaffle): Expressive voice synthesis service specialized for Japanese (v2.82.0 and later)
- OpenAI TTS: OpenAI's voice synthesis service supporting multiple languages
- Azure TTS: Microsoft Azure's multilingual voice synthesis service

## Voice Test

Voice test allows you to play the voice of the selected voice synthesis engine.

### Voice Test Execution

1. Select the voice synthesis engine.
2. Enter the text you want to play in the voice test.
3. Click the "Play" button.
4. The voice will play.

## Chibi TTS (v2.83.0 and later) {#chibi-tts}

Chibi TTS reads Japanese text aloud in your browser without a speech synthesis API key or server. Configure the AI service for your conversations separately.

1. Open AITuberKit over HTTPS or on `localhost` and set the language to Japanese in [Basic Settings](/en/guide/basic-settings).
2. Select `chibi-tts` under **Voice** in **Easy Setup** or in **Voice Synthesis Settings**.
3. Choose a model, `int4` (default) or `int8`, and a speaker, `mio` (default) or `yamato`.
4. In **Voice Synthesis Settings**, enter a Japanese sentence under **Voice Test** and click **Play**.

![Model and speaker selection in Chibi TTS](/images/voice_chibi_f7m2k.webp)

The first playback can take longer because the browser downloads the pronunciation dictionary and model from Hugging Face. If you switch to a language other than Japanese, AITuberKit switches to Google Text-to-Speech. Select Chibi TTS again when you switch back to Japanese.

On VRM characters, the mouth opens and closes with the volume of the voice. This helps the mouth close during pauses, even when the character is smiling.

### Setting Defaults with Environment Variables

```bash
NEXT_PUBLIC_SELECT_VOICE="chibi-tts"
# chibi-tts (Japanese speech synthesis in the browser)
# Model: int4, int8
NEXT_PUBLIC_CHIBI_TTS_MODEL="int4"
# Speaker: mio, yamato
NEXT_PUBLIC_CHIBI_TTS_VOICE="mio"
```

## VOICEVOX

```bash
# Server URL
VOICEVOX_SERVER_URL=http://localhost:50021
# Speaker ID
NEXT_PUBLIC_VOICEVOX_SPEAKER=46
# Speed
NEXT_PUBLIC_VOICEVOX_SPEED=1.0
# Pitch
NEXT_PUBLIC_VOICEVOX_PITCH=0.0
# Intonation
NEXT_PUBLIC_VOICEVOX_INTONATION=1.0
```

[VOICEVOX](https://voicevox.hiroshiba.jp/) is a high-quality voice synthesis engine specialized for Japanese.

### Server URL

Set the URL to access the VOICEVOX Engine API. The standard URL for running VOICEVOX locally is `http://localhost:50021`.

When `VOICEVOX_SERVER_URL` is configured as a server-side environment variable in a public deployment, the TTS API that uses this URL is controlled by `AITUBERKIT_SERVER_SECRET_ACCESS_MODE`. Use `demo` for public demos, or `protected` for external apps and administrative use.

### Speaker Selection

Select from available speakers in VOICEVOX. You can fetch the latest speaker list with the "Update Speaker List" button. You can test play the selected speaker's voice with the "Test Voice" button.

When AITuberKit and VOICEVOX are running on the same machine, you can update the speaker list while keeping the default `disabled` mode. When using VOICEVOX on another host, add its origin to `AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS`. For public URLs, use `protected` or `demo` as needed.

### Voice Parameter Adjustment

- **Speed**: Adjustable in the range of 0.5 to 2.0 (higher values make speech faster)
- **Pitch**: Adjustable in the range of -0.15 to 0.15 (higher values make the voice higher)
- **Intonation**: Adjustable in the range of 0.0 to 2.0 (higher values make intonation stronger)

## Koeiromap

```bash
# API key
NEXT_PUBLIC_KOEIROMAP_KEY=
```

[Koeiromap](https://koemotion.rinna.co.jp) is a voice synthesis engine for Japanese with rich emotional expression. It has now been renamed to Koemotion.

### API Key

Set the API key for using the Koeiromap API. API keys can be obtained from [Koemotion](https://koemotion.rinna.co.jp).

### Presets and Adjustment

- **Presets**: You can select from presets like "Cute", "Energetic", "Cool", and "Deep"
- **X-axis**: Adjust voice quality in the range of -10 to 10
- **Y-axis**: Adjust voice quality in the range of -10 to 10

## Google Text-to-Speech

```bash
# Path to JSON file for authentication
GOOGLE_APPLICATION_CREDENTIALS="./credentials.json"
# API key
GOOGLE_TTS_KEY=""
# Language/model setting
NEXT_PUBLIC_GOOGLE_TTS_TYPE=
```

Google Cloud Text-to-Speech is a voice synthesis service supporting multiple languages.

### Settings

- **Language Selection**: Set the language/voice model to use
- **Authentication**: API key or authentication JSON file (credentials.json) is required

For detailed voice models, refer to the [Google Cloud official documentation](https://cloud.google.com/text-to-speech/docs/voices).

## Style-Bert-VITS2

```bash
# Server URL
STYLEBERTVITS2_SERVER_URL=""
# API key
STYLEBERTVITS2_API_KEY=""
# Model ID
NEXT_PUBLIC_STYLEBERTVITS2_MODEL_ID=0
# Style
NEXT_PUBLIC_STYLEBERTVITS2_STYLE=Neutral
# SDP/DP mix ratio
NEXT_PUBLIC_STYLEBERTVITS2_SDP_RATIO=0.2
# Speaking speed
NEXT_PUBLIC_STYLEBERTVITS2_LENGTH=1.0
```

[Style-Bert-VITS2](https://github.com/litagin02/Style-Bert-VITS2) is a high-quality voice synthesis engine with style control. It supports Japanese, English, and Chinese.

### Server URL

Set the URL for the Style-Bert-VITS2 server.

### API Key

This is required when launched with RunPod. Generally not needed.

### Voice Parameter Adjustment

- **Model ID**: Specify the ID of the model to use
- **Style**: Specify the voice style (e.g., Neutral)
- **SDP/DP Mix Ratio**: Adjustable in the range of 0.0 to 1.0
- **Speaking Speed**: Adjustable in the range of 0.0 to 2.0

## AivisSpeech

```bash
# Server URL
AIVIS_SPEECH_SERVER_URL=http://localhost:10101
# Speaker ID
NEXT_PUBLIC_AIVIS_SPEECH_SPEAKER=888753760
# Speed
NEXT_PUBLIC_AIVIS_SPEECH_SPEED=1.0
# Pitch
NEXT_PUBLIC_AIVIS_SPEECH_PITCH=0.0
# Tempo dynamics
NEXT_PUBLIC_AIVIS_SPEECH_TEMPO_DYNAMICS="1.0"
# Style strength
NEXT_PUBLIC_AIVIS_SPEECH_INTONATION_SCALE="1.0"
# Pre phoneme silence
NEXT_PUBLIC_AIVIS_SPEECH_PRE_PHONEME_LENGTH="0.1"
# Post phoneme silence
NEXT_PUBLIC_AIVIS_SPEECH_POST_PHONEME_LENGTH="0.1"
```

[AivisSpeech](https://aivis-project.com/) is a Japanese voice synthesis engine.

### Server URL

Set the URL for the AivisSpeech server. The standard URL for running AivisSpeech locally is `http://localhost:10101`.

When `AIVIS_SPEECH_SERVER_URL` is configured as a server-side environment variable in a public deployment, the TTS API that uses this URL is controlled by `AITUBERKIT_SERVER_SECRET_ACCESS_MODE`. Use `demo` for public demos, or `protected` for external apps and administrative use.

### Speaker Selection

Select from available speakers in AivisSpeech. You can update the speaker list with the "Update Speaker List" button.

When AITuberKit and AivisSpeech are running on the same machine, you can update the speaker list while keeping the default `disabled` mode. When using AivisSpeech on another host, add its origin to `AITUBERKIT_ALLOWED_TTS_SERVER_ORIGINS`. For public URLs, use `protected` or `demo` as needed.

### Voice Parameter Adjustment

- **Speed**: Adjustable in the range of 0.5 to 2.0 (higher values make speech faster)
- **Speaker Selection**: Select from available speakers
- **Pitch**: Adjustable in the range of -0.15 to 0.15
- **Tempo dynamics**: Adjustable in the range of 0.5 to 2.0
- **Style strength**: Adjustable in the range of 0.0 to 2.0 (affected by style)
- **Pre phoneme silence**: Adjustable in the range of 0.0 to 1.0
- **Post phoneme silence**: Adjustable in the range of 0.0 to 1.0

## Aivis Cloud API

```bash
# API Key
AIVIS_CLOUD_API_KEY=""
# Model UUID
NEXT_PUBLIC_AIVIS_CLOUD_MODEL_UUID=""
# Style ID
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_ID="0"
# Style Name
NEXT_PUBLIC_AIVIS_CLOUD_STYLE_NAME=""
# Use style name or not (true/false)
NEXT_PUBLIC_AIVIS_CLOUD_USE_STYLE_NAME="false"
# Speed
NEXT_PUBLIC_AIVIS_CLOUD_SPEED="1.0"
# Pitch
NEXT_PUBLIC_AIVIS_CLOUD_PITCH="0.0"
# Tempo dynamics
NEXT_PUBLIC_AIVIS_CLOUD_TEMPO_DYNAMICS="1.0"
# Emotional intensity
NEXT_PUBLIC_AIVIS_CLOUD_INTONATION_SCALE="1.0"
# Pre phoneme silence
NEXT_PUBLIC_AIVIS_CLOUD_PRE_PHONEME_LENGTH="0.1"
# Post phoneme silence
NEXT_PUBLIC_AIVIS_CLOUD_POST_PHONEME_LENGTH="0.1"
```

[Aivis Cloud API](https://hub.aivis-project.com/cloud-api/) is the cloud version of AivisSpeech.

### API Key
Set the API key for using Aivis Cloud API. You can obtain the API key from [Aivis Cloud](https://hub.aivis-project.com/cloud-api/).

### Model UUID
Set the UUID of the model to use. You can find a list of models at [AivisHub](https://hub.aivis-project.com/).

### Style ID / Style Name
Set the ID or name of the style to use. You can check this from the model detail page. Default is `0` or `Normal`.

### Voice Parameter Adjustment
- **Speed**: Adjustable in the range of 0.5 to 2.0 (higher values make speech faster)
- **Pitch**: Adjustable in the range of -0.15 to 0.15 (higher values make voice higher)
- **Tempo dynamics**: Adjustable in the range of 0.5 to 2.0
- **Emotional intensity**: Adjustable in the range of 0.0 to 2.0 (affected by style)
- **Pre phoneme silence**: Adjustable in the range of 0.0 to 1.0
- **Post phoneme silence**: Adjustable in the range of 0.0 to 1.0

## GSVI TTS

```bash
# Server URL
GSVI_TTS_URL=http://127.0.0.1:5000/tts
# Legacy client-exposed setting (retained for compatibility)
NEXT_PUBLIC_GSVI_TTS_URL=""
# Model ID
NEXT_PUBLIC_GSVI_TTS_MODEL_ID=0
# Batch size
NEXT_PUBLIC_GSVI_TTS_BATCH_SIZE=2
# Speaking rate
NEXT_PUBLIC_GSVI_TTS_SPEECH_RATE=1.0
```

GSVI TTS is a customizable voice synthesis engine. It is available when the UI language is Japanese, Chinese (Simplified or Traditional), English, or Korean. If another language is selected, the voice engine automatically switches to Google Text-to-Speech.

### Server URL

Set the URL for the GSVI TTS server. For new configurations, use the server-side `GSVI_TTS_URL`; audio is fetched through AITuberKit's `/api/tts-gsvi` endpoint. Loopback URLs on the same machine are available even in the default `disabled` mode. `NEXT_PUBLIC_GSVI_TTS_URL` is retained for compatibility with legacy configurations.

### Voice Parameter Adjustment

- **Model ID**: Specify the ID of the model to use
- **Batch Size**: Affects inference speed (1-100, larger is faster but uses more memory)
- **Speaking Rate**: Adjustable in the range of 0.5 to 2.0

## ElevenLabs

```bash
# API key
ELEVENLABS_API_KEY=""
# Voice ID
NEXT_PUBLIC_ELEVENLABS_VOICE_ID=""
```

[ElevenLabs](https://elevenlabs.io/api) is a high-quality voice synthesis service supporting multiple languages.

### API Key

Set the API key for using the ElevenLabs API.

### Voice ID

Set the ID of the voice to use (can be checked from the [ElevenLabs API](https://api.elevenlabs.io/v1/voices))

## Cartesia

```bash
# API key
CARTESIA_API_KEY=""
# Model ID
NEXT_PUBLIC_CARTESIA_VOICE_ID=""
```

[Cartesia](https://cartesia.ai/) is a high-quality voice synthesis service.

### API Key

Set the API key for using Cartesia API. You can obtain the API key from [Cartesia](https://cartesia.ai/). It's available for free.

### Model ID
Set the model ID of the voice to use. You can check the models from [here](https://docs.cartesia.ai/api-reference/voices/list).

## Waffle (Aniwaffle) (v2.82.0 and later)

```bash
# API key
ANIWAFFLE_API_KEY=""
# Voice ID (falls back to ANIWAFFLE_VOICE_ID, then the built-in voice "Nagi")
NEXT_PUBLIC_ANIWAFFLE_VOICE_ID=""
# Server-side voice ID (used when the voice ID in settings is empty)
ANIWAFFLE_VOICE_ID=""
```

[Waffle](https://aniwaffle.com) is an expressive voice synthesis API from Aniwaffle that is specialized for Japanese.

### API Key

Set the API key for using the Waffle API. You can obtain the API key from [Aniwaffle](https://aniwaffle.com). If you do not enter one on the settings screen, the server-side `ANIWAFFLE_API_KEY` is used.

### Voice Type Selection

Enter the API key and press "Update Speaker List" to fetch the voices available to that API key from Waffle and choose one from the dropdown. If an API key is already entered, the list is also fetched when you open the settings screen.

### Voice ID

You can also enter the voice ID directly. If it is left empty, the server-side environment variable `ANIWAFFLE_VOICE_ID` is used, and if that is not set either, the built-in voice "Nagi" (`builtin_voice_062`) is used.

To use another voice, open the voice in Aniwaffle Studio and copy its ID with "More actions › Copy ID". For details, see the [Waffle voice documentation](https://aniwaffle.com/docs/voices).

### Emotions and Sound Tags

The character's emotion is reflected in the voice acting automatically. `happy` / `angry` / `sad` / `surprised` are sent as Waffle emotion tags, and `neutral` / `relaxed` are read without a tag.

The following sound tags in the conversation text are passed to Waffle as they are. Any other tags in the `[...]` or `<...>` form are removed before sending.

`[sighing]` `[gasping]` `[panting]` `[sniffing]` `[laughing]` `[groaning]` `[crying]` `[coughing]`

::: tip
Requests that use the server-side `ANIWAFFLE_API_KEY` / `ANIWAFFLE_VOICE_ID` are subject to the access control described in [Server-Side Secret Environment Variables](/en/guide/ai/model-provider#server-side-secret-environment-variables). Requests that send your own API key from the settings screen are not.
:::

## OpenAI TTS

```bash
# API key
OPENAI_TTS_KEY=""
# Voice type
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# Model
NEXT_PUBLIC_OPENAI_TTS_MODEL=tts-1
# Speaking speed
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0
```

OpenAI's multilingual voice synthesis service.

### API Key

Set the API key for using the OpenAI API.

### Voice Parameter Adjustment

- **Voice Type**: Select from alloy, echo, fable, onyx, nova, shimmer
- **Model**: Select from tts-1 (standard), tts-1-hd (high quality), or gpt-4o-mini-tts
- **Speaking Speed**: Adjustable in the range of 0.25 to 4.0

## Azure OpenAPI TTS

```bash
# API key
AZURE_TTS_KEY=""
# Endpoint
AZURE_TTS_ENDPOINT=""
# Voice type
NEXT_PUBLIC_OPENAI_TTS_VOICE=shimmer
# Speaking speed
NEXT_PUBLIC_OPENAI_TTS_SPEED=1.0
```

Microsoft Azure's multilingual voice synthesis service.

### API Key

Set the Azure TTS API key.

### Endpoint

Set the Azure TTS endpoint URL.

### Voice Parameter Adjustment

- **Voice Type**: Select the voice type to use
- **Speaking Speed**: Adjustable in the range of 0.25 to 4.0
