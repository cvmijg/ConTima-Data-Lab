# ConTima Data Lab

Upload the CSV files from YouTube Analytics and get a report in plain words: what works, where viewers leave, what earns, and what to try next. Then ask questions about your own numbers in a chat.

![Start page of ConTima](docs/start.png)

## Why

YouTube Studio exports performance, retention and revenue as separate tables. ConTima reads several of them together, so that you do not have to join them by hand.

## What you get

- The type of every file: performance, retention, revenue or traffic
- Insights for performance, retention, revenue and thumbnails, as far as the files contain them
- Charts that fit your data
- Recommendations, each marked as high, medium or low impact
- A chat that knows your files and the report

## Start

You need [Node.js](https://nodejs.org) 20 or newer and a [Gemini API key](https://aistudio.google.com/apikey).

1. Install the packages:

   ```
   npm install
   ```

2. Make a file `.env.local` in this folder:

   ```
   GEMINI_API_KEY=your key
   ```

3. Start the app and open http://localhost:3000:

   ```
   npm run dev
   ```

## Good to know

- The content of your CSV files is sent to the Gemini API. Files longer than 150,000 characters are cut.
- The report is written by an AI model. Check important numbers in YouTube Studio.
- The API key is part of the page in the browser. Run ConTima on your own computer, and do not put it online like this.

## Built with

React 19, TypeScript, Vite, Recharts and the Gemini API (`gemini-3-flash-preview`).

| Path | Content |
|---|---|
| `services/geminiService.ts` | Instructions for Gemini, the form of the report, the chat |
| `components/` | Upload, report with charts, chat |
| `utils/fileUtils.ts` | Reads the CSV files |

Made by [Shivam Singh](https://github.com/cvmijg)
