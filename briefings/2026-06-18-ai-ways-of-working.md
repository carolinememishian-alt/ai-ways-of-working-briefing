# AI Ways of Working — Week of June 18, 2026


---

## 🔥 This Week's Top Finds

- **Context engineering is the new PM superpower** — Forget prompt engineering. Shopify's Tobi Lütke now [requires employees to demonstrate context engineering proficiency before requesting headcount](https://aiinasia.com/guides/context-engineering-the-ai-skill-that-replaced-prompt-engineering). The shift: stop tweaking individual prompts, start designing the *entire information environment* your AI sees — memory, tools, state, and retrieval. [Andrej Karpathy](https://blog.getzep.com/what-is-context-engineering/) calls it "the art of filling the context window with just the right information for the next step."

- **OpenAI Codex is now a PM tool, not just a coding tool** — The [June 2 expansion](https://openai.com/index/codex-for-every-role-tool-workflow/) added role-specific plug-ins for Product Design, Data Analytics, Creative Production, and Sales. The new "Sites" feature lets you build interactive dashboards and scenario planners from natural language — no code required. Non-programmers are 20% of users and growing [3× faster](https://techcrunch.com/2026/06/02/openai-launches-new-codex-tools-for-white-collar-work/) than devs.

- **Ethan Mollick warns: stop "setting time on fire" customizing AI workflows** — In his latest [One Useful Thing](https://www.oneusefulthing.org/) post, Mollick argues teams are over-customizing AI setups and losing productivity. His advice: build *standardized, repeatable* prompt libraries, A/B test AI assistants on concrete tasks, and track real output quality — not just how cool the setup feels.

- **Elena Verna: "Your AI strategy has a trust problem, not a tooling problem"** — In her [June 5 post](https://www.elenaverna.com/archive), Verna argues the biggest gap in AI adoption isn't better tools — it's building organizational trust, empowerment, and a culture of experimentation. PMs take note: your adoption challenges may be people problems, not tech problems.

- **Dan Shipper's "Every" runs a 25-person company on 4 AI agents** — The [Chain of Thought](https://every.to/@danshipper) newsletter documents how Every uses custom AI agents for prioritization, note-taking, goal tracking, and growth — with sample prompts you can replicate. Shipper describes the shift from the "knowledge economy" to the ["allocation economy"](https://every.to/chain-of-thought/the-knowledge-economy-is-over-welcome-to-the-allocation-economy) where directing AI matters more than doing the work yourself.

---

## 🛠️ Tools Worth Trying

| Tool | What It Does | Best For | Pricing |
|------|-------------|----------|---------|
| **[Granola](https://www.granola.ai)** | Botless AI meeting notes — listens from your device, [enhances your rough notes with transcript context](https://www.granola.ai/blog/ai-notes-product-managers) | PMs doing discovery/interviews | Free / $14/mo |
| **[Saner.AI](https://www.saner.ai)** | AI "second brain" — [auto-organizes notes, emails, and tasks](https://www.saner.ai/blogs/best-ai-tools-for-knowledge-workers) across all your apps; natural language search | Anyone drowning in info scatter | Free / $8-20/mo |
| **[OpenAI Codex Sites](https://openai.com/index/codex-for-every-role-tool-workflow/)** | Build interactive dashboards, scenario planners, launch hubs from natural language | PMs, Strategy, Analysts | Included with Codex |
| **[Gamma](https://gamma.app)** | AI-generated presentations from text prompts in seconds | Anyone who hates PowerPoint | Freemium |
| **[Consensus](https://consensus.app)** | AI-summarized research with [verifiable citations from scientific literature](https://www.saner.ai/blogs/best-ai-tools-for-knowledge-workers) | Evidence-based decision-making | Freemium |
| **[Every's AI Apps](https://every.to/)** | Suite: Spiral (writing), Cora (email), Monologue (dictation), Sparkle (file org), Plus One (Slack AI) | Knowledge workers wanting an integrated AI stack | Subscription |

---

## 💡 Techniques & Practices

### Context Engineering: The Skill That Replaced Prompt Engineering

The game has shifted. [Context engineering](https://www.taskade.com/blog/productize-context-engineering) is about designing the full information environment an AI operates in — what memory, tools, state, and retrieval it has access to. Here's how to apply it this week:

1. **Build a "product context doc"** — a living document with your product area, user personas, OKRs, and quality bar. Paste it into every AI conversation instead of re-explaining your world each time.
2. **Create reusable prompt templates** with parameters: `"As a PM on [product], given [user segment + context], draft [output type] that addresses [goal]"`
3. **Save your best-performing prompts** as team assets — treat them like shared code. Simon Willison's [Agentic Engineering Patterns](https://grokipedia.com/page/Agentic_Engineering_Patterns) project documents this for engineering; the same applies for PM work.
4. **Use Claude Projects or ChatGPT Projects** to create persistent, team-shared "contexts" — [avoid re-explaining your world every sprint](https://www.institutepm.com/knowledge-hub/best-ai-pm-newsletters).

### Ethan Mollick's Workflow Discipline Framework

From [One Useful Thing](https://www.oneusefulthing.org/): Stop endlessly configuring AI. Instead:
- **Standardize**: Build repeatable prompt libraries that survive model changes
- **Measure**: A/B test AI assistants on concrete business tasks — track leading *and* lagging indicators
- **Budget for switching costs**: Hidden productivity costs appear when teams adopt new tools. Factor them in.

### Simon Willison's "Agentic Engineering Patterns"

Willison's [open-source guide](https://grokipedia.com/page/Agentic_Engineering_Patterns) documents structured patterns for working with AI coding agents. The standout: **Red/Green TDD with agents** — write a failing test, prompt the agent to write code that passes it, verify. This keeps AI-generated code reliable and succinct. The pattern applies beyond engineering — PMs can use the same "define success criteria first, then let AI generate" approach for PRDs, research summaries, and competitive analyses.

---

## 👤 AI for Product Management

- **PRD co-authoring with few-shot examples**: PMs using [Notion AI](https://www.notion.so) and Claude to draft specs, feeding existing PRDs as examples. AI surfaces edge cases and missing acceptance criteria you hadn't considered.

- **Elena Verna's AI growth playbook**: On [Lenny's Podcast](https://www.lennysnewsletter.com/p/the-new-ai-growth-playbook-for-2026-elena-verna), Verna reveals that only 30-40% of classic SaaS playbooks apply to AI products — you need to "re-find PMF every 3 months." She advocates shipping [Minimum Lovable Products](https://www.growthtalent.org/insights/elena-verna-on-why-100m-arr-doesn-t-mean-you-have-product-market-fit) (not MVPs) and making activation happen inside the AI workflow itself.

- **Automated competitive intelligence**: [Crayon AI](https://www.crayon.co) now tracks competitors continuously — PMs get daily briefings without manual research. Teams report saving 3-5 hours/week on competitive analysis.

- **Lenny's latest deep-dive**: How to design [AI agent loops with schedules, goals, and subagents](https://app.sandhill.io/feeds/lenny-s-newsletter-0adf4798-fde3-474a-b798-340d58258eee). Key insight for PMs: think of AI agents as persistent loops (like sprint cadences), not one-shot tools.

- **Reforge on AI evals**: Their latest piece argues [AI evals aren't optional anymore](https://www.reforge.com/blog) — rigorous evaluation of AI outputs is now table stakes for product teams. If your team ships AI features without structured eval, you're flying blind.

---

## 👤 AI for Design

- **Figma AI prompt-to-prototype**: Describe a product idea in natural language → Figma generates interactive prototypes you can [test immediately](https://www.figma.com). Days of iteration compressed to minutes.

- **Automated accessibility audits**: Figma's AI now auto-flags contrast issues, inconsistent spacing, and accessibility gaps in real-time.

- **AI-powered user research at scale**: [Maze AI](https://maze.co) conducts automated usability tests, transcribes sessions, and synthesizes findings into actionable reports — friction points surfaced without manual analysis.

---

## 👤 AI for Engineering

- **Vibe coding goes mainstream**: Engineers describe features conversationally and iterate — ["Can you make this more concurrent?" "Add audit logging."](https://goalsandprogress.com/ai-productivity-tools-2026/) Skill is shifting from writing code to writing effective intent.

- **Prompt libraries as team assets**: Engineering teams saving successful prompts as [reusable templates](https://www.aitooldiscovery.com/guides/ai-productivity-tools-2026), treating prompt quality as seriously as code quality.

- **Simon Willison's code economics insight**: Generating code is now ["free and instant"](https://simonwillison.net/tags/ai/) — it's disposable and regenerable. This changes how workflows are automated: more things can be generated and retried on demand.

---

## 👤 AI for Strategy/Ops

- **AI scenario planning**: Strategy teams using [Miro AI](https://miro.com) (now merged with Reforge) to run multi-scenario "war games" — testing strategic bets with AI-generated market simulations.

- **Process mining with AI**: [Celonis](https://www.celonis.com) and UiPath using AI to identify process bottlenecks from digital traces — Ops teams finding 20-30% efficiency gains in workflows they thought were already optimized.

- **Real-time competitive dashboards**: [AlphaSense and Crayon](https://www.crayon.co) generate AI-summarized competitive briefs automatically — no more quarterly reviews that are stale before they ship.

---

## 📡 From the Sources You Follow

### Lenny's Newsletter
Latest posts cover [AI agent design patterns](https://app.sandhill.io/feeds/lenny-s-newsletter-0adf4798-fde3-474a-b798-340d58258eee) (schedules, goals, subagents), a [Claude Fable 5 review](https://substaker.com/newsletter/lennys-newsletter), and community wisdom on how AI is changing product operating models. His Elena Verna episode on the [new AI growth playbook](https://www.lennysnewsletter.com/p/the-new-ai-growth-playbook-for-2026-elena-verna) is a must-listen.

### Elena Verna (Growth Scoop)
Two standout June posts: ["Your AI Strategy Has a Trust Problem"](https://www.elenaverna.com/archive) (June 5) on organizational trust as the real AI adoption barrier, and ["Cowboys and Farmers"](https://www.elenaverna.com/) (June 2) on hiring builders vs. operators for AI-native teams.

### Reforge Blog
Reforge was [acquired by Miro](https://miro.com/blog/reforge-joins-miro-team/) in March 2026. Recent content focuses on [AI evals for product teams](https://www.reforge.com/blog) and an "AI Prototyping Mastery Ladder" of 15 essential skills. The PM role is being redefined as ["orchestrating AI workflows"](https://www.institutepm.com/knowledge-hub/ai-product-management-2026) rather than managing isolated features.

### One Useful Thing (Ethan Mollick)
Latest: ["What it feels like to work with Mythos"](https://www.oneusefulthing.org/) — exploring how the relationship with AI is evolving beyond raw capabilities. Key practical advice: build standardized, repeatable workflows; stop over-customizing.

### Simon Willison
[Agentic Engineering Patterns](https://grokipedia.com/page/Agentic_Engineering_Patterns) project is the go-to guide for structured AI agent workflows. Observation: code generation is now ["free and instant"](https://simonwillison.net/tags/ai/) — changing the economics of what's worth automating.

### Every / Chain of Thought (Dan Shipper)
Running a company on [4 AI agents](https://every.to/@danshipper). The shift from "knowledge economy" to ["allocation economy"](https://every.to/chain-of-thought/the-knowledge-economy-is-over-welcome-to-the-allocation-economy). Every's own AI apps (Spiral, Cora, Monologue) are built from internal workflow experiments.

---

## 🌊 Emerging Patterns

1. **The "Allocation Economy" is here** — Dan Shipper's framing is catching on: your ability to *direct and orchestrate AI* is now more valuable than doing the work yourself. PMs who master this will outperform those who just "use AI tools."

2. **Context > Prompts**: The shift from prompt engineering to context engineering is the biggest workflow mindset change of 2026. Build reusable context environments, not better one-off prompts.

3. **AI is eating the "glue work"**: Meeting notes, status updates, competitive research, stakeholder summaries — the connective tissue of PM work is increasingly automated. PMs leaning into this reclaim 5-10 hours/week for strategic thinking.

4. **Standardize before you customize**: Ethan Mollick's warning — teams are "setting time on fire" with bespoke AI setups. Build repeatable, model-agnostic workflows first. Customize later.

5. **The lean AI stack wins**: The most productive professionals run 3-4 tools, not 15. One for reasoning (Claude/ChatGPT), one for meetings (Granola/Fireflies), one for automation (Codex/Zapier), one for knowledge (Saner/Notion AI).

---

## ⚡ Quick Hits

- **[Fireflies.ai](https://fireflies.ai)** hit 90%+ transcription accuracy and now auto-assigns action items to your CRM.
- **Reforge + Miro** merger means [PM frameworks + visual collaboration](https://miro.com/blog/reforge-joins-miro-team/) are converging — watch this space.
- Teams using AI tools report [45% greater productivity and save 9+ hours/week](https://www.saner.ai/blogs/best-ai-tools-for-knowledge-workers) — the ROI case is no longer theoretical.
- **[Everyday AI Podcast](https://www.institutepm.com/knowledge-hub/best-ai-pm-podcasts)** is worth subscribing to for daily, practical AI workflow tips.

---

*Sources: [Lenny's Newsletter](https://www.lennysnewsletter.com) · [Elena Verna](https://www.elenaverna.com) · [One Useful Thing](https://www.oneusefulthing.org) · [Simon Willison](https://simonwillison.net) · [Every](https://every.to) · [Reforge](https://www.reforge.com/blog) · [Institute of PM](https://www.institutepm.com) · [TechCrunch](https://techcrunch.com) · [OpenAI](https://openai.com) · [Granola](https://www.granola.ai) · [Saner.AI](https://www.saner.ai) · [Crayon](https://www.crayon.co) · [Maze](https://maze.co)*

*This briefing curates the most actionable AI workflow upgrades for PMs and adjacent roles. Items are ranked by actionability, impact, and practitioner credibility. Pure industry news is excluded unless it has direct workflow implications.*
