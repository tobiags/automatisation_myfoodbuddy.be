# FoodBuddy WhatsApp Ordering Bot Automation

## 🎯 Executive Summary

Complete **WhatsApp ordering bot automation** for a Belgian food truck business using **n8n Cloud Pro + Meta WhatsApp Cloud API + Google Sheets**. The system handles order conversations, session management, and includes an AI-powered **Self Healing** workflow that automatically diagnoses and fixes errors.

**Status:** Production-ready | **Technology Stack:** n8n, Meta WhatsApp API v18.0, Google Sheets API, Groq LLM

---

## 🏗️ Architecture Overview

### System Architecture (Scaffolding)

```
WhatsApp Message
       ↓
   [Webhook POST] ← Meta sends JSON payload
       ↓
   [Parse Payload] → Extract phone, messageText, messageType
       ↓
   [Is Text Message] → IF isMessage=true AND messageType=text
       ↓
   [Read SESSIONS] → Fetch user conversation state from Google Sheets
       ↓
   [Handle Empty Sessions] → Pass empty item if sheet is empty (prevents flow stop)
       ↓
   [Read MENU] → Fetch today's menu & quotidien (daily) items from Google Sheets
       ↓
   [Main Logic] → State machine: welcome → menu → selection → drinks → confirm
       ↓
   [Should Update Session?] → If action needed (not 'none'), update sheet
       ↓
   ├─→ [Update Session] → Write/append phone + step + order JSON
       ↓
   [Send to Client] → POST to Meta API: send WhatsApp message response
       ↓
   [Should Notify Owner?] → If order confirmed, notify owner
       ↓
   [Notify Owner] → POST to Meta API: send admin notification
```

### Four Core Workflows

| Workflow | Purpose | Trigger | Key Action |
|----------|---------|---------|-----------|
| **Main Workflow** | WhatsApp ordering bot | Webhook (real messages) | Conversation state machine + Google Sheets sync |
| **Meta Webhook Verification** | Validates webhook callback | GET request from Meta | Returns token + challenge to prove URL ownership |
| **Session Cleanup** | Removes expired sessions | Hourly cron | Deletes sessions older than 24h from SESSIONS sheet |
| **Self Heal** | Error diagnosis & recovery | Workflow errors (trigger) | Groq API analyzes error → formats → notifies owner |

---

## ✨ Key Features

### 1. **Stateful Conversation Management**
- Tracks user conversation state (step) in Google Sheets SESSIONS tab
- Supports multi-turn dialogue: welcome → menu → selection → drinks → name → confirmation
- Handles both "formule complète" (full meal) and "plat seul" (plate only) orders
- Special case: Wednesday Popettes (dessert choice workflow)

### 2. **Dynamic Menu System**
- **Menu du jour** (daily menu) in MENU sheet: plats, concept, desserts, formule price
- **Quotidien** (everyday sandwiches) in MENU sheet: always available
- Auto-numbers quotidien items sequentially after daily plats
- Business hours enforcement: Mon–Fri 11h–14h (Brussels time)

### 3. **Order Confirmation & Tracking**
- Order JSON stored in SESSIONS: plat, boisson, dessert, prix_plat, prix_boisson, total, confirmed_at
- Owner notifications with: customer name, phone, items, price, timestamp
- Session state transitions: "start" → "menu_shown" → "item_chosen" → "boisson" → "name_asked" → "confirmed"

### 4. **Self Healing (YOUR SPECIALTY) 🏥**

The **Self Heal workflow** is the innovation that sets this apart:

**When an error occurs in Main Workflow:**
- Error Trigger captures: error message, workflow ID, timestamp
- **Classify Error** routes to: Sheets Timeout | Meta Rate Limit | Session Corruption | Other
- **Fix nodes** handle each class:
  - **Fix Sheets Timeout** → retries Google Sheets read with exponential backoff
  - **Fix Meta Rate Limit** → waits 30s then retries HTTP POST
  - **Reset Corrupt Sessions** → clears malformed session rows
- **AI Diagnosis** (Groq API) analyzes unclassified errors:
  - Sends error + context to Groq llama-3.3-70b-versatile
  - Parses response: root cause, remediation steps
  - Formats: "Error in [node]: [cause]. Fix: [steps]"
- **Log to ERRORS Sheet** → append error record for audit trail
- **Notify Owner** → sends WhatsApp message with diagnosis to admin

**Why this matters for your portfolio:**
- Demonstrates advanced error handling beyond try/catch
- Shows AI integration (Groq for natural language diagnostics)
- Proves production-readiness (systems that fix themselves > systems that fail)
- Reduces manual debugging (owner gets diagnosis instantly)

---

## 📸 Workflow Diagrams

