#  Job Application Tracker — n8n Automation

An automated job application tracking system built with n8n. It monitors your Gmail for sent applications and incoming replies, logs everything to Google Sheets, and sends you instant Telegram notifications — with zero manual data entry.

---

##  Overview

| | |
|--|--|
| **Tool** | n8n |
| **Triggers** | Gmail (Sent + Inbox) |
| **AI** | OpenAI / Claude (Basic LLM Chain) |
| **Storage** | Google Sheets |
| **Notifications** | Telegram Bot |

---

##  How It Works

### Flow A — Outgoing Application
Triggered when you send a job application email.

```
Gmail Trigger (Sent) → AI Node → Google Sheets (Append Row)
```

1. **Gmail Trigger** watches the Sent folder
2. **AI Node** extracts company name and job role from the email body
3. **Google Sheets** appends a new row with status = `Applied`

---

### Flow B — Incoming Reply
Triggered when a recruiter replies to your application.

```
Gmail Trigger (Inbox) → AI Node → Code Node → IF Node → Google Sheets (Update Row) → Telegram
```

1. **Gmail Trigger** watches inbox (filtered to exclude job boards and noreply senders)
2. **AI Node** classifies the reply type and extracts key info
3. **Code Node** parses the AI JSON output
4. **IF Node** stops the flow if status is `No Match`
5. **Google Sheets** finds the matching row by email and updates the status
6. **Telegram** sends you a formatted notification

---

##  Google Sheet Structure

| Column | Set by | Description |
|--------|--------|-------------|
| Company | Flow A | Company name extracted by AI |
| Role | Flow A | Job title extracted by AI |
| Date Applied | Flow A | Date you sent the application |
| Status | Flow A / B | Applied → Replied / Interview Scheduled / Rejected / Offer Received |
| Reply Date | Flow B | Date the reply was received |
| Notes | Flow B | One-line AI summary of the reply |
| Interview Date | Flow B | Date/time if interview was mentioned |

---

##  AI Prompts

### Flow A — Extract Company + Role

**System message:**
```
You are a parser. Given this email body, return ONLY a JSON object 
with two fields: company (the company name) and role (the job title). 
If you can't find one, return null.
Example: {"company": "Stripe", "role": "Backend Engineer"}
```

**User message:**
```
{{ $json.snippet }}
```

---

### Flow B — Classify Reply

**System message:**
```
You are an email classifier for a job application tracker.
You will receive an email body sent to a job applicant.
Your job is to classify the email and extract key information.

Return ONLY a valid JSON object with no extra text, no markdown, no explanation.

JSON format:
{
  "status": "<one of: Replied | Interview Scheduled | Rejected | Offer Received | No Match>",
  "company": "<company name if identifiable, otherwise null>",
  "interview_date": "<date and time if mentioned, otherwise null>",
  "notes": "<one short sentence summarizing the email, max 15 words>"
}

Classification rules:
- "Replied"             → generic reply or acknowledgment with no next step
- "Interview Scheduled" → mentions interview, call, or meeting with date or link
- "Rejected"            → position filled, not moving forward, no longer considered
- "Offer Received"      → contains job offer or mentions compensation/start date
- "No Match"            → not related to a job application at all
```

**User message:**
```
{{ $json.snippet }}
```

---

##  Code Node — Parse AI Output (Flow B)

```javascript
const raw = $input.first().json.output;
const parsed = JSON.parse(raw);

return [{
  json: {
    status: parsed.status,
    company: parsed.company,
    company_email: parsed.company_email ?? null,
    interview_date: parsed.interview_date ?? "—",
    notes: parsed.notes
  }
}];
```

---

## 📬 Telegram Notification Message

```
🔔 Job Application Update
Company: {{ $json.company }}
Status: {{ $json.status }}
Date: {{ $now.toFormat('dd MMM yyyy') }}
Note: {{ $json.notes }}
{{ $json.interview_date && $json.interview_date !== '—' ? 'Interview: ' + $json.interview_date : '' }}
```

---

##  Setup Instructions

### 1. Gmail
- Connect your Gmail account in n8n credentials
- Flow A trigger: watch **Sent Mail** label

### 2. Google Sheets
- Create a new Sheet with the columns listed above
- Flow A node: operation = **Append Row**
- Flow B node: operation = **Update Row**, lookup column = your email column

### 3. Telegram Bot
- Create a bot via `@BotFather` on Telegram and copy the token
- Get your chat ID by visiting:
  ```
  https://api.telegram.org/bot<YOUR_TOKEN>/getMe
  ```
  Then send your bot a message and visit:
  ```
  https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
  ```
- Add the token and chat ID to the Telegram node in n8n

### 4. AI Node
- Use **Basic LLM Chain** node
- Set Source for Prompt to **Define below**
- Recommended models: `gpt-4o-mini` or `openai/gpt-oss-120b:free` (paid or free)

---

##  Status Flow

```
Applied → Replied → Interview Scheduled → Offer Received
                  ↘ Rejected
```

---

##  Project Structure

```
n8n-job-tracker/
├── README.md
├── flow_a_send_application.json    # n8n exported workflow
└── flow_b_incoming_reply.json      # n8n exported workflow
```

> To import workflows: open n8n → top right menu → Import from file

---

##  Ideas to Extend This Project

- Add a **Schedule trigger** to send you a weekly summary of all applications
- Connect to **Google Calendar** to auto-create interview events from `interview_date`
- Add a **Notion** node to mirror the Sheet as a Kanban board
- Send a **follow-up reminder** if status stays "Applied" for more than 7 days

---

##  Built With

- [n8n](https://n8n.io) — workflow automation
- [OpenAI API](https://platform.openai.com) or [OpenRouter](https://openrouter.ai/)
- Gmail API via n8n credentials
- Google Sheets API via n8n credentials
- Telegram Bot API

---

##  License

MIT
