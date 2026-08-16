<div align="center">

# 💰 Automated Expense Tracker

### Telegram Bot + Gemini AI + SMS Auto-Capture + Live Dashboard

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Database-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Dashboard-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Android](https://img.shields.io/badge/Android_only-SMS_Capture-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## What this is

A personal finance tracker made of two pieces that share one Google Sheet as their database:

1. **An n8n workflow** that runs a Telegram bot. You can log an expense in **two ways**:
   - **Talk to the bot** — just type a normal sentence like `450 Zomato dinner via UPI` any time you want. No command, no format to memorize.
   - **SMS auto-capture (Android only)** — your phone forwards bank/UPI/credit-card SMS to n8n. A regex parser (no API call, no cost) extracts the amount/account/date for known bank formats; only SMS it can't confidently parse fall back to Gemini. Either way, the bot pings you on Telegram with **📝 Add Detail** / **⏭ Skip** buttons — so a GPay payment or card swipe becomes its own reminder to log it.
   - Plus `/report`, `/monthly`, `/yearly`, `/dashboard` commands, a daily 9pm reminder, and an automatic 1st-of-month summary.
2. **A dashboard** — a single-file HTML app served by nginx in Docker, showing charts and breakdowns of the same sheet.

This README is written for someone setting this up from scratch — every external service (Telegram, Google Cloud, Docker, MacroDroid) is walked through step by step.

---

## Table of contents

1. [⚠️ Secrets — read this first](#️-secrets--read-this-first)
2. [🌐 Networking — n8n needs a real public HTTPS domain](#-networking--n8n-needs-a-real-public-https-domain)
3. [Repo layout](#repo-layout)
4. [Part 1 — Create your Telegram bot](#part-1--create-your-telegram-bot)
5. [Part 2 — Set up Google Sheets, the API key, the service account, and Apps Script](#part-2--set-up-google-sheets-the-api-key-the-service-account-and-apps-script)
6. [Part 3 — Import and configure the n8n workflow](#part-3--import-and-configure-the-n8n-workflow)
7. [Part 4 — Run the dashboard in Docker](#part-4--run-the-dashboard-in-docker)
8. [Part 5 — SMS auto-capture with MacroDroid (⚠️ Android only)](#part-5--sms-auto-capture-with-macrodroid-️-android-only)
9. [Using the bot day-to-day](#using-the-bot-day-to-day)
10. [Architecture](#architecture)
11. [Troubleshooting](#troubleshooting)

---

## ⚠️ Secrets — read this first

This repo is **public** and contains **no real credentials** — every ID/key you'll see is a placeholder. You will generate your own in the steps below and fill them in **locally only**. Never commit real values.

| Placeholder | Used in | What it is |
|---|---|---|
| `YOUR_GOOGLE_SHEET_ID` | workflow JSON, `dashboard/index.html` | Your Google Sheet's document ID |
| `YOUR_GOOGLE_API_KEY` | `dashboard/index.html` | A Google Cloud API key, read-only, Sheets API only |
| `YOUR_APPS_SCRIPT_URL` | `dashboard/index.html` | A deployed Apps Script Web App URL — **this grants write access to your sheet**, treat it like a password |
| `YOUR_TELEGRAM_CHAT_ID` | workflow JSON | Your personal Telegram numeric chat ID |
| Telegram Bot Token | n8n credential (not in any file) | From @BotFather, stored only in n8n's encrypted credential store |

One important consequence: because the dashboard reads the sheet with a plain API key (not a login), **your Google Sheet has to be link-shared** for it to work (Part 2 explains this). That means the Sheet's URL itself is effectively a secret too — don't paste it into chats, tickets, or public repos.

---

## 🌐 Networking — n8n needs a real public HTTPS domain

Read this before you set anything up — it decides where you can host n8n at all.

Both the Telegram bot and the SMS auto-capture webhook depend on **outside services reaching your n8n instance over the public internet**. If that path doesn't exist, the workflow doesn't error loudly — it just never receives anything, which is a confusing way to discover it.

- **Telegram requires HTTPS with a valid, non-self-signed certificate**, on port `443`, `80`, `88`, or `8443`. When you activate the workflow, n8n registers your bot's webhook URL with Telegram's servers (`setWebhook`) — Telegram then calls that URL directly from the public internet every time someone messages your bot. If n8n isn't reachable there, Telegram silently can't deliver anything and your bot never responds.
- **⚠️ Tailscale and MagicDNS will NOT work for this.** If n8n only has a Tailscale IP (`100.x.x.x`) or a MagicDNS/tailnet hostname (e.g. `n8n.tailXXXX.ts.net` without also exposing it publicly), that address only resolves and routes for devices on your own tailnet. Telegram's servers are not on your tailnet and have no way to reach it — `setWebhook` will fail outright, or silently point at an address nothing external can call. This is a common trap if you're already running other self-hosted services behind Tailscale and assume n8n can piggyback on the same setup — it can't, for the Telegram-facing parts.
  - The same reachability requirement applies to the `📩 SMS Webhook` node: MacroDroid on your phone needs to reach it over the internet too, unless your phone is joined to the same tailnet as n8n (in which case *only* the SMS piece could work over Tailscale — Telegram still needs a real public domain regardless).
- You need an actual domain name pointed at n8n with a valid TLS certificate in front of it. Common ways to get there:
  - A reverse proxy (nginx, Caddy, Traefik) with a Let's Encrypt certificate.
  - A **Cloudflare Tunnel** (`cloudflared`) pointing a domain at n8n — no port forwarding or public IP needed. This is how our own instance is exposed.
  - **n8n Cloud**, which gives you a public HTTPS URL out of the box.
- Before activating the workflow, make sure n8n knows its own public URL — set the `WEBHOOK_URL` (or `N8N_HOST` / `N8N_PROTOCOL` / `N8N_PORT`, depending on your setup) environment variable to your real domain. If this is left as `localhost` or a Tailscale address, the Telegram Trigger and Webhook nodes will register the wrong URL even if the domain itself is otherwise reachable.

---

## Repo layout

```
expense-tracker/
├── n8n/
│   └── expense-tracker-workflow.json   # Import this into n8n
└── dashboard/
    ├── index.html                      # Static dashboard, single file
    ├── Dockerfile                      # nginx:alpine serving index.html
    ├── nginx.conf
    └── docker-compose.yml              # docker compose up -d → :8082
```

---

## Part 1 — Create your Telegram bot

1. Open Telegram (app or web) and search for **`@BotFather`** — this is Telegram's official bot for creating bots. Start a chat with it.
2. Send `/newbot`.
3. BotFather asks for a **display name** — this is what shows in chats, e.g. `My Expense Tracker`.
4. BotFather asks for a **username** — must be unique and end in `bot`, e.g. `my_expense_tracker_bot`.
5. BotFather replies with your **API token**, a string like `123456789:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw`. Copy it and keep it somewhere safe — this is the only place it's shown, and anyone with it can control your bot.
6. Find your **Telegram chat ID** (this is `YOUR_TELEGRAM_CHAT_ID`, used for reminders/summaries):
   - Send any message (e.g. "hi") to your new bot.
   - In a browser, visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` (replace `<YOUR_TOKEN>` with the token from step 5).
   - Look for `"chat":{"id":123456789, ...}` in the JSON response — that number is your chat ID.
   - Easier alternative: message **`@userinfobot`** on Telegram and it will reply with your ID directly.
7. Save both values — you'll paste the token into n8n as a credential in Part 3, and the chat ID directly into the workflow JSON.

---

## Part 2 — Set up Google Sheets, the API key, the service account, and Apps Script

This is the longest part, but you only do it once. There are four things to create: the Sheet itself, a read-only API key (for the dashboard), a service account (for n8n, read+write), and an Apps Script "write endpoint" (so the dashboard can save new expenses from your browser).

### Step A — Create the Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a new blank spreadsheet. Rename it, e.g. **"Expense Tracker"**.
2. Rename the first tab (bottom-left) to exactly **`Expenses`**, and add this header row:
   ```
   id  amount  description  payment_method  payment_detail  category  subcategory  emoji  date  month  year  month_num  day  timestamp  chat_id  raw_message
   ```
3. Add a second tab named exactly **`Pending`** (this holds SMS-detected expenses waiting for you to tap Add Detail / Skip), with this header row:
   ```
   id  amount  payment_method  payment_detail  category  subcategory  emoji  date  month  year  month_num  day  time  timestamp  chat_id  sender  raw_message  status  telegram_message_id
   ```
4. Copy the **Sheet ID** from the address bar. The URL looks like:
   `https://docs.google.com/spreadsheets/d/`**`1AbCdEfGhIjKlMnOpQrStUvWxYz`**`/edit`
   The bolded part is `YOUR_GOOGLE_SHEET_ID` — save it.

### Step B — Create a Google Cloud project and an API key (for the dashboard, read-only)

1. Go to the [Google Cloud Console](https://console.cloud.google.com) and sign in with the same Google account.
2. Click the project dropdown (top-left, next to "Google Cloud") → **New Project** → name it e.g. `expense-tracker` → **Create**.
3. With that project selected, go to **APIs & Services → Library**, search for **"Google Sheets API"**, open it, and click **Enable**.
4. Go to **APIs & Services → Credentials → + Create Credentials → API key**. A key is generated instantly — copy it. This is `YOUR_GOOGLE_API_KEY`.
5. **Restrict it** (strongly recommended): click the key to edit it → under **API restrictions**, choose **Restrict key** → select only **Google Sheets API** → **Save**. This stops the key from being usable for anything else if it ever leaks.
6. **Share the Sheet for API-key access**: open your Sheet → **Share** (top-right) → change **General access** to **"Anyone with the link"** → role **Viewer** → **Done**. A plain API key (no login) can only read sheets that are link-shared — this is a Google limitation, not a choice — which is exactly why the sheet link itself needs to stay private.

### Step C — Create a Google Service Account (for n8n, read + write)

1. In the same Cloud project: **APIs & Services → Credentials → + Create Credentials → Service account**.
2. Name it e.g. `n8n-expense-tracker` → **Create and Continue** → skip the optional role/access screens → **Done**.
3. Click the new service account → **Keys** tab → **Add Key → Create new key → JSON → Create**. A `.json` file downloads containing a private key — keep this file safe, it is a real credential, never commit it anywhere.
4. Copy the service account's **email address** — it looks like `n8n-expense-tracker@expense-tracker-123456.iam.gserviceaccount.com`.
5. Open your Google Sheet → **Share** → paste that email address → give it **Editor** access → **Share**. This is what lets n8n both read and write expenses.
6. You'll use this downloaded JSON file to create the credential in n8n in Part 3.

### Step D — Deploy the Apps Script Web App (lets the dashboard save new expenses)

1. Open your Google Sheet → **Extensions → Apps Script**.
2. Delete any starter code in the editor. The `doPost` script you need is already included as a comment near the bottom of [`dashboard/index.html`](dashboard/index.html) — open that file, search for `doPost`, and paste that whole block into the Apps Script editor.
3. Click **Deploy → New deployment**. For "Select type," choose **Web app**.
4. Set **Execute as: Me**, and **Who has access: Anyone**. ("Anyone" is what lets the dashboard save expenses straight from your browser without a login flow — it's also exactly why this URL needs to be treated as a secret, since anyone holding it can write to your sheet.)
5. Click **Deploy**. Google will ask you to authorize permissions for your own script — click through the "unverified app" warning (it's unverified because it's yours, not published).
6. Copy the **Web app URL** shown (it ends in `/exec`). This is `YOUR_APPS_SCRIPT_URL`.

---

## Part 3 — Import and configure the n8n workflow

1. Get n8n running if it isn't already (self-hosted via Docker, or [n8n.cloud](https://n8n.io)).
2. Before importing, it's easiest to open [`n8n/expense-tracker-workflow.json`](n8n/expense-tracker-workflow.json) in a text editor and use **Find & Replace** to swap:
   - `YOUR_GOOGLE_SHEET_ID` → your real Sheet ID (Part 2, Step A)
   - `YOUR_TELEGRAM_CHAT_ID` → your real chat ID (Part 1, step 6)

   (You can also do this per-node inside the n8n UI after importing, but a text-editor find & replace is far faster since the Sheet ID alone appears 11 times.)
3. In n8n: **Workflows → Import from File** → select your edited JSON.
4. **Every node that needs a credential will show up with none attached** — this is intentional. n8n credentials live in each instance's own encrypted vault and are never included in exported workflow JSON, so there's nothing to strip from *the actual secret* — but the workflow JSON published here has also had every node's internal credential *reference* (the `id`/`name` pointer n8n normally exports, which only resolves on the original instance) removed, specifically so nothing stale or confusing carries over when you import it into a different n8n instance. Attach your own on each:
   - Every **Telegram** node → create/select a **Telegram API** credential using the bot token from Part 1.
   - Every **Google Sheets** node → create/select a **Google Service Account** credential using the JSON key file from Part 2, Step C.
   - The two **Google Gemini** model nodes → create/select a **Google Gemini (PaLM) API** credential. Get a free API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
   - n8n can usually apply one credential to every node of the same type in one go: select all the Telegram nodes (or Sheets, or Gemini) on the canvas, then set the credential on any one of them.
5. Toggle the workflow **Active** (top-right switch).
6. Test it: send `/start` to your bot in Telegram — you should get the welcome message back.

---

## Part 4 — Run the dashboard in Docker

1. **Install Docker** if you don't have it:
   - Mac/Windows: install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
   - Linux: `curl -fsSL https://get.docker.com | sh`
   - Confirm it worked: `docker --version`
2. Clone this repo and go into the dashboard folder:
   ```bash
   git clone https://github.com/dhaval9911/automated-n8n-expense-tracker.git
   cd automated-n8n-expense-tracker/dashboard
   ```
3. Open `index.html` in any text editor, find the config block near the top of the `<script>` section, and replace the three placeholders with your real values from Part 2:
   ```js
   const SHEET_ID  = 'YOUR_GOOGLE_SHEET_ID';   // Part 2, Step A
   const API_KEY   = 'YOUR_GOOGLE_API_KEY';    // Part 2, Step B
   const APPS_SCRIPT_URL = 'YOUR_APPS_SCRIPT_URL'; // Part 2, Step D
   ```
   Save the file.
4. Build and run the container:
   ```bash
   docker compose up -d --build
   ```
5. Check it's running: `docker ps` should list a container named `expenses`, mapped to port `8082`.
6. Open **`http://localhost:8082`** (or `http://<server-ip>:8082` if you're running this on a remote box, like ours does on our home server).
7. To update later after pulling changes: `docker compose up -d --build`. To stop it: `docker compose down`.

> Putting this behind a real domain with HTTPS (e.g. via a reverse proxy or a Cloudflare Tunnel) is optional and not covered here — that's how our own instance is reachable externally.

---

## Part 5 — SMS auto-capture with MacroDroid (⚠️ Android only)

> **⚠️ This entire section only works on Android.** MacroDroid is an Android automation app, and iOS does not allow any app to read the content of your SMS messages — there is no equivalent on iPhone. If you're on iOS, skip this part entirely; everything else in this repo (manual Telegram logging, reports, dashboard) works fine regardless of phone.

1. Install **MacroDroid** from the Google Play Store.
2. Open MacroDroid → tap **+** to add a new macro.
3. **Trigger**: choose category **Phone** → **SMS Received**. Leave the sender filter blank — the n8n workflow already filters out OTPs/promos/credits on its own. Save the trigger.
4. **Action**: tap **+** → category **Connectivity** → **HTTP Request**.
5. Configure the HTTP Request action:
   - **Method**: `POST`
   - **URL**: your n8n workflow's **production** webhook URL — from the `📩 SMS Webhook` node in n8n, copy the **Production URL** (it looks like `https://your-n8n-domain.com/webhook/sms-expense`). Do **not** use the `webhook-test` URL — that one only fires once for manual testing in the n8n editor and stops working after. This has to be a real public HTTPS URL your phone can reach over mobile data/Wi-Fi — see [Networking](#-networking--n8n-needs-a-real-public-https-domain) if n8n is only reachable over Tailscale.
   - **Content-Type header**: `application/json`
   - **Body / Data** — enter exactly this:
     ```json
     {"sender": "{sms_name}", "message": "{sms_message}", "timestamp": "{time}"}
     ```
     These exact tokens — `{sms_name}`, `{sms_message}`, `{time}` — are the confirmed working magic-text variables for the SMS Received trigger on current MacroDroid versions. Type them exactly as shown, curly braces included; MacroDroid replaces them with the real SMS data at runtime.
6. Save the action, name the macro (e.g. `Forward Bank SMS to n8n`), and save the macro.
7. **Grant SMS permission**: if MacroDroid doesn't prompt you automatically, go to `Settings → Apps → MacroDroid → Permissions → SMS → Allow`.
8. **Disable battery optimization for MacroDroid**: `Settings → Apps → MacroDroid → Battery → Unrestricted` (exact wording varies by phone/Android version). Without this, Android may kill MacroDroid in the background and SMS forwarding will silently stop.
9. **Test it**: wait for a real bank/UPI/credit-card SMS (or trigger the macro manually from within MacroDroid if it supports a test-run option). Check the n8n workflow's execution list to confirm it fired, and check Telegram for the **Add Detail / Skip** prompt.

### How SMS parsing avoids an AI call on every message

Once an SMS survives the keyword pre-filter, it goes through `🧮 Regex Parse SMS` first — a plain JavaScript Code node with regex patterns for our known banks (RBL, BOI, SBI) and cards (One Card, SBI Credit Card). If it confidently finds an amount, a debit signal, and a recognised payment method, it's saved straight to the `Pending` sheet — **zero API calls, instant**. Only SMS the regex can't confidently parse (an unfamiliar bank format, an odd wording) fall through to the Gemini branch as a fallback, so you're not paying for (or waiting on) an LLM call for every single transaction.

If your bank isn't in the list, or SMS keep falling back to Gemini that you'd rather have parsed for free, open `🧮 Regex Parse SMS` in n8n and add a pattern to the `bankMap` / `creditCardMap` arrays near the top of the code.

---

## Using the bot day-to-day

**You don't need SMS auto-capture to log an expense.** At any time, just send the bot a normal sentence:

```
450 Zomato dinner via UPI
2500 Amazon purchase via HDFC Credit Card
150 Auto ride via SBI UPI
8000 Flight ticket via ICICI Credit Card
```

Gemini reads the free-form text, works out the amount, category, and matches it against your configured bank accounts / credit cards, then logs it straight to the `Expenses` sheet with a confirmation message back. No fixed command or syntax required — write it however feels natural.

**Commands:**

| Command | What it does |
|---|---|
| `/start` | Welcome message + quick instructions |
| `/report` | Current month's summary |
| `/monthly YYYY-MM` | Summary for any specific month |
| `/yearly` | Full-year overview |
| `/dashboard` | Sends the dashboard link |
| `/help` | Re-shows the welcome message |

**When an SMS is detected** (Part 5), the bot instead sends you a pre-filled summary with two buttons:
- **📝 Add Detail** — reply with what the expense was for, and it gets logged with your description.
- **⏭ Skip** — dismiss it, nothing gets logged.

---

## Architecture

```
Phone SMS ──(MacroDroid, Android only)──▶ n8n Webhook ──▶ keyword filter ──▶ regex parse ──(confident)──▶ Pending sheet
                                                                                    │
                                                                            (not confident)
                                                                                    ▼
                                                                              Gemini parse ──▶ Pending sheet
                                                                                                    │
                                                                                                    ▼
                                                                                      Telegram: Add Detail / Skip
                                                                                                    │
                                                      Skip ◀───────────────────────────────────────┼──────────▶ Add Detail (your reply = description)
                                                                                                                            │
                                                                                                                            ▼
Manual message to bot ("450 lunch via UPI") ──▶ Gemini parse ─────────────────────────────────────────────────▶  Expenses sheet
                                                                                                                            │
                                        Telegram /report /monthly /yearly ◀────────────────────────────────────────────────┤
                                                                                                                            ▼
                                                                                                                dashboard (nginx/Docker)
```

---

## Troubleshooting

- **Bot doesn't respond at all** → check the workflow is toggled **Active** in n8n, and that the Telegram credential's bot token is correct.
- **SMS never triggers anything** → confirm you're using the **production** webhook URL (not `webhook-test`), that MacroDroid has SMS permission, and that it's exempt from battery optimization.
- **SMS webhook fires but nothing gets logged** → open the `⚙️ Normalize & Filter SMS` node's execution data — if `sender`/`message` show literal text like `{sms_name}` instead of real values, MacroDroid isn't substituting its magic text correctly; double-check the body field matches Part 5 exactly.
- **Dashboard shows no data / errors** → open the browser console (F12) on the dashboard page; a 403 usually means the Sheet isn't link-shared (Part 2, Step B.6), and a "not configured" toast means one of the three placeholders in `index.html` wasn't replaced.
- **Dashboard can't save new expenses** → `APPS_SCRIPT_URL` wasn't set, or the Apps Script deployment's access isn't set to "Anyone" (Part 2, Step D.4).
