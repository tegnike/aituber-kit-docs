# Voice Input Settings

## Overview

Voice input settings let you configure how microphone audio is converted to text and how the start and end of an utterance are detected. Choose from four modes.

1. **Browser standard**: Uses the browser's Web Speech API to transcribe while you speak.
2. **chibi-asr** transcribes Japanese in your browser when you stop recording.
3. **OpenAI transcription after recording**: Sends the audio to the OpenAI transcription API after recording ends.
4. **OpenAI transcription while speaking**: Connects to `gpt-live-transcribe` over WebRTC and displays partial transcription results while you speak.

::: info About OpenAI transcription while speaking
This mode only converts voice input to text. AI response generation and text-to-speech (TTS) continue to use the processes selected in the AI and voice settings. It is separate from Realtime API mode, which uses the OpenAI Realtime API to handle everything from voice input through spoken responses.
:::

**Environment Variables**:

```bash
# Speech recognition mode (browser, chibi-asr, whisper, live-transcription)
NEXT_PUBLIC_SPEECH_RECOGNITION_MODE=browser

# Speech recognition timeout (seconds)
NEXT_PUBLIC_INITIAL_SPEECH_TIMEOUT=5.0

# Silence detection timeout (seconds)
NEXT_PUBLIC_NO_SPEECH_TIMEOUT=2.0

# Show silence progress bar (true/false)
NEXT_PUBLIC_SHOW_SILENCE_PROGRESS_BAR=true

# Continuous microphone input mode (true/false)
NEXT_PUBLIC_CONTINUOUS_MIC_LISTENING_MODE=false

# OpenAI API key (for OpenAI transcription)
NEXT_PUBLIC_OPENAI_KEY=

# Model used for transcription after recording
NEXT_PUBLIC_WHISPER_TRANSCRIPTION_MODEL=gpt-transcribe
```

## Microphone Input Methods

The following microphone input methods are available:

1. **Using a keyboard shortcut**

   - Hold down the Alt key (Option on Mac) to accept voice input.
   - Release the key when you finish speaking to send the request.
   - From v2.64.0, you can change the key with the voice input shortcut setting (environment variable: `NEXT_PUBLIC_VOICE_INPUT_SHORTCUT`, e.g. `Alt`, `Control+Space`). In text input fields, character keys without a modifier key do not respond.

2. **Using the microphone button**
   - Click the microphone button at the bottom of the screen to start voice input.
   - Click the button again when you finish speaking to send the request.
   - In Browser standard and OpenAI transcription while speaking, set the silence detection timeout above zero to send automatically after a pause of that length.

## Speech Recognition Modes

### Browser Standard

Uses the browser's built-in Web Speech API. Recognition results are displayed while you speak, and no OpenAI API key is required. Accuracy, supported languages, and availability vary by browser and operating system.

### chibi-asr (v2.84.0 and later) {#chibi-asr}

Use chibi-asr to transcribe short phrases in Japanese directly in your browser. You don’t need an API key for transcription. Open AITuberKit over HTTPS or on localhost and allow microphone access when prompted.

1. In **Voice Input Settings**, select **chibi-asr** under **Voice recognition mode**.
2. Click the microphone button to start recording and click it again to stop. You can also hold down Alt (Option on Mac) while speaking and release it to stop recording.
3. When recording stops, AITuberKit transcribes your speech and sends the text to your selected AI service. The first transcription takes longer because your browser downloads a model of about 30 MB from Hugging Face. Wait for the download to finish without recording again. AITuberKit displays an error if it detects no progress for 10 minutes while loading the model or if transcription takes 2 minutes or longer after the model loads.

![Voice Input Settings with chibi-asr selected](/images/speech_chibi_k4p8s.webp)

While the browser is waiting for microphone permission, you can cancel by clicking the microphone button again or releasing Alt (Option on Mac). Even if you grant access afterward, AITuberKit won’t start recording or send a message.

