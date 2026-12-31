# AISaaS Kit (`@aisaaskit`)

[![npm version](https://img.shields.io/npm/v/aisaaskit?label=aisaaskit&color=2563eb)](https://www.npmjs.com/package/aisaaskit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/aisaaskit/kit/blob/main/LICENSE)
[![Free 10s GEO Audit](https://img.shields.io/badge/Audit-aisaaskit.app%2Faudit-10b981)](https://aisaaskit.app/audit)

**Stack-Agnostic AI SaaS Operating Kit + `$5/mo` Cloudflare Workers Default Runtime.**

AISaaS Kit is built in two clean layers so solo founders, indie hackers, and coding agents can adopt only what they need:

1. **Stack-Agnostic AI SaaS Operating Kit (Works With Any Stack)** — Already running Next.js, Vercel, Remix, Rails, or Supabase? Keep your existing codebase. Run 15-rule 2026 GEO/SEO audits, AppGraph-targeted Playwright QA walkthroughs, 14 coding-agent skills (Claude Code, Cursor, Codex, Windsurf, Gemini), 4-layer AI unit economics, and 4-engine GEO patrols via `npx aisaaskit project adopt`.
2. **`$5/mo` Cloudflare Workers Default Runtime (Optional Full-Stack Path)** — Starting a new AI SaaS from scratch? Scaffold Edge React 19 + Hono SSR across Cloudflare Workers, D1 SQLite, KV, R2, and Queues with sub-50ms global cold starts, Stripe/Paddle/Polar.sh/Creem + Hybrid Credits FinOps, lifecycle email drips, and per-tenant AI spend circuit breakers on Cloudflare's `$5/mo` baseline.

---

## Quick Start

### 1. 10-Second Zero-Install GEO & SEO Audit (Any Stack)

Audit any live URL against 2026 Generative Engine Optimization (GEO) and SSR rules right from your terminal — or run it free in your browser at **[aisaaskit.app/audit](https://aisaaskit.app/audit)**:

```bash
npx aisaaskit project qa seo --url https://your-site.com
```

### 2. Adopt an Existing Repo or Scaffold a New `$5/mo` Edge App

```bash
# Option A — Existing Next.js / Vercel / any stack repo (zero migration)
npx aisaaskit project adopt

# Option B — New Edge React 19 + Hono + Cloudflare D1 AI SaaS project
npm create aisaaskit@latest my-app
cd my-app && npx aisaaskit doctor --json

# Install 14 coding-agent skills globally (Claude Code, Cursor, Codex, Windsurf, Gemini)
npx aisaaskit skill install --global --agent all
```

### 3. Prefer a Minimal Zero-Lock-In Boilerplate First?

Evaluate our free, MIT-licensed single-dependency Cloudflare Workers starter with Web Crypto **Stripe + Paddle** HMAC webhooks, per-tenant AI cost guardrails, and a standalone 15-point `seo-geo-check` CLI:

- **[github.com/aisaaskit/cloudflare-saas-starter-lite](https://github.com/aisaaskit/cloudflare-saas-starter-lite)**

---

## MIT Open Core (`$0` Forever) vs. Optional Console Cloud

| Capability | MIT Open Core (`$0` Forever) | Optional [Console Cloud](https://console.aisaaskit.app) |
| --- | --- | --- |
| **CLI, 15-Rule GEO Audit & Local Playwright QA** | Included (`npx aisaaskit project qa seo`, AppGraph walkthroughs, `doctor`, 14 agent skills) | Hosted fleet scheduling, historical trend diffs & PR/release gates |
| **Edge Runtime SDK & Billing/Credits FinOps** | Included (`@aisaaskit/kit`, `@aisaaskit/agent`, `@aisaaskit/core`, `starter-lite`, 100% self-hosted) | Multi-site telemetry aggregation & cross-app governance |
| **4-Layer AI Unit Economics & Funnel Forensics** | Local `/e` QA-isolated tracking & per-tenant AI cost circuit breakers | Hosted 4-layer unit-economics dashboard (cost/tenant, gross margin, token/credit burn, funnel ROI) |
| **4-Engine GEO Visibility Patrols** | Run locally on demand (`seo` CLI & open-source `@aisaaskit/plugin-patrol` BYO Runner) | Scheduled 4-engine citation tracking (ChatGPT, Perplexity, Claude & Google AIO) + IndexNow automation |
| **Autonomous Patrol Runner & Control Plane** | **BYO Runner** via open-source `@aisaaskit/plugin-patrol` on your own machine/CI | Managed ticket triage, encrypted credential vault, human approval gates (`A1–A4`) & shared fleet Wiki |

---

## Packages [![npm latest](https://img.shields.io/npm/v/aisaaskit?label=npm&color=2563eb)](https://www.npmjs.com/package/aisaaskit) · [github.com/aisaaskit/kit](https://github.com/aisaaskit/kit) · [Full Package Catalog](https://aisaaskit.app/packages)

| Package | Role |
| --- | --- |
| [`aisaaskit`](https://www.npmjs.com/package/aisaaskit) / [`@aisaaskit/cli`](https://www.npmjs.com/package/@aisaaskit/cli) / [`create-aisaaskit`](https://www.npmjs.com/package/create-aisaaskit) | Progressive-schema CLI (`project`, `discover`, `growth`, `ops`, `console`, `skill`, `game`, `ml`, `mcp`, `doctor`) + `npm create aisaaskit@latest` scaffolder + 14 `aisaaskit-*` coding-agent skills |
| [`@aisaaskit/core`](https://www.npmjs.com/package/@aisaaskit/core) | Zero-platform TypeScript contracts, `defineAction`, `defineConfig`, and deterministic AppGraph impact & destructive-change gates |
| [`@aisaaskit/contracts`](https://www.npmjs.com/package/@aisaaskit/contracts) | CLI envelope & exit codes (`0..9`), LoopLog telemetry schemas, `A1..A4` autonomy state machines, and dual-line SDK version governance |
| [`@aisaaskit/kit`](https://www.npmjs.com/package/@aisaaskit/kit) | `$5/mo` Cloudflare Workers, D1 & R2 default runtime: `/commerce` (Stripe, Paddle, Polar.sh & Creem), `/credits` (atomic D1 hybrid subscription + top-up ledger), `/email` (RFC 8058 lifecycle drips), `/seo` (2026 SSR head, JSON-LD & `/llms.txt`), `/auth`, `/oauth-intent`, `/share-artifact`, `/tracking`, `/ssrf`, and `/ai` |
| [`@aisaaskit/agent`](https://www.npmjs.com/package/@aisaaskit/agent) | Agent Protocol v2 runtime with human-in-the-loop approvals, WorkspaceFS, sandbox adapters, and Streamable HTTP `/mcp` server with HTTP 402 / credit metering |
| [`@aisaaskit/extractors`](https://www.npmjs.com/package/@aisaaskit/extractors) | Edge-safe video/transcript/comment, web, DNS-over-HTTPS, 15-rule GEO audit, and PDF integer-cent extraction engines |
| [`@aisaaskit/game-sdk`](https://www.npmjs.com/package/@aisaaskit/game-sdk) | HTML5 web portal & mini-game bridge (Poki, CrazyGames, Playgama, WeChat, Douyin, XHS), rewarded ads, and daily challenge cards |
| [`@aisaaskit/sandbox-runner`](https://www.npmjs.com/package/@aisaaskit/sandbox-runner) | Zero-dependency HTTP/SSE execution runner with Linux `bwrap` namespace sandboxing for untrusted tool execution |
| [`@aisaaskit/plugin-patrol`](https://www.npmjs.com/package/@aisaaskit/plugin-patrol) | **Open-source BYO Runner** — run autonomous L1–L4 site QA, SDK repair, growth experiment, and meta-evolution patrols on your own machine/CI or paired with Console Cloud |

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
