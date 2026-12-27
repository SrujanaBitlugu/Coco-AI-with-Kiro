# Key and Login Setup Guide

COCO AI runs at http://localhost:5000. Some apps need a private key that only
you can create from your own account. This guide shows how to get each key,
where to paste it, and how to connect the app after a restart.

Rules:
- Paste keys only into the `.env` file in the project root. Never commit `.env`.
- After you change `.env`, the server must be restarted.
- Do not share keys or passcodes in chat or in project files.
- Until a key is present, the Integrations page shows "Needs server key" and a
  disabled "Not available yet" button. This is not an error.

---

## 1. Gmail (sign in with your Google account)

What you need: `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`.

1. Open https://console.cloud.google.com/ and sign in with your Google account.
2. Create a project (or pick one).
3. Go to **APIs & Services → Library**, search **Gmail API**, and press **Enable**.
4. Go to **APIs & Services → OAuth consent screen**. Choose **External**, fill
   the app name and your email, and add your own Google account under **Test
   users**.
5. Go to **APIs & Services → Credentials → Create credentials → OAuth client ID**.
6. Application type: **Web application**.
7. Under **Authorized redirect URIs**, add exactly:
   `http://localhost:5000/api/integrations/gmail/callback`
8. Copy the **Client ID** and **Client secret**.
9. Open `.env` in the project root and set:
   ```
   GOOGLE_CLIENT_ID=your-client-id
   GOOGLE_CLIENT_SECRET=your-client-secret
   ```
10. Restart the server (see section 6).
11. Open **Integrations → Gmail → Connect Gmail**. You will be sent to Google.
    Sign in with your account and press **Allow**.
12. Back in COCO AI, the card shows your connected Google address. You can
    remove access at any time; this also revokes the token at Google.

Kiro can list or read selected messages and send email only after you press
Confirm.

---

## 2. Meeting bot (Attendee)

What you need: `ATTENDEE_API_KEY`.

1. Sign up at https://app.attendee.dev.
2. Copy your API key from the dashboard.
3. In `.env`:
   ```
   ATTENDEE_API_KEY=your-attendee-key
   ```
4. Restart the server.
5. Open **Integrations → COCO Meeting Bot**, allow the plugin.
6. Open a scheduled meeting that has a Zoom, Google Meet or Teams link and
   consent checked, then invite Kiro.

Kiro joins only meetings you schedule and never bypasses a waiting room or
host approval.

---

## 3. AI chat and reports

Pick one option.

**Option A — BytePlus ModelArk**
1. Sign up for BytePlus ModelArk and create an API key.
2. In `.env`:
   ```
   ARK_API_KEY=your-key
   ```
   Set `AI_BASE_URL` and `AI_MODEL` if your ModelArk console gives different values.

**Option B — any OpenAI-compatible provider**
```
AI_API_KEY=your-key
AI_BASE_URL=https://your-provider.example/v1
AI_MODEL=your-model-name
```

Restart the server. `GET /api/chat/status` should show `mode:"ai"`. Without a
key, Kiro still works with the built-in tutor and workspace tools.

---

## 4. WhatsApp

What you need: `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`,
`WHATSAPP_VERIFY_TOKEN`.

Important: personal WhatsApp has no official API for apps. COCO AI uses Meta's
WhatsApp Cloud API, which needs a Meta app and a WhatsApp Cloud API number.

1. Go to https://developers.facebook.com/ and create an app with the
   **WhatsApp** product (Cloud API).
2. Copy the **temporary or permanent access token** and the **Phone number ID**.
3. Choose any private string as your verify token (for example a long random
   word mix). You will use the same string in Meta and in `.env`.
4. In `.env`:
   ```
   WHATSAPP_ACCESS_TOKEN=your-token
   WHATSAPP_PHONE_NUMBER_ID=your-phone-number-id
   WHATSAPP_VERIFY_TOKEN=your-verify-token
   ```
5. Restart the server.
6. Open **Integrations → WhatsApp**, allow the plugin, and save your phone
   number in **Settings**. Press **Send test**.
7. For incoming replies, Meta must call a public HTTPS URL:
   `<PUBLIC_APP_URL>/api/whatsapp/webhook`
   Localhost cannot be reached by Meta. Use a tunnel or a deployed URL for the
   webhook. Use the same verify token in Meta.

---

## 5. Apps that work with no keys

- Local transcription: upload a recording on a meeting page (consent required).
- Calendar feed (.ics): allow the plugin and copy the private link.
- Webhook alerts: allow the plugin, paste a Discord/Slack/Zapier webhook URL,
  and press **Send test**.
- Built-in Kiro chat and workspace tools.

---

## 6. Restart and check

Git Bash on Windows:

```bash
# Find the PID listening on port 5000
powershell.exe -NoProfile -Command '(Get-NetTCPConnection -LocalPort 5000 -State Listen).OwningProcess'

# Stop it
taskkill //PID <PID> //F

# Start again
(npm start > /tmp/coco-server.log 2>&1 &)

# Check status
curl -s http://localhost:5000/api/health
```

In the health JSON, a service flag turns `true` when its key is configured:
`meetingBot`, `ai`, `gmail`, `whatsapp`. Then open Integrations and allow the
plugin; for Gmail press **Connect Gmail** and sign in.

If the app does not pick up a new key, make sure the `.env` line has no spaces
and no quotes, then restart again.
