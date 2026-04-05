# FoodBuddy System Architecture

## High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    External Systems                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Customer WhatsApp  ←→  Meta Cloud API v18.0  ←→  n8n Webhooks  │
│                                                                   │
│  Google Sheets (Data) ←→  n8n Workflows ←→  Groq API (AI)       │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Complete System Diagram

```
CUSTOMER SIDE                   n8n CLOUD                    DATA & AI
═════════════════              ═══════════════              ═══════════

  WhatsApp                   ┌─────────────┐
  Message ─────────→ Meta ──→ │ Webhook     │
  (inbound)           API     │ POST        │
                              │ "foodbuddy" │
                              └──────┬──────┘
                                     │
                              ┌──────▼──────────┐
                              │ Parse Payload   │
                              │ (extract phone, │
                              │  messageText)   │
                              └──────┬──────────┘
                                     │
                              ┌──────▼────────┐
                              │ Is Text       │
                              │ Message?      │
                              └──┬────────┬───┘
                       FALSE ──→ │        │ ← TRUE
                                 │        │
                            (skip)        │
                                 │   ┌────▼─────────┐
                                 │   │ Read         │    ↓ Read
                                 │   │ SESSIONS     │    Google
                                 │   │ Sheet        │    Sheets
                                 │   └────┬─────────┘
                                 │        │
                                 │   ┌────▼──────────────────┐
                                 │   │ Handle Empty Sessions  │
                                 │   │ (if sheet empty, pass  │
                                 │   │  dummy item to avoid   │
                                 │   │  flow stop)            │
                                 │   └────┬──────────────────┘
                                 │        │
                                 │   ┌────▼──────┐
                                 │   │ Read MENU │     ↓ Read
                                 │   │ Sheet     │     Google
                                 │   └────┬──────┘     Sheets
                                 │        │
                                 │   ┌────▼─────────────────┐
                                 │   │ Main Logic (Code)     │
                                 │   │ ✨ State Machine      │
                                 │   │ - welcome             │
                                 │   │ - menu_shown          │
                                 │   │ - item_chosen         │
                                 │   │ - formule_yes/no      │
                                 │   │ - boisson_chosen      │
                                 │   │ - name_asked          │
                                 │   │ - confirmed           │
                                 │   │                       │
                                 │   │ Output:               │
                                 │   │ - responseMessage     │
                                 │   │ - nextStep            │
                                 │   │ - order_json          │
                                 │   │ - whatsappPayload     │
                                 │   │ - ownerPayload        │
                                 │   └────┬────────────────┘
                                 │        │
                              ┌──────────▼───────────────┐
                              │ Should Update Session?   │
                              │ (if action ≠ 'none')     │
                              └──┬─────────┬─────────┬───┘
                        FALSE ──→ │         │         │ ← TRUE
                                  │         │    ┌────▼───────────┐
                                  │         │    │ Update SESSIONS │  ↓ Write
                                  │         │    │ Sheet           │  Google
                                  │         │    └────┬────────────┘  Sheets
                                  │         │         │
                      ┌───────────┴────┐    │    ┌────▼──────────┐
                      │ Send to Client │←───┼────┤              │
                      │ (HTTP POST)    │    │    └──────────────┘
                      │ ↓              │    │
                      │ Meta API       │    │
                      │ /messages      │    │
                      └───────┬────────┘    │
                              │            │
                     ┌────────▼─────────────┴─┐
                     │ Should Notify Owner?    │
                     │ (if order confirmed)    │
                     └──┬──────────┬───────────┘
              FALSE ──→ │          │ ← TRUE
                        │     ┌────▼────────────┐
                        │     │ Notify Owner    │
                        │     │ (HTTP POST)     │
                        │     │ ↓               │
                        │     │ Meta API        │
                        │     │ /messages       │
                        │     └────┬────────────┘
                        │          │
                   ┌────▼──────────▼──┐
                   │ WhatsApp Response │  Response sent to customer
                   │ Sent ✓            │  + Owner notified ✓
                   └───────────────────┘
```

---

## Workflow Interdependencies

