# WhatsApp-Driven Google Drive Assistant (n8n)

## Overview
A no-code workflow to control your Google Drive via WhatsApp using n8n, Twilio, and OpenAI.

## Features
- WhatsApp command interface (LIST, DELETE, MOVE, SUMMARY)
- Google Drive integration (OAuth2)
- AI-powered document summarisation
- Audit logging
- Safety checks for destructive actions

## Setup

### 1. Twilio Sandbox for WhatsApp
1. Sign up at [Twilio](https://www.twilio.com/try-twilio) and activate the WhatsApp Sandbox.
2. Note your Sandbox number (e.g., `whatsapp:+14155238886`).
3. Set the webhook URL in Twilio to your n8n endpoint (e.g., `https://<your-n8n-domain>/webhook/whatsapp-gdrive`).
4. Join the sandbox from your WhatsApp by sending the join code to the sandbox number.

### 2. Google OAuth Credentials
1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create a new OAuth 2.0 Client ID (type: Web application).
3. Add your n8n instance URL as an authorized redirect URI (e.g., `https://<your-n8n-domain>/rest/oauth2-credential/callback`).
4. Copy the Client ID and Secret into your `.env` or n8n credential setup.

### 3. OpenAI API Key
1. Sign up at [OpenAI](https://platform.openai.com/).
2. Create an API key and add it to your `.env` as `OPENAI_API_KEY`.

### 4. n8n Installation (Docker)
1. Copy `env-sample` to `.env` and fill in your credentials.
2. Run n8n with Docker:
   ```sh
   docker run -it --rm \
     --env-file .env \
     -p 5678:5678 \
     -v ~/.n8n:/home/node/.n8n \
     n8nio/n8n
   ```
3. Access n8n at [http://localhost:5678](http://localhost:5678) (or your server IP).

### 5. Import the Workflow
1. In n8n, go to **Workflows > Import from File**.
2. Select `workflow/whatsapp-gdrive-assistant.json`.
3. Set up Google Drive, Google Sheets, and OpenAI credentials in n8n (use OAuth2 for Google).
4. Set up the webhook URL in Twilio to match the workflow trigger.

## Usage
- Send WhatsApp messages to your Twilio Sandbox number using the following commands:

## Command Syntax
- `/LIST /ProjectX` — List files in `/ProjectX`
- `/DELETE /ProjectX/report.pdf` — Delete a file (requires confirmation)
- `/MOVE /ProjectX/report.pdf /Archive` — Move a file
- `/SUMMARY /ProjectX` — Summarize all documents in a folder
- `/HELP` — Show command help

### Example Conversation
```
You: /LIST /ProjectX
Bot: Files in /ProjectX:
• report.pdf
• notes.txt

You: /DELETE /ProjectX/report.pdf
Bot: Are you sure? Reply with CONFIRM DELETE to proceed.
You: CONFIRM DELETE
Bot: File deleted.

You: /SUMMARY /ProjectX
Bot: Summary for report.pdf:
- ...
Summary for notes.txt:
- ...
```

## Deployment
- Import the workflow JSON into n8n.
- Set up environment variables in `.env`.
- Run n8n with Docker.
- Set Twilio webhook to your n8n endpoint.

## Troubleshooting
- **Webhook not triggered:** Check Twilio webhook URL and n8n port.
- **Google Drive errors:** Ensure OAuth2 credentials are correct and consent screen is published.
- **OpenAI errors:** Check API key and usage limits.
- **No WhatsApp reply:** Check Twilio logs and ensure your number is joined to the sandbox.

## Optional Extras
- `/HELP` command for usage info
- Natural language parser (uses OpenAI for flexible commands)
- Webhook security: Add a secret token to the webhook path and check it in the workflow
