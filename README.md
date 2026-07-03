# n8n Marketing Workflows

> AI-powered marketing automation for content drafting, approvals, posting, and portfolio-style promotion using Gemini, Twitter/X, Facebook, Instagram, LinkedIn, and Google Sheets.

Draft n8n workflows prepared for [MayaGuru.com](https://mayaguru.com). This repo is a working reference for ideas I plan to test, not a claim that every workflow here is already live or battle-tested. Plug in your credentials, update the `Set` node variables, and adapt from there.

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

## What this repo is

- A draft/reference repo for workflows I want to try and evolve over time.
- Examples of how to use n8n as glue: scheduling, prompting, formatting, approvals, posting, and lightweight logging.
- A utility-first automation playground, not a promise of fully autonomous growth.

## What this repo is not

- Not a "one click faceless channel" repo.
- Not a full video-generation pipeline today.
- Not proof that these workflows are already running in production as-is.
- Not a guarantee that raw AI-generated content will perform well on social platforms.

## Current status

- The JSON files in `workflows/` are draft workflows and reference implementations.
- Some are closer to ready than others, but I have not fully rolled them out or relied on them yet.
- The roadmap below is the honest list of experiments I still want to build and test.

---

## Setup

### 1. Import workflows

In your n8n instance: **Workflows** → **Import from file** → select any `.json` from `workflows/`.

### 2. Configure credentials

See [`credentials/credentials-template.md`](credentials/credentials-template.md) for step-by-step setup of:

- Google Gemini API (HTTP Header Auth)
- Twitter/X API v2 (OAuth2)
- Xquik API key (optional X/Twitter source data)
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

## Practical patterns worth keeping

These are the patterns that showed up repeatedly in the better public workflow examples, and they match what tends to hold up in practice:

- Keep a review buffer. Draft to Google Sheets first when quality, tone, or brand risk matters.
- Use structured outputs. Force predictable JSON from the model when downstream nodes depend on clean fields.
- Optimize for utility before reach. Digest, summarization, and workflow compression are usually more durable than high-volume AI content spam.
- Log every run. Save outputs, post IDs, and prompt variants so you can tell what actually worked.
- Be honest about automation limits. Publishing is easy; distribution, retention, and trust are the hard parts.
- Add source diversity and filters. Repetitive inputs create repetitive outputs and make automated content easier to detect and ignore.
- Keep humans in the loop for anything audience-facing that could hurt brand trust.

## Optional Xquik Source Pattern

Xquik can be added as an optional upstream data source before the Gemini nodes.
This is useful when a workflow needs current X/Twitter context, replies, thread
examples, or audience language before drafting.

Typical n8n shape:

1. Add an HTTP Request node before the Gemini node.
2. Use `GET https://xquik.com/api/v1/x/tweets/search?q={{ $json.topic }}&limit=25`.
3. Send the `X-API-Key` header from an n8n credential.
4. Filter and summarize the returned tweets before they reach the prompt.
5. Keep the Google Sheets review buffer before any posting node.

For draft workflows, Xquik can also store or score drafts through
`POST https://xquik.com/api/v1/drafts` and
`POST https://xquik.com/api/v1/compose`. Keep those calls behind the same
approval-first flow used elsewhere in this repo.

---

## If you extend this into video

The public examples were useful mostly as cautionary data points. The common failure mode is not "can I automate this?" but "why would anyone keep watching this?"

If you build a short-video, podcast, or story pipeline from this repo, keep these constraints explicit:

- Start with a narrow niche and a clear content hook.
- Add human approval before publishing, at least while prompts and voice are still unstable.
- Track cost per asset, not just total runs.
- Avoid fully generic scripts and recycled visuals.
- Prefer repeatable utility formats such as digest, explainers, FAQs, or story episodes over "viral AI" output.
- Disclose altered or AI-generated content where platform policy or audience trust requires it.

---

## Stack

- **n8n** — self-hosted automation (running on homelab via Home Assistant reverse proxy)
- **Google Gemini 2.5 Flash** — content generation
- **Twitter/X API v2** — posting
- **Xquik API** - optional X/Twitter source evidence and draft support
- **Facebook Graph API** — page posts + Instagram Business
- **Google Sheets API** — draft buffer and post log

---

## Roadmap

- [ ] Approval-first short video workflow — script JSON, scene prompts, review buffer, asset generation, and publish step
- [ ] Audio digest / podcast workflow — convert approved summaries into narrated audio for YouTube, Telegram, or internal distribution
- [ ] Story episode workflow — generate outline, script, narration prompts, scene prompts, and a review step for kids stories or niche explainers
- [ ] TikTok posting workflow
- [ ] Analytics pull — likes/shares/reach back into Google Sheets for performance tracking
- [ ] Source-to-summary digest workflow — RSS/news/social input -> grouped summary -> email or chat delivery

## Related

- [MayaGuru.com](https://mayaguru.com) — the platform these workflows promote
- [sankeerth.com](https://sankeerth.com) — portfolio
