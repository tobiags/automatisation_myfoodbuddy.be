# FoodBuddy Installation & Configuration Guide

## Quick Start (30 minutes)

### ✅ Prerequisites Checklist
- [ ] n8n Cloud Pro account created
- [ ] Meta Business Manager account (with WhatsApp Business Account)
- [ ] Google Cloud project with Sheets API enabled
- [ ] Groq API account (for Self Heal)
- [ ] 4 JSON workflow files ready for import

---

## Step 1: Google Sheets Setup (5 min)

### 1.1 Create Spreadsheet
1. Go to **Google Sheets** → Create new spreadsheet
2. Name it: `FoodBuddy - Bot Data`
3. Create 4 tabs:
   - **SESSIONS** (user conversation state)
   - **MENU** (daily menus + quotidien items)
   - **ERRORS** (error logs from Self Heal)
   - **LOG** (optional: transaction log)

### 1.2 Add Headers

**SESSIONS tab:**
```
phone | step | order_json | timestamp
```

**MENU tab:**
```
jour | concept | plats_json | dessert | formule_prix
```

**ERRORS tab:**
```
timestamp | workflow | error_message | classification | fix_applied | root_cause | status
```

**LOG tab (optional):**
```
timestamp | event_type | phone | details
```

### 1.3 Add Sample Data

**MENU tab - Example:**
```
Row 1 (Headers): jour | concept | plats_json | dessert | formule_prix
Row 2: lundi | Burger Spécial | [{"id":1,"nom":"Burger","description":"Beef burger","prix":6.50}] | Mousse Chocolate | 12.50
Row 3: quotidien | - | [{"id":1,"nom":"Jambon","description":"Ham sandwich","prix":4.00},{"id":2,"nom":"Fromage","description":"Cheese sandwich","prix":4.00}] | - | -
```

⚠️ **IMPORTANT:** No tab characters in headers! Use clean spaces/commas.

### 1.4 Get Spreadsheet ID
- Copy the Spreadsheet ID from the URL:
  ```
  https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit
  ```
- Save for later: `1aK1jgTN0GpuPRyvf_J3q5TePdb8guelkkRiYPjiAsd4` (example)

---

## Step 2: Google Cloud Service Account (5 min)

### 2.1 Create Service Account
1. Go to **Google Cloud Console** → Select your project
2. **APIs & Services** → **Credentials**
3. Create **Service Account**:
   - Name: `n8n-foodbuddy`
   - Grant role: `Editor` (for Sheets access)
4. Go to **Keys** → **Create New Key** → **JSON**
5. Download JSON file (save securely)

### 2.2 Share Spreadsheet with Service Account
1. Open JSON file, copy `client_email` (looks like: `n8n-foodbuddy@project.iam.gserviceaccount.com`)
2. Open your Google Sheet → **Share**
3. Paste email → **Editor** access → Send

### 2.3 Verify Access
- In Google Sheets, the service account email should now be listed as a collaborator

---

## Step 3: Meta WhatsApp Setup (10 min)

