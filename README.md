# 💰 Expense Tracker — Telegram + Gemini + SMS Auto-Capture

A personal expense tracker made of two pieces that share one Google Sheet:

1. **[`n8n/`](n8n/)** — an n8n workflow that logs expenses via a Telegram bot, in three ways:
   - **Manual**: send `<amount> <description> via <payment method>` to the bot.
   - **SMS auto-capture**: an Android phone forwards bank/UPI/credit-card SMS to an n8n webhook. Gemini parses the amount, account/card, and date/time, then the bot pings you on Telegram with **📝 Add Detail** / **⏭ Skip** buttons — no manual entry needed for every GPay or card swipe.
   - **Reports**: `/report`, `/monthly`, `/yearly`, `/dashboard`, plus a daily 9pm reminder and an automatic 1st-of-month summary.
2. **[`dashboard/`](dashboard/)** — a static single-page dashboard (nginx + Docker) that reads the same sheet and shows charts/breakdowns.

## ⚠️ Before you do anything: secrets

This repo is public and contains **no real credentials** — every ID/key below is a placeholder. You must supply your own locally and never commit them:

| Placeholder | Where it's used | What it is |
|---|---|---|
| `YOUR_GOOGLE_SHEET_ID` | `n8n/expense-tracker-workflow.json`, `dashboard/index.html` | Your Google Sheet's document ID |
| `YOUR_GOOGLE_API_KEY` | `dashboard/index.html` | A Google Cloud API key with the Sheets API enabled (read-only) |
| `YOUR_APPS_SCRIPT_URL` | `dashboard/index.html` | A deployed Google Apps Script Web App URL that grants **write** access to the sheet — treat it like a secret, not just an ID |
| `YOUR_TELEGRAM_CHAT_ID` | `n8n/expense-tracker-workflow.json` | Your personal Telegram numeric chat ID (reminders/summaries get sent here) |

The dashboard reads the sheet via a plain API key rather than OAuth, which only works if the sheet is shared as "Anyone with the link can view" — so if you fork this, be aware your sheet link itself becomes the real secret. Don't paste it anywhere public either.

## Repo layout

```
expense-tracker/
├── n8n/
│   └── expense-tracker-workflow.json   # Import into n8n
└── dashboard/
    ├── index.html                      # Static dashboard, single file
    ├── Dockerfile                      # nginx:alpine serving index.html
    ├── nginx.conf
    └── docker-compose.yml              # docker compose up -d → :8082
```

## Setup — n8n workflow

1. Google Sheet: create one with two tabs.
   - **`Expenses`** columns: `id, amount, description, payment_method, payment_detail, category, subcategory, emoji, date, month, year, month_num, day, timestamp, chat_id, raw_message`
   - **`Pending`** columns: `id, amount, payment_method, payment_detail, category, subcategory, emoji, date, month, year, month_num, day, time, timestamp, chat_id, sender, raw_message, status, telegram_message_id`
2. Import [`n8n/expense-tracker-workflow.json`](n8n/expense-tracker-workflow.json) into n8n.
3. Wire up credentials: Telegram Bot API, Google Service Account (Sheets), Google Gemini API.
4. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID` throughout (find & replace before/after import).
5. Activate the workflow.

### SMS auto-capture (Android)

The SMS branch expects a webhook POST of `{"sender": "...", "message": "...", "timestamp": "..."}`.

Using **MacroDroid** (free):
1. Trigger: **SMS Received**.
2. Action: **HTTP Request** → POST → the workflow's *production* webhook URL (`.../webhook/sms-expense`, not `webhook-test`) → Content-Type `application/json`.
3. Build the JSON body using MacroDroid's **⚡ Magic Text picker** for each field — don't type placeholder text manually, or the literal text gets sent instead of the real SMS data.
4. Grant MacroDroid SMS permission and exempt it from battery optimization.

The workflow pre-filters obvious non-spend SMS (OTPs, promos, pure incoming-credit alerts) with keyword matching before it ever calls Gemini, to keep API usage low.

## Setup — dashboard

1. Edit `dashboard/index.html`, replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_GOOGLE_API_KEY`, and `YOUR_APPS_SCRIPT_URL` at the top of the `<script>` block with your real values (locally — don't commit them).
2. `cd dashboard && docker compose up -d --build`
3. Visit `http://<host>:8082`.

The Apps Script source used for the write endpoint (`doPost`) is documented inline near the bottom of `index.html`.

## Architecture

```
Phone SMS ──(MacroDroid)──▶ n8n Webhook ──▶ keyword filter ──▶ Gemini parse ──▶ Pending sheet
                                                                                      │
                                                                                      ▼
                                                                        Telegram: Add Detail / Skip
                                                                                      │
                                                        Skip ◀───────────────────────┼──────────▶ Add Detail (reply = description)
                                                                                                              │
                                                                                                              ▼
                                                                                                      Expenses sheet
                                                                                                              │
                                          Telegram /report /monthly /yearly ◀──────────────────────────────┤
                                                                                                              ▼
                                                                                                     dashboard (nginx/Docker)
```
