# Introduction

## Overview

AITuberKit is an open-source toolkit that allows anyone to easily build web applications for chatting with AI characters. It features AI character interaction and AITuber streaming functions, along with various extension capabilities.

## Main Features

### 1. AI Character Interaction

- Easily chat with AI characters using various LLM API keys
- Multimodal support to recognize camera footage and uploaded images to generate responses
- Retains recent conversations as memory

### 2. AITuber Streaming

- Retrieves YouTube stream comments for automatic AI character responses
- Conversation continuation mode allows proactive speaking even without comments
- Comments starting with "#" are not read aloud

### 3. Other Features

- **External Linkage Mode**: Connect with server applications via WebSocket to achieve more advanced features
- **Slide Mode**: Mode where AI characters automatically present slides
- **Realtime API Mode**: Low-latency interaction and function execution using OpenAI's Realtime API
- **Presence Detection Mode**: Auto-detect visitors via camera face detection for greeting and response
- **Idle Mode**: Character automatically speaks during periods of no input
- **Kiosk Mode**: Input restrictions, NG word filter, and passcode protection for demo terminals

## Supported Character Models

- **3D Models**: VRM files
- **2D Models**: Live2D files (Cubism 3 and later)
- **PNGTuber**: PNG image-based character
- **LivLiv**: .livliv files ([LivLiv Player](https://github.com/livliv-dev/player)). No characters are bundled

### Supported LLMs

- OpenAI
- Anthropic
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
- Local LLM
- Dify

## Supported Voice Synthesis Engines

- VOICEVOX
- [Chibi TTS](/en/guide/voice-settings#chibi-tts) (runs in the browser, Japanese only)
- Koeiromap
- Google Text-to-Speech
- Style-Bert-VITS2
- AivisSpeech
- Aivis Cloud API
- GSVI TTS
- ElevenLabs
- Cartesia
- Waffle (Aniwaffle)
- OpenAI
- Azure OpenAI
- Nijivoice

## System Requirements

- Node.js: 24.x
- npm: ^11.6.2

## Security Considerations

This repository is intended for personal use, local development, and commercial use with appropriate security measures. However, please note the following when deploying to a web environment:

- **API Key Handling**: The system is designed to call AI services (OpenAI, Anthropic, etc.) and TTS services via a backend server, so proper API key management is necessary.

### Production Use

When using in a production environment, one of the following approaches is recommended:

1. **Implement a Backend Server**: Manage API keys on the server side and avoid direct API access from clients
2. **Provide Appropriate Explanations to Users**: If users are using their own API keys, explain the security considerations
3. **Implement Access Restrictions**: Implement appropriate authentication and authorization mechanisms as needed

## Support and Community

- [GitHub](https://github.com/tegnike/aituber-kit)
- [Discord](https://discord.gg/5rHEue52nZ)
- [X (Twitter)](https://x.com/tegnike)

## License

From version v2.0.0 onwards, this project has adopted a **custom license**. For details, please check the [License page](/en/guide/license).
