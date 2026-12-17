# pilgrim-ai

An AI travel assistant for Umrah websites. It answers questions from the site's own content, builds priced Makkah and Madinah hotel stays through natural conversation, and hands the chosen option to an agent on WhatsApp.

## What it does

- **Answers questions with sources.** Hybrid search (keyword + vector) with reranking over website pages, PDFs, text and Markdown, citing every answer.
- **Recommends hotel stays.** Collects travelers, dates and the Makkah/Madinah split, then shows priced options as cards and refines them.
- **Hands off to a person.** Saves the lead, then opens WhatsApp with the full request pre-filled.

## How it's built

- **Generic engine + domain pack.** slots, pricing rules, ranking, cards and prompts live in versioned config.
- **Exact prices.** Computed in code from rate tables, never by an LLM.
- **Resilient.** LLM fallback chain: Groq → Gemini → Workers AI → OpenAI, with a no-LLM degraded mode.
- **Guardrail design.** The README maps project safeguards to relevant OWASP LLM risks; this is not an independent audit or certification.
- **Development architecture.** Cloudflare services are part of the documented design. Review active deployment settings and provider limits before assuming availability or cost.

## Verify the engine locally

Review the engine exports: schema-based pack compilation, slot policy, preference updates and grounded-turn processing. Run `pnpm test` from the workspace and use synthetic hotel tables to check that rates come from code and data rather than prose from a model.

The WhatsApp step opens a lead enquiry for staff. It is not a WhatsApp Business API integration or a completed booking.

## Tech stack

TypeScript · Hono · Cloudflare Workers, Durable Objects, D1, Vectorize, Workers AI, AI Gateway, KV, R2, Queues, Pages · Vercel AI SDK · Zod · Preact · WordPress plugin (PHP) · Python (Docling, Pydantic) for offline ingestion