**Each recording is limited to 15 seconds.** At that point, AITuberKit automatically stops recording, transcribes the audio, and sends the text. This mode does not support partial transcripts, automatic submission after silence, or continuous microphone input.

The audio stays on your device. To have your browser read replies aloud too, set the language to Japanese and choose [Chibi TTS](/en/guide/voice-settings#chibi-tts). If you use a cloud AI service, sending the transcript requires an internet connection and may incur usage fees.

To use chibi-asr by default, set the following environment variable.

```bash
NEXT_PUBLIC_SPEECH_RECOGNITION_MODE=chibi-asr
```

### OpenAI Transcription After Recording

Sends the audio data to the OpenAI transcription API after recording ends. An OpenAI API key and model selection are required. Partial results are not displayed while you speak.

### OpenAI Transcription While Speaking

Uses OpenAI's `gpt-live-transcribe`. When you press the microphone button, AITuberKit obtains a short-lived client secret and starts a WebRTC connection. Once connected, transcription results are progressively displayed in the input field while you speak.

Establishing the connection may take some time depending on the network environment. Transcription begins only after the connection is ready, so start speaking after the microphone button becomes active. The model is fixed to `gpt-live-transcribe` and cannot be selected in the settings screen.

::: warning Note
While Realtime API mode or Audio mode is active, the speech recognition mode is fixed to Browser standard.
:::

## Utterance-End Settings

The following settings apply to Browser standard and OpenAI transcription while speaking.

### Speech Recognition Timeout

Sets how long to wait for the first utterance after speech recognition starts. If no utterance is detected within this period, speech recognition stops automatically. Set it to 0 seconds for an unlimited waiting time.

Use the slider to adjust the value from 0 to 60 seconds.

### Silence Detection Timeout

Sets how long to wait after silence is detected before automatically completing speech recognition and sending the request. Set it to 0 seconds to disable automatic completion on silence; press the microphone button again to send the request.

Use the slider to adjust the value from 0 to 10 seconds.

### Show Silence Progress Bar

Controls whether a progress bar is displayed when silence is detected during voice input. When enabled, it shows the remaining time until the silence timeout.

### Continuous Microphone Input

This setting is available only with Browser standard. It automatically restarts microphone input after the AI finishes speaking and sends the request after the configured period of silence.

If the speech recognition timeout is reached without detecting speech, continuous microphone input turns OFF automatically. Set the speech recognition timeout to 0 seconds to keep it waiting indefinitely.

::: warning Note
In Realtime API mode, the speech recognition timeout, silence detection timeout, silence progress bar, and continuous microphone input settings are disabled.
:::

## OpenAI API Settings

An OpenAI API key is required when using either OpenAI transcription after recording or OpenAI transcription while speaking. You can obtain an API key from the OpenAI dashboard.

### Selecting a Model for Transcription After Recording

The model selector is displayed only for OpenAI transcription after recording. The following models are available:

- **gpt-transcribe**: The recommended default model for new transcription configurations
- **whisper-1**: Use when you need word-level timestamps, SRT/VTT subtitles, or audio translation into English
- **gpt-4o-transcribe**: An existing GPT-4o-based transcription model
- **gpt-4o-transcribe-diarize**: Supports speaker identification
- **gpt-4o-mini-transcribe**: An existing GPT-4o mini-based transcription model
- **gpt-4o-mini-transcribe-2025-12-15**: A pinned snapshot of `gpt-4o-mini-transcribe`

Accuracy, speed, features, and pricing vary by model. In most cases, start with `gpt-transcribe` and select another model only when you need a specific feature such as subtitles, timestamps, translation, or speaker identification.

## Notes

- Browser standard speech recognition accuracy and supported languages vary by browser and operating system.
- OpenAI API usage charges apply when using an OpenAI transcription mode.
- OpenAI transcription while speaking requires HTTPS or localhost so the browser can access the microphone.
