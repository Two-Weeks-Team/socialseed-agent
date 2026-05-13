# SocialSeed.ing By Agent

> A **hireable autonomous social-seeding agent** for **TikTok / TikTok Shop**. A brand "hires the agent" with a product and a budget; the agent then runs the entire seeding campaign loop on its own — strategy → creator sourcing → AI briefs/assets → publishing → measurement → kill-and-scale reallocation → ROI report — and is billed **$0.01 per verified view** (hard budget cap; 4-stage fraud filter: dedup → watch-time → source-anomaly → attribution; mandatory `#ad` disclosure). You don't manage a campaign — you hire the agent and pay for the views it delivers.

**Status: scaffold only (2026-05-13).** Built for the **Google for Startups AI Agents Challenge** — **Track 3: Refactor for Google Cloud Marketplace & Gemini Enterprise** (framing: "we run social seeding for brands today; this is the refactored, Marketplace-listable, Gemini-Enterprise-compatible, A2A-interoperable autonomous version, deployed on Agent Engine"). Track 1 (Build) mechanics are kept as the always-valid fallback.

## Hard rules (production safety — non-negotiable)

This is a **brand-new project with synthetic data only.** It is **completely separate** from any existing production social-seeding system:
- **Never touch the production server** (it runs on port `8080`; only the user starts/stops/restarts it).
- The test environment (`.env.test`, port `8081`) and any dashboards (port `9001`) are **out of scope**.
- **No production credentials anywhere** — `.env.example` only; `.env` is gitignored.
- Creators, marketplaces, TikTok/TikTok Shop endpoints, and metrics here are **synthetic / mocked** (schema-faithful so the agent code is production-portable; the live TikTok API is approval-gated and is a documented deployment step, not a hackathon dependency).

## Architecture (ADK multi-agent)

- **Orchestrator** — ADK root agent + `Runner`; runs the campaign as a deterministic state machine: `INTAKE → STRATEGY → SOURCING → BRIEFING → PUBLISHING → MEASURE → REALLOCATE ⟲ → CLOSE`. The loop edge (`MEASURE → REALLOCATE → STRATEGY/SOURCING/CONTENT → …`) is what makes it multi-cycle, not one-shot.
- **5 specialist sub-agents over A2A** (each with an agent card so the system is Gemini-Enterprise / Marketplace discoverable):
  1. **Strategist** — brand brief + product → a structured `CampaignStrategy` (audiences, hook angles, creator personas, formats, posting cadence, success metric + kill threshold). *(MVP: live.)*
  2. **Creator-Sourcing** — query the (synthetic) creator marketplace + TikTok Shop affiliate marketplace; rank micro-creators by fit/price/past-performance/safety; invite with terms (incl. mandatory `#ad`). *(MVP: live.)*
  3. **Content** — per-creator brief + hook variants + captions + storyboards; brand-safety + Community-Guidelines + `#ad`/branded-content disclosure enforced before any brief leaves the agent. *(MVP: briefs/captions/hooks live; AI video stubbed.)*
  4. **Publisher/Ops** — schedule posts (creator hand-off; owned-account auto-posting gated off by default), attach TikTok Shop product links/affiliate codes, track status, handle no-shows. *(MVP: simulated.)*
  5. **Analytics & Billing** — pull view/watch-time/engagement/click/GMV metrics; run the 4-stage fraud filter on raw view events → verified-view count → bill at $0.01 × verified views against the hard cap; decide kill/scale reallocation; emit the ROI report; loop back via A2A. *(MVP: live — the demo's heartbeat.)*
- **3 MCP servers** (Cloud Run): `creator-mcp` (synthetic marketplace), `platform-mcp` (mock TikTok metrics + TikTok Shop orders + the **metrics simulator** + `brand-safety.check`), `ledger-mcp` (the $0.01-per-verified-view meter, hard cap, reclaim, decisions/audit log).
- **Intelligence**: Gemini on **Vertex AI** (not AI Studio). **Deployment**: Vertex AI **Agent Engine** *and* a **local ADK `Runner` path** that reproduces the whole end-to-end campaign over the synthetic dataset + simulator with **no billing account** (`PANEL_MOCK_LLM=true` falls back to deterministic canned LLM outputs so a judge with no GCP at all still sees the loop run).
- **The 4-stage fraud filter** (`dedup → watch-time → source-anomaly → attribution`) is a separate, auditable module with deterministic rules + unit tests — the bill is recomputable from the raw event log. (Addresses the self-dealing concern: in production, verified-view counting moves to third-party attestation; in the hackathon, the metrics simulator plays that role and the raw-log recompute is the audit.)

A textual architecture diagram lives in [`PLAN.md`](PLAN.md) (mirrored from the umbrella tracker).

## Track 3 deliverables (Marketplace & Gemini Enterprise)

In `marketplace/`: listing metadata, the **$0.01-per-verified-view metered pricing model** doc (+ minimums), integration/onboarding docs, Gemini-Enterprise-compatibility notes, support/SLA stub — i.e. what a monetizable, Marketplace-listable, Gemini-Enterprise-discoverable agent ships with. (Per the rubric: an **architecture diagram** is required in the submission; A2A interoperability + Agent Engine deployment + Vertex-powered intelligence are Track-3 mandates.)

## Repo layout

```
socialseed-agent/
├── agents/
│   ├── orchestrator/              # ADK root agent + Runner (the campaign state machine)
│   ├── strategist/                # → CampaignStrategy
│   ├── creator-sourcing/          # marketplace search/rank/invite
│   ├── content/                   # briefs / hooks / captions / storyboards + brand-safety
│   ├── publisher/                 # schedule posts / link products (simulated)
│   └── analytics-billing/         # metrics + 4-stage fraud filter + $0.01 meter + kill/scale reallocation + ROI report
├── mcp-servers/
│   ├── creator-mcp/               # synthetic creator/affiliate marketplace
│   ├── platform-mcp/              # mock TikTok metrics + TikTok Shop orders + metrics simulator + brand-safety.check
│   └── ledger-mcp/                # budget ledger: $0.01×verified-views meter, hard cap, reclaim, decisions/audit log
├── simulator/                     # the metrics simulator (Poisson view arrival, watch-time dist, source mix, clicks, GMV, injected fraud; seeded/deterministic)
├── apps/web/                      # hosted front end ("Hire the agent" flow → live campaign console → ROI report card; calls the Agent-Engine agent)
├── marketplace/                   # Track 3: listing metadata, pricing-model doc, integration/onboarding docs, Gemini-Enterprise notes, SLA
├── infra/                         # GCP IaC (Agent Engine, Cloud Run for the MCP servers + ledger, Vertex)
├── scripts/                       # `make demo` (the scripted $300 campaign), `make doctor`, dev helpers
├── docs/                          # architecture diagram, ADRs
├── PLAN.md                        # the full ideation/plan (mirrored from the umbrella tracker)
├── HANDOFF.md                     # session handoff
└── LICENSE                        # Apache-2.0
```

## Plan & status

Full plan: [`PLAN.md`](PLAN.md). Tracking: [`Two-Weeks-Team/hackathon-submissions`](https://github.com/Two-Weeks-Team/hackathon-submissions) → `projects/google-for-startups-ai-agents-challenge/planning/socialseed-agent-ideation.md`, plus the 26-mockup PreviewDD gallery at https://two-weeks-team.github.io/socialseed-agent-gallery/ . Scaffolded 2026-05-13; implementation not started.

## License

[Apache License 2.0](LICENSE).