```
┌─────────────────────────────────────────────┐
│  Main Workflow (Primary Bot)                 │
│  ├─ Trigger: Webhook (real WhatsApp msgs)   │
│  ├─ Reads: SESSIONS, MENU sheets            │
│  ├─ Writes: SESSIONS sheet                  │
│  ├─ Calls: Meta API (send/receive)          │
│  └─ Error Handler: → Self Heal (on fail)    │
└─────────────────────────────────────────────┘
                    ↓ (errors)
┌─────────────────────────────────────────────┐
│  Self Heal Workflow (Error Recovery)         │
│  ├─ Trigger: Main Workflow error            │
│  ├─ Logic:                                  │
│  │  ├─ Classify error (sheets/meta/corrupt) │
│  │  ├─ Run specialized fix node             │
│  │  ├─ Call Groq API for diagnosis         │
│  │  ├─ Log error to ERRORS sheet            │
│  │  └─ Notify owner of error + fix          │
│  └─ Reads: SESSIONS, ERRORS sheets          │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  Meta Webhook Verification (Setup)           │
│  ├─ Trigger: GET request from Meta          │
│  ├─ Logic: Verify token + echo challenge    │
│  └─ Purpose: Prove webhook URL ownership    │
└─────────────────────────────────────────────┘
        (runs once during setup,
         then auto-renews periodically)

┌─────────────────────────────────────────────┐
│  Session Cleanup (Maintenance)               │
│  ├─ Trigger: Every hour (cron)              │
│  ├─ Logic: Delete sessions > 24h old        │
│  ├─ Reads: SESSIONS sheet                   │
│  ├─ Writes: SESSIONS sheet                  │
│  └─ Logs: DELETE count to LOG sheet         │
└─────────────────────────────────────────────┘
```

---

## State Machine (Main Logic)

```
┌─────────────────┐
│  START/RESTART  │
│  (step = null)  │
└────────┬────────┘
         │
    ┌────▼──────────────────────────┐
    │ Welcome State                  │
    │ Response: "Bienvenue chez      │
    │ Food Buddy! Menu du jour = XYZ"│
    │ Next Step: 'start'             │
    └────┬─────────────────────────────┘
         │ (user replies: YES/OUI?)
    ┌────▼──────────────────┐
    │ Menu Shown State       │
    │ Response: Full menu    │
    │ with all plats         │
    │ Next Step: menu_shown  │
    └────┬──────────────────┘
         │ (user selects: 1, 2, 3...)
    ┌────▼─────────────────────────┐
    │ Item Chosen State             │
    │ Response: "Confirm item?      │
    │ Want formule?" (YES/NO)       │
    │ Next Step: item_chosen        │
    └────┬────────┬────────────────┘
         │ (YES)  │ (NO)
    ┌────▼───┐  ┌─▼──────────────────┐
    │ Formule │  │ No Formule State   │
    │ YES     │  │ → Ask for drink    │
    │ State   │  │ next               │
    │ → Ask   │  └────┬───────────────┘
    │ for     │       │
    │ drink   │  ┌────▼────────────────┐
    │         │  │ Formule NO Boisson  │
    │ Next:   │  │ State               │
    │ formule │  │ Show drinks list    │
    │ _yes_   │  │ Next: formule_no_   │
    │ boisson │  │ boisson             │
    └────┬────┘  └────┬────────────────┘
         │            │
         │ (both paths converge)
         │
    ┌────▼──────────────────────────┐
    │ Boisson Chosen State           │
    │ (for formule YES)              │
    │ if today = Wednesday:          │
    │   → Popettes (dessert) state   │
    │ else:                          │
    │   → Ask name state             │
    │ Next: formule_yes_dessert OR   │
    │        name_asked              │
    └────────────────────────────────┘
         │
    ┌────▼──────────────────────┐
    │ Formule NO Boisson State  │
    │ (for formule NO)          │
    │ Ask for name directly     │
    │ Next: name_asked          │
    └────┬─────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │ Name Asked State               │
    │ (converges here from both      │
    │  formule paths)                │
    │ Response: "Quel est votre      │
    │ prénom?"                       │
    │ Next: confirmed                │
    └────┬───────────────────────────┘
         │ (user enters: "Tobi", "Jean"...)
    ┌────▼──────────────────────────┐
    │ ✅ CONFIRMED STATE             │
    │                                │
    │ Response: Order recap          │
    │ + total price                  │
    │ Action: Save to DB             │
    │ Action: Notify owner           │
    │ Action: Set for next cycle     │
    │ Next: confirmed (ready to      │
    │ restart conversation)          │
    └────────────────────────────────┘
         │
         └─────→ Loop back to START
```

