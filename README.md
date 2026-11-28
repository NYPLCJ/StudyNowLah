# StudyNowLah
Polytechnic and secondary students frequently struggle to break down dense lecture notes into manageable revision blocks, leading to procrastination and exam anxiety. Most existing productivity apps require heavy manual setup before delivering value. The Solution I designed and built StudyNowLah.
# StudyNowLah (`@StudyNowLah_bot`)

An AI-powered Telegram study assistant designed to help students break down complex topics into structured, bite-sized revision plans and manage academic workflows through natural conversation.

## Key Features
- **Conversational Study Support:** Interactive Q&A and topic breakdowns powered by the OpenAI Chat Completions API.
- **Persistent User Context:** Maintains per-user conversation history and local SQLite storage for personalized, multi-turn study sessions.
- **Asynchronous Telegram Integration:** Built with `python-telegram-bot` for responsive command handling (`/start`) and real-time typing feedback.

## Tech Stack
- **Language:** Python 3.10+
- **Bot Framework:** `python-telegram-bot`
- **AI Integration:** OpenAI API
- **Storage & Config:** SQLite3, `python-dotenv`

## Local Setup
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/studynowlah-bot.git
   cd studynowlah-bot
