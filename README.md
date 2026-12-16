# Jarvis — freelance clothing catalogue agent

A local assistant for your clothing catalogue side hustle: lookbooks, seasonal
catalogues and size-and-price pages for boutiques, thrift shops, tailors,
streetwear brands and shoe shops. It finds these shops, drafts personal emails,
waits for your approval, watches your inbox for replies, searches the web, and
sends you an SMS when something needs you.

## Run it

```bash
cp .env.example .env     # fill in what you have
bun install
bun run start            # http://127.0.0.1:8787
```

Every feature is optional. With an empty `.env` the app still runs: you get demo
leads, template email drafts, and the web dashboard.

## The Jarvis chat (the main screen)

Type anything in plain words. Jarvis picks its own tools, works through the
steps, and answers. It keeps the chat history.

What it can do with the tools:

- search the web and read pages
- find local businesses and save them as leads
- look for public contact emails, scan up to 5 sites at a time
- draft an outreach email and put it in the approval queue
- list leads, drafts and replies
- check your inbox and sort replies by intent
- write a suggested reply for you to copy
- send you an SMS
- save a report as a markdown file in `reports/`
- write social post ideas

It cannot send email on its own. It writes the draft and you press send. That is
the safety rule.

Example things to type:

```
write me a report on kettles
find boutiques in Nairobi with no website
what did my inbox say this week
make a lookbook pricing plan for a thrift shop
```

## Who Jarvis looks for

The lead hunt splits its slots across product niches. Shoes come first, then
clothes, bags and jewellery. Electronics is off until you switch it on.

| Niche | Default | Share of a 10-result hunt |
| --- | --- | --- |
| Shoes | on | 4 to 5 results |
| Clothes | on | 3 results |
| Bags | on | 1 result |
| Jewellery | on | 1 result |
| Electronics | off | 1 result when on |

Change the weights, the words each niche searches, or the default switches in
`src/niches.ts`. Then restart.

The chat needs an AI key. Set `LLM_API_KEY` in `.env` and restart.

Groq is the quickest free start:

1. Sign in at console.groq.com (free plan, no card).
2. Open console.groq.com/keys and press Create API Key.
3. Copy the key. It starts with `gsk_`.
4. Put it in `.env` as `LLM_API_KEY=gsk_...`, then restart.

The app reads the key shape. A `gsk_` key goes to Groq
(`https://api.groq.com/openai/v1`, model `openai/gpt-oss-120b`). A `sk-or-` key
goes to OpenRouter. Anything else goes to OpenAI. Leave `LLM_BASE_URL` and
`LLM_MODEL` empty to keep that automatic choice, or fill them to force a model.

Press **Test AI** in the chat card to check the key before you trust it.

## What works without keys

- Dashboard, lead list, manual leads
- Email drafts from built-in hooks (no AI key needed)
- Approval queue
- SMS fallback: alerts appear in the activity log
- Social post drafts and platform notes
- Web search (free DuckDuckGo fallback, no key needed; slower and lighter)

## What needs a key

| Feature | Key | Where |
| --- | --- | --- |
| Lead finder | `GOOGLE_PLACES_API_KEY` | Google Cloud, enable **Places API (New)** |
| Send email | `SMTP_USER`, `SMTP_PASS` | Gmail app password, or any SMTP |
| Read replies | `IMAP_USER`, `IMAP_PASS` | Gmail IMAP |
| SMS alerts | `TWILIO_*`, `ALERT_PHONE` | Twilio |
| AI brain and chat | `LLM_API_KEY` | Any OpenAI-compatible API |
| Web search (better) | `SEARCH_API_KEY` | Tavily, Brave or Novada |

## Safety defaults

- `DRY_RUN=1` builds and logs emails but sends nothing. Set `DRY_RUN=0` to send.
- Nothing leaves the app without your click. The agent queues, you decide.
- Lead emails come from public contact pages only. The lead finder uses the
  official Places API, not scraping.

## Command line

```bash
bun run src/cli.ts run --query "boutique" --city "Nairobi" --limit 10
bun run src/cli.ts poll
bun run src/cli.ts brief
bun run src/cli.ts research "how much do menu designers charge"
```

## Cold email rules that keep you legal and out of spam

- Send 10 to 20 a day from one address, no more.
- Say who you are, why you wrote, and how to stop. Real replies only.
- Keep a "do not contact" list. The app marks `not_interested` leads.
- Do not buy email lists. Do not email role addresses about unrelated things.

## DukaFlow (Flask app in this folder)

DukaFlow is a multi-tenant shop catalogue, stock and debts (debtor/creditor) ledger app for Kenyan hardware, auto spares and wholesale shops.

### Set up the environment

1. Copy the example file and fill in the values:
   ```bash
   cp .env.example .env
   ```
2. Generate a strong secret key and put it in `.env`:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```
   Set `SECRET_KEY=` to that value.
3. Generate the Master Control password hash:
   ```bash
   python -c "from werkzeug.security import generate_password_hash; print(generate_password_hash('use-a-long-unique-password'))"
   ```
   Set `SUPER_ADMIN_USERNAME` and `SUPER_ADMIN_PASSWORD_HASH` in `.env`.
4. Optional: set `APP_ENV=production`, `SESSION_COOKIE_SECURE=1`, `MPESA_PAYBILL`, `SUPPORT_WHATSAPP`, and `DATABASE_URL` (PostgreSQL) as needed.

### Install and run

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt   # Windows
# or: .venv/bin/pip install -r requirements.txt  # macOS/Linux
.venv/Scripts/python app.py                     # http://127.0.0.1:5000
```

The demo shop (`savannah-hardware`) is seeded automatically on an empty database. Staff PIN: `2468`. Owner override PIN: `1357`.

New shops can be created by anyone at `/start`; Master Control lists every shop created.

### Production notes

- Set `APP_ENV=production` (or `FLASK_ENV=production`) and a `SECRET_KEY` of at least 32 characters.
- Set `SESSION_COOKIE_SECURE=1` when served over HTTPS.
- Use PostgreSQL via `DATABASE_URL` for multi-worker deployments.
- Use a shared rate-limit backend (`RATELIMIT_STORAGE_URI=redis://...`) when running several workers.
