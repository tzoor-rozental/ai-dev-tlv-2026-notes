# AI Dev TLV 2026 — Hall A research (pre-notes)

Event: AI Dev TLV '26, Sunday 21 Dec 2026, Tel Aviv. One-day, practitioner-only conference (the CFP discouraged product pitches).
Source of truth: https://aidevtlv.com/agenda/ and the per-session pages under https://aidevtlv.com/events/.
Caveat: the agenda page still says time slots "are not final" — confirm order against slide photos.
Venue: not on the official site; a third-party listing (ConferenceGrid) says David Intercontinental, Tel Aviv — unverified.

Abstracts below are paraphrased from the official session pages, collected before the talks. They describe what was *promised*, not what was said.

## Hall A schedule

| Time | Session | Speaker(s) | Lang |
|---|---|---|---|
| 09:00 | Opening words | — | — |
| 09:35 | Keynote: The Agentic Web | Liad Yosef (Co-founder & CTO, Ora) | EN |
| 10:00 | Who's On-Call at 2 A.M.? Putting Autonomous AI Agents in Production Ops | Shira Navot (Principal AI Researcher, UVeye) | HE |
| 10:25 | Why Our Agents Got Worse, and the Repo Structure That Fixed It | Or Rozenzweig (Backend TL, Wix Domains) | EN |
| 10:50 | Build Whatever the Hell You Want | Ido Salomon (creator of MCP-UI, AgentCraft; MCP Apps co-maintainer) | HE |
| 11:15 | The AI Control Plane: The Supply Chain Behind Dark Agent Factories | Oren Melamed (Assoc. Director, AI Transformation Lead, AT&T) | HE |
| 11:45 | Break | | |
| 12:05 | 6 Steps to Heaven: How AI Agents Automated the Designer-Developer Handshake | Nofit Hay (Product Designer, Check Point), Oren Efraim (Tech Leader, ex-Check Point, now HUMAN Security) | HE |
| 12:30 | Engineering Trust at Machine Speed | Vlad Luzin (CTO, BAND) | HE |
| 12:50 | Breaking the Linear Ceiling: Building an Agentic Business | Lior Schachter (CTO, Natural Intelligence) | HE |
| 13:10 | Real-World Prompt Engineering: From Vibes to Metrics | Nir Kaufman (Tech Lead, Tikal) | HE |
| 13:40 | Lunch | | |
| 14:40 | Panel: AI Transformation in R&D – From Writing Code to Orchestrating Autonomous Agents | Boris Dinkevich (mod., CTO Xyte), Amit Porat (CTO Appcharge), May Walter (CTO Hud), Yuval Carmel (VP R&D Twine Security) | HE |
| 15:30 | Taming the AI Coding Bill: Our Journey to Sustainable DevEx | Yarin Ronel (R&D Group Manager, Papaya) | HE |
| 15:50 | Code, Don't Admin: Building a Multi-Agent System to Automate Our Sprint | Dina Matveev (Data Engineer, Zynga) | HE |
| 16:15 | PRs by Non-Devs: How a Non-Technical Revenue Team Shipped Five Production AI Systems | Raziel Amir (AI Evangelist, Revenue, WSC Sports) | HE |

Closing remarks & raffles (16:35) were in Hall B.

## Session abstracts (as promised)

### Keynote: The Agentic Web — Liad Yosef
The web shifts from a place we navigate to an environment where agents act on our behalf. Covers WebMCP and MCP Apps — how sites expose capabilities and UI to agents.

### Who's On-Call at 2 A.M.? — Shira Navot
UVeye inspects 3M+ vehicles/month across global camera sites. Static alert rules couldn't catch nuanced failures (camera drift, stalled lanes, degraded images). They put an LLM agent on call, with existing detectors exposed as tools; it chooses what to check, investigates root cause across logs/storage/metrics, and triggers workflows. Hardest problem: earning enough trust that engineers act on its findings. Promised: architecture, a real catch, tool design.

