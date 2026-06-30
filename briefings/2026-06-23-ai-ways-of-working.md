# AI Ways of Working — Week of June 23, 2026


*Practical AI workflow upgrades for PMs and adjacent roles. What can you adopt this week to be better at your job?*

---

## 🔥 This Week's Top Finds

- **Stop collecting tools — build a layered AI "stack."** The sharpest framing this week comes from the [2026 AI Workflows Playbook for PMs](https://stonewall.dev/blog/ai-workflows-for-product-managers/), which argues you should stop adopting isolated tools and instead architect four layers: a **reasoning layer** (Claude/Gemini/ChatGPT as thinking partners), a **research layer** (Perplexity, NotebookLM, Elicit), an **execution layer** (Linear AI, Notion AI), and an **automation layer** (n8n, Zapier, Make) that stitches the handoffs together. Try it this week: map your three most-repeated tasks to a layer and wire one handoff.

- **PMs are being measured on outcomes, not "AI usage."** [Productside's workflows breakdown](https://productside.com/the-ai-product-management-workflows-2026/) and [InstitutePM's 2026 review](https://www.institutepm.com/knowledge-hub/ai-product-management-2026) both note the shift from activity metrics to impact ("AI-guided onboarding cut time-to-value 40%"). Reframe your next AI experiment around a business metric before you start.

- **Synthetic evals catch bad specs before they hit a sprint.** Run your TAM→SAM→SOM and logic checks through an AI with a hard citation requirement so it flags hallucinated assumptions before the work is committed — a technique highlighted in [Productside's PM workflows guide](https://productside.com/the-ai-product-management-workflows-2026/).

- **Persistent context beats one-off prompting.** Tools like Claude Projects and Google Gems hold product and stakeholder context across multi-stage work instead of starting cold each session — see the [Ultimate AI Workflow Guide for PMs](https://theproductspace.in/blogs/product-fundamentals/the-ultimate-ai-workflow-guide-for-product-managers-in-2026). Spin up one persistent workspace for your current top initiative.

---

## 🛠️ Tools Worth Trying

| Tool | What it does | Best for | Source |
|------|--------------|----------|--------|
| **v0 by Vercel** | Natural-language → working interactive prototypes | PMs/designers validating concepts fast | [PM tools, tested](https://www.prodmgmt.world/resources/ai-tools-for-product-managers) |
| **Bulby** | AI-guided "brainwriting" for structured, bias-resistant ideation | Discovery & ideation sessions | [The Ultimate AI Workflow Guide](https://theproductspace.in/blogs/product-fundamentals/the-ultimate-ai-workflow-guide-for-product-managers-in-2026) |
| **Zapier AI** | Turns copy-paste handoffs between apps into automated multi-step pipelines | Cross-tool automation | [Best AI Productivity Tools 2026](https://aitoolfinder.org/best-ai-productivity-tools-2026/) |
| **Reclaim.ai** | Auto-defends focus time, reschedules tasks around meetings | Calendar Tetris sufferers | [Best AI Productivity Tools 2026](https://aitoolfinder.org/best-ai-productivity-tools-2026/) |
| **Motion AI** | AI auto-prioritizes tasks and builds your daily schedule | Solo prioritization | [15 Best AI Productivity Tools 2026](https://thedigitalprojectmanager.com/tools/best-ai-productivity-tools/) |
| **Uizard Next** | Generates editable prototypes from rough prompts or sketches | PMs sketching flows pre-design | [12 Best AI Tools for PMs](https://www.remotesparks.com/best-ai-tools-for-product-managers/) |

*(Featuring tools not covered last week — Granola, Saner, Gamma, Consensus, and the Every suite were in the June 18 edition.)*

---

## 💡 Techniques & Practices

**Role-based subagent decomposition.** Instead of one mega-prompt, split work across specialized agents with scoped context and permissions — e.g., a Research agent → Writer agent → QA/critique agent → Coordinator that decides when to escalate to a human. The key discipline: define **explicit handovers** (typed input/output, not loose strings) and add a **reflection/critique step** before anything is labeled "final." Frameworks like CrewAI and LangChain Agents make this concrete.

**Quick win for this week:** Take a recurring deliverable (a spec, a competitive scan, a stakeholder update) and split it into a draft agent + a separate critique agent with a checklist. The two-pass approach reliably beats single-shot output.

---

## 👤 AI for Product Management

The [prodmgmt.world "15 AI Tools PMs Use Daily"](https://www.prodmgmt.world/resources/ai-tools-for-product-managers) and [InstitutePM 2026 review](https://www.institutepm.com/knowledge-hub/ai-product-management-2026) converge on a clear message: the PM role is shifting from shipping features to **orchestrating agent workflows**. Concretely, that means owning permission boundaries, failsafes, and escalation paths for AI agents that now diagnose issues, file tickets, and follow up end-to-end. The PMs pulling ahead aren't the ones with the most tools — they're the ones designing the *information environment and guardrails* their agents operate in.

---

## 🌊 Emerging Patterns

- **From tool adoption → workflow architecture.** Every credible source this week frames AI maturity as *how your layers connect*, not which app you opened.
- **Outcome accountability.** "We used AI" is no longer a result. Impact metrics are becoming the unit of measurement for AI-augmented work.
- **Human-in-the-loop is becoming structural**, not optional — built in as a named step (critique/approval agents), not a vibe check at the end.

---

## ⚡ Quick Hits

- Pair **Perplexity/Elicit** (retrieval) directly into your reasoning model to compress days of competitive research into hours — [PM workflow stack](https://stonewall.dev/blog/ai-workflows-for-product-managers/).
- **Zapier AI** turns copy-paste handoffs between your apps into automated pipelines — [Best AI Productivity Tools 2026](https://aitoolfinder.org/best-ai-productivity-tools-2026/).
- **NotebookLM** turns scattered docs into a queryable, cited research base for discovery — [PM tools, tested](https://www.prodmgmt.world/resources/ai-tools-for-product-managers).

---

*Curated from practitioner sources and tool reviews published around June 2026. Reply with what you'd like more (or less) of next week.*
