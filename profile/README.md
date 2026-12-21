# AISaaS Kit (`@aisaaskit`)

Agent-first CLI, Cloudflare Workers SDK, and closed-loop Growth Ops infrastructure for shipping and operating AI-native SaaS and web tools.

## Packages (`@aisaaskit/*` on npm)

| Package | Role |
|---|---|
| `@aisaaskit/cli` | Progressive-schema CLI (`app`, `db`, `env`, `deploy`, `qa`, `obs`, `discover`, `skill`, plus plugin services like `growth`, `ticket`, `ml`, `game`) |
| `@aisaaskit/core` | Shared contracts, AppGraph schema, exit codes, and dual-line SDK version policy |
| `@aisaaskit/kit` | Edge-ready Workers/Astro/Next.js SDK: auth, Paddle/Stripe billing, entitlements, AI usage ledger, first-party paired funnel tracking (`startOperation`), feature flags, and SSR SEO/GEO helpers |
| `@aisaaskit/extractors` | Structured content & media extraction primitives for AI tools |

## Quick Start

```bash
npm i -g @aisaaskit/cli
aisaas doctor --json
aisaas schema --json
```

- **Control Plane**: [aisaas.convee.cn](https://aisaas.convee.cn)
- **Contact**: convee.cn@gmail.com
