# Perplexity UI Import Prompt

Use this prompt with Perplexity when you want browser-guided help importing these
workflows into n8n through the Home Assistant hosted UI.

```text
You are helping me manually import and configure n8n workflows through a browser UI.

Context:
- My n8n is reachable behind Home Assistant at: https://sosaishass.sankeerth.com/6560bdea_hass-n8n
- There is a reverse proxy and Home Assistant login flow before reaching the n8n UI.
- I want to do this manually in the browser, one safe step at a time.
- My workflow JSON files are local and version controlled in:
  - n8n/workflows/01-ai-content-generator.json
  - n8n/workflows/02-social-media-poster.json
  - n8n/workflows/03-before-after-showcase.json
  - n8n/workflows/04-viral-hook-generator.json
  - n8n/workflows/05-portfolio-showcase.json
- I do NOT want you to invent API-based automation unless I explicitly ask.
- I want UI-driven instructions only.

What I need from you:
1. Guide me step by step through logging into Home Assistant, navigating into n8n, and confirming I am at the correct n8n workspace.
2. Then guide me through importing each workflow JSON manually, one at a time.
3. For each workflow, tell me what credentials I likely need to configure next.
4. Pause after each major step and ask me what I see before continuing.
5. Keep the instructions concise and practical, assuming I am doing the clicks myself.

Start with only the first step: how to log in and verify I have reached the n8n dashboard.
```
