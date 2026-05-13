<!-- Mirrored from Two-Weeks-Team/hackathon-submissions:projects/google-for-startups-ai-agents-challenge/planning/socialseed-agent-ideation.md . The umbrella copy is the source of truth for planning; this is the in-repo copy. Track = Track 3 (Refactor for Marketplace & Gemini Enterprise), confirmed 2026-05-13. -->

# SocialSeed.ing By Agent — Ideation Record (Google for Startups AI Agents Challenge)

Recorded at KST: `2026-05-12` · Updated `2026-05-12` with user decisions.
Project name: **SocialSeed.ing By Agent** (short: *SocialSeed.ing* / *SocialSeed*).

> Planning/brainstorming record — not a submission claim, not an official source capture. Official facts stay in `../sources/`. User-confirmed decisions are marked `[DECIDED]`; remaining forks are in § "Open decisions".

---

## 1. Source-grounded constraints (from `../sources/`)

| Area | Fact | Source |
|---|---|---|
| Event | Google for Startups AI Agents Challenge — skill contest; build a solution to one of three tracks; framed for **startups solving their own / their customers' business problem**. Every eligible startup that creates a project gets **$500 GCP credits**; total prize pool ~$90,000. | `official_rules_pdf.txt`, `designed_guide_pdf.txt` |
| Submission deadline | Intake board records `2026-06-06 09:00 KST`. The rules PDF gives the Judging Period two ways ("June 4–11, 2026" in the JUDGING section vs "June 11–18, 2026" elsewhere); "Winners announced on or around June 22, 2026 (10:00 AM PT)". **Confirm the exact submission close from the Devpost page** (currently access-gated — `access-report.md`). | `official_rules_pdf.txt`, `MAY-2026-TRACKING.md` |
| Region | Open to everyone except a sanctioned-country list (incl. North Korea); **South Korea is eligible** → **APAC** regional prize bucket. | `official_rules_pdf.txt` |
| Tracks | **Track 1 Build** — net-new agent, ADK (or OSS like LangChain/CrewAI), use **MCP** to connect external tools and act autonomously. **Track 2 Optimize** — harden an existing agent. **Track 3 Refactor** — refactor an existing agent for **Google Cloud Marketplace & Gemini Enterprise**; explicit architectural mandates: Vertex-powered intelligence (Gemini, or 3rd-party LLM via Vertex AI), **A2A interoperability**, deploy on **Agent Engine**, migrate to / meet **Gemini Enterprise** requirements, be **Marketplace-listing-ready**. | `official_rules_pdf.txt` |
| Mandatory tech (all tracks) | Intelligence = Gemini API **or** a third-party LLM **exclusively via Vertex AI** (Gemini on AI Studio is *not* credit-eligible). Orchestration = **ADK** or a supported OSS framework. Designed guide pushes: multi-agent design with ADK, deploy on **Agent Engine**, articulate the business case, include an **architecture diagram**. Bootstrap via the **Agents CLI** / **Agent Starter Pack** multi-agent templates. | `official_rules_pdf.txt`, `designed_guide_pdf.txt` |
| Judging | Technical Implementation **30%** (clean/efficient/documented code; effective use of ADK core concepts) · Business Case **30%** (compelling problem; impact on the startup/customers) · Innovation & Creativity **20%** · Demo & Presentation **20%** (clear problem; effective demo + docs; explained ADK/tools usage; **architecture diagram included**). | `official_rules_pdf.txt` |
| Prizes | Overall Grand: $15,000 + $10,000 GCP credits + perks (×1). **Best of each theme** (Build / Optimize / Refactor): $10,000 + $7,500 credits (×3). **Regional winners** (APAC & EMEA): $5,000 + $2,500 credits (×2). One prize max per project. | `official_rules_pdf.txt`, `designed_guide_pdf.txt` |
| Judge testing | Judges must be able to access a working project for testing → a **local ADK `Runner` path must work** without a billing account, in addition to the Agent Engine deployment. | `official_rules_pdf.txt` |

Planning implication: Tech 30 + Demo 20 = 50% rewards a *visible, well-documented ADK multi-agent + MCP + architecture diagram*. Business Case 30% is naturally strong (real revenue model for a real startup). Innovation 20% comes from the **performance-priced autonomous workforce** framing — "hire the agent, pay per view". Target: a **theme winner ("Best of Build" or "Best of Refactor")** and/or **APAC regional**; Grand Prize is the ceiling, not the plan.

