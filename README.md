# Telegram to Google Sheets Automation

An n8n workflow that automatically saves the details of anyone who messages a Telegram bot into a Google Sheet, then sends them a confirmation reply.

Built by **Tonnycard** | Taji Core Ops (TCO) | Project 1 of my automation journey

---

## What it does

When someone sends a message to the Telegram bot:

1. Their **name**, **chat ID** and **message** are captured.
2. A new row is added to a Google Sheet.
3. The bot replies to confirm the message was received.

No manual copying, no missed messages.

## Workflow overview

```
Telegram Trigger → Edit Fields → Google Sheets → Telegram Send Message
```

| Node | Purpose | Configuration |
|---|---|---|
| **Telegram Trigger** | Starts the workflow when a message arrives | Update: `Message` |
| **Edit Fields** | Extracts the data we need | `name`, `chat_id`, `message` |
| **Google Sheets** | Saves the data | Operation: `Append Row` |
| **Telegram Send Message** | Confirms successful submission | Sends text to the sender's `chat_id` |

## Tools used

- [n8n](https://n8n.io) (workflow automation)
- Telegram Bot API (via BotFather)
- Google Sheets
- Railway (hosting n8n)

## Setup

### 1. Create the Telegram bot
1. Open Telegram and message **@BotFather**.
2. Send `/newbot` and follow the steps.
3. Copy the **bot token**.

### 2. Prepare the Google Sheet
Create a sheet with these headers in row 1:

| name | chat_id | message |
|---|---|---|

### 3. Import the workflow
1. In n8n, create a new workflow.
2. Click the menu (⋯) → **Import from file**.
3. Select `telegram-to-google-sheets.json`.

### 4. Add your credentials
- Add your **Telegram bot token** to both Telegram nodes.
- Connect your **Google account** on the Google Sheets node.
- Select your document and sheet.

### 5. Test and activate
1. Click **Execute workflow** and send your bot a message.
2. Confirm a new row appears and you receive the reply.
3. Toggle the workflow to **Active**.

## Troubleshooting

- **Trigger not firing:** n8n needs a public HTTPS URL. On Railway, set the `WEBHOOK_URL` environment variable to your public domain.
- **Empty field errors:** check that credentials and the sheet are selected in each node.

## Security note

Never commit API keys, bot tokens, or credentials to GitHub. The exported workflow file contains no credentials; add your own after importing.

## What I learned

- How triggers, data mapping and actions fit together in n8n
- How to connect Telegram and Google Sheets
- How to document and share an automation project

## Next steps

- Add a timestamp column
- Validate and filter empty messages
- Connect an AI agent to reply with personalized responses

## Contact

**Tonnycard** | 
Feel free to open an issue or reach out about automation projects.
