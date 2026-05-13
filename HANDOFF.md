# SocialSeed.ing By Agent — Session Handoff

> New session: `cd ~/Documents/GitHub/socialseed-agent` then `/handon` (this file is at repo root).

Last updated: 2026-05-13 KST. **Status: scaffold only — implementation not started.**

## §0 — Two-line summary
A hireable autonomous social-seeding agent for TikTok / TikTok Shop, billed $0.01 per verified view (hard budget cap; 4-stage fraud filter; mandatory #ad). ADK multi-agent (Orchestrator + 5 specialists over A2A) + 3 MCP servers + a metrics simulator + a budget ledger; Gemini on Vertex AI; deployed on Agent Engine + a local ADK Runner path (keyless via `PANEL_MOCK_LLM=true`). Built for the **Google for Startups AI Agents Challenge — Track 3 (Refactor for Marketplace & Gemini Enterprise)** (~2026-06-06/09 KST deadline — confirm via Devpost; Track 1 mechanics kept as fallback). **Greenfield/synthetic data only — completely separate from any production social-seeding system (never touch port 8080, never edit `.env`).**

## §1 — Repo state
- Repo: `Two-Weeks-Team/socialseed-agent` (public, Apache-2.0; created 2026-05-13). Local clone: `~/Documents/GitHub/socialseed-agent/`.
- A 26-mockup PreviewDD gallery (Preview Forge `max` profile) for this idea is published at https://two-weeks-team.github.io/socialseed-agent-gallery/ (repo `Two-Weeks-Team/socialseed-agent-gallery`); cross-panel #1 = "Mission Control" (SRE-style ops console); recommended build = anchor on Mission Control + graft P25's live A2A trace pane + P24's per-step approval/kill-switch + P05's "Hire Mira" entry flow + P09 CLI (local Runner) + P21 landing.

## §2 — Full plan
[`PLAN.md`](PLAN.md) (mirrored from `hackathon-submissions:projects/google-for-startups-ai-agents-challenge/planning/socialseed-agent-ideation.md`). Built from a 3-expert-team analysis. Track 3 confirmed by the user 2026-05-13 → the Marketplace-readiness pack (`marketplace/`) is a central deliverable. Covers: source-grounded constraints, the multi-agent architecture, the social-seeding procedure to automate, the metrics simulator + $0.01 meter + 4-stage fraud filter, the MVP (3 live agents + 2 stubbed-in-graph), the demo (3-min video + local judge-test path), the rubric play (Technical 30 / Business 30 / Innovation 20 / Demo 20), risks, and open decisions.

## §3 — Repo layout
`agents/{orchestrator,strategist,creator-sourcing,content,publisher,analytics-billing}` · `mcp-servers/{creator-mcp,platform-mcp,ledger-mcp}` · `simulator/` · `apps/web/` · `marketplace/` (Track 3) · `infra/` · `scripts/` · `docs/`. All dirs currently `.gitkeep` + a README stub — no implementation yet.

## §4 — Decided (2026-05-13)
- Track = **Track 3 (Refactor for Marketplace & Gemini Enterprise)** confirmed (user override of the expert-team Track-1 recommendation). Marketplace-readiness pack = central deliverable. Track 1 mechanics = fallback.
- Repo slug = `socialseed-agent`.
- Time constraints set aside per user; build order across the team's projects = Qdrant-first (Panelyst, 6/1), then this.

## §5 — Open items
See PLAN.md §10/§11. Highlights: Devpost Team authenticated access + confirm the exact submission deadline (rules PDF gives June 4–11 vs June 11–18); entry as the startup org vs individual; GCP project name & billing owner; AI video generation in/out of scope (currently out — storyboard only); which 2 agents to stub (recommended: Content video + Publisher); simulator fidelity ceiling.

## §6 — Next work
See PLAN.md §11. Build order: get Devpost access + confirm deadline → GCP project + Vertex + Agent Engine + Cloud Run + $500 credits → bootstrap the ADK multi-agent skeleton via the Agents CLI / Agent Starter Pack multi-agent template; wire Gemini-on-Vertex; A2A agent cards for all 5 → synthetic creator-marketplace dataset + `creator-mcp` → `platform-mcp` (mock TikTok metrics + TikTok Shop orders) + the metrics simulator → `ledger-mcp` ($0.01/verified-view meter, hard cap, reclaim, 4-stage fraud filter, decisions log) → wire the 3 core agents end-to-end over the simulator (Strategist, Creator-Sourcing, Analytics-&-Billing; Content + Publisher stubbed-in-graph) → real A2A messaging + ADK callbacks (budget circuit-breaker, per-step approval gate) → deploy to Agent Engine; confirm the keyless local `adk run` path (`PANEL_MOCK_LLM=true`) → build the front end (anchor: Mission Control + graft the A2A trace pane, the approval/kill-switch, the "Hire Mira" entry, the CLI, the landing) → the scripted demo campaign ($300 DTC-skincare story, deterministic) → the **Marketplace-readiness pack** (`marketplace/`) → architecture diagram → README → 3-min video → Devpost writeup mapped to the rubric.

## §7 — Resume prompt
> Working dir: `~/Documents/GitHub/socialseed-agent/` (loaded via `/handon`). Scaffold only — no implementation yet. Read PLAN.md. Track = Track 3 (Refactor for Marketplace & Gemini Enterprise). Hard rules: greenfield/synthetic data only; never touch any production social-seeding system (port 8080, `.env`); separate repo. Stack: ADK multi-agent + MCP + A2A + Agent Engine + Gemini on Vertex AI. Next: [Devpost access / GCP setup / ADK skeleton / MCP servers + simulator + ledger / wire the 3 core agents / front end / Marketplace pack / video]. Note: the team is building Panelyst (Qdrant 6/1) first; this is next.
