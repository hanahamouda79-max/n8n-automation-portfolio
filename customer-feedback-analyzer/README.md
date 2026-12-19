# Customer Feedback Analyzer

Turns raw customer feedback into a personalized reply, a priority level, and a clean record in Google Sheets.

## The problem

Businesses collect feedback but rarely reply to it or sort it by urgency.

## What it does

- Collects feedback through an n8n form (name, email, message)
- Uses AI to detect sentiment and assign a priority
- Sends a personalized reply: a thank-you for positive feedback, an apology for negative feedback
- Logs everything in a Google Sheet for tracking
- Includes protection against spam, abusive language, and prompt-injection attempts

## How it works

`Form Trigger → AI analysis → Code validation → Gmail reply + Google Sheets log`

## Requirements

- n8n
- OpenAI or OpenRouter key
- Gmail and Google Sheets accounts

## Setup

1. Import `03-customer-feedback-analyzer.json`.
2. Connect your credentials.
3. Create a sheet and set `YOUR_GOOGLE_SHEET_ID`.
4. Replace the logo URL (`https://example.com/logo.png`) with your own.
5. Open the form URL and submit a test entry.

## Notes

Sample data only. Review the spam and profanity rules to match your business before going live.