### Why Our Agents Got Worse — Or Rozenzweig
"Context decay": after ~6 months the agent re-proposed patterns the team had already rejected. AGENTS.md says *where*, skills say *what*, nothing records *why*. Fix at Wix Domains (18+ projects):
- **Design Logs** — immutable, timestamped decision records in the repo, read by the agent before changes.
- **Context-Driven Development** — shared `pm/ dev/ qa/ design-log/` layout for humans and agents; DESIGN → PLAN → EXECUTE → REVIEW loop.
- Honest costs: where it breaks, when logs become noise.

### Build Whatever the Hell You Want — Ido Salomon
AI can build almost anything but pulls output toward the average. How to collaborate with agents on meaningful/creative work, from personal tools to web infrastructure, and push past the average.

### The AI Control Plane — Oren Melamed
Governing the "supply chain" of agent capabilities — MCP servers, skills, models, tools — plus observability and feeding operational data back. Based on AT&T's GenAI program ("dark agent factories" = agents running unattended at scale).

### 6 Steps to Heaven — Nofit Hay & Oren Efraim
Six-step agent pipeline for design→dev handoff at Check Point: from one approved Figma frame an agent generates all interactive states → Git integration → live-data injection → an autonomous Review Agent compares production against design tokens. Claims shorter cycles without the "hallucination trap"; reusable frontend blueprint.

### Engineering Trust at Machine Speed — Vlad Luzin
Human review can't scale to agent output volume. Proposes "loop engineering": shared, persistent structures with checks built in, so trust comes from the system rather than per-PR review.

### Breaking the Linear Ceiling — Lior Schachter
Building an agentic business unit at Natural Intelligence. An "industry brain" connecting shared domain knowledge, agent orchestration and business-outcome feedback, with human experts steering. Early lessons.

### Real-World Prompt Engineering — Nir Kaufman
Code-first: treat prompts as tested software — schemas, evals, metrics. "Prompt whispering gets you a flashy demo; production readiness demands engineering rigor."

### Panel: AI Transformation in R&D
Moving from AI-writes-code to orchestrating autonomous agents across the SDLC: how R&D teams, engineering leadership, processes and tooling change.

### Taming the AI Coding Bill — Yarin Ronel
How Papaya controlled AI coding-assistant spend without hurting developer experience.

### Code, Don't Admin — Dina Matveev
Multi-agent system (LangGraph/LangChain on Vertex AI, Jira) that removes sprint admin at Zynga: real-time risk triage, continuous backlog hygiene (unestimated tickets, ghost bugs, missing AC), estimation from codebase + historical PR data, async sprint summaries.

### PRs by Non-Devs — Raziel Amir
WSC Sports revenue team (no coders) went from buying SaaS to running five production AI systems in under a year: forecasting app with signed immutable snapshots; deck builder replacing a per-seat SaaS; AI BDR with an explainable rubric and human approval gate (10 leads: 4 advanced, 6 correctly rejected, 0 false positives); RFP assistant grounded in a Slack knowledge base; SDK preview tool for prospects. Harness: skills, evals, human gates, "no black box in a decision". Stack: Claude Code, MCPs, Skills, Salesforce, Snowflake Agents, Gemini.

## Cross-cutting themes (expected)
1. **Trust & verification over generation** — on-call agent trust (Navot), loop engineering (Luzin), review agents (Hay/Efraim), human gates (Amir), prompt metrics (Kaufman).
2. **Context is the bottleneck** — design logs / CDD (Rozenzweig), industry brain (Schachter).
3. **Governance & cost** — AI control plane (Melamed), coding bill (Ronel).
4. **Agents beyond coding** — ops, design handoff, sprint admin, revenue teams.
5. **MCP everywhere** — Agentic Web / WebMCP (Yosef), MCP-UI / MCP Apps (Salomon), MCP supply chain (Melamed).