---

## 2. The concept (one paragraph)

**SocialSeed.ing By Agent is a hireable, fully autonomous social-seeding workforce for TikTok and TikTok Shop.** A brand "hires the agent" with a product and a budget; the agent then runs the entire seeding-campaign loop on its own — strategy → creator sourcing → briefs/AI-assisted assets → publishing → measurement → reallocation → reporting — and the brand is billed **$0.01 per delivered, verified view** (performance pricing, hard budget cap). It is an **ADK multi-agent system**; tools (creator marketplace, TikTok/TikTok Shop, analytics, billing) are exposed over **MCP**; agents coordinate via **A2A**; reasoning runs on **Gemini via Vertex AI**; the system deploys on **Agent Engine** and is architected to be **Gemini-Enterprise-compatible and Google-Cloud-Marketplace-listing-ready** from day one. `[DECIDED]` core deliverable = **hybrid: marketplace-first orchestration of human micro-creators + AI-generated briefs/captions/assets**.

Why this is a real AI-agents story (not "an LLM with a UI"): the value *is* the autonomy + the closed measurement loop + the incentive-aligned price. A human social-seeding team does exactly these steps; the agent replaces the team and prices itself on the outcome it produces — which is also exactly the kind of packaged, monetizable agent a Marketplace listing wants.

---

## 3. Track choice & positioning `[DECIDED 2026-05-13: Track 3 — Refactor for Marketplace & Gemini Enterprise — confirmed primary]`

> User confirmed Track 3 as the primary, overriding the 3-expert-team recommendation to flip to Track 1 (the teams argued "greenfield → refactor framing is weak"). Implication: **the Marketplace-readiness pack is now a central, non-optional deliverable**, not cheap insurance. Frame the submission as "we run social seeding for brands today; this is the refactored, Marketplace-listable, Gemini-Enterprise-compatible, A2A-interoperable autonomous version, deployed on Agent Engine." Mandates to satisfy (Track 3): Vertex-powered intelligence (Gemini) ✓, **A2A interoperability** ✓, deploy on **Agent Engine** ✓, **Gemini Enterprise compatibility** (build it), **Marketplace-listing-ready** (listing metadata, the $0.01/verified-view metered pricing model doc, integration/onboarding docs, support/SLA). Realistic prize: Best-of-Refactor theme ($10k+$7.5k credits — less crowded than Build) and/or APAC regional ($5k). Keep Track 1 mechanics as the always-valid fallback if a Track-3 mandate slips.

- **Build it net-new, but architect to Track 3's mandates from day 1** (now the plan of record, not a contingency):
  - **Track 1 (Build)** — the safe framing: net-new ADK agent using MCP to reach external tools. Always satisfiable.
  - **Track 3 (Refactor for Marketplace & Gemini Enterprise)** — the *upside* framing the user wants to pursue: package the same system as a Marketplace-listable, Gemini-Enterprise-compatible agent. Track 3's prompt assumes "an existing, functional agent" — so the play is: build the working agent early (week 1–2), then the last week is a genuine **refactor pass to meet the mandates** (Vertex intelligence ✓, A2A ✓, Agent Engine deploy ✓, Gemini Enterprise compatibility, Marketplace listing artifacts: agent/SaaS listing metadata, pricing, integration docs, support terms). That refactor pass *is* the Track 3 story.
  - Decision rule: if ~1 week before the deadline the Marketplace-readiness artifacts are solid → submit to **Track 3** (less crowded than Build; "monetizable asset" matches the per-view model perfectly). Otherwise → submit to **Track 1**.
- **Region: APAC.**
- **Entry as the startup org vs. an individual** — still open (see § Open decisions). Org entry strengthens the Business Case axis.

---

## 4. Multi-agent architecture (ADK)

Root orchestrator (ADK `Runner` + coordinator agent) drives five specialist sub-agents that talk over **A2A**; each sub-agent's external capabilities are **MCP tools**; LLM calls go to **Gemini on Vertex AI**; the multi-agent system deploys on **Agent Engine** (and runs locally via the ADK `Runner` for judge testing).

