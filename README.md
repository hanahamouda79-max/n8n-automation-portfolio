# n8n Automation Portfolio

Hi, I'm **Hana Hamouda**, an AI automation developer building business workflows with **n8n**: WhatsApp assistants, email support agents, document processing, and MCP-based agents.

Each project below solves a real business problem end to end: input → AI processing → action → record keeping.

## Projects

| # | Project | What it does | Good fit for |
|---|---------|--------------|--------------|
| 1 | [Training Center WhatsApp Booking](./training-center-whatsapp-booking) | Answers course questions on WhatsApp, books center visits, checks the calendar, and sends a confirmation email | Training centers, academies, nurseries, language schools |
| 2 | [Email Support RAG Agent](./email-support-rag-agent) | Reads customer emails, classifies them, replies from a knowledge base, and escalates complaints to a human on Telegram | Online stores, shipping companies, any busy support inbox |
| 3 | [Customer Feedback Analyzer](./customer-feedback-analyzer) | Analyzes feedback sentiment and priority, sends a personalized thank-you or apology, and logs everything in a sheet | Restaurants, hotels, service businesses |
| 4 | [Student Results Processor](./student-results-processor) | Reads a grades PDF, extracts the data, and emails each student a result message (pass / distinction / fail) | Training centers, schools, universities |
| 5 | [Vacation Assistant (MCP Agent)](./vacation-assistant-mcp-agent) | Lets employees check leave balance, book, and cancel leave through an AI agent using MCP tools | Companies with HR leave requests |

## Tech stack

n8n · OpenAI / OpenRouter · WhatsApp Business Cloud API · Google Sheets · Google Calendar · Gmail · Telegram · Supabase (vector store) · MCP

## How to use these workflows

1. Open n8n and choose **Import from file**, then select the `.json` file.
2. Connect your own credentials (Google, WhatsApp, Telegram, OpenAI/OpenRouter, etc.). All credentials, IDs, and emails were removed from these files.
3. Replace placeholders such as `YOUR_GOOGLE_SHEET_ID` and `your-email@example.com` with your own values.
4. Test with sample data before using real customer data.

## Notes

- Everything here uses sample data. No real customer information is included.
- Each project folder has its own README with setup details.

## Contact

Available for AI automation projects. Find me on Upwork and LinkedIn (links coming soon).
