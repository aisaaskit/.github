# AISaaS Kit (`@aisaaskit`)

**Ship & Autonomously Grow Profitable AI SaaS on Cloudflare Workers.**

AISaaS Kit is an agent-native TypeScript SDK, progressive-schema CLI, and closed-loop growth platform built for solo founders, indie hackers, and AI product teams shipping on the Cloudflare global edge:

- **Edge React 19 + Hono SSR** — Sub-50ms global cold starts on Cloudflare Workers, D1 SQLite, KV, R2, and Queues with zero Node polyfill bloat.
- **Stripe & Paddle + Hybrid Credits FinOps** — Dual Merchant-of-Record / direct billing, atomic webhook idempotency, subscription + top-up credit ledgers, and per-tenant AI spend circuit breakers.
- **15-Rule 2026 GEO / SEO Engine** — Server-rendered JSON-LD (`FAQPage` <-> `<details>` 1:1 parity), `max-image-preview:large`, raster `og:image` checks, AI-crawler `robots.txt` (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`), `/llms.txt`, and IndexNow loops.
- **Autonomous Playwright QA & Growth Loops** — AppGraph-targeted visual & business-journey walkthroughs, QA-isolated first-party funnel telemetry (`/e`), 4-layer unit economics, and coding-agent skills for Claude Code, Cursor, Codex, and Gemini.

---

## Quick Start

### 1. 10-Second Zero-Install GEO & SEO Audit

Audit any live URL against 2026 Generative Engine Optimization (GEO) and Edge SSR rules right from your terminal — or run it in the browser at **[aisaaskit.app/audit](https://aisaaskit.app/audit)**:

```bash
npx aisaaskit qa seo https://your-app.com
```

### 2. Scaffold a Full Edge AI SaaS App

```bash
# Scaffold an Edge React 19 + Hono + Cloudflare D1 AI SaaS project
npm create aisaaskit@latest my-app
cd my-app

# Verify runtime toolchain, contracts, and progressive CLI schema
npx aisaaskit doctor --json

# Install coding-agent skills globally (Claude Code, Cursor, Codex, Windsurf, Gemini)
npx aisaaskit skill install --global --agent all
```

### 3. Prefer a Minimal Zero-Lock-In Boilerplate First?

Evaluate our free, MIT-licensed single-dependency starter with Web Crypto **Stripe + Paddle** HMAC webhooks, per-tenant AI cost guardrails, and a standalone 15-point `seo-geo-check` CLI:

- **[github.com/aisaaskit/cloudflare-saas-starter-lite](https://github.com/aisaaskit/cloudflare-saas-starter-lite)**

---

## Packages (`v0.3.33` on npm · [github.com/aisaaskit/kit](https://github.com/aisaaskit/kit))

| Package | Role |
| --- | --- |
| [`aisaaskit`](https://www.npmjs.com/package/aisaaskit) / [`@aisaaskit/cli`](https://www.npmjs.com/package/@aisaaskit/cli) | Progressive-schema CLI (`project`, `db`, `env`, `deploy`, `qa`, `ops`, `growth`, `discover`, `skill`, `mcp`, `console`) + `npm create aisaaskit@latest` scaffolder |
| [`@aisaaskit/core`](https://www.npmjs.com/package/@aisaaskit/core) | Shared TypeScript contracts, AppGraph schema, deterministic exit codes (`0..9`), and dual-line SDK version governance |
| [`@aisaaskit/kit`](https://www.npmjs.com/package/@aisaaskit/kit) | Modular Cloudflare Workers SDK including `/commerce` (Stripe & Paddle), `/credits` (hybrid subscription + credit FinOps ledger), `/email` (transactional & lifecycle drips), `/agent` (tool loops & evals), `/mcp-server`, `/seo` (2026 SSR head, JSON-LD & `/llms.txt`), `/auth`, `/entitlements`, `/analytics`, and `/flags` |
| [`@aisaaskit/extractors`](https://www.npmjs.com/package/@aisaaskit/extractors) | Structured web, document, and media extraction primitives for AI workflows |
| [`@aisaaskit/sandbox-runner`](https://www.npmjs.com/package/@aisaaskit/sandbox-runner) | Isolated execution & verification runner for untrusted code, builds, and deterministic QA gates |
| [`@aisaaskit/plugin-patrol`](https://www.npmjs.com/package/@aisaaskit/plugin-patrol) | 24/7 autonomous site patrol, loop telemetry monitoring, and regression triage plugin |
| [`@aisaaskit/plugin-ml`](https://www.npmjs.com/package/@aisaaskit/plugin-ml) | PII-redacted dataset curation, TS/Python parity checks, and canary 4-tier model routing plugin |
| [`@aisaaskit/plugin-game`](https://www.npmjs.com/package/@aisaaskit/plugin-game) | HTML5 web portal & mini-game asset budget, ad-hygiene, and release qualification plugin |

---

## Links

- **Open-Source SDK & CLI Monorepo (MIT)**: [https://github.com/aisaaskit/kit](https://github.com/aisaaskit/kit)
- **Website**: [https://aisaaskit.app](https://aisaaskit.app)
- **Free Live GEO & SEO Audit**: [https://aisaaskit.app/audit](https://aisaaskit.app/audit)
- **Pricing & Cloud Plans**: [https://aisaaskit.app/pricing](https://aisaaskit.app/pricing)
- **Cloud Console**: [https://console.aisaaskit.app](https://console.aisaaskit.app)
- **npm**: [https://www.npmjs.com/package/aisaaskit](https://www.npmjs.com/package/aisaaskit)
- **Free MIT Starter**: [https://github.com/aisaaskit/cloudflare-saas-starter-lite](https://github.com/aisaaskit/cloudflare-saas-starter-lite)