### Main Workflow (The Ordering Bot)
![Main Workflow](./screenshots/main_workflow.png)

**Flow:**
1. Webhook receives WhatsApp message → Parse JSON
2. Verify it's a text message (not media/buttons)
3. Read user's session history from SESSIONS sheet
4. Read today's menu from MENU sheet
5. Execute Main Logic state machine
6. Update SESSIONS with new state + order JSON
7. Send response via Meta WhatsApp API
8. If order confirmed, notify owner

**Critical Node: Main Logic (Code)**
- ~350 lines of JavaScript
- Implements 7-state conversation flow
- Builds WhatsApp payload + owner notification message as JSON strings
- Handles edge cases: closed hours, new users, invalid menu choices

---

### Self Heal Workflow (Error Recovery)
![Self Heal Workflow](./screenshots/self_heal_workflow.png)

**Flow:**
1. **Error Trigger** → catches Main Workflow errors
2. **Classify Error** → routes to specialized fix nodes
3. **Fix Nodes** (3 branches):
   - Fix Sheets Timeout (retry with backoff)
   - Fix Meta Rate Limit (wait 30s, retry)
   - Shared branch: Read Sessions → Reset Corrupt Sessions
4. **Route Error** → classify for AI or skip
5. **AI Diagnosis** (Groq API):
   - POST to Groq: error message + context
   - Parse: root cause + remediation
6. **Prepare Log** → format for ERRORS sheet
7. **Log to ERRORS Sheet** → append error record
8. **Format Owner Message** → human-readable diagnosis
9. **Notify Owner** → send diagnosis via WhatsApp

**Why it's powerful:**
- No manual error review needed
- Owner gets root cause instantly (AI-powered)
- Unclassified errors → AI determines fix strategy
- Complete audit trail in ERRORS sheet

---

### Session Cleanup Workflow (Maintenance)
![Session Cleanup](./screenshots/session_cleanup_workflow.png)

**Flow:**
1. Hourly trigger (cron)
2. Read all SESSIONS
3. Filter: timestamp > 24h old
4. Delete expired sessions
5. Log result to ERRORS sheet

**Purpose:** Prevents sheet from growing unbounded; cleans up zombie sessions.

---

### Meta Webhook Verification (Setup)
![Meta Webhook Verification](./screenshots/meta_webhook_verification.png)

**Flow:**
1. Meta sends GET request to webhook URL with query params:
   - `hub.mode=subscribe`
   - `hub.verify_token` (must match: `foodbuddy_verify_2025`)
   - `hub.challenge` (random token to echo back)
2. Webhook GET handler checks token
3. If valid → return challenge (HTTP 200)
4. If invalid → return 403 Forbidden
5. Meta confirms webhook is reachable

**Status:** Verified ✅ (shown in Meta Console as "Abonné(e)")

---

## 🛠️ Tech Stack

| Component | Technology | Role |
|-----------|-----------|------|
| **Orchestration** | n8n Cloud Pro | Workflow engine, webhooks, scheduling |
| **Chat API** | Meta WhatsApp Cloud API v18.0 | Sending/receiving WhatsApp messages |
| **Data Storage** | Google Sheets (+ Service Account) | SESSIONS, MENU, ERRORS, LOG tables |
| **AI/Diagnostics** | Groq API (llama-3.3-70b-versatile) | Error analysis, natural language understanding |
| **Authentication** | HTTP Header Auth (Bearer tokens) | Secure API calls to Meta |
| **State Management** | Google Sheets JSON columns | Order state stored as stringified JSON |
| **Business Logic** | n8n Code nodes (JavaScript) | Conversation state machine, payload builders |

---

## 📋 Data Schema

### SESSIONS Sheet
```
phone | step | order_json | timestamp
------|------|-----------|----------
+32... | confirmed | {"plat":"Jambon","prix_plat":4.00,...} | 2026-04-05T13:22:30Z
```

### MENU Sheet
```
jour | concept | plats_json | dessert | formule_prix
-----|---------|-----------|---------|---------------
lundi | Plat 1 | [{"id":1,"nom":"Chicken",...}] | Mousse | 12.50
quotidien | - | [{"id":1,"nom":"Jambon",...}] | - | -
```

### ERRORS Sheet
```
timestamp | workflow | error_message | classification | fix_applied | root_cause | status
----------|----------|---------------|-----------------|------------|-----------|-------
2026-04-05T13:22:30Z | Main | Sheets timeout | Sheets Timeout | retry | Rate limit | fixed
```

---

## 🚀 Setup Instructions

### Prerequisites
1. **n8n Cloud Pro** account (myfoodbuddy.app.n8n.cloud)
2. **Meta Business Account** with WhatsApp Business Account (WABA)
3. **Google Cloud Project** with Sheets API enabled + Service Account JSON
4. **Groq API** account for AI diagnostics

