<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Shield Hub

**Shield Hub** is a modern Android AI command center built with Kotlin and Jetpack Compose. It brings cloud intelligence, custom external AI APIs, and offline on-device models together in a single, unified workspace.

## Key Features

- **Built-in Gemini Engine**: Powered by Firebase AI Logic (`gemini-4-hydrogen`, `gemini-3.5-flash-lite`, `gemini-3.8-flash`, and `gemini-4-argon`) with live streaming responses, multi-turn chat history, automatic model failover, and multimodal image analysis via the Android Photo Picker.
- **Custom API Connector**: Add and manage any external or self-hosted AI API—including OpenAI, Anthropic Claude, Groq, OpenRouter, DeepSeek, Ollama, and custom REST endpoints—with configurable system prompts, temperature controls, SSE streaming, and a built-in live connection tester.
- **Offline On-Device Models**: Import local model files from your device or download them via direct URL to run MediaPipe `.task` and `.bin` models completely offline using `LlmInference`.
- **Modern Adaptive UI**: Cyber-obsidian dark & light Material 3 themes, bilingual Arabic (RTL) and English (LTR) support, formatted code blocks with one-tap copy, and responsive layouts for phones and tablets.
- **Local Persistence**: Conversations, custom API configurations, and local model registries are stored privately on-device using Room and DataStore.

## Community

Join the official designer Discord server for updates, model recommendations, and feedback:
https://discord.gg/j75C4KWGQm

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/21ca7b1d-1e68-434f-9fa4-b68c04e01e97

## Run Locally

**Prerequisites:**  [Android Studio](https://developer.android.com/studio)


1. Open Android Studio
2. Select **Open** and choose the directory containing this project
3. Allow Android Studio to fix any incompatibilities as it imports the project.
4. Create a file named `.env` in the project directory and set `GEMINI_API_KEY` in that file to your Gemini API key (see `.env.example` for an example)
5. Remove this line from the app's `build.gradle.kts` file: `signingConfig = signingConfigs.getByName("debugConfig")`
6. Run the app on an emulator or physical device

