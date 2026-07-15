# Cold Email Writer for n8n

A free, import-and-go n8n workflow: paste a lead's name, company, and website URL into a form — get back a personalized cold email **grounded in what their website actually says**.

**Import → add your LLM key → open the form → draft in 2 minutes.** No code.

## What it does

```
Form (lead + website URL) → fetch their site → extract text → AI writes email → draft shown
```

- 🔎 Fetches the lead's real website and extracts the page text before writing a word
- ✍️ Writes one email citing a concrete detail from their site (their product, launch, customer base)
- 🚫 Never invents facts — every claim about the lead must come from their own site text
- 🧑‍💼 If the site is empty, broken, or too thin to say anything real, it outputs `[NEEDS-HUMAN]` instead of a generic template
- 📏 Enforces the boring-but-important stuff: subject under 60 chars, body 60–120 words, no "I hope this email finds you well"
- 🌍 Writes in the language of the lead's website

## Quick start

1. **Import**: n8n → Workflows → Import from File → `workflow-lite.json`
2. **Credentials**: open the Chat Model node and add your OpenAI key
   - *Running a free local model instead*: point the credential's Base URL at any OpenAI-compatible endpoint (Ollama, vLLM, LM Studio) and type your model name
3. **Activate** the workflow, open the form URL, fill in a lead, and get your draft

Requirements: any n8n instance (cloud trial or self-hosted) and an LLM key or local model.

## Lite vs. Pro

This free version writes one email at a time via a form. If you have a *list* of leads, the production version runs the whole sheet:

| | **This repo (free)** | **[Pro version ($24 launch)](https://haoyang86.gumroad.com/l/leadgen-outreach-n8n)** |
|---|---|---|
| Website-grounded personalized email | ✅ | ✅ |
| Weak-lead detection (`[NEEDS-HUMAN]`) | ✅ shown in form | ✅ flagged in your sheet |
| Google Sheets batch processing (whole lead list in one run) | ❌ | ✅ |
| Status/subject/body written back per row, safe re-runs | ❌ | ✅ |
| 3 email frameworks (Observation-led / PAS / Straight-value) | ❌ | ✅ |
| 14-test acceptance suite (run against YOUR model) | ❌ | ✅ |
| Setup + troubleshooting guides | README | ✅ Full docs |

→ **[Get the Pro version on Gumroad](https://haoyang86.gumroad.com/l/leadgen-outreach-n8n)** — 14-day refund, follow-up-sequence version as a free future update.

## FAQ

**Which n8n version?** Built and verified on n8n 2.30. Official nodes only (`formTrigger`, `httpRequest`, `html`, `agent`, `lmChatOpenAi`).

**Why does it sometimes refuse to write?** If the site text is under ~40 useful words (parked domain, JS-only page, error page), a grounded email is impossible — so it tells you instead of faking one. That's the feature.

**Does it send emails?** No. It writes a draft; you copy it into your email tool. You stay in control of your domain reputation.

## License

MIT — use it for anything, including client work.
