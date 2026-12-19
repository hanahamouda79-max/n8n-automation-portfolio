# Email Support Agent with RAG

An AI support agent that reads incoming customer emails, answers from a company knowledge base, and escalates difficult cases to a human on Telegram.

## The problem

Support inboxes fill up with repetitive questions, while real complaints get buried.

## What it does

- Watches a Gmail inbox for customer emails
- Filters out spam and no-reply senders
- Classifies each email (question, complaint, etc.)
- Searches a knowledge base (RAG) and replies with grounded answers
- Verifies that the sender matches the request before sharing any customer-specific data
- Escalates complaints or uncertain cases to a human via Telegram

## Two workflows

| File | Purpose |
|------|---------|
| `02a-ingestion.json` | Loads a knowledge document from Google Drive/Docs, splits it, creates embeddings, and stores them in a Supabase table (`support_docs`) |
| `02b-agent.json` | The email agent that reads from that knowledge base and replies |

Run **02a first** so the knowledge base exists.

## Requirements

- n8n
- Gmail account
- Supabase project with a vector table
- Embeddings provider. The original uses **Ollama** (local). To run without Ollama, swap the embeddings node for OpenAI embeddings.
- Telegram bot for escalations
- OpenAI or OpenRouter key

## Setup

1. Import both files and connect your credentials.
2. Replace `YOUR_DOC_ID` and the other placeholders.
3. Run the ingestion workflow once.
4. Update the Gmail trigger filters for your inbox.
5. Publish the agent workflow and send a test email.

## Notes

- Use the same embedding model for ingestion and for retrieval, or the search results will be wrong.
- Always review escalation rules before using this with real customers.
