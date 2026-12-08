# TextGenius - Google Chrome Built-in AI Challenge 2025

TextGenius is an on-device AI assistant that makes the web more accessible, private, and efficient. Powered by Gemini Nano and Chrome's Built-in AI APIs, it provides a suite of tools to help users understand, rewrite, and translate web content instantly.

**https://youtu.be/YIofYKSAhJE**

## The Problem
The web is full of complex information. Users often face barriers due to difficult language, information overload, or language differences. Cloud-based AI tools can help, but they compromise user privacy, have potential costs, and fail without an internet connection.

## Our Solution: TextGenius
TextGenius is designed to use Chrome's on-device AI APIs on supported devices. It offers:
- **On-device processing:** Core AI features are designed to process selected text locally using supported Chrome APIs.
- **Offline Functionality:** Supported features can work offline after required models have downloaded.
- **Zero Cost:** No server costs or API keys are required.
- **Universal Access:** Works on supported web pages; browser-restricted pages may not permit extension access.

## Features & APIs Used
- **Summarize (Summarizer API):** Instantly get key points from long articles or selected text.
- **Explain Like I'm 5 (Prompt API):** Simplify complex topics using an advanced system prompt.
- **Rewrite (Rewriter API):** Change the tone of text to be simpler, more formal, or more casual.
- **Translate (Translator API):** Translate text with auto-detection of the source language and a user-friendly UI to select the target language.
- **Quiz Generator (Prompt API):** Generate comprehension quizzes from any block of text.

## Installation & Testing
1.  Download this repository as a ZIP file and unzip it.
2.  Open Google Chrome (Dev or Canary, version 127+ with AI flags enabled).
3.  Navigate to `chrome://extensions`.
4.  Enable **"Developer mode"**.
5.  Click **"Load unpacked"** and select the unzipped project folder.
6.  **Note:** The AI models may need to download on first use. This can be monitored at `chrome://components`.

This project demonstrates the power and potential of on-device AI to create truly helpful and private user experiences on the web.

## Permissions and compatibility

The extension currently requests broad host access (`<all_urls>`) for content scripts. Review `manifest.json` before installation. API availability depends on Chrome version, device, language and model download status. This project has not undergone an independent privacy audit.
