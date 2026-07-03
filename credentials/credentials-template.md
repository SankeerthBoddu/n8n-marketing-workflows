# n8n Credentials Setup Guide

Set up these credentials in your n8n instance before activating the workflows.
Go to **Settings** → **Credentials** → **New Credential** for each entry below.

---

## 1. Google Gemini API (HTTP Request Auth)

**Credential Type:** HTTP Request (Header Auth)
**Name in n8n:** `Google Gemini API`

```
Header Name:  x-goog-api-key
Header Value: <your GOOGLE_API_KEY from .env>
```

**Endpoint used:**
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent
```

---

## 2. X (Twitter) API v2

**Credential Type:** OAuth2 (Twitter API v2)
**Name in n8n:** `X (Twitter) API`

Required scopes: `tweet.read tweet.write users.read offline.access`

Steps:
1. Go to https://developer.twitter.com/en/portal/dashboard
2. Create a project + app with "Read and Write" permissions
3. Generate OAuth 2.0 Client ID and Secret
4. Add callback URL: `https://<your-n8n-domain>/rest/oauth2-credential/callback`
5. Enter Client ID + Secret in n8n

---

## 3. Xquik API (Optional Source Evidence)

Use this credential only if you add the optional Xquik source pattern from the
README.

**Credential Type:** HTTP Request (Header Auth)
**Name in n8n:** `Xquik API`

```
Header Name:  X-API-Key
Header Value: <your XQUIK_API_KEY>
```

Useful endpoints:

```
GET  https://xquik.com/api/v1/x/tweets/search?q=<query>&limit=25
POST https://xquik.com/api/v1/drafts
POST https://xquik.com/api/v1/compose
GET  https://xquik.com/api/v1/events
```

Keep Xquik outputs in the draft and review path. Do not wire generated content
directly to publishing without the Google Sheets approval step.

---

## 4. Facebook Graph API (Page Posts)

**Credential Type:** Facebook Graph API
**Name in n8n:** `Facebook MayaguruAI Page`

Required: Page Access Token with `pages_manage_posts`, `pages_read_engagement` permissions

Steps:
1. Go to https://developers.facebook.com/tools/explorer/
2. Select your MayaGuru Facebook Page
3. Request permissions: `pages_manage_posts`, `pages_read_engagement`
4. Generate a long-lived Page Access Token (60-day → extend to never-expiring via token exchange)
5. Get your Page ID from: https://www.facebook.com/MayaguruAI (About section → Page ID)

**n8n Config:**
```
Access Token: <page access token>
Page ID:      <your facebook page ID>
```

---

## 5. Instagram Business API

**Credential Type:** HTTP Request (OAuth2)
**Name in n8n:** `Instagram MayaguruAI`

Note: Instagram Business API is accessed via Facebook Graph API. You need:
- Instagram Business Account connected to your Facebook Page
- Same Page Access Token as Facebook credential above
- Your Instagram Business Account ID

Steps:
1. Connect your Instagram account to your Facebook Page (Facebook Business Settings)
2. Get your Instagram Business Account ID:
   ```
   GET https://graph.facebook.com/v18.0/me/accounts?access_token=<PAGE_ACCESS_TOKEN>
   ```
   Then: `GET https://graph.facebook.com/v18.0/<page-id>?fields=instagram_business_account&access_token=<TOKEN>`
3. For image posts: Use `/{ig-user-id}/media` + `/{ig-user-id}/media_publish` API

---

## 6. LinkedIn API (Optional - for developer audience)

**Credential Type:** OAuth2 (LinkedIn)
**Name in n8n:** `LinkedIn Personal`

Required scopes: `w_member_social`, `r_liteprofile`, `r_emailaddress`

Steps:
1. Go to https://www.linkedin.com/developers/apps
2. Create app with "Sign In with LinkedIn" + "Share on LinkedIn" products
3. Add OAuth 2.0 redirect URL: `https://<your-n8n-domain>/rest/oauth2-credential/callback`
4. Note Client ID + Client Secret
5. Authenticate via n8n OAuth2 flow

---

## 7. Google Sheets (Draft Review Buffer)

**Credential Type:** Google Sheets OAuth2
**Name in n8n:** `Google Sheets MayaGuru`

Steps:
1. Go to https://console.cloud.google.com
2. Enable Google Sheets API
3. Create OAuth2 credentials (Desktop App type)
4. Download credentials JSON
5. In n8n: Add Google Sheets OAuth2 credential and authorize

Create a Google Sheet with these tabs:
- `Content Drafts` — columns: Date, Type, Title, Body, Status (Draft/Approved/Posted)
- `Post Log` — columns: Date, Platform, Post ID, URL, Likes, Shares

---

## 8. MayaGuru Internal Webhook

**Credential Type:** HTTP Request (Header Auth)
**Name in n8n:** `MayaGuru API`

```
Header Name:  Authorization
Header Value: Bearer <N8N_WEBHOOK_SECRET>
```

Set `N8N_WEBHOOK_SECRET` in your MayaGuru production `.env` / Vercel env vars.
Use a strong random string (32+ chars): `openssl rand -hex 32`

---

## 9. n8n Webhook URL (for MayaGuru to trigger n8n)

When you create a Webhook node in n8n, you'll get a URL like:
```
https://<your-n8n-domain>/webhook/<uuid>
```

Set this as `N8N_WEBHOOK_URL` in MayaGuru's `.env` for outbound triggers from the app.

---

## Security Notes

- Never commit real API keys to the repo
- Store all secrets in n8n's encrypted credential store
- Rotate the `N8N_WEBHOOK_SECRET` if you suspect it was exposed
- Use environment variables in n8n for secrets when possible
- Limit Facebook/Instagram token scopes to what's strictly needed