| # | Agent | Job | Key MCP tools | MVP status |
|---|---|---|---|---|
| 1 | **Strategist** | Brand brief + product → seeding strategy: target audiences, hook angles, creator personas, content formats, posting cadence, success metric. | — (Gemini reasoning + RAG over brand/product context) | **MVP core** |
| 2 | **Creator Sourcing** | Query the creator marketplace (synthetic dataset, TikTok-Creator-Marketplace-shaped) + TikTok Shop affiliate marketplace; rank micro-creators by fit/price/past performance; assign briefs / negotiate terms. | `creator-market.search`, `creator-market.invite`, `tiktokshop.affiliate.invite` | **MVP core** (marketplace = synthetic, real schema) |
| 3 | **Content** | Per-creator brief generation, hook variants, captions, hashtags, AI script/storyboard drafts; brand-safety + TikTok Community Guidelines + mandatory **#ad / branded-content disclosure** baked in. | `brand-safety.check`, `asset.generate` (script/storyboard; video gen optional) | **MVP: briefs/captions/hooks live; video assets stubbed** |
| 4 | **Publisher / Ops** | Schedule posts (creator hand-off or owned accounts), attach TikTok Shop product links / affiliate codes, track post status. | `tiktok.schedule_post`, `tiktokshop.link_product` | **MVP: simulated** |
| 5 | **Analytics & Billing** | Pull view / watch-time / engagement / click / GMV metrics; **fraud-filter views** (dedup, watch-time threshold, source-anomaly, attribution check); compute the **$0.01 × verified-views** bill against the budget ledger; decide reallocation (kill losers, scale winners); report to the brand; loop back to Strategist. | `tiktok.metrics`, `tiktokshop.orders`, `ledger.charge` | **MVP core** (metrics from a seeded simulator) |

Supporting services:
- **Budget ledger / billing service** (Cloud Run) — brand pre-funds; meter spend at $0.01/verified-view; hard stop at cap. The artifact that makes the Business Case concrete and demoable.
- **MCP server(s)** (Cloud Run) — one wrapping the **synthetic creator marketplace** (real-ish schema), one wrapping **mock TikTok / TikTok Shop** endpoints with realistic seeded metrics/orders. No connection to any production system.
- **Metrics simulator** — realistic per-post view/click/GMV time series so the loop + the bill run end-to-end without live TikTok access.
- **Marketplace-readiness pack** (Track 3) — listing metadata, pricing-model doc ($0.01/view + minimums), integration/onboarding docs, Gemini Enterprise compatibility notes, support/SLA stub.

**Architecture diagram** (rubric requirement): clean SVG/PNG — brand → Orchestrator → {5 agents over A2A} → MCP tools → {synthetic creator marketplace, TikTok mock APIs, ledger} → metrics loop → brand report; annotate Vertex/Gemini, Agent Engine, Cloud Run. Put it in the README and the video.

---

## 5. Data & infrastructure stance `[DECIDED: fully greenfield]`

