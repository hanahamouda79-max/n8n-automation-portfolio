# Student Results Processor

Reads a grades PDF, extracts each student's result with AI, and emails the right message automatically.

## The problem

Entering grades and writing result emails by hand is slow and error-prone.

## What it does

- Receives a results PDF through Telegram
- Extracts the text and uses AI to pull out the student name and score as structured data
- Chooses the message: **pass**, **pass with distinction**, or **fail**
- Sends the email
- Sends a confirmation after the run

## How it works

`Telegram Trigger → Extract from PDF → AI extraction (JSON) → Email → Confirmation`

## Requirements

- n8n
- Telegram bot
- Gmail account
- OpenAI or OpenRouter key

## Setup

1. Import `04-student-results-processor.json`.
2. Connect your credentials and set `YOUR_CHAT_ID`.
3. Send a sample PDF to your bot.

## Notes

- For testing, emails go to a fixed placeholder address (`your-email@example.com`). In production, use each student's real email address.
- Add error handling for cases where the AI returns invalid JSON.
- Student data is sensitive. Use only sample data when testing.
