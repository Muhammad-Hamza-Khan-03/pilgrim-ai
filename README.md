# pilgrim-ai: config-driven AI chat assistant for Umrah travel websites (TypeScript monorepo)

pilgrim-ai is a chat assistant for travel agency websites selling Umrah packages. It answers visitor questions from the site's own content with cited sources, collects trip details (travellers, dates, nights in Makkah and Madinah) through conversation, recommends priced hotel stays as cards, and hands the chosen option to a human agent through a pre-filled WhatsApp message. The business rules live in a YAML "domain pack" instead of code, so the same engine can run a different business (a car-rental pack is included). It is a TypeScript monorepo with Hono, Zod and Vitest, an embeddable chat widget, and a WordPress plugin. The engine, retrieval, widget and demo are built and tested (646 passing tests); the Cloudflare production deployment and real LLM providers are the next phase.

**Topics:** AI chatbot · conversational AI · retrieval-augmented generation · RAG · hybrid search · reranking · LLM guardrails · TypeScript · Node.js · Hono · Zod · Vitest · pnpm monorepo · multi-tenant SaaS · WordPress plugin · PHP · Cloudflare Workers · travel tech

## What it does

- **Answers with sources.** Content is chunked and indexed (Markdown and CSV connectors today; web pages and PDFs through an offline Python step are planned); questions are answered from hybrid keyword and vector retrieval with reranking, and every answer cites its sources. If retrieval finds too little evidence, it says so instead of guessing.
- **Fills slots through conversation.** The pack defines what to collect (`travelers`, `start_date`, `total_nights`, nights per city, optional budget) and rules such as "nights per city must add up to total nights", with missing values derived when possible.
- **Prices in code, not by the model.** Hotel options are built from rate tables: room capacity is matched to travellers, nightly rates are applied by date range, and results are ranked by the pack's preferences (higher stars, shorter distance to the Haram). The LLM never produces a price.
- **Hands off to a person.** The chosen stay is saved as a lead and opened in WhatsApp with the request filled in. There is no booking or payment.
- **Keeps tenants separate.** Each website is a tenant with its own data; isolation and retention rules have their own tests.

## Architecture

```mermaid
flowchart LR
  subgraph Site["Client website (WordPress)"]
    plugin["WordPress plugin<br/>(PHP)"] --> loader["Widget loader<br/>lazy, one script tag"]
    loader --> chat["Chat panel"]
  end
  chat -->|"POST /chat"| api["@pilgrim/api<br/>Hono"]
  api --> engine
  subgraph engine["@pilgrim/engine"]
    pack["Pack compiler<br/>YAML → typed rules (Zod)"]
    slots["Slot policy<br/>and preferences"]
    rec["Recommender<br/>prices from rate tables"]
    turn["Grounded turn<br/>answer or ask or recommend"]
  end
  packs[("packs/*.yaml<br/>umrah-stays, car-rental")] --> pack
  turn --> ingest["@pilgrim/ingest<br/>chunk, index, hybrid retrieval, rerank"]
  rec --> catalog[("Catalog<br/>@pilgrim/catalog-schema")]
  api --> leads["@pilgrim/leads-analytics<br/>lead + WhatsApp handoff"]
  api --> id["@pilgrim/identity<br/>tenants, access, retention"]
  admin["@pilgrim/control-plane<br/>admin preview"] --> ingest
```

## Packages

| Package | Purpose | Tests |
|---|---|---:|
| `engine` | Compiles domain packs, validates slots, evaluates rules, ranks and prices options, decides each conversation turn | 87 |
| `ingest` | Connectors (Markdown, CSV), chunking, table extraction, versioned staging and publishing, hybrid retrieval, reranking, evidence gate | 173 |
| `identity` | Tenant model, request context, authorisation, isolation, data retention | 113 |
| `leads-analytics` | Lead lifecycle and handoff records | 82 |
| `widget` | Embeddable chat widget: lazy loader, host isolation, panel, bundle checks | 68 |
| `api` | Hono HTTP API (`/health`, `/chat`), request validation, LLM call wrapper | 63 |
| `client-demo` | Local demo of the visitor experience with invented hotels | 28 |
| `control-plane` | Admin preview of content and widget per tenant | 17 |
| `catalog-schema` | Generates catalog schemas from a pack | 15 |
| `wp-plugin/` | WordPress plugin that adds the widget script with settings | PHP checks |

## Design decisions worth reusing

- **Engine plus pack.** Business-specific facts (what to ask, how to price, how to rank, what cards look like) are data. Changing a hotel rule is a config edit, not a deploy.
- **Deterministic money.** Any number a customer may rely on is computed in code and can be traced to a rate row.
- **Evidence gate before answering.** The model only answers when retrieval returns enough relevant context; otherwise the reply says it does not know.
- **Degraded mode.** If the answer service fails, the widget still works with rule-based replies.
- **Planned LLM fallback chain:** Groq, then Gemini, then Cloudflare Workers AI, then OpenAI, so free tiers are used first and one provider outage does not stop the chat. Today the API uses a deterministic local mock, which keeps tests offline and repeatable.

## Run it

Needs Node.js 22 and pnpm.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/pilgrim-ai.git
cd pilgrim-ai
pnpm install --frozen-lockfile
pnpm -r test                                    # all packages
pnpm --filter @pilgrim/client-demo demo         # demo at http://127.0.0.1:8788/
```

Demo walkthrough: ask a question (answer with source chips), get hotel recommendation cards, ask something off-topic such as "Do you fly to Mars?" (insufficient evidence), simulate an outage (degraded mode), then open the advisor handoff form. The demo sends nothing and collects no contact data.

## Status and roadmap

| Done | Next |
|---|---|
| Engine, packs, slot policy, pricing, ranking | Deploy API to Cloudflare Workers with Durable Objects for sessions |
| Ingestion, hybrid retrieval, reranking, evidence gate (in memory) | D1 full-text search and Vectorize for the index; R2 for files |
| Tenant isolation, leads, widget, WordPress plugin | Real LLM providers with the fallback chain |
| Local demo and admin preview | Hosted widget build for the plugin |

The full plan is in [plans/plan_base.md](plans/plan_base.md).

## Project layout

```
packages/        engine, ingest, identity, leads-analytics, widget, api, control-plane, catalog-schema, client-demo
packs/           umrah-stays and car-rental domain packs (YAML)
wp-plugin/       WordPress plugin and verification script
plans/           design plan and task contracts
```

## What this project shows

- Designing a reusable AI assistant where business rules are configuration.
- Retrieval with citations and an explicit "not enough evidence" path.
- Keeping prices and other critical numbers out of LLM output.
- A tested TypeScript monorepo with multi-tenant boundaries.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
