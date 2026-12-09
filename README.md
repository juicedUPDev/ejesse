# ejesse.com

**ejesse.com is Jesse's home on the web — the hub for JuicedUP and the HustleHack card system, JuiceBot, and the juicedUPDev channel.**

- **Live site:** https://ejesse.com
- **Contact:** jesse@ejesse.com
- **GitHub:** https://github.com/juicedupdev

> This repo (`juicedupdev/ejesse`) is the site's home / pointer repo. It contains this README only — no site code. The site code lives in [`ejesse-website`](https://github.com/juicedupdev/ejesse-website). See [How this repo fits together](#how-this-repo-fits-together) and [Status](#status).

## What is ejesse.com?

ejesse.com is the personal hub for Jesse's JuicedUP ecosystem:

- **JuicedUP / HustleHack** — the Hustle Card system on ejesse.com. 138 collectible cards mapped, with a 27-card launch set live, across 5 categories (Mindset, Money, Tech, Recovery, Flip Hacks) and 4 rarity tiers.
- **JuiceBot** — the AI companion / product work built around the HustleHack system.
- **juicedUPDev** — Jesse's YouTube channel, [@juicedUPDev](https://www.youtube.com/@juicedUPDev).

## What lives here

| Place | What it is |
|---|---|
| https://ejesse.com | Jesse's personal site and JuicedUP / HustleHack home |
| [JuicedUP-HustleHack](https://github.com/juicedupdev/JuicedUP-HustleHack) | HustleHack codebase — Python, "Built using Gemini Argon" |
| [ejesse-website](https://github.com/juicedupdev/ejesse-website) | Site code — Next.js / TypeScript. Its README contains a "2026 AI Landscape \| Agentic Era" page in the JuicedUP brand palette |
| [juicedUP-repo](https://github.com/juicedupdev/juicedUP-repo) | Prompt-engineering consulting codebase with versioning — Python, 85 commits, the most actively developed of the JuicedUP repos |
| [juicedUP-DAM](https://github.com/juicedupdev/juicedUP-DAM) | juicedUP digital asset management — TypeScript / Vite |
| [JuiceFlow-](https://github.com/juicedupdev/JuiceFlow-) | Workspace flows for juicedUP — Next.js / TypeScript |
| [juicedUP-Omega-OS](https://github.com/juicedupdev/juicedUP-Omega-OS) | "Omega OS" — TypeScript / Vite, with HustleHack card data |

## How this repo fits together

This repo used to say only "Built with AI Studio / The fastest path from prompt to production with Gemini." That told a visitor nothing about ejesse.com, so this README replaces it.

- **`ejesse` (this repo)** — the pointer. No code, no build, no run command. If you are looking for the site, start at https://ejesse.com and the [`ejesse-website`](https://github.com/juicedupdev/ejesse-website) repo.
- **`ejesse-website`** — where the site code lives.
- **`JuicedUP-HustleHack` / `juicedUP-repo`** — where the HustleHack / prompt-engineering product code lives.

### How to run / contribute

There is nothing to run in this repo — it has no code, no dependencies, and no build step.

To work on the site itself, use the `ejesse-website` repo. To work on HustleHack, use the `JuicedUP-HustleHack` repo. Follow the run instructions in those repos' READMEs.

Contributions / corrections: open an issue in the repo the change belongs to, or contact Jesse at jesse@ejesse.com.

## Status

- **Repo state (verified 2026-11-27):** 1 commit, 2 stars, 0 forks, created 2026-07-30. Only file was `README.md` (the AI Studio stub this file replaces). No releases, no tags, no license file.
- **Live site (verified 2026-11-27):** https://ejesse.com currently renders as "Maypo AI Consulting Platform" — AI-powered consulting, a prompt-engineering console, real-time analytics, cost optimisation, and API endpoints (`GET /api/v1/consult`, `POST /api/v1/submit`, `GET /api/v1/history`, `GET /api/v1/prompts`, `GET /api/v1/analytics/usage`, `GET /health`), with Vercel Web Analytics.
- **[Pending Update] — homepage mismatch:** the live Maypo content does not match the HustleHack / "2026 AI Landscape" content in the `ejesse-website` repo, and the `JuicedUP-HustleHack` repo's README is also titled "Maypo AI Consulting Platform". Jesse to confirm which deployment is the intended ejesse.com homepage — Maypo, HustleHack, or the AI Landscape page — and which repo deploys it.
- **[Pending Update] — license:** no license file was found in this repo. Add one if the site content is meant to be reused.
- **[Pending Update] — deployment:** the repo does not say how ejesse.com is deployed (host, branch, or workflow). Confirm and record it here when known.

## Links

- Site: https://ejesse.com
- YouTube: https://www.youtube.com/@juicedUPDev
- GitHub: https://github.com/juicedupdev
- Contact: jesse@ejesse.com
