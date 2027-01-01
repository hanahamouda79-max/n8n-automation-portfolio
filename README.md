# FutureTech Academy – AI Customer Support Bot

A Telegram bot that answers students' questions in Egyptian Arabic about courses, prices, branches and policies, using a RAG pipeline built with n8n and Supabase.

## Problem
A training center receives many repeated questions every day. Manual replies are slow, and a generic chatbot may invent prices or dates.

## Solution
- The Excel file (3 sheets) is the single source of truth.
- Its rows are embedded and stored in a Supabase vector table.
- An AI Agent searches that table before answering and is instructed to say so when information is missing.
- Conversation memory handles follow-ups such as “How much is it?”.
- Saving an update to the Excel file on Google Drive reloads the data.

## Architecture
```mermaid
flowchart LR
  A[Excel on Google Drive] --> B[n8n: Load Data] --> C[(Supabase pgvector)]
  D[Student on Telegram] --> E[n8n: AI Agent] --> D
  E <--> C
```

## Tech stack
n8n · Supabase (pgvector) · Ollama `nomic-embed-text` · OpenRouter `openai/gpt-oss-120b` · Telegram Bot API · Google Drive

## Setup
1. Run `supabase/setup.sql` in the Supabase SQL Editor.
2. Run `ollama pull nomic-embed-text`.
3. Import both files from `workflows/` into n8n.
4. Create and select credentials: Google Drive, Supabase (URL + service_role key), Ollama, OpenRouter, Telegram.
5. In **Load Data**, replace `YOUR_DRIVE_FOLDER_ID` with your folder.
6. Publish both workflows, then upload the Excel file and save it once more so the “File Updated” trigger runs.

A local n8n needs a public HTTPS URL for Telegram (for example ngrok, set as `WEBHOOK_URL`).

## Expected Excel structure
Row 1 is a title, row 2 holds the column headers.

| Sheet | Content |
|---|---|
| `Courses_Pricing` | Courses, prices, discounts, status |
| `Branches_Locations` | Addresses, phones, working hours |
| `Policies_FAQs` | Payment, refund and other policies |

Column names must match those used in the Code nodes.

## Try it
- كورس بايثون بكام؟
- مدته قد إيه؟ (memory)
- عندكم كورس طبخ؟ (should not invent an answer)

## Limitations
- Each update deletes all rows and reloads them. If the run fails midway, fix the file and save it again.
- Conversation memory is held in n8n and is lost on restart.
- Grounding relies on retrieval and prompt instructions, so answers should still be tested.
