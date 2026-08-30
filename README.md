# My AI Chatbot

A mobile-friendly AI chatbot using Express and the OpenAI Responses API.

## Run locally

1. Install Node.js 18+.
2. Run:
   npm install
3. Copy `.env.example` to `.env`.
4. Put your OpenAI API key in `.env`.
5. Start:
   npm start
6. Open http://localhost:3000

## Deploy

Deploy the project to a Node-compatible host such as Render, Railway, or another Node.js service.

Set these environment variables on the host:

- `OPENAI_API_KEY` = your OpenAI API key
- `OPENAI_MODEL` = `gpt-5.6-luna` (optional)
- `PORT` = supplied automatically by most hosts

Never put your API key in `public/index.html` or commit `.env` to GitHub.

## Voice input

The microphone button uses the browser's Web Speech API when supported. Availability depends on the browser/device.
