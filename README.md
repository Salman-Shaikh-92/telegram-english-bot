# 🎙️ English Learning Telegram Voice Bot

A smart, conversational Telegram bot designed to help users improve their spoken and written English. Built entirely using a No-Code architecture, this bot leverages advanced AI to understand context, correct grammar, and reply with both text and natively generated voice messages.

## 🚀 Features
* **Voice & Text Input:** Users can send either text messages or voice notes.
* **AI-Powered Corrections:** Uses **Google Gemini Flash** to analyze the input, correct English grammar, and provide natural, conversational responses.
* **Text-to-Speech (TTS):** Automatically converts the AI's summarized response into a voice message using the **Google Translate TTS API**.
* **Multilingual Understanding:** Understands user inputs in English, Hindi, or Hinglish, but helps improve English fluency.
* **100% No-Code Setup:** The entire backend logic and API routing are built using **Make.com** (formerly Integromat).

## 🛠️ Tech Stack
* **Make.com** (Automation & Logic Routing)
* **Telegram Bot API** (User Interface)
* **Google Gemini API** (LLM for Processing & Grammar Correction)
* **Google TTS HTTP API** (Voice Generation)

## ⚙️ How It Works (Architecture)
1. **Trigger:** The bot watches for new messages (Webhooks via Telegram).
2. **Router:** Splits the logic based on whether the user sent a Text or a Voice message.
3. **Processing:** * *If Voice:* Downloads the audio file, uploads it to Gemini, and asks for transcription/correction.
   * *If Text:* Directly sends the text to Gemini.
4. **JSON Parsing:** Gemini is strictly prompted to return a JSON object containing `telegram_text` (detailed response) and `audio_text` (short summary).
5. **Delivery:** Sends the detailed text back to the Telegram chat, makes an HTTP GET request to Google TTS with the summary, and sends the resulting `.mp3` buffer as a Voice Message.

## 📥 Installation & Setup
To run this bot on your own Make.com account, follow these steps:

### Prerequisites
1. A [Make.com](https://www.make.com/) account.
2. A Telegram Bot Token (Get this from [@BotFather](https://t.me/botfather) on Telegram).
3. A Google Gemini API Key (Get this from Google AI Studio).

### Import Instructions
1. Download the `Integration Telegram Bot.blueprint.json` file from this repository.
2. Log in to your Make.com account and create a **New Scenario**.
3. Click the **More** (three dots) menu at the bottom and select **Import Blueprint**.
4. Upload the downloaded `.json` file.
5. **Reconfigure Connections:**
   * Click on the Telegram modules and add your Bot Token.
   * Click on the Gemini modules and add your API Key.
   * Set up a new Webhook in the first Telegram module to connect it to your bot.
6. Save the scenario and turn it **ON**.
