# n8n Webhook AI Agent Alerts

An event-driven, production-ready AI agent workflow built in **n8n** with **Google Gemini (`models/gemini-3.5-flash`)**, **Google Sheets**, and **Telegram Bot API**. Incoming `POST` webhook events are routed to an autonomous AI Agent that extracts structured fields via `$fromAI()`, persists records with deterministic ISO timestamps (`$now.toISO()`), and dispatches real-time Telegram notifications.

## Key Features

- **Webhook-Driven Execution:** Accepts external `POST` JSON payloads and routes them directly into the AI Agent.
- **Dynamic Tool Calling:** Uses n8n AI Agent sub-nodes (`+` port) with `$fromAI()` parameter mapping for autonomous tool invocation.
- **Deterministic Data Persistence:** Appends rows to Google Sheets (`Sheet1`) with `Timestamp` generated via `{{ $now.toISO() }}` to avoid LLM-fabricated dates.
- **Instant Alerting:** Sends concise Telegram alerts via the Telegram Bot API.
- **Portfolio-Safe Export:** Sanitized workflow JSON removing instance IDs, credential bindings, and personal identifiers.

## Architecture

```text
External Client (curl / PowerShell / App)
        │  POST (JSON payload)
        ▼
┌───────────────┐
│    Webhook    │
└───────┬───────┘
        │
        ▼
┌────────────────────────────────────────┐
│               AI Agent                 │
│  Model: Google Gemini (gemini-3.5-flash)│
└───┬────────────────────────────────┬───┘
    │ ai_tool                        │ ai_tool
    ▼                                ▼
┌───────────────────────┐      ┌───────────────────────┐
│ Google Sheets Tool    │      │ Telegram Tool         │
│ (Append Row, Sheet1)  │      │ (Send Message)        │
└───────────────────────┘      └───────────────────────┘
```

## Google Sheet Schema (`Sheet1`)

| Column | Source / Mapping | Description |
| :--- | :--- | :--- |
| `Timestamp` | `={{ $now.toISO() }}` | Exact execution timestamp in ISO format |
| `Category` | `={{ $fromAI('category', 'Event category such as Work or Alert') }}` | Event classification inferred by the agent |
| `Note` | `={{ $fromAI('note', 'Summary of the webhook task or message') }}` | Concise summary of the incoming payload |

## Repository Structure

```text
n8n-webhook-ai-agent-alerts/
├── README.md
├── .gitignore
├── workflows/
│   └── n8n-webhook-ai-agent-alerts.workflow.json
└── examples/
    ├── test-request.curl.sh
    └── test-request.ps1
```

## Prerequisites

- Self-hosted or cloud **n8n** instance (LangChain AI Agent nodes enabled)
- **Google Gemini API** credential
- **Google Sheets OAuth2 API** credential with access to your target spreadsheet
- **Telegram Bot API** credential and target `chatId`

## Setup & Deployment

1. **Clone the repository**
   ```bash
   git clone [https://github.com/PrinceLafiz/n8n-webhook-ai-agent-alerts.git](https://github.com/PrinceLafiz/n8n-webhook-ai-agent-alerts.git)
   cd n8n-webhook-ai-agent-alerts
   ```
2. **Import the workflow**
   In n8n, open **Workflows → Import from File** and select `workflows/n8n-webhook-ai-agent-alerts.workflow.json`.
3. **Configure credentials & targets**
   - Attach your **Google Gemini**, **Google Sheets**, and **Telegram** credentials to their respective nodes.
   - Replace `YOUR_GOOGLE_SHEET_ID` and verify the target sheet name (`Sheet1`).
   - Replace `YOUR_TELEGRAM_CHAT_ID` with your destination chat/channel ID.
   - Set your desired `Webhook` path.
4. **Activate**
   Save the workflow and toggle it to **Active** so the production webhook endpoint listens for incoming requests.

## Testing

### PowerShell
```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook/YOUR_WEBHOOK_PATH_OR_UUID" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"task":"Ship webhook AI agent demo","category":"Work","priority":"high"}'
```

### cURL
```bash
curl -X POST "http://localhost:5678/webhook/YOUR_WEBHOOK_PATH_OR_UUID" \
  -H "Content-Type: application/json" \
  -d '{"task":"Ship webhook AI agent demo","category":"Work","priority":"high"}'
```

## Notes & Security

- Keep `.env`, local exports, and credential files out of version control (covered by `.gitignore`).
- When using `Schedule Trigger` alongside conversational memory nodes in other variants, switch memory **Session ID** from `Connected Chat Trigger Node` to `Define below` to avoid missing-session errors.
