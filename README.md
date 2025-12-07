# n8n – Upwork Job Analyzer & Proposal Generator

This repository contains an n8n workflow that:

- Receives Upwork job data from a **Chrome extension** via a webhook
- Normalizes the job fields (title, link, budget, description, etc.)
- Uses **Groq (Llama 3.3 70B)** to:
  - Score how good a fit the job is for n8n/automation work
  - Generate a **ready-to-use proposal draft**
- Sends **high-priority jobs** to **Telegram** with:
  - Score, reason, red flags, opportunity type
  - Full proposal draft
  - Direct link to the job

## Files

- `upwork-job-analyzer-workflow.json` – the n8n workflow export

## Placeholders to configure

In the workflow JSON:

- `{{TELEGRAM_CHAT_ID}}` – your Telegram chat ID (where you want alerts)
- `GROQ_API_CREDENTIAL_ID` – create a Groq credential in n8n and reselect it
- `TELEGRAM_API_CREDENTIAL_ID` – create a Telegram credential in n8n and reselect it

## Usage (high level)

1. Import the workflow into n8n.
2. Configure the **Webhook** URL in your Chrome extension to POST job data to this workflow.
3. Set up **Groq** and **Telegram** credentials in n8n.
4. Adjust the **score threshold** in `IF - High Priority` if needed (default: >= 5).
5. Enable the workflow and start browsing Upwork – high-priority jobs will be pushed to Telegram with an AI-generated proposal.
