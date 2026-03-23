# n8n Marketing Workflows

> AI-powered marketing automation — content generation, social media posting, and video shorts using Gemini, fal.ai, Twitter/X, Facebook, Instagram, and YouTube.

Production n8n workflows built for [MayaGuru.com](https://mayaguru.com). Shared as a reference for anyone building similar automation. Plug in your credentials, update the `Set` node variables, and go.

---

## Workflows

### 01 — AI Content Generator
**Trigger:** Scheduled (daily)

Calls Google Gemini to generate platform-tailored content for Twitter/X, Facebook, Instagram, and LinkedIn based on MayaGuru's tool catalog and recent product updates. Saves drafts to a Google Sheets review buffer before posting.

**Nodes:** Schedule Trigger → Gemini HTTP Request → Code (format per platform) → Google Sheets

---

### 02 — Social Media Poster
**Trigger:** Webhook (from Google Sheets approval or manual trigger)

Takes approved content from the Sheets buffer and posts to Twitter/X and Facebook/Instagram simultaneously. Handles image vs. text-only posts, platform character limits, and logs post IDs back to the sheet.

**Nodes:** Webhook → If (has image?) → Twitter → Facebook Graph API → Log to Sheets

---

### 03 — Before/After Showcase (Weekly)
**Trigger:** Scheduled (weekly)

Pulls recent before/after image pairs from MayaGuru's API, generates caption copy via Gemini, and posts as a showcase thread. Highlights specific tools (Virtual Staging, Day-to-Dusk, etc.) on rotation.

**Nodes:** Schedule → MayaGuru API → Gemini caption → Twitter thread → Facebook post

---

### 04 — Viral Hook Generator (3×/week)
**Trigger:** Scheduled (Mon/Wed/Fri)

Generates engagement-optimized hooks for real estate and e-commerce audiences using Gemini with tool-specific context. Posts to X and logs to Sheets for performance tracking. Built to test different angles (pain point, curiosity, social proof, stat-based).

**Nodes:** Schedule → Set context → Gemini → Code (pick hook style) → Twitter → Google Sheets

---

### 05 — Portfolio Showcase
**Trigger:** Webhook

Employer/recruiter-facing workflow. Triggered externally, generates a structured summary of MayaGuru's architecture and stats via Gemini, and returns it as a webhook response. Useful for "tell me about your project" automations.

**Nodes:** Webhook → Set context → Gemini → Google Sheets log → Respond to Webhook

---

## Setup

### 1. Import workflows

In your n8n instance: **Workflows** → **Import from file** → select any `.json` from `workflows/`.

### 2. Configure credentials

See [`credentials/credentials-template.md`](credentials/credentials-template.md) for step-by-step setup of:
- Google Gemini API (HTTP Header Auth)
- Twitter/X API v2 (OAuth2)
- Facebook Graph API (Page Access Token)
- Instagram Business API
- Google Sheets (OAuth2)
- LinkedIn (optional)

### 3. Update variables

Each workflow has a `Set` node at the start with configurable variables (tool names, post schedules, Sheets IDs). Update those before activating.

### 4. Activate

Toggle workflows active one at a time. Check execution logs after the first scheduled run.

---

## Adapting for your own project

These workflows aren't MayaGuru-specific beyond the `Set` node variables. To reuse:

1. Replace the `Set` node values (product name, tool descriptions, tone)
2. Swap the MayaGuru API calls with your own or remove them
3. Update the Google Sheets column structure in `credentials/credentials-template.md`
4. Adjust Gemini prompts in `prompts/system-prompts.md` for your brand voice

---

## Stack

- **n8n** — self-hosted automation (running on homelab via Home Assistant reverse proxy)
- **Google Gemini 2.5 Flash** — content generation
- **Twitter/X API v2** — posting
- **Facebook Graph API** — page posts + Instagram Business
- **Google Sheets API** — draft buffer and post log

---

## Roadmap

- [ ] YouTube Shorts automation — AI-generated video scripts + fal.ai visuals + YouTube Data API upload
- [ ] TikTok posting workflow
- [ ] Analytics pull — likes/shares/reach back into Google Sheets for performance tracking

## Related

- [MayaGuru.com](https://mayaguru.com) — the platform these workflows promote
- [sankeerth.com](https://sankeerth.com) — portfolio

