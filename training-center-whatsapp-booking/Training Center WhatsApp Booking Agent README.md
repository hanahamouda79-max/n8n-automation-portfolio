# Training Center WhatsApp Booking Agent

An AI assistant that answers course inquiries on WhatsApp and books visits to a training center, with a confirmation email at the end.

## The problem

Training centers get the same questions all day (course details, prices, schedules), and bookings get lost in chat history.

## What it does

- Receives WhatsApp messages and replies in the customer's language
- Answers course questions from a Google Sheet (so the center can update info without touching the workflow)
- Checks Google Calendar for free slots and creates the booking
- Logs each booking in a Google Sheet
- Sends a confirmation email to the customer
- Keeps conversation memory per customer (by WhatsApp number)

## How it works

`WhatsApp Trigger → AI Agent (tools + memory) → Send WhatsApp message`

Agent tools: courses sheet, calendar availability check, calendar event creation, appointments sheet, confirmation email.

## Requirements

- n8n (self-hosted or Cloud)
- WhatsApp Business Cloud API (Meta developer app and phone number)
- OpenAI or OpenRouter API key
- Google account (Sheets, Calendar, Gmail)

## Setup

1. Import `training-center-whatsapp-booking.json`.
2. Connect your credentials and replace the placeholder IDs.
3. Create a sheet with a **Courses** tab and an **Appointments** tab.
4. Point the WhatsApp Trigger's production URL to your Meta app webhook.
5. Publish the workflow and send a test message.

## Notes

- The AI model can be swapped for any OpenAI-compatible model.
- Customers can only start conversations freely within WhatsApp's 24-hour window. Business-initiated messages require approved templates.
- Suggested improvement: filter out WhatsApp delivery and read status events before the agent.