### 3.1 Create System User & Token
1. Go to **Meta Business Suite** → **Settings** → **Users** → **System Users**
2. Create new system user: `foodbuddy-bot`
3. Generate token (copy and save - you won't see it again!)
4. Grant permissions:
   - `whatsapp_business_messaging`
   - `whatsapp_business_account_management`

### 3.2 Add Phone Number
1. **WhatsApp Setup** → **Phone Numbers**
2. Click **Add phone number**
3. Enter your business WhatsApp number (e.g., +32...)
4. Verify via SMS/call (choose your method)
5. **Once verified:** Copy the **Phone ID** (long number next to phone)
   - Example: `1081594311695034`
   - Save this for workflow configuration

### 3.3 Configure Webhook
1. Still in **Meta Business Suite** → **WhatsApp** → **Configuration**
2. **Webhook callback URL:**
   ```
   https://your-n8n-instance.app.n8n.cloud/webhook/foodbuddy
   ```
3. **Verify token:**
   ```
   foodbuddy_verify_2025
   ```
4. **Subscribe to fields:**
   - Check: `messages`
5. Click **Verify and save**

### 3.4 Subscribe Phone Number to App
This is **critical** — without it, real messages won't trigger webhooks.

Use this curl command (replace values):
```bash
curl -X POST "https://graph.facebook.com/v18.0/YOUR_PHONE_ID/subscribed_apps" \
  -H "Authorization: Bearer YOUR_META_TOKEN" \
  -d "business_account_id=YOUR_BUSINESS_ACCOUNT_ID"
```

Or use Postman:
- **Method:** POST
- **URL:** `https://graph.facebook.com/v18.0/{phone-id}/subscribed_apps`
- **Authorization:** Bearer `{access-token}`
- **Body (form-data):** `business_account_id={your-business-id}`

**Success response:** `{"success": true}`

---

## Step 4: n8n Setup (10 min)

### 4.1 Create Credentials

#### Google Sheets Credential
1. n8n → **Credentials** → **+ Create New**
2. Search: `Google Sheets`
3. **Service Account JSON:** Paste the JSON file content
4. Name: `Google Service Account account`
5. Save

#### Meta WhatsApp Credential
1. **Credentials** → **+ Create New**
2. Search: `HTTP Header Auth`
3. **Authorization:**
   ```
   Authorization: Bearer {your-meta-system-user-token}
   ```
4. Name: `Meta WhatsApp API`
5. Save

#### Groq API Credential (Optional - for Self Heal)
1. **Credentials** → **+ Create New**
2. Create **Custom** HTTP credential:
   ```
   Authorization: Bearer {your-groq-api-key}
   ```
3. Name: `Groq API`
4. Save

### 4.2 Import Main Workflow
1. **Workflows** → **Create new**
2. **Import** → **From file**
3. Select: `FoodBuddy - Main Workflow.json`
4. Review nodes (should have green checkmarks if credentials are linked)
5. **Update these values:**
   - All nodes: Ensure `Google Service Account account` credential is selected
   - `Send to Client` node: Meta WhatsApp API credential
   - `Notify Owner` node: Meta WhatsApp API credential
   - `Main Logic` node: Update `OWNER_PHONE` (replace `32472840463` with your number)
   - Both HTTP nodes: Change Phone ID in URL if needed (from step 3.2)

### 4.3 Configure Phone ID
In both `Send to Client` and `Notify Owner` nodes:
- **URL:** `https://graph.facebook.com/v18.0/{PHONE_ID}/messages`
- Replace `{PHONE_ID}` with the value from step 3.2

### 4.4 Import Other Workflows
Repeat the import process for:
1. `FoodBuddy - Meta Webhook Verification.json` (GET webhook handler)
2. `FoodBuddy - Session Cleanup.json` (hourly cleanup)
3. `FoodBuddy - Self Heal.json` (error recovery - optional but recommended)

### 4.5 Activate All Workflows
For each workflow:
1. Click the **toggle** in top right → **ON** (blue)
2. Verify it says **"Active"**

---

## Step 5: Testing (5 min)

### 5.1 Webhook Verification Test
1. Go to Meta **WhatsApp** → **Configuration**
2. Click **Test** next to your webhook URL
3. Check n8n **Executions** tab
4. You should see one execution from the Meta test
5. Verify status: **Completed successfully**

### 5.2 Manual WhatsApp Test
1. Send a text message to your WhatsApp Business number from your phone
2. Go to n8n **Main Workflow** → **Executions** tab
3. Refresh and look for new execution (should appear within 2 seconds)
4. Click the execution to see the flow
5. Verify: `Parse Payload` → `Is Text Message` → `Read SESSIONS` (should continue through all nodes)
6. Check your WhatsApp: you should receive a bot response within 3-5 seconds

**If no execution appears:**
- Check Meta webhook status (Configuration page)
- Verify phone number is subscribed to app (step 3.4)
- Verify webhook URL is correct
- Check n8n webhook path: should be `foodbuddy`

### 5.3 Order Flow Test
1. Send message: `OUI` (French for "yes")
2. Bot should respond with the menu
3. Send menu number: `1`
4. Bot should ask about formule
5. Send: `OUI`
6. Bot should show drinks list
7. Send drink number: `1`
8. Bot should ask for name
9. Send your name: `Tobi`
10. Bot should confirm order and send you the recap
11. Check Google Sheets **SESSIONS** tab — your phone number should have a row with `step: confirmed`

---

## Step 6: Customization

### 6.1 Edit Menu (Most Common)
1. Google Sheets → **MENU** tab
2. Edit rows for each day (lundi, mardi, etc.)
3. Format for `plats_json`:
   ```json
   [
     {"id":1,"nom":"Chicken Burger","description":"Grilled chicken","prix":6.50},
     {"id":2,"nom":"Veggie Bowl","description":"Fresh vegetables","prix":5.50}
   ]
   ```
4. Update `formule_prix` (e.g., `12.50`)
5. Update `dessert` (e.g., `Mousse Chocolate`)
6. **Do NOT edit** the `quotidien` row unless you're adding/removing everyday items

### 6.2 Change Business Hours
1. n8n → **Main Workflow** → **Edit**
2. Open **Main Logic** node
3. Find these lines:
   ```javascript
   const hour = brusselsNow.getHours();
   const dayIndex = brusselsNow.getDay();
   const isOpen = dayIndex >= 1 && dayIndex <= 5 && hour >= 11 && hour < 14;
   ```
4. Change `11` (start hour) or `14` (end hour) as needed
5. **Test:** Send message outside business hours → should see "ouvert du lundi au vendredi..." message

### 6.3 Change Owner Phone
1. **Main Logic** node
2. Find: `const OWNER_PHONE = '32472840463';`
3. Replace `32472840463` with your phone (without + sign)
4. Save

### 6.4 Add New Conversation State
1. **Main Logic** node
2. Find the `// ---- ROUTER ----` section
3. Add new `else if` block:
   ```javascript
   else if (step === 'your_new_state') {
     // Your logic here
     responseMessage = "Your prompt";
     nextStep = 'next_state_name';
   }
   ```
4. The state will be saved in SESSIONS and triggered next time user messages

---

## Troubleshooting

### ❌ "No executions found" in n8n
**Cause:** Webhook not triggered by Meta
**Fix:**
1. Check Meta Configuration page: does it show your webhook URL?
2. Verify phone subscription: `POST /{phone-id}/subscribed_apps`
3. Try Meta "Send Message" button to test webhook (it should trigger n8n)
4. Check n8n webhook URL is correct: `https://myfoodbuddy.app.n8n.cloud/webhook/foodbuddy`

### ❌ "Sheets Timeout" errors
**Cause:** Google Sheets read/write taking >30s
**Fix:**
- Reduce sheet size (archive old SESSIONS rows)
- Check Google Sheets API quotas (Google Cloud Console)
- Self Heal workflow will auto-retry with exponential backoff

### ❌ "Meta Rate Limit" (429 error)
**Cause:** Sending too many messages too fast
**Fix:**
- Space out test messages (wait 10s between messages)
- Self Heal workflow auto-waits 30s then retries
- Production: should not happen unless 100+ concurrent users

### ❌ "Invalid Phone ID" in Send to Client
**Cause:** Phone ID in URL doesn't match your business account
**Fix:**
1. Go back to Meta → WhatsApp → Phone Numbers
2. Copy the correct Phone ID
3. Update both `Send to Client` and `Notify Owner` URLs in n8n

### ❌ Bot doesn't respond but execution runs
**Cause:** `Send to Client` node failing silently
**Fix:**
1. Open **Main Workflow** → Executions
2. Click the failed execution
3. Click **Send to Client** node to see error
4. Common issues:
   - Wrong phone number format (should include country code, no +)
   - `jsonBody` expression returning null
   - Meta API token expired or invalid

---

## Production Checklist

Before going live:
- [ ] Menu data is complete and correct
- [ ] Owner phone number is set
- [ ] Business hours are accurate (timezone)
- [ ] All 4 workflows are active (blue toggle)
- [ ] Webhook verified in Meta (shows ✅)
- [ ] Phone number subscribed to app
- [ ] Test message flow works end-to-end
- [ ] SESSIONS sheet formatted correctly
- [ ] Google Sheets shared with service account
- [ ] Self Heal workflow active (if using Groq)
- [ ] Error notifications working (owner receives test error message)
- [ ] Backup plan: manual monitoring of ERRORS sheet

---

## Support & Debugging

**Enable Detailed Logging:**
1. n8n → **Settings** → **Logging**
2. Set **Log Level** to `DEBUG`
3. Run workflow and check logs (Executions tab)

**Export Workflow for Support:**
1. Workflow → **Menu** (3 dots) → **Download**
2. Share the JSON file with support team (no credentials will be exported)

---

**Last Updated:** 2026-04-05 | **Version:** 1.0