- **No reuse of the existing `social-seeding-backend`.** The hackathon project uses a **schema-faithful synthetic dataset** for creators and metrics. Clean, self-contained, judge-reproducible.
- Standing safety rules anyway (the user runs a real social-seeding production system): the hackathon project is a **separate new repo**; **never touch the production server** (port `8080` — user-controlled only); no production credentials anywhere; `.env.example` only; the test environment (`.env.test`, port `8081`) and dashboards (port `9001`) are also out of scope.
- GCP: a new project (e.g., `socialseed-agent-challenge`), the $500 challenge credits, Vertex AI + Agent Engine + Cloud Run. No org attachment (per the designed guide's setup steps).

---

## 6. The pricing model — "$0.01 per verified view" (the Business Case)

- Brand deposits a budget (demo: **$300**). The agent runs until verified-views × $0.01 = budget, or the campaign window ends.
- A "view" counts only if it passes the **fraud filter**: deduplicated viewer, minimum watch-time threshold, not from a flagged/anomalous source, attributable to an agent-managed post. (MVP: simplified rules over the simulator; the *design* of the filter is what's judged.)
- The agent **reallocates continuously**: 24–48h after launch it kills the bottom performers and reroutes remaining budget to the top creators/hooks; logs every decision.
- **Brand-facing report**: verified views delivered, actual CPV, clicks to TikTok Shop, GMV / orders attributed, creators used, full spend ledger — a clean ROI statement a founder/LP understands in seconds.
- For Track 3, this *is* the Marketplace pricing model — a packaged, metered, monetizable agent.
- Address in the writeup (not the demo): unit economics — cost to *deliver* a verified view (creator pay + compute + platform fees) vs the $0.01 charged; is the margin real or is $0.01 an anchor/loss-leader? Have a credible answer.

---

## 7. MVP scope (before submission)

Time budget: the **Gemma 4 Good Hackathon was dropped (2026-05-12)**, so this is the team's #2 priority after Reddit/vibe-mod; ~3 weeks to the (to-confirm) ~June 5 deadline. Weeks 1–2 = build the working agent; week 3 = Track 3 refactor pass + demo/video/writeup.

**Must build:**
1. ADK multi-agent skeleton: Orchestrator + Strategist + Creator Sourcing + Analytics & Billing live; Content + Publisher present in the graph but stubbed. Runs locally via ADK `Runner` **and** deployed on **Agent Engine**. A2A between agents. Gemini on Vertex AI.
2. MCP server(s): synthetic creator marketplace (real-ish schema) + mock TikTok metrics / TikTok Shop orders.
3. Budget ledger / billing service (Cloud Run): $0.01-per-verified-view meter + hard cap + reallocation trigger.
4. Metrics simulator: realistic per-post view/click/GMV time series.
5. One scripted end-to-end demo campaign (§ 8).
6. Architecture diagram; README with setup + ADK explanation; **3-minute demo video**; Devpost writeup mapped to the rubric.
7. (Track 3) Marketplace-readiness pack: listing metadata, pricing doc, integration/onboarding docs, Gemini Enterprise compatibility notes.

**Out of scope for MVP:** live TikTok / TikTok Shop API integration (approval-gated — document as a deployment step), real creator payments, anything touching the existing social-seeding production stack, AI video generation (script/storyboard only; video stubbed).

---

## 8. Demo story (3-minute video outline)

1. A small DTC skincare brand sells on TikTok Shop, wants views, has no time/team for influencer ops.
2. They open SocialSeed.ing, drop in the product + brand voice, set a **$300** budget, click **Hire**.
3. The agent works autonomously on screen: Strategist drafts the seeding plan → Sourcing pulls 12 micro-creators from the marketplace and assigns tailored briefs → Content writes 12 hook variants + captions with **#ad** disclosure (+ storyboard drafts) → Publisher schedules the posts (simulated) → Analytics watches the numbers.
4. 24h jump: the agent kills 4 underperformers, reroutes budget to 3 winners, logs the decision.
5. Campaign close at the $300 cap: report card — **~30,000 verified views, ~1,400 clicks to TikTok Shop, $X GMV, $0.0100 actual CPV**, full spend ledger.
6. Pull back to the architecture: ADK multi-agent on Agent Engine, A2A between agents, MCP tools, Gemini on Vertex AI, reproducible run logs — and (if Track 3) the Marketplace listing + pricing. End line: *"You don't manage a campaign. You hire the agent and pay for the views it delivers."*

Label simulated data as simulated; don't claim live posting or real GMV unless shown.

---

## 9. Risks & mitigations

| Risk | Mitigation |
|---|---|
| TikTok / TikTok Shop APIs are approval-gated | Use mock endpoints seeded with realistic data for the hackathon; document production integration as a deployment step, not a dependency; be transparent in the writeup. |
| "$0.01/view" invites view fraud | Ship a real (if simplified) fraud-filter **design** — dedup, watch-time threshold, source-anomaly detection, attribution check; never count raw impressions; explain it. |
| Auto-generated/auto-posted content vs TikTok ToS / branded-content rules | Content agent enforces TikTok Community Guidelines checks + mandatory #ad / branded-content disclosure; MVP defaults to creator hand-off, not fully synthetic auto-posting. |
| Track 3's "existing agent" premise vs. our greenfield build | Build the working agent in weeks 1–2 so the week-3 Marketplace/Gemini-Enterprise refactor is a *genuine* refactor; keep Track 1 as the always-valid fallback; decide at submission. |
| Multi-agent ADK + Agent Engine + A2A learning curve | Bootstrap from the **Agents CLI** / **Agent Starter Pack** multi-agent template (per the designed guide); don't hand-roll orchestration. |
| Touching the production social-seeding system | Hard rules in § 5: separate repo, synthetic data, no prod creds, never port 8080, never `.env`. |
| Scope creep (5 agents, real integrations, video gen) | MVP = 3 live agents + 2 stubs + simulators; integrations mocked; video stubbed; loop + bill must work end-to-end over the simulator. |
| Devpost page access-gated → exact deadline/extra rules unknown | Get authenticated Devpost Team access early; plan to the conservative ~June 5 close until confirmed; capture hidden pages into `../sources/`. |

---

## 10. Open decisions (still need the user's call)

1. **Final track** — auto-decided at submission per the § 3 rule (Track 3 if the Marketplace-readiness pack is solid, else Track 1). Confirm the rule is acceptable.
2. **Entry as the startup org vs. an individual** on Devpost. (Org → stronger Business Case; needs Devpost Team org access.)
3. **GCP project name / billing owner** — who owns the GCP account used for the $500 credits + Vertex/Agent Engine.
4. **AI video generation in scope?** — currently *no* (script/storyboard only). Revisit only if weeks 1–2 finish early.
5. **Repo name slug** — `Two-Weeks-Team/socialseed-agent`? `socialseed-ing`? `socialseeding-by-agent`?

Resolved: core deliverable = hybrid (marketplace-first + AI briefs/assets) ✓ · data = fully greenfield synthetic ✓ · name = "SocialSeed.ing By Agent" ✓ · Track 3 = under active consideration ✓.

---

## 11. Next work

> **PreviewDD done (2026-05-12)**: ran Preview Forge `max` profile (26 advocates + 4 panels) → 26 self-contained mockups + 26-card gallery in `../previewdd/runs/r-20260512T105627/` (`mockups/gallery.html`). Cross-panel #1 = **P02 "Mission Control"** (the-ops-veteran — SRE-style ops console: health board, verified-view ledger w/ per-post fraud verdicts, budget circuit-breaker + PAUSE-ALL, audit log); single-panel winners P05 "Hire Mira" (UP), P24 Approval Mode (RP), P09 CLI (TP), P21 landing/checkout (BP). 6 mitigations in `runs/r-20260512T105627/mitigations.json` — chiefly MIT-1 (high): an agent that both publishes #ad content under the brand AND self-attests the views it bills on = TikTok branded-content/automation-ToS + FTC exposure + self-dealing → verified-view counting must be auditable from raw logs (3rd-party attestation for real deployment; hackathon stays mock-TikTok + synthetic data). Run stopped at Gate H1 by choice — no preview locked, no SpecDD/TestDD yet. **When building, anchor the spec on P02's surface but graft in P24's per-step-approval + kill-switch (MIT-3) and P25's live A2A agent-trace pane (MIT-4) so the ADK/A2A/MCP stack is visible for the Technical-30% rubric.**

1. Confirm the § 10 items (esp. org-vs-individual, GCP owner, repo slug).
2. Create the repo (`Two-Weeks-Team/<slug>`), Apache-2.0, with `.env.example`, README skeleton, the § 5 production-safety rules pinned at the top, and a `HANDOFF.md`.
3. Stand up the GCP project + Vertex AI + Agent Engine; redeem the $500 challenge credits.
4. Bootstrap the ADK multi-agent skeleton via the Agents CLI / Agent Starter Pack multi-agent template; wire Gemini-on-Vertex; A2A between agents.
5. Build the synthetic creator-marketplace dataset + the `creator-market` MCP server; build the mock TikTok metrics / TikTok Shop MCP server.
6. Build the budget ledger + metrics simulator; implement the $0.01-per-verified-view meter + reallocation trigger.
7. Wire the 3 core agents end-to-end over the simulator; stub Content/Publisher in the graph.
8. Deploy on Agent Engine; confirm the local ADK `Runner` path works for judges.
9. (Week 3) Track 3 refactor pass: Marketplace listing metadata, pricing doc, integration/onboarding docs, Gemini Enterprise compatibility notes; A2A discoverability polish.
10. Architecture diagram → README → 3-minute video → Devpost writeup mapped to the rubric (Tech 30 / Business 30 / Innovation 20 / Demo 20). Decide final track.
11. Get authenticated Devpost Team access; capture hidden pages into `../sources/`; confirm the exact submission deadline.