### 1. Configure Google Sheets
- Create spreadsheet with tabs: SESSIONS, MENU, ERRORS, LOG
- Add headers (no tab characters!)
- Create Service Account in Google Cloud → download JSON key
- Share spreadsheet with Service Account email
- Note the Spreadsheet ID

### 2. Set Up Meta WhatsApp
- Go to Meta developers → WhatsApp → Phone Numbers
- Add/verify your business phone number → get Phone ID
- Create system user with token
- Configure webhook in Meta console:
  - URL: `https://myfoodbuddy.app.n8n.cloud/webhook/foodbuddy`
  - Verify token: `foodbuddy_verify_2025`
  - Subscribe to: `messages` field
- Subscribe phone number to app (POST to `/{phone-id}/subscribed_apps`)

### 3. Import Workflows into n8n
1. n8n → New Workflow
2. Import JSON: `FoodBuddy - Main Workflow.json`
3. Update credentials:
   - Google Sheets: paste Service Account JSON, set Spreadsheet ID
   - Meta WhatsApp API: paste access token
   - (Optional) Groq API: paste API key for Self Heal
4. Repeat for: Session Cleanup, Self Heal, Meta Webhook Verification
5. Activate all workflows
6. Test Meta webhook: POST test message from your phone

### 4. Customize
- Update OWNER_PHONE in Main Logic (e.g., `32472840463`)
- Add your daily menus to MENU sheet with proper JSON
- Adjust business hours in Main Logic (`hour >= 11 && hour < 14`)
- Set timezone in Brussels format

---

## 🧪 Testing

### Local Test (Meta API Setup)
1. Use Meta's "Send Message" button in API Setup → triggers webhook test
2. Check n8n Executions: should see execution with `isMessage: true`
3. Verify response sent: check WhatsApp for bot message

### Real Message Test
1. Send WhatsApp message from your verified test number
2. Monitor n8n Executions tab
3. Confirm webhook triggered → Main Logic executed → response received

### Error Recovery Test
1. Intentionally break a Google Sheets connection → workflow fails
2. Self Heal triggers → diagnoses issue → logs to ERRORS sheet
3. Owner receives WhatsApp with diagnosis

---

## 🎨 Customization Examples

### Add New Conversation State
In Main Logic code node, add new `else if (step === 'your_state')` block:
```javascript
else if (step === 'location_asked') {
  // Handle location response
  responseMessage = "Quelle est votre lieu de livraison?";
  nextStep = 'location_confirmed';
}
```

### Change Menu Format
Update MENU sheet to include:
- `dietary_notes` (allergens, vegan, etc.)
- `image_url` (for rich messages)
Then modify Main Logic `formatMenu()` to display.

### Add Payment Integration
After order confirmation, add node:
- Stripe/PayPal HTTP POST
- Store payment_id in order_json
- Only mark as "confirmed" if payment succeeds

---

## 📊 Metrics & Monitoring

**Track in ERRORS sheet:**
- Error count by type (Sheets, Meta, Corruption)
- Time-to-fix (Self Heal latency)
- Rate of re-occurrences

**Track in SESSIONS sheet:**
- Daily active users (unique phones)
- Conversion rate (started → confirmed)
- Average time-to-order

**Track in LOG sheet** (optional):
- All state transitions
- All menu choices
- All dropped conversations

---

## 🔐 Security

- **Google Sheets:** Service Account (not personal credentials)
- **Meta API:** System user token (restricted scopes, not app token)
- **Groq API:** Stored in n8n credentials (encrypted at rest)
- **Webhook verification token:** Checked on every GET request from Meta
- **Order JSON:** No PII in Sheets (phone is key, not stored as clear text in order)

---

## ⚠️ Known Limitations & Future Work

**Current:**
- No payment integration (cash on delivery only)
- No multi-language support
- No broadcast messaging (only 1-to-1)
- Self Heal requires manual Groq API setup

**Roadmap:**
- Add Stripe payment flow
- Support Français / English language toggle
- Implement broadcast campaigns (special offers)
- Dashboard: order analytics + real-time monitoring
- Webhook retry logic (handle Meta timeouts)
- Session backup to Google Drive (snapshot)

---

## 📬 Contact & Questions

**Developer:** Tobias AGOSSOU
**Portfolio:** https://github.com/tobiags
**Business:** https://myfoodbuddy.be/

For questions about this automation:
- n8n architecture: see workflow diagrams above
- Google Sheets schema: see Data Schema section
- Meta API integration: see Tech Stack
- Error handling: see Self Heal workflow

---

**Last Updated:** 2026-04-05
**Status:** Production | **Environment:** n8n Cloud Pro
**License:** [Choose: MIT / Proprietary / etc.]