---

## Data Models

### Session Object
```javascript
{
  phone: "3261234567",           // User phone (Meta format)
  step: "name_asked",            // Current conversation state
  order_json: {                  // User's order (stringified)
    plat: "Burger",
    prix_plat: 6.50,
    formule: true,
    boisson: "Coca",
    prix_boisson: 2.50,
    dessert: "Mousse",
    total: 12.50,
    confirmed_at: "2026-04-05T13:22:30Z"
  },
  timestamp: "2026-04-05T13:22:30Z"
}
```

### Menu Object
```javascript
{
  jour: "lundi",
  concept: "Burger Spécial",
  plats_json: [                  // Daily dishes (stringified JSON)
    {
      id: 1,
      nom: "Classic Burger",
      description: "Beef burger with lettuce",
      prix: 6.50
    }
  ],
  dessert: "Mousse Chocolate",
  formule_prix: 12.50,
  timestamp: "2026-04-05T00:00:00Z"
}
```

### WhatsApp Message Object (from Meta)
```javascript
{
  entry: [
    {
      changes: [
        {
          value: {
            messaging_product: "whatsapp",
            messages: [
              {
                from: "3261234567",     // Sender phone
                type: "text",
                text: {
                  body: "OUI"           // Message text
                },
                timestamp: "1712329350"
              }
            ]
          }
        }
      ]
    }
  ]
}
```

---

## API Contracts

### Meta WhatsApp Send Message
```
POST /v18.0/{PHONE_ID}/messages
Authorization: Bearer {TOKEN}
Content-Type: application/json

Body:
{
  "messaging_product": "whatsapp",
  "to": "3261234567",
  "type": "text",
  "text": {
    "body": "Your message here"
  }
}

Response:
{
  "messages": [
    {
      "id": "wamid.xxxxx",
      "message_status": "accepted"
    }
  ]
}
```

### Google Sheets Read
```
GET /v4/spreadsheets/{SPREADSHEET_ID}/values/{SHEET_NAME}
Authorization: Bearer {TOKEN}

Response:
{
  "values": [
    ["phone", "step", "order_json", "timestamp"],  // Headers
    ["3261234567", "confirmed", "{...}", "2026-04-05T13:22:30Z"],
    ...
  ]
}
```

### Google Sheets Append
```
POST /v4/spreadsheets/{SPREADSHEET_ID}/values/{SHEET_NAME}:append
Authorization: Bearer {TOKEN}
Content-Type: application/json

Body:
{
  "values": [
    ["3261234567", "name_asked", "{...}", "2026-04-05T13:22:30Z"]
  ]
}
```

### Groq API (for Self Heal)
```
POST https://api.groq.com/openai/v1/chat/completions
Authorization: Bearer {GROQ_API_KEY}
Content-Type: application/json

Body:
{
  "model": "llama-3.3-70b-versatile",
  "messages": [
    {
      "role": "user",
      "content": "Error in Main Workflow: Timeout reading SESSIONS sheet after 30s. Fix it."
    }
  ],
  "max_tokens": 500
}

Response:
{
  "choices": [
    {
      "message": {
        "content": "Root cause: Google Sheets API rate limit hit (100 requests/minute). Remediation: Add exponential backoff retry logic (1s, 2s, 4s). Consider caching SESSIONS locally."
      }
    }
  ]
}
```

---

## Error Handling Flow

