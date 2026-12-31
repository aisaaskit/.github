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
npx aisaaskit project qa seo --url https://your-app.com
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

## Packages (`v0.7.11` on npm · [github.com/aisaaskit/kit](https://github.com/aisaaskit/kit) · [Full Package Catalog](https://aisaaskit.app/packages))

| Package | Role |
| --- | --- |
| [`aisaaskit`](https://www.npmjs.com/package/aisaaskit) / [`@aisaaskit/cli`](https://www.npmjs.com/package/@aisaaskit/cli) / [`create-aisaaskit`](https://www.npmjs.com/package/create-aisaaskit) | Progressive-schema CLI (`project`, `discover`, `growth`, `ops`, `console`, `skill`, `game`, `ml`, `mcp`, `doctor`) + `npm create aisaaskit@latest` scaffolder + 14 `aisaaskit-*` coding-agent skills |
| [`@aisaaskit/core`](https://www.npmjs.com/package/@aisaaskit/core) | Zero-platform TypeScript contracts, `defineAction`, `defineConfig`, and deterministic AppGraph impact & destructive-change gates |
| [`@aisaaskit/contracts`](https://www.npmjs.com/package/@aisaaskit/contracts) | CLI envelope & exit codes (`0..9`), LoopLog telemetry schemas, `A1..A4` autonomy state machines, and dual-line SDK version governance |
| [`@aisaaskit/kit`](https://www.npmjs.com/package/@aisaaskit/kit) | Edge SaaS runtime for Cloudflare Workers, D1 & R2: `/commerce` (Stripe, Paddle, Polar.sh & Creem), `/credits` (atomic D1 hybrid subscription + top-up ledger), `/email` (RFC 8058 lifecycle drips), `/seo` (2026 SSR head, JSON-LD & `/llms.txt`), `/auth`, `/oauth-intent`, `/share-artifact`, `/tracking`, `/ssrf`, and `/ai` |
| [`@aisaaskit/agent`](https://www.npmjs.com/package/@aisaaskit/agent) | Agent Protocol v2 runtime with human-in-the-loop approvals, WorkspaceFS, sandbox adapters, and Streamable HTTP `/mcp` server with HTTP 402 / credit metering |
| [`@aisaaskit/extractors`](https://www.npmjs.com/package/@aisaaskit/extractors) | Edge-safe video/transcript/comment, web, DNS-over-HTTPS, 15-rule GEO audit, and PDF integer-cent extraction engines |
| [`@aisaaskit/game-sdk`](https://www.npmjs.com/package/@aisaaskit/game-sdk) | HTML5 web portal & mini-game bridge (Poki, CrazyGames, Playgama, WeChat, Douyin, XHS), rewarded ads, and daily challenge cards |
| [`@aisaaskit/sandbox-runner`](https://www.npmjs.com/package/@aisaaskit/sandbox-runner) | Zero-dependency HTTP/SSE execution runner with Linux `bwrap` namespace sandboxing for untrusted tool execution |
| [`@aisaaskit/plugin-patrol`](https://www.npmjs.com/package/@aisaaskit/plugin-patrol) | Autonomous L1–L4 site QA, SDK repair, growth experiment, and meta-evolution patrol orchestrator |

---

## Links

- **Open-Source SDK & CLI Monorepo (MIT)**: [https://github.com/aisaaskit/kit](https://github.com/aisaaskit/kit)
- **Website & Quickstart Docs**: [https://aisaaskit.app](https://aisaaskit.app) · [Quickstart](https://aisaaskit.app/docs) · [CLI Reference](https://aisaaskit.app/docs/cli)
- **SDK & Agent Docs**: [Kit Runtime SDK](https://aisaaskit.app/docs/kit) · [Agents & Sandbox](https://aisaaskit.app/docs/agent) · [14 Agent Workflows](https://aisaaskit.app/docs/workflows) · [Evals & Playwright QA](https://aisaaskit.app/docs/evals) · [AI Unit Economics & GEO](https://aisaaskit.app/docs/growth)
- **Interactive Tools & Showcase**: [Free 10s Live GEO & SEO Audit](https://aisaaskit.app/audit) · [AI SaaS Playground](https://aisaaskit.app/playground) · [11 npm Packages](https://aisaaskit.app/packages) · [Apps Built with AISaaS Kit](https://aisaaskit.app/apps)
- **Pricing & Cloud Plans**: [https://aisaaskit.app/pricing](https://aisaaskit.app/pricing)
- **Cloud Console**: [https://console.aisaaskit.app](https://console.aisaaskit.app)
- **npm**: [https://www.npmjs.com/package/aisaaskit](https://www.npmjs.com/package/aisaaskit)
- **Free MIT Starter**: [https://github.com/aisaaskit/cloudflare-saas-starter-lite](https://github.com/aisaaskit/cloudflare-saas-starter-lite)