```
┌──────────────────┐
│ Main Workflow    │
│ Encounters Error │
└────────┬─────────┘
         │
         │ (Error Trigger catches it)
         ↓
┌─────────────────────────┐
│ Classify Error          │
├─────────────────────────┤
│ ├─ Sheets Timeout?      │
│ ├─ Meta Rate Limit?     │
│ ├─ Session Corrupt?     │
│ └─ Other/Unknown?       │
└──┬────────┬────────┬────┘
   │        │        │
   │        │        │ (Unknown → AI Diagnosis)
   ├─→┌─────▼────────┴──────┐
   │  │ Fix Sheets Timeout   │
   │  │ Retry with backoff   │
   │  │ (1s, 2s, 4s)        │
   │  └────┬─────────────────┘
   │       │
   └──────────┐
              │
   ├─→┌──────▼─────────────────┐
   │  │ Fix Meta Rate Limit     │
   │  │ Wait 30s, then retry    │
   │  └────┬────────────────────┘
   │       │
   └───────────┐
               │
   ├─→┌────────▼──────────────────────┐
      │ Reset Corrupt Sessions         │
      │ Delete bad rows from SESSIONS  │
      └────┬──────────────────────────┘
           │
   └───────────┐
               │
   ├─→┌────────▼─────────────────────────────┐
      │ AI Diagnosis (Groq)                  │
      │ Send error + context to LLM          │
      │ Parse: root cause + fix steps        │
      └────┬──────────────────────────────────┘
           │
   └───────────────────┐
                       ↓
           ┌─────────────────────────┐
           │ Log to ERRORS Sheet     │
           │ timestamp, workflow,    │
           │ error_msg, class,       │
           │ fix_applied, root_cause,│
           │ status                  │
           └────┬────────────────────┘
                │
           ┌────▼─────────────────┐
           │ Notify Owner via      │
           │ WhatsApp with         │
           │ diagnosis + fix       │
           └──────────────────────┘
```

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────┐
│  n8n Cloud Pro                                       │
│  ├─ Region: EU (Frankfurt)                          │
│  ├─ 4 Active Workflows:                             │
│  │  ├─ Main Workflow (webhook-triggered)           │
│  │  ├─ Self Heal (error-triggered)                 │
│  │  ├─ Session Cleanup (cron: hourly)              │
│  │  └─ Meta Verification (webhook GET)             │
│  └─ Credentials (encrypted):                        │
│     ├─ Google Sheets Service Account               │
│     ├─ Meta WhatsApp Bearer Token                  │
│     └─ Groq API Key (optional)                     │
└─────────────────────────────────────────────────────┘
         ↓                    ↓                    ↓
    ┌────────────┐   ┌──────────────┐   ┌──────────────┐
    │ Google     │   │ Meta         │   │ Groq         │
    │ Sheets API │   │ WhatsApp     │   │ API          │
    │ (Data)     │   │ Cloud API    │   │ (AI/Diag)    │
    │ -SESSIONS  │   │ (Messaging)  │   │ (Optional)   │
    │ -MENU      │   │              │   │              │
    │ -ERRORS    │   │              │   │              │
    │ -LOG       │   │              │   │              │
    └────────────┘   └──────────────┘   └──────────────┘
         ↑                    ↑
         │                    │
    [Data Storage]      [Message Routing]
         │                    │
         ↓                    ↓
    ┌────────────────────────────────────┐
    │ Business Logic (n8n Code Nodes)     │
    │ ├─ State Machine (Main Logic)       │
    │ ├─ Error Classification (Self Heal) │
    │ └─ Session Cleanup Logic            │
    └────────────────────────────────────┘
         ↑                    ↑
         │                    │
         └────────┬───────────┘
                  │
         ┌────────▼────────┐
         │ Orchestration   │
         │ (n8n Engine)    │
         └─────────────────┘
```

---

## Monitoring & Observability

```
┌──────────────────────────────────────┐
│ Monitoring Points                     │
├──────────────────────────────────────┤
│ 1. n8n Executions Tab                │
│    ├─ Per-workflow execution logs     │
│    ├─ Success/error status            │
│    └─ Node-level debugging            │
│                                       │
│ 2. Google Sheets ERRORS Tab           │
│    ├─ Error classification            │
│    ├─ Fix applied status              │
│    └─ Root cause (from AI)            │
│                                       │
│ 3. Google Sheets LOG Tab (optional)   │
│    ├─ All state transitions           │
│    ├─ All user inputs                 │
│    └─ All confirmations               │
│                                       │
│ 4. Meta Developer Console             │
│    ├─ Webhook delivery status         │
│    ├─ Message delivery rate           │
│    └─ Phone number health             │
│                                       │
│ 5. Groq API Logs (if used)            │
│    ├─ API calls                       │
│    ├─ Diagnosis accuracy              │
│    └─ Latency metrics                 │
└──────────────────────────────────────┘
```

---

**Generated:** 2026-04-05
**For:** FoodBuddy WhatsApp Bot Automation Portfolio
**Status:** Production-Ready Architecture
