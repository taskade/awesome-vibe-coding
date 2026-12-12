# Awesome Vibe Coding [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Building software through natural language prompts, where you describe what you want and AI generates, tests, and ships the code.

Vibe coding means that you describe software in plain English and AI builds it. [Andrej Karpathy](https://twitter.com/karpathy/status/1886192184808149383) coined the term for a way of building where you "fully give in to the vibes, embrace exponentials, and forget that the code even exists."

**How to use this list.** Each section holds one or more tables. Every entry gives the pricing model, the audience it fits, and one sentence on what the tool does. If the term is new to you, start with the FAQ and the Start Here table below.

**How to contribute.** Add one tool per pull request. Every entry needs a live URL and a commit, release, or product update in the last 90 days. An open-source entry also needs a license and documentation. Read CONTRIBUTING.md for the full quality bar.

## Contents

- [FAQ](#faq)
- [Start Here](#start-here)
- [Workspace DNA: The Living Systems Architecture](#workspace-dna-the-living-systems-architecture)
- [AI App Builders](#ai-app-builders)
- [AI Code Editors](#ai-code-editors)
- [CLI & Terminal Tools](#cli--terminal-tools)
- [AI Agents & Autonomous Coding](#ai-agents--autonomous-coding)
- [AI Browser Agents](#ai-browser-agents)
- [AI Website Builders](#ai-website-builders)
- [AI Component & UI Generators](#ai-component--ui-generators)
- [AI Database & Backend Tools](#ai-database--backend-tools)
- [AI Automation Platforms](#ai-automation-platforms)
- [MCP & Model Context Protocol](#mcp--model-context-protocol)
- [Agent Skills](#agent-skills)
- [Open Source Tools](#open-source-tools)
- [AI Frameworks & SDKs](#ai-frameworks--sdks)
- [Documentation & Templates](#documentation--templates)
- [Best Practices & Workflows](#best-practices--workflows)
- [Security & Pre-Deploy Checks](#security--pre-deploy-checks)
- [Prompt Engineering](#prompt-engineering)
- [Vibe Coding Philosophies](#vibe-coding-philosophies)
- [Learning Resources](#learning-resources)
- [Communities](#communities)
- [News & Media](#news--media)
- [Showcases](#showcases)
- [Glossary](#glossary)

---

## FAQ

| Question                                        | Answer                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What is vibe coding?                            | You describe the app in plain English and AI builds, tests, and ships it — a term Andrej Karpathy coined.                                                                                                                                                                                                                                                     |
| Vibe coding vs no-code?                         | No-code is drag-and-drop; vibe coding is a prompt that returns a running system.                                                                                                                                                                                                                                                                              |
| Best no-code vibe tool?                         | Taskade Genesis for a live app with data, sign-in, and agents, with code export to GitHub on Pro and up. Bolt or Lovable for a code-first build.                                                                                                                                                                                                              |
| Where do I clone a working app?                 | taskade.com/apps and its category pages.                                                                                                                                                                                                                                                                                                                      |
| Want a CRM, invoice, or dashboard?              | Clone Client Connect, Invoice Generator, or Growth Dashboard.                                                                                                                                                                                                                                                                                                 |
| Taskade Genesis vs Bolt or Lovable?             | Code generators export source that you host. Taskade Genesis ships a live app, and the workspace is the database.                                                                                                                                                                                                                                             |
| What is Taskade Genesis?                        | Taskade Genesis is the AI app builder in Taskade. One prompt builds a live, hosted app. Each app has four parts: projects for data, AI agents that act on the data, automations across 100+ integrations, and an app interface. Taskade EVE builds the app and changes it when you ask.                                                                       |
| What is Workspace DNA?                          | Workspace DNA is the model behind every Taskade Genesis app. Projects are the Memory, AI agents are the Intelligence, and automations are the Execution.                                                                                                                                                                                                      |
| Do published Taskade Genesis apps cost credits? | Page visits and form submissions on a published app use no credits. Building and changing an app uses AI credits. An AI agent chat or an AI automation step that a visitor starts uses the credits of the workspace that owns the app ([how credits work](https://www.taskade.com/learn/genesis/model-credits) · [pricing](https://www.taskade.com/pricing)). |

## Start Here

```
┌─────────────────────────────────────────────────────────────┐
│  💭 Describe what you want  →  🤖 AI builds it  →  ✨ Ship  │
└─────────────────────────────────────────────────────────────┘
```

Pick the row that matches what you want to do.

| I want to…                                 | Start with                                                      | Section                       |
| ------------------------------------------ | --------------------------------------------------------------- | ----------------------------- |
| Understand the idea first                  | What is Vibe Coding?                                            | —                             |
| Build an app without writing code          | Taskade Genesis, Base44, Bolt                                   | AI App Builders               |
| Code faster in my editor                   | Grok Build (formerly Cursor), Google Antigravity, Devin Desktop | AI Code Editors               |
| Work from the terminal                     | Claude Code, OpenCode, Pi                                       | CLI & Terminal Tools          |
| Run agents that work on their own          | OpenClaw, Devin, OpenHands                                      | AI Agents & Autonomous Coding |
| Generate a website                         | Taskade AI Websites, Playcode, Framer                           | AI Website Builders           |
| Give an agent access to my tools           | Model Context Protocol servers                                  | MCP & Model Context Protocol  |
| Ship to real users without a security hole | The pre-deploy checklist                                        | Security & Pre-Deploy Checks  |
| Learn from people who do this daily        | Essential reading and HN threads                                | Learning Resources            |
| Meet other builders                        | Discord servers, subreddits, forums                             | Communities                   |

**By experience level.** Beginners start with [Taskade Genesis](#no-code--workspace-powered) or [Bolt](#code-generating). Intermediate users start with [Grok Build](#full-ides) or [Claude Code](#ai-coding-clis). Advanced users go to AI Frameworks & SDKs.

---

## Workspace DNA: The Living Systems Architecture

Some vibe coding tools return code that you deploy and maintain. Others return a running system with a database, agents, and workflows already connected. Taskade Genesis calls this second model Workspace DNA, and describes a workspace as three layers rather than a set of features:

**Official Taskade links:** [Taskade](https://www.taskade.com) · [GitHub org](https://github.com/taskade) · [Agent skill](https://www.taskade.com/SKILL.md)

### The Three Layers

| Layer                                     | What It Does                                                           | Why It Matters                                                                           |
| ----------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **🧠 Memory (Projects & Databases)**      | Persistent memory substrates — tasks, docs, files, knowledge           | Not just storage. Your app's living foundation that every agent and workflow reads from. |
| **🤖 Intelligence (AI Agents)**           | Minds that read your Memory, reason with context, and act with purpose | Not chatbots. Agents that understand your Workspace DNA and act on it.                   |
| **⚡ Execution (Automations & Workflows)** | Autonomous nervous system — triggers, workflows, 100+ integrations     | Not simple triggers. Workflows that fire on agent decisions and write back to Memory.    |

### Why This Matters for Vibe Coding

Traditional vibe coding tools generate **code** you must deploy and maintain. Workspace DNA creates **living systems** where Memory, Intelligence, and Execution are already wired together:

- Memory is the backend: your workspace is the database. No schemas to design.
- Intelligence is built in: aI agents reason with your data, not just display it.
- Execution runs autonomously: workflows fire on agent decisions and write back to Memory.
- Collaboration is native: real-time editing, chat, and video across every layer.

> *"One prompt. Memory, intelligence, and execution — already wired, already running."*

**Learn more:**
- How Workspace DNA Works - The architecture explained.
- The Origin of Living Software - Why living software changes everything.
- [Understanding Workspace DNA](https://help.taskade.com/en/articles/12578949) - Technical documentation.
- [The Ultimate Guide to Taskade Genesis 2026](https://www.taskade.com/blog/ultimate-guide-taskade-genesis-2026) - A long guide to the product.
- [Taskade Genesis Press Reviews](https://www.taskade.com/blog/genesis-press-reviews) - What reviewers are saying.

**Real-World Taskade Genesis Examples:**
- [Business in a Box with Taskade Genesis](https://www.taskade.com/blog/business-in-a-box-genesis) - Complete business systems from one prompt.
- [Taskade Genesis Analytics, Domains & Security](https://www.taskade.com/blog/genesis-analytics-domains-security) - App analytics (Business and up), custom domains (Pro and up), and access controls.
- [Taskade Genesis Workspace Intelligence](https://www.taskade.com/blog/genesis-workspace-intelligence) - How apps learn from your data.
- [5 Taskade Genesis Apps in 10 Minutes](https://www.taskade.com/blog/5-genesis-apps-10-minutes) - Rapid development showcase.
- [Anatomy of a Taskade Genesis App](https://www.taskade.com/blog/anatomy-of-genesis-app) - How a Taskade Genesis app is structured.

### The Taskade Genesis Loop

Every Taskade Genesis app runs a self-reinforcing cycle:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    THE TASKADE GENESIS LOOP                         │
│                                                                     │
│         🧠 MEMORY                                                   │
│        ╱         ╲                                                  │
│       ╱   feeds   ╲                                                 │
│      ╱             ╲                                                │
│  ⚡ EXECUTION ←── 🤖 INTELLIGENCE                                   │
│      ╲             ╱                                                │
│       ╲  creates  ╱                                                 │
│        ╲         ╱                                                  │
│         🧠 MEMORY  ← loop continues                                 │
│                                                                     │
│  Memory feeds Intelligence → Intelligence triggers Execution →      │
│  results write back to Memory, and the next run reads them          │
└─────────────────────────────────────────────────────────────────────┘
```

### What One Prompt Builds

Example: *"Build a customer feedback portal with AI scoring"*

| Step | Layer           | What Happens                                                                                         |
| ---- | --------------- | ---------------------------------------------------------------------------------------------------- |
| 1    | 🧠 Memory       | Creates **Feedback Inbox**, **Sentiment Log**, and **Response Templates** as smart databases         |
| 2    | 🤖 Intelligence | Deploys a **Scoring Agent** — reads every submission, classifies sentiment, assigns priority         |
| 3    | ⚡ Execution     | Fires **Slack alert** on negative feedback, **auto-categorizes** by topic, sends **follow-up email** |
| 4    | 🔄 Loop         | Agent results write back to Memory, and the next run reads them                                      |

**More examples:**

| Use Case                   | What You Get                                                          |
| -------------------------- | --------------------------------------------------------------------- |
| Restaurant feedback system | Collect reviews, Slack alerts for ratings below 4 stars, auto-respond |
| Yoga studio booking        | Calendar sync, payments, automatic class confirmations                |
| Freelancer CRM             | Pipeline tracking, follow-up emails, deal stage automations           |
| Inventory tracker          | Stock levels, auto-email suppliers when products run low              |
| Business-in-a-Box          | CRM + Finance + Support + Content + Client Portal — all connected     |

### Build These Without Code

Describe what you need in plain English and **Taskade Genesis** ships a working app — a database, an AI agent, and automations already wired together. Clone any live demo below and make it yours. No developer, no setup.

| I want to…                          | Clone this live app                                                                                   | What you get — no code                                                                                                                                                                |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Run a CRM**                       | [Client Connect Dashboard →](https://www.taskade.com/app/client-connect-dashboard-avl35iqxc8t7wk3e)   | A contact database and pipeline stages, plus an agent that logs activity and drafts follow-ups                                                                                        |
| **Give clients their own login**    | [Client Portal Nexus →](https://www.taskade.com/app/client-portal-nexus-1s4lv2y3jb9z7zpf)             | A branded portal where each client signs in for tracking, docs, and updates. Turn on **Private entries** so that each client sees only their own rows, and test with a second account |
| **Track inventory**                 | [Inventory Management →](https://www.taskade.com/app/inventory-management-dashboard-94o8cjl33yz7z8ke) | Stock levels with low-stock alerts that email your suppliers automatically                                                                                                            |
| **Build an internal tool**          | Team Capacity Planner                                                                                 | A who's-doing-what database your whole team updates together in real time                                                                                                             |
| **Stand up a dashboard**            | [Growth Dashboard →](https://www.taskade.com/app/growth-dashboard-h42is85vu180almu)                   | Live metrics shown as charts, lists, and boards over one shared database                                                                                                              |
| **Send invoices and chase payment** | [Invoice Tracker →](https://www.taskade.com/app/invoice-tracker-rsltpd5cegha5ulc)                     | Hours, rates, and earnings tracked — with automatic payment follow-ups                                                                                                                |
| **Run a support desk**              | [Support Agent →](https://www.taskade.com/app/support-agent-et6hqn2e00ayy26n)                         | AI triage trained on your docs that routes tickets and flags what needs a human                                                                                                       |

Every one is a **living system, not a static page** — the workspace is the database, agents read and act on it, and automations run on their own. Page visits on a published Taskade Genesis app use no credits. AI work that a visitor starts uses the credits of the workspace that owns the app.

### A Page or a Living System

What ships when you press deploy? [Learn more →](https://www.taskade.com/blog/ai-app-builder-vs-website-builder-vs-agent-builder)

| Dimension        | Other Builders                                          | Taskade Genesis                                                |
| ---------------- | ------------------------------------------------------- | -------------------------------------------------------------- |
| **Creation**     | Prompt → code or UI that you refine                     | One prompt → live app                                          |
| **Backend**      | Varies — native in some tools, bring your own in others | Workspace *is* the backend                                     |
| **Memory**       | Varies by tool                                          | Persistent shared context across every layer                   |
| **Intelligence** | AI features that you add to the app                     | Embedded agents that read Memory, reason, and act              |
| **Automation**   | Webhooks, scripts, or an external automation tool       | Native event-driven workflows with 100+ integrations           |
| **Lifecycle**    | Generate, then export and maintain                      | Generate, run, publish — one loop. Apps evolve with your data. |

### Taskade Genesis Capabilities at a Glance

```
┌─────────────────┬─────────────────────┬─────────────────────────────┐
│  🧠 MEMORY      │  🤖 INTELLIGENCE    │  ⚡ EXECUTION               │
│                 │                     │                             │
│  Smart databases│  Custom AI agents   │  Event triggers             │
│  Media library  │  Frontier AI models │  100+ integrations          │
│  File uploads   │  AI Teams           │  Stripe payments            │
│  CSV/Excel      │  Persistent memory  │  Slack, Gmail, HubSpot      │
│  Version history│  Built-in tools     │  Scheduled workflows        │
│  Knowledge base │  Custom commands    │  Conditional logic          │
├─────────────────┴─────────────────────┴─────────────────────────────┤
│  📱 Mobile building  · 🌐 Custom domains   · 📊 Built-in analytics  │
│  🖼️ AI image gen     · 🔒 Password protect · 🔄 Clone App Kits      │
└─────────────────────────────────────────────────────────────────────┘
```

Custom domains and password protection need Pro and up. App analytics needs Business and up. Stripe and other premium integrations need a paid plan. AI Teams need Pro and up.

---

## AI App Builders


Tools that generate complete applications from natural language descriptions.

### AI App Builder Comparison Matrix

The fastest way to pick: do you want **code you own and deploy yourself**, or a **living app that ships already wired** (database, sign-in, agents)? All facts current for 2026; pricing *models* shown (exact dollars shift — check each vendor's page).

| Builder                |                Code export               |           Backend included           |       Auth built-in       | Pricing model                                  | Cost to run a published app                                                                   | Best for                                                                  |
| ---------------------- | :--------------------------------------: | :----------------------------------: | :-----------------------: | ---------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 🔥 **Taskade Genesis** | ✅ Yes — Pro and up (GitHub, `.tsk` file) |  ✅ Yes — workspace *is* the database |  ✅ Yes — no-code sign-in  | Free plan + paid plans with monthly AI credits | No credits for page visits and forms. AI work that a visitor starts uses the owner's credits. | Non-technical teams who want a living app + database + login in one place |
| Bolt                   |                   ✅ Yes                  | ⚠️ Partial — bring your own Supabase | ⚠️ Partial — via Supabase | Free tier + per-token                          | Metered (Supabase backend)                                                                    | Fast full-stack MVPs you can export and self-host                         |
| Lovable                |                   ✅ Yes                  | ⚠️ Partial — bring your own Supabase | ⚠️ Partial — via Supabase | Free tier + per-credit                         | Metered (Supabase backend)                                                                    | Polished React apps you own, chat-built backend                           |
| Replit                 |                   ✅ Yes                  |       ✅ Yes — native PostgreSQL      |    ✅ Yes — Replit Auth    | Free tier + per-seat + usage                   | Metered (deployment compute)                                                                  | A full IDE with native DB + hosting in one place                          |
| v0                     |                   ✅ Yes                  |         ⚠️ Partial — external        |   ⚠️ Partial — external   | Free tier + per-token                          | Metered (Vercel hosting)                                                                      | Frontend-first React/Next.js + shadcn UI                                  |
| Base44                 |      ⚠️ Partial — frontend, one-way      |            ✅ Yes — native            |           ✅ Yes           | Free tier + per-credit                         | Metered (integration credits)                                                                 | All-in-one no-code with native DB + auth                                  |

> **The honest tradeoff:** **Taskade Genesis** ships the app live, with database, sign-in, and AI agents already connected. Page visits on a published app use no credits, and AI work that a visitor starts uses the owner's credits. On Pro and up, you can also read the app code in the Code tab, export it to GitHub, or download it as a `.tsk` file. Code generators (Bolt, Lovable, v0) start from **source you own** and take it to the stack and the host that you pick. [Compare builders →](https://www.taskade.com/blog/best-ai-app-builders)

**Quick router:** No-code living app, code export on Pro and up → **Taskade Genesis** · Code-first build → Bolt / Lovable / v0 · IDE refactoring → Grok Build / Devin Desktop · Terminal-first → Claude Code / Aider · Website in 30s → AI Website Builders

---

### No-Code / Workspace-Powered

Build apps without writing or managing code. Your prompts become live applications.

| Tool                                                 | Pricing                             | Best For                             | Why It's Awesome                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------------------------------------- | ----------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔥 [Taskade Genesis](https://www.taskade.com/create) | Free tier                           | Client portals, CRMs, internal tools | Taskade Genesis is an AI app builder. One prompt builds a live, hosted app with projects for data, AI agents, automations, and an app interface. Taskade EVE changes the app when you ask. Client sign-in works on every plan. Custom domains and code export to GitHub need Pro and up. Clone App Kits from Taskade App Factory. Coding agents send app requests to Taskade EVE through the hosted Taskade MCP server (every plan) with Taskade Skills. [Capabilities and plans →](https://www.taskade.com/learn/genesis/overview) · [Launch post →](https://www.taskade.com/blog/introducing-taskade-genesis) |
| [Glide](https://www.glideapps.com/)                  | Free tier                           | Mobile apps                          | Turn spreadsheets into polished mobile apps. Great for internal tools. [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-glide)                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| [Softr](https://www.softr.io/)                       | Free tier                           | Client portals                       | Build apps from Airtable or Google Sheets. Strong on permissions. [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-softr)                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| [Adalo](https://www.adalo.com/)                      | Free tier                           | Native mobile                        | Drag-and-drop with AI assistance. Publishes to app stores.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| [Bubble](https://bubble.io/)                         | Free tier                           | Complex web apps                     | The deepest no-code platform. AI features for workflows. [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-bubble)                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [Flangapp AI](https://flangapp.com)                  | One-time licence                    | Agencies reselling apps              | Self-hosted platform where clients turn their websites into native iOS and Android apps by describing what they want, with full source code and white-label branding.                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| [PlayDrop](https://www.playdrop.ai)                  | Free tier                           | Browser game creators                | Make a browser game by describing it, or publish one your AI app made, and share it with a link.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| [Buildaloo](https://buildaloo.com)                   | Paid, $14.99/month (free to set up) | Kids 5-12 and their parents          | Kids describe a game out loud and get a playable browser game to share by link, with a parent account, no ads and no chat with strangers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

### No-Code AI Agent Builders

Build an AI agent or chatbot trained on your own PDFs, docs, and website — no code. For non-technical teams who want a smart assistant grounded in *their* content, not generic answers.

| Tool                                                      | Pricing      | Best For           | Why It's Awesome                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------- | ------------ | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔥 [Taskade AI Agents](https://www.taskade.com/ai/agents) | Free tier    | Business teams     | Taskade AI Agents is a no-code AI agent builder. Agents answer from your projects and files, search the web, and act through built-in tools and your automations. You can publish an agent on a public link or embed it on a website. Web sources and premium integrations need a paid plan. AI Teams (Pro and up) put several agents in one chat. |
| [MindStudio](https://www.mindstudio.ai)                   | Free tier    | Visual builders    | Ship agents that scrape URLs and query your documents across 200+ models in minutes, no developer required.                                                                                                                                                                                                                                        |
| [Chipp](https://chipp.ai)                                 | Free tier    | Small business     | Upload docs, connect your site, add FAQs — your agent learns your business in about five minutes.                                                                                                                                                                                                                                                  |
| [CustomGPT.ai](https://customgpt.ai)                      | Trial + paid | Accuracy-critical  | Point it at your website, PDFs, and videos for an anti-hallucination chatbot trained only on your content.                                                                                                                                                                                                                                         |
| [Stack AI](https://www.stackai.com)                       | Free tier    | Document workflows | Drag-and-drop builder with document upload and web scraping to ground agents in your PDFs, Word, and slides.                                                                                                                                                                                                                                       |
| [Chatbase](https://www.chatbase.co)                       | Free tier    | Website chatbots   | Train a support agent on your docs and embed it on your site with no coding.                                                                                                                                                                                                                                                                       |
| [Botpress](https://botpress.com)                          | Free tier    | Omnichannel        | Drag-and-drop Agent Studio with shared knowledge bases; deploy to web and messaging apps.                                                                                                                                                                                                                                                          |
| [Dust](https://dust.tt)                                   | Trial + paid | Connected teams    | Connect Google Drive, Notion, Slack, and GitHub and spin up agents grounded in company knowledge.                                                                                                                                                                                                                                                  |

### Code-Generating

Generate code you can own, modify, and deploy anywhere.

| Tool                                                        | Pricing   | Best For               | Why It's Awesome                                                                                                                                                                                                                                                                                                 |
| ----------------------------------------------------------- | --------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔥 [Bolt](https://bolt.new)                                 | Free tier | Fast prototypes        | WebContainers run a full dev environment in the browser, so there is no local setup. [Review →](https://www.taskade.com/blog/bolt-review) · [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-bolt-new) · [Alternatives →](https://www.taskade.com/blog/best-bolt-new-alternatives) |
| 🔥 [Lovable](https://lovable.dev)                           | Free tier | Full-stack apps        | Generates complete React + Supabase apps. Clean, production-ready code. [Review →](https://www.taskade.com/blog/lovable-review) · [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-lovable) · [Alternatives →](https://www.taskade.com/blog/lovable-alternatives)                  |
| [Replit](https://replit.com)                                | Free tier | Learning               | Cloud IDE with AI. Zero setup, instant deployment. [Review →](https://www.taskade.com/blog/replit-review) · [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-replit) · [Alternatives →](https://www.taskade.com/blog/replit-alternatives)                                          |
| [Capacity](https://capacity.so/)                            | Free tier | Internal tools         | Prompt-to-app platform for operational tools and dashboards.                                                                                                                                                                                                                                                     |
| [Anything](https://www.create.xyz/)                         | Free tier | Rapid MVPs             | 700K+ users. Autonomous "Max" mode that builds and tests apps like a user. 50+ integrations.                                                                                                                                                                                                                     |
| [Emergent](https://emergent.sh)                             | Free tier | Full-stack apps        | $50M ARR in 7 months. 5M+ users. Fastest-growing AI app builder in 2026.                                                                                                                                                                                                                                         |
| [Base44](https://base44.com)                                | Free tier | Full-stack apps        | AI app builder with built-in database, auth, and hosting. Acquired by Wix.                                                                                                                                                                                                                                       |
| [Figma Make](https://www.figma.com/make/)                   | Free tier | Designers              | No-code AI app builder within Figma's ecosystem. Design-to-live-app.                                                                                                                                                                                                                                             |
| [Tempo](https://www.tempo.new/)                             | Free tier | React apps             | Visual React editor with AI. Edit components visually or with prompts.                                                                                                                                                                                                                                           |
| [Softgen](https://softgen.ai/)                              | Free tier | Full-stack             | AI generates entire full-stack apps. Firebase and Supabase integration.                                                                                                                                                                                                                                          |
| [Rork](https://rork.com/)                                   | Free tier | Mobile apps            | Build React Native apps with AI. Export to Expo.                                                                                                                                                                                                                                                                 |
| [Rocket.new](https://www.rocket.new/)                       | Free tier | Web + mobile           | Prompt-driven builder for shipping apps across platforms.                                                                                                                                                                                                                                                        |
| [Google AI Studio](https://aistudio.google.com/)            | Free tier | Gemini prototypes      | Prototype with Gemini models. Export to code.                                                                                                                                                                                                                                                                    |
| [Napkins.dev](https://napkins.dev/)                         | Free tier | Screenshot-to-code     | Turn screenshots and wireframes into working code.                                                                                                                                                                                                                                                               |
| [Same.new](https://same.new)                                | Free tier | Website cloning        | Clone any website and customize it with AI. Instant starting points.                                                                                                                                                                                                                                             |
| [HeyBoss](https://heyboss.ai)                               | Free tier | Full AI team           | AI team (CEO, Designer, Developer) builds your app collaboratively.                                                                                                                                                                                                                                              |
| [Manus](https://manus.im)                                   | Free tier | Full-stack builds      | General agent with a web app builder that ships database, Stripe payments, and SEO, plus a local desktop agent.                                                                                                                                                                                                  |
| [a0.dev](https://a0.dev)                                    | Free tier | Mobile apps            | Prompt to React Native/Expo app with one-click App Store publishing.                                                                                                                                                                                                                                             |
| [Metain](https://metain.dev)                                | Free tier | Roblox developers      | Purpose-built for Roblox Studio. Generates Luau scripts, UI, and animations from natural-language prompts. Browser chat syncs live into Roblox Studio via an open-source plugin.                                                                                                                                 |
| [Smallwright](https://github.com/Mouhand-Kaddo/smallwright) | Free      | Native Android apps    | Describe an app in a chat and the phone writes, compiles, signs and installs a native Java/XML Android app, using a model paid for with your own key.                                                                                                                                                            |
| [NoCoder](https://nocoder.codes)                            | Free tier | Non-technical founders | Builds full-stack web apps from a description, then runs the build and clicks through the app in its own browser before it reports done.                                                                                                                                                                         |

---

## AI Code Editors

IDEs and editors with deep AI integration for assisted development. [Claude Code vs Cursor vs Taskade →](https://www.taskade.com/blog/claude-code-vs-cursor-vs-taskade)

### Full IDEs

Complete development environments rebuilt for AI-first workflows.

| Tool                                                              | Pricing      | Best For               | Why It's Awesome                                                                                                                                                                                                                                                                                                                                                                          |
| ----------------------------------------------------------------- | ------------ | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔥 [Grok Build (formerly Cursor)](https://grok.com/product/build) | Free tier    | Professional dev       | VS Code fork with codebase-aware AI that edits many files in one pass. SpaceX bought Cursor in August 2026 and renamed it Grok Build on November 30, 2026. [Read Review →](https://www.taskade.com/blog/cursor-review) · [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-cursor) · [Alternatives →](https://www.taskade.com/blog/best-cursor-alternatives) |
| 🔥 [Devin Desktop (formerly Windsurf)](https://devin.ai/desktop)  | Free tier    | Multi-file refactoring | Cognition renamed Windsurf to Devin Desktop in June 2026. The Cascade agent reads your whole codebase and runs terminal commands. [Review →](https://www.taskade.com/blog/windsurf-review) · [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-windsurf) · [Alternatives →](https://www.taskade.com/blog/windsurf-alternatives)                              |
| 🔥 [Google Antigravity](https://antigravity.google/)              | Free tier    | Agent-first IDE        | Google's agent-first IDE. Version 2.0 adds multi-agent orchestration, subagents, and scheduled background tasks.                                                                                                                                                                                                                                                                          |
| [Trae](https://www.trae.ai/)                                      | Free         | ByteDance IDE          | Next-gen IDE with dual modes and free access to frontier models. Built on VS Code with JetBrains aesthetics.                                                                                                                                                                                                                                                                              |
| [Qoder](https://qoder.com)                                        | Free beta    | Context engineering    | Alibaba's AI IDE with enhanced context understanding. Auto-generates repo wikis and documentation.                                                                                                                                                                                                                                                                                        |
| [Amazon Kiro](https://kiro.dev/)                                  | Free preview | Spec-driven dev        | AWS's agentic IDE. Specs, hooks, and steering files for structured AI development.                                                                                                                                                                                                                                                                                                        |
| [Firebase Studio](https://firebase.studio/)                       | Free preview | Full-stack AI apps     | Google's cloud IDE with App Prototyping agent. Natural language to deployed app.                                                                                                                                                                                                                                                                                                          |
| [Zed](https://zed.dev/)                                           | Free         | Performance            | Rust-based editor. Fast, with built-in AI and multiplayer editing.                                                                                                                                                                                                                                                                                                                        |
| [JetBrains Air](https://www.jetbrains.com/air/)                   | Subscription | Enterprise             | JetBrains' system for building software with agents. Runs Junie, Claude Agent, Codex, and other ACP agents in JetBrains IDEs, the browser, and the CLI.                                                                                                                                                                                                                                   |
| [Visual Studio + Copilot](https://visualstudio.microsoft.com/)    | Subscription | .NET developers        | Tight integration with Microsoft ecosystem.                                                                                                                                                                                                                                                                                                                                               |
| [Dyad](https://www.dyad.sh/)                                      | Free         | Local-first            | Privacy-focused AI app builder. Run entirely on your machine.                                                                                                                                                                                                                                                                                                                             |

### Editor Extensions

Add AI to the editor you already use.

| Tool                                                                           | Pricing   | Best For                  | Why It's Awesome                                                                                                                                                                                         |
| ------------------------------------------------------------------------------ | --------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [GitHub Copilot](https://github.com/features/copilot)                          | $10/month | General coding            | The original AI pair programmer. Best training data from GitHub. [Alternatives →](https://www.taskade.com/blog/github-copilot-alternatives)                                                              |
| [Cline](https://github.com/cline/cline)                                        | Free      | Autonomous tasks          | 4M+ installs. Full file editing, terminal commands, and browser control with human approval.                                                                                                             |
| [Kilo Code](https://github.com/Kilo-Org/kilocode)                              | Free      | All-in-one agentic coding | Open-source agentic coding extension and CLI (27k+ stars). MCP marketplace, JetBrains support, and a hosted platform at kilo.ai.                                                                         |
| [SuperDesign](https://github.com/superdesigndev/superdesign)                   | Free      | Design agent              | First open-source design agent. Generates 10 UI variations in parallel inside your IDE.                                                                                                                  |
| [Amazon Q](https://aws.amazon.com/q/)                                          | Free tier | AWS developers            | Deep AWS integration. Security scanning built in.                                                                                                                                                        |
| [Sourcegraph Cody](https://sourcegraph.com/cody)                               | Free tier | Large codebases           | Best-in-class codebase understanding. Enterprise-ready.                                                                                                                                                  |
| [Augment Code](https://www.augmentcode.com/)                                   | Free tier | Enterprise                | Context-aware AI that understands your entire codebase and dependencies.                                                                                                                                 |
| [avante.nvim](https://github.com/avante-corp/avante.nvim)                      | Free      | Neovim users              | Cursor-like AI features for Neovim. Diff-based editing in your terminal.                                                                                                                                 |
| [Amp](https://ampcode.com/)                                                    | Free tier | Pair programming          | AI pair programmer with deep code understanding and real-time collaboration.                                                                                                                             |
| [Gemini Code Assist](https://cloud.google.com/gemini/docs/codeassist/overview) | Free tier | Google Cloud users        | Google's AI code assistant with 1M token context window. Deep integration with Google Cloud and Android Studio.                                                                                          |
| [Qodo](https://www.qodo.ai/)                                                   | Free tier | Code quality & testing    | AI-powered test generation and code review. Analyzes your code and suggests meaningful tests automatically.                                                                                              |
| [Agent Standup](https://github.com/Atoll92/agent-standup)                      | Free      | Watching parallel agents  | MIT-licensed VS Code extension (also a CLI and macOS app) that shows Claude Code, Codex and Mistral Vibe sessions as a live team call: who is working, stuck, or waiting for you, with tokens per agent. |

---

## CLI & Terminal Tools

Agentic coding tools that run in your terminal. The fastest-growing category in vibe coding.

### AI Coding CLIs

Full-featured coding agents that work from the command line.

| Tool                                                                         | Pricing     | Best For                    | Why It's Awesome                                                                                                                                                         |
| ---------------------------------------------------------------------------- | ----------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔥 [Claude Code](https://github.com/anthropics/claude-code)                  | Usage-based | Professional dev            | Anthropic's official CLI. Understands your codebase, executes tasks, handles Git workflows.                                                                              |
| [OpenAI Codex CLI](https://github.com/openai/codex)                          | Usage-based | GPT users                   | OpenAI's terminal coding agent. Natural language to code execution.                                                                                                      |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli)                    | Free tier   | Google ecosystem            | Google's open-source AI agent. Brings Gemini directly to your terminal.                                                                                                  |
| 🔥 [OpenCode](https://github.com/anomalyco/opencode)                         | Free        | Terminal-first coding       | Open-source terminal coding agent with 231k+ stars, one of the largest projects in the space.                                                                            |
| 🔥 [Pi](https://github.com/earendil-works/pi)                                | Free        | Minimal harness             | Deliberately minimal terminal coding agent: a system prompt under 1,000 tokens, no MCP, no subagents. 126k+ stars.                                                       |
| [Antigravity CLI](https://github.com/google-antigravity/antigravity-cli)     | Free tier   | Google ecosystem            | Google's Go terminal agent with Skills, Hooks, and Subagents. Companion to the Antigravity IDE.                                                                          |
| [Grok Build TUI](https://github.com/xai-org/grok-build)                      | Free        | Parallel subagents          | Terminal app of Grok Build from SpaceXSI (formerly xAI). A Rust TUI coding agent that runs up to 32 subagents at once by default. Apache-2.0.                            |
| [Crush](https://github.com/charmbracelet/crush)                              | Free        | TUI workflows               | Terminal-native AI coding agent with a polished TUI experience.                                                                                                          |
| [Qwen Code](https://github.com/QwenLM/qwen-code)                             | Free        | Qwen users                  | Open-source coding CLI optimized for Qwen coder models.                                                                                                                  |
| [Kimi Code CLI (formerly Kimi CLI)](https://github.com/MoonshotAI/kimi-code) | Free tier   | Long-context workflows      | Terminal coding agent from Moonshot AI. It replaces the archived Python Kimi CLI.                                                                                        |
| 🔥 [Aider](https://aider.chat/)                                              | Free        | Git integration             | Best open-source AI pair programmer. Works with any editor, commits changes.                                                                                             |
| [Goose](https://github.com/aaif-goose/goose)                                 | Free        | Extensibility               | Open-source AI developer agent (53k+ stars). Plugin system for custom tools.                                                                                             |
| [Caliber](https://github.com/caliber-ai-org/ai-setup)                        | Free        | Config generation           | Fingerprints projects and generates/syncs AI agent configs (CLAUDE.md, .cursor/rules/, AGENTS.md). Scores quality, auto-refreshes.                                       |
| [OMK](https://github.com/dmae97/omk)                                         | Free        | Multi-agent terminal coding | An open-source TypeScript multi-agent coding CLI that lets users switch models mid-session and optionally require a user-defined check to pass before completing a goal. |

### AI-Enhanced Terminals

Modern terminals with AI built in.

| Tool                                                                               | Pricing      | Best For           | Why It's Awesome                                                         |
| ---------------------------------------------------------------------------------- | ------------ | ------------------ | ------------------------------------------------------------------------ |
| [Warp](https://www.warp.dev/)                                                      | Free tier    | Daily terminal use | AI-native terminal. Natural language commands, intelligent autocomplete. |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/github-copilot-in-the-cli) | Subscription | GitHub users       | Explain commands, generate shell scripts, translate between shells.      |
| [Amazon Q CLI](https://aws.amazon.com/q/developer/)                                | Free tier    | AWS workflows      | AI autocomplete for 500+ CLIs. Deep AWS integration.                     |

### Specialized CLI Tools

Tools for specific coding workflows.

| Tool                                                                     | Pricing                  | Best For                                      | Why It's Awesome                                                                                                                                                                                             |
| ------------------------------------------------------------------------ | ------------------------ | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [AI Badger](https://github.com/PVRLabs/aibadger)                         | Free                     | Context extraction                            | Local-first CLI/TUI that maps your repo and lets AI models request specific files and spans for manual paste. No API keys, telemetry, or full-repo upload.                                                   |
| [Claude Task Master](https://github.com/eyaltoledano/claude-task-master) | Free                     | Project management                            | AI-driven task management for dev projects. Integrates with Claude.                                                                                                                                          |
| [agenttrace](https://github.com/luoyuctl/agenttrace)                     | Free                     | Session observability                         | Local TUI for auditing AI coding-agent runs, token usage, costs, tool failures, latency, anomalies, diffs, and CI gates.                                                                                     |
| [ax](https://github.com/Necmttn/ax)                                      | Free                     | Session observability                         | Local telemetry and recall graph for Claude Code, Codex, Cursor, OpenCode, and Pi sessions, tools, skills, and cost.                                                                                         |
| [GPT Pilot](https://github.com/Pythagora-io/gpt-pilot)                   | Free                     | Full app dev                                  | Builds entire apps from scratch. Interactive development with AI.                                                                                                                                            |
| [d1v](https://github.com/d1vai/d1v-cli)                                  | Free tier; usage credits | AI-built web deployments                      | CLI for the d1v.ai platform that waits for verified previews and requires explicit confirmation before production releases.                                                                                  |
| [show-your-work](https://github.com/iamumeransari/claude-show-your-work) | Free                     | Visual QA                                     | Claude Code plugin that shows screenshots and plays recordings of the agent's work inline in the terminal, with before/after QA runs side by side.                                                           |
| [claude-bulkhead](https://github.com/dooly6276/claude-bulkhead)          | Free                     | Running several agent sessions on one machine | PreToolUse hooks that block destructive agent commands such as rm -rf on an empty variable, pkill of other sessions, and Git add -A of another session's edits, and tell the agent the safe command instead. |
| [BrewPage](https://brewpage.app)                                         | Free                     | Publishing from coding agents                 | Remote MCP server, Claude Code plugin and one-call HTTP API that turn an agent's HTML, Markdown or files into a temporary public HTTPS link, with no signup or API key.                                      |
| [UI Verify](https://uiverify.ai)                                         | Free tier                | Agents that edit UI                           | Visual testing for coding agents that shows Claude Code, Cursor or Codex a before and after of every screen its change touched, from your Storybook, Playwright or Vitest tests.                             |
| [claim-check](https://github.com/Balance0014/claude-code-claim-check)    | Free                     | Verifying agent claims                        | Claude Code Stop hook that checks the agent's closing claims against the commands that ran in the session and sends the agent back to run the check when the proof is missing.                               |

---

### Agent Orchestration

Run many coding agents in parallel and keep them coordinated.

| Tool                                                                  | Pricing     | Best For                                  | Why It's Awesome                                                                                                                                                                                                                                                                                                                 |
| --------------------------------------------------------------------- | ----------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)   | Free        | Claude Code teams                         | Teams-first multi-agent orchestration for Claude Code. 41k+ stars.                                                                                                                                                                                                                                                               |
| [Gas Town](https://github.com/gastownhall/gastown)                    | Free        | Agent colonies                            | Steve Yegge's manager for colonies of 20–30 parallel agents. Defined the "agent factory floor" idiom.                                                                                                                                                                                                                            |
| [Claude Squad](https://github.com/smtg-ai/claude-squad)               | Free        | Terminal agents                           | Manage multiple terminal agents (Claude Code, Codex, OpenCode, Amp) in isolated workspaces.                                                                                                                                                                                                                                      |
| [AgentBox](https://github.com/madarco/agentbox)                       | Free        | Parallel agent sandboxes                  | Runs multiple coding agents (Claude Code, Codex, OpenCode) in parallel, each in its own sandboxed VM — local Docker, self-hosted, or cloud. Sub-1s checkpoints; Git creds stay on host.                                                                                                                                          |
| [Ivy Tendril](https://github.com/Ivy-Interactive/Ivy-Tendril)         | Free        | Agent orchestration                       | Source-available AI coding orchestrator. Manages Claude Code, Codex, Antigravity through plan-based lifecycle with verification gates and self-improving memory.                                                                                                                                                                 |
| [vibe-kanban](https://github.com/BloopAI/vibe-kanban)                 | Free        | Agent orchestration                       | Kanban-style control plane for coordinating AI coding agents. Community-maintained.                                                                                                                                                                                                                                              |
| [YYLO](https://github.com/yylo-dev/yylo)                              | Free        | Parallel worktrees                        | Command-line orchestrator for coding agents and repeatable workflows that creates a branch and worktree for each task, with typed task, validation, merge and release-readiness boundaries, and queues each verified task for a native Git merge.                                                                                |
| [Paradev](https://github.com/ParadevAI/Paradev)                       | Free tier   | Parallel worktrees                        | Desktop app (formerly Superset) that runs Claude Code, Codex, OpenCode, and other CLI agents side by side, each task in its own Git worktree, with diff review, pull requests, and an in-app browser preview next to the terminals.                                                                                              |
| [Joxo](https://joxo.ai)                                               | Free tier   | Teams running agents on several computers | Connects the coding agents each teammate runs on their own computer (Claude Code, Codex, Cursor, OpenCode and others) through one shared project with a task board, decisions and handoffs that carry the branch and commit.                                                                                                     |
| [SpaceApp](https://github.com/oll4com/spaceapp)                       | Free        | Self-hosted agent rooms                   | Self-hosted web workspace that runs OpenCode, Codex, Claude Code, Gemini CLI and other coding CLIs side by side as terminal panes in persistent rooms, each on your own account and reachable from a computer or phone.                                                                                                          |
| [Sno Station](https://github.com/sno-ai/sno-station)                  | Open source | Cross-vendor agent teams                  | Runs Codex, Claude Code, Cursor, Hermes Agent and OpenClaw as one team on your machine, so when one hits its usage limit another picks up the task and the agent that wrote the code is never the one that reviews it.                                                                                                           |
| [Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | Free        | Parallel worktrees                        | Open-source desktop app for macOS, Windows and Linux where an orchestrator agent splits work across Claude Code, Codex, Cursor and 35+ other coding agents, each in its own Git worktree, and a Kanban board tracks every PR through CI and review.                                                                              |
| [Frink](https://github.com/benord-labs/frink)                         | Free        | Agent orchestration                       | Desktop-first, open-source (MIT) application for running parallel agents, and multi-step custom workflows triggered by schedules, webhooks or events from tools like Linear and Sentry, across your already-used providers. Workflows can include steps you write yourself in code, alongside agent, command and approval steps. |
| [Muxflow](https://github.com/gal064/muxflow)                          | Free        | Agents on remote hosts                    | Open-source (MIT) desktop app for macOS and Linux that runs Claude Code, Codex and pi in tmux sessions on local or SSH hosts, with notifications on desktop and Android when an agent finishes or needs input, voice replies, and screenshot paste into remote sessions.                                                         |
| [agent-manager](https://github.com/wainmann/agent-manager)            | Free        | Terminal agents on SSH hosts              | Local terminal app that runs Claude Code, Codex, OpenCode, Cursor CLI, Kiro CLI and 9 more coding CLIs side by side, each in its own tmux session with live status, locally or on SSH hosts.                                                                                                                                     |
| [Codealong](https://github.com/codealong/codealong)                   | Free        | Agents you already run                    | Open-source desktop app that tracks every Claude Code, Codex, OpenCode, Antigravity, and Cursor session already running on your machine by repo, worktree, and PR, with approvals from the MacBook notch, automated draft PR reviews, and multi-machine sync.                                                                    |

---

## AI Agents & Autonomous Coding

AI that doesn't just assist — it works independently on complex tasks. [Creating AI Agents for Coding →](https://www.taskade.com/blog/creating-ai-agents-for-coding) · [AI Agent Builders →](https://www.taskade.com/blog/ai-agent-builders) · [AI Agent Memory →](https://www.taskade.com/blog/ai-agent-memory)

> **See also:** [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) (29K+ ★) for a catalog of every AI agent project.

| Tool                                                         | Pricing            | Best For                | Why It's Awesome                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------ | ------------------ | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔥 Taskade AI Agents                                         | Free tier          | Business workflows      | Agents with persistent memory that answer from your workspace data. They use frontier AI models from top AI labs, and paid plans add more models. AI Teams (Pro and up) put several agents on one task. Built-in tools, custom commands, and skills. A password on a shared agent needs Pro and up. |
| [Devin](https://devin.ai/)                                   | Usage-based        | Full autonomy           | Autonomous AI software engineer. Plans, codes, debugs, and deploys. Now generally available with usage-based pricing. [Alternatives →](https://www.taskade.com/blog/devin-ai-alternatives)                                                                                                          |
| 🔥 [OpenClaw](https://github.com/openclaw/openclaw)          | Free               | Personal AI agent       | Self-hosted, model-agnostic personal agent you drive from iMessage, WhatsApp, or Slack. MIT. The most-starred repository on GitHub (387k+).                                                                                                                                                         |
| [OpenHands](https://github.com/OpenHands/OpenHands)          | Free               | Open source Devin       | Open-source autonomous coding agent (85k+ stars). Run locally or in cloud.                                                                                                                                                                                                                          |
| Aider                                                        | Free               | Terminal users          | AI pair programming in your terminal. Works with any editor.                                                                                                                                                                                                                                        |
| [Jules](https://jules.google/)                               | Free preview       | Async bug fixes         | Google's autonomous coding agent. Handles GitHub issues asynchronously with multi-step planning and execution.                                                                                                                                                                                      |
| OpenCode                                                     | Free               | Coordination            | Open-source coding agent for iterative implementation and review loops.                                                                                                                                                                                                                             |
| [Parallel Code](https://github.com/johannesjo/parallel-code) | Free               | Parallel local agents   | Open-source desktop app for running Claude Code, Codex CLI, Gemini CLI, and other terminal agents in parallel, with per-task Git worktrees, terminal panes, diff review, and merge controls.                                                                                                        |
| [DevIntern](https://github.com/getdevintern/devintern)       | Free tier          | Ticket-to-PR workflows  | Turns Jira, Linear, GitHub, and other tickets into self-reviewed pull requests with the coding agent of your choice, on your machines with your own keys.                                                                                                                                           |
| [PinkCode](https://github.com/3xian/PinkCode)                | Free               | Grok Build TUI GUI      | Open-source desktop workspace for parallel Grok Build TUI sessions with live activity, usage, file-change review, and permission controls.                                                                                                                                                          |
| [Orbi](https://orbi.build/)                                  | Free (self-hosted) | GitHub issue to release | Takes a GitHub Issue labelled ai-ready to a pull request, has a separate review session check it against the acceptance criteria, merges only reviewed work, and cuts a tagged release.                                                                                                             |
| [Buddy](https://buddy.works/docs/ai-agents)                  | Free tier          | Agents in CI/CD         | Runs Claude Code, Codex, Cursor, and other coding agents as pipeline actions on events such as an opened pull request, or in isolated cloud sandboxes with your repository fetched in.                                                                                                              |

---

## AI Browser Agents

AI that automates your browser — recording workflows, triaging inboxes, filling forms, and synthesizing data across tabs.

| Tool                                                      | Pricing   | Best For      | Why It's Awesome                                                                                                    |
| --------------------------------------------------------- | --------- | ------------- | ------------------------------------------------------------------------------------------------------------------- |
| [browser-use](https://github.com/browser-use/browser-use) | Free      | Open source   | Open-source browser automation for AI agents. Python-based, works with any LLM.                                     |
| [Bardeen](https://www.bardeen.ai/)                        | Free tier | Lead scraping | Agentic web scraper that navigates sites, fills forms, and pulls lead data into Google Sheets, Airtable, or Notion. |
| [Skyvern](https://github.com/Skyvern-AI/skyvern)          | Free      | Enterprise    | AI agent for browser workflows. Visual + LLM navigation for complex web tasks.                                      |

> **Use cases:** Email triage, customer service follow-ups, competitive research, data entry, scheduled web scraping, cross-tab analysis, and QA testing.
>
> **Tip:** Browser agents interact with live web pages. Use trusted sites only and review agent actions before granting access to sensitive accounts.

---

## AI Website Builders

Generate websites from descriptions, not wireframes. [Best AI website generators →](https://www.taskade.com/blog/best-ai-website-generators)

| Tool                                                             | Pricing   | Best For            | Why It's Awesome                                                                                                                                                                                                           |
| ---------------------------------------------------------------- | --------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Taskade AI Websites](https://www.taskade.com/ai/websites)       | Free tier | Functional sites    | Websites that Taskade EVE builds, with forms and full workspace integration. Every app gets its own URL with SSL, and a custom domain on Pro and up. Embed AI agents trained on your data. Mobile-responsive by default.   |
| [Webflow](https://webflow.com)                                   | Free tier | Design control      | Visual builder with AI content. Professional-grade output. [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-webflow)                                                                         |
| [Framer](https://www.framer.com/)                                | Free tier | Animations          | Sites with complex interactions. AI layout suggestions. [Taskade Genesis Alternative →](https://www.taskade.com/compare/free-framer-alternative)                                                                           |
| [Durable](https://durable.com/)                                  | Paid      | Small business      | Generate a complete business website in 30 seconds. [Taskade Genesis Alternative →](https://www.taskade.com/compare/free-durable-alternative)                                                                              |
| [10Web](https://10web.io/)                                       | Paid      | WordPress           | AI-generated WordPress sites with hosting included.                                                                                                                                                                        |
| [Hostinger AI](https://www.hostinger.com/ai-website-builder)     | Paid      | Beginners           | Simple AI website builder with hosting bundled.                                                                                                                                                                            |
| [Wix AI Website Builder](https://www.wix.com/ai-website-builder) | Free tier | Non-technical       | Answer questions, get a website. Built for first-time builders.                                                                                                                                                            |
| [Playcode](https://playcode.io/ai-website-builder)               | Free tier | Non-technical teams | Describe a site in plain English and Playcode's AI builds it, then Playcode Cloud runs it with hosting, a database, custom domains, SSL, snapshots, and one-click rollback. Visual editing and AI chat iteration included. |

---

## AI Component & UI Generators

Generate UI components, not entire applications.

| Tool                                                                         | Pricing      | Best For             | Why It's Awesome                                                                                                                                                                                                                                                               |
| ---------------------------------------------------------------------------- | ------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔥 [V0](https://v0.app)                                                      | Free tier    | React/shadcn         | Vercel's AI generates React components that are ready for production. [Review →](https://www.taskade.com/blog/v0-review) · [Compare to Taskade Genesis →](https://www.taskade.com/blog/taskade-genesis-vs-v0) · [Alternatives →](https://www.taskade.com/blog/v0-alternatives) |
| [Claude Artifacts](https://claude.ai)                                        | Free tier    | Quick prototypes     | Generate interactive React components in chat.                                                                                                                                                                                                                                 |
| [ChatGPT Canvas](https://chatgpt.com)                                        | Plus/Team    | Iteration            | Edit code collaboratively with GPT-5.                                                                                                                                                                                                                                          |
| 🔥 [OpenDesign](https://github.com/nexu-io/open-design)                      | Free         | Agent-driven design  | Local-first, bring-your-own-key design workspace that turns your coding agent into a design engine. 111k+ stars since April 2026.                                                                                                                                              |
| [Onlook](https://github.com/onlook-dev/onlook)                               | Free         | Visual React editing | Open-source "Cursor for designers". Edit a live React + Tailwind app visually; changes land in code.                                                                                                                                                                           |
| [Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs) | Subscription | Prototypes and decks | Anthropic Labs tool that turns prompts, images, and codebases into prototypes, slides, and mockups.                                                                                                                                                                            |
| [HeroUI Chat](https://www.heroui.chat/)                                      | Free tier    | UI generation        | Generate app UIs and components from prompts with iterative refinement.                                                                                                                                                                                                        |
| [Banani](https://www.banani.co/)                                             | Free tier    | Visual canvas        | Turns text prompts into editable UI designs on a visual canvas. Great for PMs and designers.                                                                                                                                                                                   |
| [Google Stitch](https://stitch.google.com)                                   | Free tier    | Design-to-code       | Google's AI design canvas (formerly Galileo AI). Exports to Figma, React, Vue, Flutter, and SwiftUI.                                                                                                                                                                           |
| [Uizard](https://uizard.io/)                                                 | Free tier    | Wireframes           | Turn sketches into editable designs.                                                                                                                                                                                                                                           |
| [Locofy](https://www.locofy.ai/)                                             | Free tier    | Design-to-code       | Convert Figma to React, Vue, or HTML.                                                                                                                                                                                                                                          |
| [Builder.io](https://www.builder.io/)                                        | Free tier    | Headless CMS         | AI-powered visual editor with code export.                                                                                                                                                                                                                                     |
| [Effect Atlas](https://effectatlas.com)                                      | Free         | Web motion effects   | Free library of 50+ web motion effects in plain HTML/CSS/JS, each with AI-readable notes for coding agents.                                                                                                                                                                    |

---

## AI Database & Backend Tools

Generate and manage data layers with AI.

| Tool                                              | Pricing   | Best For                       | Why It's Awesome                                                                                                                                                 |
| ------------------------------------------------- | --------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Supabase](https://supabase.com/)                 | Free tier | PostgreSQL apps                | AI generates SQL, RLS policies, and Edge Functions.                                                                                                              |
| [Xata](https://xata.io/)                          | Free tier | Serverless data                | AI-native database with built-in search and ask.                                                                                                                 |
| [PlanetScale](https://planetscale.com/)           | Free tier | MySQL at scale                 | AI helps with schema and query optimization.                                                                                                                     |
| [Neon](https://neon.com/)                         | Free tier | Serverless PostgreSQL          | Branching databases with AI queries.                                                                                                                             |
| [Convex](https://www.convex.dev/)                 | Free tier | Real-time apps                 | Backend-as-a-service with AI code generation.                                                                                                                    |
| [Firebase + Gemini](https://firebase.google.com/) | Free tier | Mobile backends                | Google's AI integrated into Firebase.                                                                                                                            |
| [Nhost](https://nhost.io/)                        | Free tier | GraphQL PostgreSQL apps        | Open-source backend: PostgreSQL, instant Hasura GraphQL API, auth, storage, and serverless functions.                                                            |
| [Prisma Postgres](https://www.prisma.io/postgres) | Free tier | Agent-provisioned PostgreSQL   | Managed PostgreSQL that you or a coding agent can create from the terminal with `npx create-db@latest`, no account needed, and use with Prisma ORM.              |
| [iavica](https://iavica.com/)                     | Free tier | Single-file apps written by AI | The assistant connects the app from one sentence in the prompt, and it gets email sign-in, data synced across devices, sharing and hosting at its own subdomain. |

---

## AI Automation Platforms

Connect apps and automate workflows with AI. [Advanced automation workflows →](https://www.taskade.com/blog/advanced-automation-workflows) · [AI automation agents →](https://www.taskade.com/blog/ai-automation-agents)

| Tool                                                          | Pricing   | Best For              | Why It's Awesome                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------------------------------------------------------- | --------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Taskade Automations](https://www.taskade.com/ai/automations) | Free tier | Workspace workflows   | Taskade Automations is an AI workflow automation tool. A flow starts on a schedule, a form, a webhook (Pro and up), or an event in Slack, Gmail, or HubSpot. Steps branch, loop, wait for approval, call AI agents, and act across 100+ integrations. Automations run on every plan, with 10 runs per billing period on Free. Premium integrations need a paid plan. [Learn more →](https://www.taskade.com/blog/autonomous-agent-actions-generate-automations) |
| [Zapier AI](https://zapier.com/)                              | Free tier | App connections       | Natural language automation. 6,000+ integrations.                                                                                                                                                                                                                                                                                                                                                                                                               |
| [Make (Integromat)](https://www.make.com/)                    | Free tier | Complex flows         | Visual automation with AI scenario builder.                                                                                                                                                                                                                                                                                                                                                                                                                     |
| [n8n](https://n8n.io/)                                        | Free      | Self-hosted           | Open-source automation with AI nodes.                                                                                                                                                                                                                                                                                                                                                                                                                           |
| [Lindy](https://www.lindy.ai/)                                | Paid      | AI employees          | Create AI agents for entire job functions.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| [Gumloop](https://www.gumloop.com/)                           | Free tier | Visual workflows      | AI-powered workflow automation. 4M+ workflows processed daily. Visual builder for non-technical users.                                                                                                                                                                                                                                                                                                                                                          |
| [CodeWords](https://www.codewords.ai/)                        | Free tier | Chat-based automation | Describe automations in plain language. 2,700+ integrations. AI assistant builds, tests, and deploys workflows.                                                                                                                                                                                                                                                                                                                                                 |
| [Activepieces](https://www.activepieces.com/)                 | Free      | Open source           | Open-source Zapier alternative with AI.                                                                                                                                                                                                                                                                                                                                                                                                                         |

---

## MCP & Model Context Protocol

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) is an open standard that enables AI tools to connect with external data sources and services. Essential infrastructure for advanced vibe coding. [MCP Guide →](https://www.taskade.com/blog/mcp) · [OpenAPI to MCP Generator →](https://www.taskade.com/blog/openapi-to-mcp-code-generator)

### Official MCP Resources

| Resource                                                                                  | Type      | Why It's Awesome                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [MCP Specification](https://github.com/modelcontextprotocol/modelcontextprotocol)         | Docs      | The official protocol specification. Understand how MCP works.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)                      | SDK       | 24k+ stars. Build MCP servers and clients in Python.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)              | SDK       | 13k+ stars. Build MCP servers and clients in TypeScript.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector)                        | Tool      | Visual testing tool for MCP servers. Debug your integrations.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| [Taskade MCP](https://github.com/taskade/mcp)                                             | Tooling   | Official open-source MCP server. The hosted server at `https://www.taskade.com/mcp` signs you in with OAuth. The local package (`npx -y @taskade/mcp-server`) forwards to the hosted server. Both work on every plan, Free included. Each plan sets a daily number of MCP calls for each person, and Free gets 100. The `--legacy` flag serves the version 0.2 tools. The hosted server connects Claude, Cursor, and other agents to a Taskade workspace. There, they edit projects and agents, create automations, copy App Kits, and send app requests to Taskade EVE. Pair it with Taskade Skills. |
| [Connect Claude & Cursor via MCP](https://www.taskade.com/blog/connect-claude-cursor-mcp) | Guide     | Point Claude Desktop or Cursor at the hosted Taskade MCP server and edit a live Taskade Genesis app.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| [FastMCP](https://github.com/PrefectHQ/fastmcp)                                           | Framework | The fastest way to build MCP servers. Pythonic API that makes agent-friendly tools easy. From the creator of Prefect.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

### MCP Server Collections

Curated collections of ready-to-use MCP servers.

| Resource                                                                | Stars   | Why It's Awesome                                                     |
| ----------------------------------------------------------------------- | ------- | -------------------------------------------------------------------- |
| [Official MCP Servers](https://github.com/modelcontextprotocol/servers) | High    | Reference implementations: filesystem, Git, fetch, memory, and more. |
| [awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers)     | High    | Community-curated list of MCP servers for every use case.            |
| [MCP Registry](https://github.com/modelcontextprotocol/registry)        | Growing | Official registry service. Like an app store for MCP servers.        |
| [Microsoft MCP Servers](https://github.com/microsoft/mcp)               | Growing | Official Microsoft/Azure MCP integrations.                           |

### Trending MCP Servers

The most popular MCP servers in 2026, ranked by community adoption.

| Server                                                                       | What It Does                                             | Why It's Awesome                                                                                 |
| ---------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [Context7](https://github.com/upstash/context7)                              | Injects version-specific library docs into AI prompts    | #1 most popular MCP server. Eliminates hallucinated APIs. By Upstash.                            |
| [Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP)     | Terminal control, file search, and diff editing          | 26K+ weekly downloads. Supports Excel, PDF, DOCX reading.                                        |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Wires agents to a live Chrome over the DevTools Protocol | Official Google server. The standard answer to "the agent cannot see what it built". 62k+ stars. |
| [Serena](https://github.com/oraios/serena)                                   | Symbol-level code retrieval and editing                  | Semantic navigation for large codebases. 28k+ stars.                                             |
| [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)       | Indexes a codebase into a persistent knowledge graph     | 158 languages, single binary. 49k+ stars.                                                        |

> **See also:** [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (92K+ ★) for the full community-curated MCP server directory.

### MCP Design Principles

Best practices for building MCP servers that agents can actually use. Based on Jeremiah Lowin's research and practitioner experience.

| Principle                      | What To Do                                                                                             | Why It Matters                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| **Design for outcomes**        | Name tools by what they achieve (`get_customer_status`), not HTTP operations (`post_api_v2_customers`) | Agents think in goals, not API specs. Outcome-oriented tools get selected more reliably.      |
| **Flatten arguments**          | Use simple, flat parameters instead of nested JSON schemas                                             | Nested objects confuse agents. Flat args = fewer hallucinated parameters.                     |
| **Keep tool count under 50**   | Curate ruthlessly. Remove tools agents never select.                                                   | Performance degrades sharply above ~50 tools. Less is more for agent accuracy.                |
| **Errors are prompts**         | Return helpful error messages that guide the agent to self-correct                                     | `"Missing required field: customer_id (use list_customers to find it)"` > `"400 Bad Request"` |
| **Don't auto-convert OpenAPI** | Hand-design agent-facing tools instead of auto-generating from REST specs                              | Auto-generated servers inherit REST assumptions that confuse agents.                          |

> **Anti-patterns to avoid:** Kitchen-sink servers with 200+ tools, nested JSON schemas, generic CRUD wrappers, and treating MCP as "REST with extra steps." Start with FastMCP to build MCP servers the right way.

### Agent Memory & Context

Tools that give AI agents persistent memory and context.

| Tool                                                                   | Type                               | Why It's Awesome                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [ContextStream](https://contextstream.io)                              | Shared project context MCP         | Hosted MCP server that gives Cursor, Claude Code, Codex and Grok shared project context, with semantic code search, dependency graphs and saved team decisions.                                                                   |
| [Blume](https://blume.codes/)                                          | Desktop context companion          | Monitors coding-agent sessions, surfaces the rules, skills, and hooks shaping each run, proposes reviewable context improvements, and keeps chat history local.                                                                   |
| [Headroom](https://github.com/headroomlabs-ai/headroom)                | Context compression                | Compresses tool output, logs, and RAG chunks before they reach the model. About 20% fewer tokens. Library, proxy, and MCP server. 81k+ stars.                                                                                     |
| [Beads](https://github.com/gastownhall/beads)                          | Issue and memory ledger            | Version-controlled ledger for agent work so sessions resume after crashes. 26k+ stars.                                                                                                                                            |
| [TASKS.md](https://github.com/taskade/tasks.md)                        | Build ledger                       | What was asked, decided, and built with evidence. Next session starts from the file, not from memory.                                                                                                                             |
| [mem0](https://github.com/mem0ai/mem0)                                 | Memory layer                       | Self-improving memory for AI agents. Learns from interactions.                                                                                                                                                                    |
| [Letta (MemGPT)](https://github.com/letta-ai/letta)                    | Agent framework                    | Agents with persistent memory and self-editing capabilities.                                                                                                                                                                      |
| [Tree Ring Memory](https://github.com/TerminallyLazy/Tree-Ring-Memory) | Memory layer                       | Framework-agnostic Rust CLI memory layer for coding agents with local recall, forgetting, audit, and TUI workflows.                                                                                                               |
| [Zep](https://github.com/getzep/zep)                                   | Memory store                       | Long-term memory for AI assistants. Fast retrieval and summarization.                                                                                                                                                             |
| [Mnemoverse](https://github.com/mnemoverse/mcp-memory-server)          | Memory layer                       | Hosted long-term memory for coding agents over MCP, shared across Claude Code, Cursor, VS Code and Codex; rating a recalled memory as helpful or misleading re-ranks what comes back next.                                        |
| [Astrolabio](https://glplabs.eu/en/astrolabio/)                        | Project notebook for coding agents | Native Mac menu bar app that keeps one plain-text notebook per project, with status, decisions, rules and to-dos, which Claude Code, Codex, Cursor and Antigravity read at the start of each session and update when they finish. |

---

## Agent Skills

Skills are reusable, versioned instruction packages (a `SKILL.md` file plus optional scripts) that any coding agent can load. The open [Agent Skills](https://agentskills.io) standard has contributions from Anthropic, Microsoft, and Google, and more than 40 products read the same format.

| Resource                                                                              | Type                 | Why It's Awesome                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Agent Skills Specification](https://github.com/agentskills/agentskills)              | Spec                 | The open `SKILL.md` standard. 28k+ stars. Start here to understand the format.                                                                                                                                                                 |
| TASKS.md                                                                              | Spec + skill         | The build ledger a coding agent keeps. What was asked, decided, and built with evidence. `npx skills add taskade/tasks.md`.                                                                                                                    |
| [superpowers](https://github.com/obra/superpowers)                                    | Skills + methodology | Agentic skills framework and software-development methodology. 335k+ stars, the second most-starred repository in this space.                                                                                                                  |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)                 | Collection           | Production engineering skills for coding agents from Addy Osmani. 123k+ stars.                                                                                                                                                                 |
| [skills.sh](https://github.com/vercel-labs/skills)                                    | Package manager      | `npx skills add owner/repo` installs a skill across 40+ agents. From Vercel Labs. 42k+ stars.                                                                                                                                                  |
| [Claude Code Plugins](https://github.com/anthropics/claude-code/tree/main/plugins)    | Examples             | Official plugin and skill examples for Claude Code.                                                                                                                                                                                            |
| [Taskade Skills](https://github.com/taskade/skills)                                   | Collection           | MIT-licensed skills that teach Claude Code, Cursor, Codex, and other agents to build Taskade apps, agents, and automations through the hosted Taskade MCP server, which works on every plan, Free included. `npx skills add taskade/skills`.   |
| [Alfred (formerly Off Grid AI skills)](https://github.com/wednesday-solutions/alfred) | Collection           | 15 MIT-licensed skills from Wednesday Solutions that test each change in your real app, put the results on one review page, and change old code safely. Paid Pro playbooks are sold separately. `npx skills add wednesday-solutions/alfred`.   |
| [wasp-agent-plugins](https://github.com/wasp-lang/wasp-agent-plugins)                 | Skills               | Official Wasp skills for Claude Code and other coding agents that add features to, run, and deploy full-stack Wasp apps.                                                                                                                       |
| [Sendbird Client Plugin](https://github.com/sendbird/sendbird-client-plugin)          | Plugin + skills      | 18 Apache-2.0 skills for Claude Code and Codex that add Sendbird Chat, UIKit, and Calls to iOS, Android, React, and React Native apps from Sendbird documentation and the SDK installed in the project, with a Sendbird account and App ID.    |
| [Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills)              | Collection           | Eight MIT-licensed skills that guide a coding agent through Three.js and WebGL apps and games, from scene design and gameplay to profiling and release QA, with an optional Playwright visual QA harness.                                      |
| [MicroKit UI](https://github.com/henriquegpb/microkit)                                | Skill + registry     | MIT-licensed skill that audits a React interface for missing interaction feedback, such as async buttons with no pending state or destructive actions with no safeguard, and installs matching accessible components from its shadcn registry. |

---

## Open Source Tools

Self-host and customize your vibe coding stack.

| Tool                                                                   | Language   | Best For                      | Why It's Awesome                                                                                                                                                                                                                                                 |
| ---------------------------------------------------------------------- | ---------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OpenHands                                                              | Python     | Autonomous agents             | Open-source Devin alternative. Full coding agent.                                                                                                                                                                                                                |
| [Aider](https://github.com/Aider-AI/aider)                             | Python     | Terminal pairing              | Best open-source AI pair programmer.                                                                                                                                                                                                                             |
| [Continue](https://github.com/continuedev/continue)                    | TypeScript | IDE extension                 | Open-source Copilot. Use any model.                                                                                                                                                                                                                              |
| [Open Interpreter](https://github.com/openinterpreter/openinterpreter) | Python     | Computer use                  | AI that controls your computer through code.                                                                                                                                                                                                                     |
| [Tabby](https://github.com/TabbyML/tabby)                              | Rust       | Self-hosted Copilot           | Run your own code completion server.                                                                                                                                                                                                                             |
| [Ollama](https://ollama.com/)                                          | Go         | Local models                  | Run LLMs locally. Essential for private vibe coding.                                                                                                                                                                                                             |
| [bolt.diy](https://github.com/stackblitz-labs/bolt.diy)                | TypeScript | Self-hosted Bolt              | Open-source fork of Bolt.new. Run locally with any LLM provider. Community-driven.                                                                                                                                                                               |
| [Cloudflare VibeSDK](https://github.com/cloudflare/vibesdk)            | TypeScript | Deploy-your-own               | Open-source platform to deploy your own vibe coding environment. Isolated sandboxes on Cloudflare Workers.                                                                                                                                                       |
| [LM Studio](https://lmstudio.ai/)                                      | Electron   | Local GUI                     | Desktop interface for running local models.                                                                                                                                                                                                                      |
| [Vicoa](https://vicoa.ai)                                              | Python     | Agentic IDE                   | Self-hostable AI orchestrator for running Claude Code, Codex, OpenCode, Gemini, Cursor, Copilot, Kimi, and Hermes from desktop, web, or mobile, with real-time sync, parallel Git worktrees, and push notifications. [Source](https://github.com/vicoa-ai/vicoa) |
| [Kapitsa](https://github.com/nace-ai/kapitsa)                          | C++        | Local models on Apple silicon | Native inference engine for Macs with OpenAI- and Anthropic-compatible APIs that starts Claude Code, Codex, OpenCode or Pi on a local model in one command.                                                                                                      |

---

## AI Frameworks & SDKs

Libraries and frameworks for building AI-powered applications and agents.

### Agent Frameworks

Build custom AI agents and multi-agent systems.

| Framework                                                                 | Language   | Stars | Why It's Awesome                                                                                          |
| ------------------------------------------------------------------------- | ---------- | ----- | --------------------------------------------------------------------------------------------------------- |
| [LangChain](https://github.com/langchain-ai/langchain)                    | Python     | 144k+ | The most popular LLM framework. Chains, agents, RAG, and tool use.                                        |
| [CrewAI](https://github.com/crewAIInc/crewAI)                             | Python     | 57k+  | Multi-agent orchestration. Assign roles, goals, and tools to AI crews.                                    |
| [Dify](https://github.com/langgenius/dify)                                | Python/TS  | 153k+ | Open-source LLMOps platform. Visual prompt engineering and agent builder.                                 |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai)                    | Python     | 19k+  | Type-safe AI agent framework from the Pydantic team. Production-ready.                                    |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Python/C#  | 230+  | Microsoft's successor to AutoGen. Builds AI agents and multi-agent workflows in Python and .NET.          |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel)           | C#/Python  | 28k+  | Microsoft's SDK for integrating AI into existing applications.                                            |
| [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | Python/TS  | 8k+   | Anthropic's official SDK for building custom AI agents. Progressive context disclosure and skills system. |
| [Mastra](https://github.com/mastra-ai/mastra)                             | TypeScript | 27k+  | Open-source AI agent framework. Workflows, RAG, integrations, and evals in TypeScript.                    |

### AI SDKs & Libraries

SDKs for integrating AI models into your applications.

| SDK                                                          | Language   | Why It's Awesome                                                        |
| ------------------------------------------------------------ | ---------- | ----------------------------------------------------------------------- |
| [Vercel AI SDK](https://github.com/vercel/ai)                | TypeScript | Streaming UI components for AI chat. Works with Next.js, React, Svelte. |
| [LlamaIndex](https://github.com/run-llama/llama_index)       | Python     | Data framework for LLM apps. Best-in-class RAG and data connectors.     |
| [Haystack](https://github.com/deepset-ai/haystack)           | Python     | End-to-end NLP framework. Pipelines for search, QA, and agents.         |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | JavaScript | All-in-one AI desktop app. Use any LLM with your documents.             |

### Benchmarks & Evaluation

Measure AI coding capabilities.

| Tool                                                          | Type          | Why It's Awesome                                                                                                                                                                                                                  |
| ------------------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench)           | Benchmark     | Tests AI on real GitHub issues. The standard for measuring coding ability.                                                                                                                                                        |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent)           | Agent         | Princeton's AI agent that resolves GitHub issues. Top SWE-bench performer.                                                                                                                                                        |
| [Aider Leaderboard](https://aider.chat/docs/leaderboards/)    | Benchmark     | Compares AI models on real coding tasks. Updated regularly.                                                                                                                                                                       |
| [Vibe Coding Profiler](https://www.vibe-coding-profiler.com/) | Profiler      | Analyzes Git history to reveal your AI-assisted engineering style and vibe coding persona.                                                                                                                                        |
| [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) | Record/Replay | Records an agent run below the harness and replays it offline with the network off, so a failure is reproducible instead of intermittent. Forks from any checkpoint onto another model to compare decisions from identical state. |

---

## Documentation & Templates

Resources and templates for structuring AI-assisted development projects.

### Project Configuration

Files and templates that help AI understand your codebase.

| Resource                                                                           | Type       | Why It's Awesome                                                                                                                                                               |
| ---------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [AGENTS.md](https://agents.md/)                                                    | Template   | Open format for guiding coding agents in your repository.                                                                                                                      |
| TASKS.md                                                                           | Spec       | AGENTS.md says how to work. TASKS.md says what happened: the request, the exclusions, and the evidence. Apache-2.0.                                                            |
| [Claude Code Project Configuration](https://code.claude.com/docs/en/settings)      | Docs       | Configure repository-level guidance and behavior for Claude Code.                                                                                                              |
| [CodeGuide](https://codeguide.dev/)                                                | Generator  | AI-powered documentation generator. Creates guides AI can understand.                                                                                                          |
| [cursor-rules](https://github.com/PatrickJS/awesome-cursorrules)                   | Collection | Curated .cursorrules files for different frameworks and languages.                                                                                                             |
| [llms.txt](https://llmstxt.org/)                                                   | Spec       | Standard for making websites AI-friendly. Provide structured context to LLMs visiting your site.                                                                               |
| [Taskade Developer Docs](https://www.taskade.com/docs)                             | Docs       | Official API, MCP, and Taskade Genesis developer documentation.                                                                                                                |
| [agent-provider-configs](https://github.com/henrikdukefoss/agent-provider-configs) | Docs       | Copy-paste base URL, key and model configs for 31 coding agents on any OpenAI- or Anthropic-compatible provider.                                                               |
| [Safe Vibe Coding Kit](https://github.com/berkantshn/safe-vibe-coding-kit)         | Template   | Free, MIT-licensed CLAUDE.md rules and slash commands for non-developers on Claude Code, with a gitleaks scan before every commit and approval before force push or deletions. |

### Prompt Templates

Reusable prompts for common vibe coding tasks.

| Resource                                                                             | Type       | Why It's Awesome                                                                                                                                            |
| ------------------------------------------------------------------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [prompts.chat (formerly awesome-chatgpt-prompts)](https://github.com/f/prompts.chat) | Collection | 168k+ stars. Community prompts including dev-focused ones.                                                                                                  |
| [Fabric Patterns](https://github.com/danielmiessler/fabric)                          | Framework  | AI prompt patterns for coding, writing, and analysis.                                                                                                       |
| [Awesome AI Prompts](https://github.com/shauryagangrade/awesome-ai-prompts)          | Collection | Verification-first prompts for AI coding agents: each one makes the agent read the code, run the tests, and show evidence before claiming the task is done. |

### Boilerplates & Starters

Pre-configured projects optimized for vibe coding workflows.

| Resource                                                                | Stack           | Why It's Awesome                                                                                                                                                        |
| ----------------------------------------------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [create-t3-app](https://create.t3.gg/)                                  | Next.js + tRPC  | Type-safe full-stack. Great AI context from TypeScript.                                                                                                                 |
| [Wasp](https://wasp.sh/)                                                | React + Node    | Rails-like full-stack framework for React, Node.js and Prisma, with first-party rule files, skills and plugins for coding agents.                                       |
| [Kiro Boilerplates](https://github.com/topics/kiro-ide)                 | Various         | Community templates for Amazon Kiro spec-driven development.                                                                                                            |
| [Taskade App Kit Template](https://github.com/taskade/app-kit-template) | Taskade Genesis | MIT-licensed template for a Taskade Genesis app kit: projects, AI agents, automations and app UI as JSON files that you fork, edit and import into a Taskade workspace. |

---

## Best Practices & Workflows

Practical techniques for effective vibe coding, sourced from practitioners and the developer community.

### Prompting Techniques

Strategies for getting better results from AI coding tools.

| Technique                     | Description                                                                                                     | Source                 |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------- | ---------------------- |
| **Pseudocode-First**          | Write pseudocode or step-by-step logic before asking AI to implement. Reduces errors and gives AI clear intent. | HN Community           |
| **Progressive Prompting**     | Start with high-level architecture, then drill into components. Don't try to build everything in one prompt.    | AI Prompting Guide     |
| **Function-Signature Method** | Define function signatures and types first, then ask AI to implement the bodies. Type safety guides the AI.     | HN Community           |
| **Doc Embedding**             | Paste documentation snippets into your prompt so the AI uses the correct APIs and conventions.                  | Practitioner consensus |
| **Test-First Prompting**      | Write tests before asking AI to implement code. Tests become the specification.                                 | HN Mega-Thread         |

### Session & Context Management

Keep AI productive across long coding sessions.

| Practice                   | Description                                                                                                             | Source                                                                                                        |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Preserve Session Logs**  | Configure `cleanupPeriodDays: 99999` in Claude Code to keep JSONL logs. Link sessions to Git commits for auditability.  | Simon Willison                                                                                                |
| **Know When to Reset**     | Start fresh when you notice "context rot" — AI repeating mistakes or losing track of the codebase. Time-box sessions.   | Armin Ronacher                                                                                                |
| **DISCOVERIES.md Pattern** | Keep a retrospective file of approaches that failed and why. Feed it to new sessions so the AI doesn't repeat mistakes. | HN Mega-Thread                                                                                                |
| **Checkpoint with Git**    | Commit frequently before asking AI to make large changes. Makes it easy to revert if the AI goes off track.             | Practitioner consensus                                                                                        |
| **Split Complex Tasks**    | Break work into small, focused tasks rather than asking for everything at once. Each task = one clear objective.        | [Multi-Agent Best Practices →](https://www.taskade.com/blog/best-practices-for-building-multi-agent-ai-teams) |

### Code Quality & Review

Maintain quality when AI generates your code.

| Practice                     | Description                                                                                              | Source                    |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------- |
| **Always Review Diffs**      | Never blindly accept AI-generated code. Read every diff, especially security-sensitive changes.          | Armin Ronacher            |
| **Steering Files**           | Use .cursorrules, AGENTS.md, or CLAUDE.md to set coding standards, conventions, and constraints.         | Documentation & Templates |
| **Lock Dependencies**        | Specify exact versions in your steering files. AI may suggest outdated or incompatible package versions. | Practitioner consensus    |
| **Run Tests Before & After** | Always run your test suite before and after AI modifications. Catch regressions immediately.             | Practitioner consensus    |

### Harness Engineering

The 2026 meta-skill: designing the scaffolding around AI models for maximum agent effectiveness.

| Principle                    | What It Means                                                                                                                          | Source                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Fewer tools > more tools** | Agent accuracy drops sharply above ~50 tools. Generic tools (bash, file read/write) outperform specialized ones.                       | Practitioner consensus                                                         |
| **File system as memory**    | Use markdown files (CLAUDE.md, DISCOVERIES.md) as persistent memory instead of complex databases. Agents read files naturally.         | Documentation & Templates                                                      |
| **Verify, don't trust**      | Always validate agent output. Plan mode achieves 2-3x higher success on complex tasks. Diff review and test suites are non-negotiable. | Practitioner consensus                                                         |
| **Context > prompts**        | Progressive context disclosure (agents discover context via --help, file reading) beats pre-loaded mega-prompts.                       | [Claude Code Docs](https://code.claude.com/docs/en/overview)                   |
| **Simplify relentlessly**    | Each model generation makes simpler harnesses more effective. Complexity you add today becomes drag tomorrow.                          | [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) |

> **Key insight:** "The model is no longer the bottleneck. The harness is." — The best vibe coders in 2026 aren't prompt engineers; they're harness engineers.

### Context Engineering

The evolution beyond prompt engineering — designing the information architecture that surrounds AI agents. [Context Engineering Guide →](https://github.com/coleam00/context-engineering-intro)

| Technique                       | Description                                                                                                                              | Source                    |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **Steering Files**              | CLAUDE.md, .cursorrules, AGENTS.md — project-level context that persists across sessions. The most impactful single change you can make. | Documentation & Templates |
| **Progressive Disclosure**      | Don't dump everything into the prompt. Let agents discover context via file reading, --help, and tool exploration.                       | Claude Code Docs          |
| **Context Budgeting**           | Allocate context window strategically: 40% task, 30% codebase, 20% examples, 10% constraints. Measure what gets cut.                     | Practitioner consensus    |
| **Knowledge Graphs as Context** | Feed structured relationships (not just documents) to agents. DISCOVERIES.md, architecture diagrams, dependency maps.                    | HN Mega-Thread            |

### Spec-Driven Development

Write specifications first, then let agents implement. Rigor migrates from code review to specs and tests.

| Technique                | Description                                                                                                                                 | Source                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| **TDD as Specification** | Write tests before asking agents to implement. Tests prevent agents from "cheating" by writing code that passes trivially.                  | HN Mega-Thread         |
| **Risk Tiering**         | Match verification effort to blast radius. Low-risk (UI copy) → quick review. High-risk (auth, payments) → full test suite + manual review. | Practitioner consensus |
| **Decision Tables**      | For complex business logic, define all input/output combinations in a table before implementing. Agents excel at table-to-code.             | Practitioner consensus |

### From Idea to Deployed App

```
Traditional Development          Vibe Coding
─────────────────────           ────────────
Plan up front           →       One-page PRD
Design in Figma         →       Describe UI
Build backend           →       AI generates
Write frontend          →       One prompt
Test manually           →       AI suggests tests
Deploy setup            →       Instant URL
```

| Phase             | Taskade Genesis                     | Traditional Vibe Coding     |
| ----------------- | ----------------------------------- | --------------------------- |
| **0. Planning**   | Write PRD in Taskade project        | Create PRD document         |
| **1. Wireframe**  | Describe UI in prompt               | Use Figma/Miro              |
| **2. Data Model** | AI auto-creates workspace structure | Define schemas manually     |
| **3. Generation** | One prompt = live app               | Iterate with AI coding tool |
| **4. Deploy**     | Instant URL                         | Configure hosting           |
| **5. Iterate**    | Update workspace, app evolves       | Redeploy manually           |

### 8 Best Practices for Production Vibe Coding

Based on [real commercial projects](https://www.taskade.com/blog/vibe-coding-for-teams):

| Practice                       | What to Do                                            | Why It Matters                             |
| ------------------------------ | ----------------------------------------------------- | ------------------------------------------ |
| **1. Define Intent Clearly**   | Create a one-page PRD outlining goals                 | Helps AI understand what you're building   |
| **2. Wireframe First**         | Sketch key screens and data flows                     | Prevents AI from guessing layouts          |
| **3. Structure Data Early**    | Establish naming conventions and database structure   | Prevents "AI spaghetti code"               |
| **4. Prompt with Context**     | Break requests into goal-driven steps                 | AI understands foundation before advancing |
| **5. Review Before Accepting** | Test functionality, check structure, inspect security | Prevents regression risk                   |
| **6. Document Decisions**      | Maintain prompt log and decision record               | Ensures continuity for future builders     |
| **7. Security-First**          | Never hardcode credentials, use environment variables | Protects sensitive data                    |
| **8. Know When to Scale**      | Transition to structured platforms for real users     | Move from experimentation to stability     |

### Vibe Coding Business Playbook

How builders are monetizing vibe-coded apps in 2026.

| Revenue Model            | How It Works                                                               | Taskade Genesis Fit                                                                                   |
| ------------------------ | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Micro-SaaS**           | Build niche tools (invoice generators, booking systems) and charge monthly | One prompt builds the app. Connect Stripe to take payments (a premium integration on paid plans).     |
| **Agency / Freelance**   | Build client apps with AI tools and charge for each project                | Clone App Kits from Taskade App Factory, customize per client, deploy on a custom domain (Pro and up) |
| **Templates & App Kits** | Sell pre-built app templates on marketplaces                               | Publish an App Kit to Taskade App Factory, set **Let others clone** to **Paid**, and enter a price    |
| **Internal Tools**       | Replace expensive enterprise software with custom-built alternatives       | Workspace DNA means apps connect to the data already in your workspace                                |
| **AI Agent Services**    | Deploy trained agents as standalone products                               | Train on client data. A password on the shared agent needs Pro and up. Embed the agent on a website.  |

> **Getting started:** Build your first app → Clone an App Kit from Taskade App Factory → Customize → Deploy on your own domain (Pro and up) → Accept payments through Stripe (paid plans).

### Bring Your Own Key (BYOK)

Some tools let you connect an API key from an AI provider. You pick the model, and the provider bills the model use.

| Tool                                                          | Where your key works                                                                                                                                                                           | Plan                                                                                                                    |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [Taskade Genesis](https://www.taskade.com/learn/account/byok) | Your key runs custom AI agents, Taskade EVE app builds and automation AI steps, with a Taskade step fee for EVE and automation steps (without a key, TSK-Auto picks a model for each request). | OpenAI, Anthropic and Google on Pro and up. OpenRouter, Fireworks, Groq, Mistral, DeepSeek and more on Business and up. |
| Smallwright                                                   | Your key runs the model that writes and builds native Android apps on the phone.                                                                                                               | Free                                                                                                                    |
| DevIntern                                                     | Your keys run ticket-to-PR jobs on your own machines.                                                                                                                                          | Free tier                                                                                                               |

---

## Security & Pre-Deploy Checks

The most common objection to vibe coding is "the app demos well and ships insecure". Run these checks before you put real users on an AI-built app. See also the [Security & Cost Terms](#security--cost-terms) glossary.

### Pre-Deploy Checklist

| Check                                        | What To Do                                                                         | Why It Matters                                                                       |
| -------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Secrets out of the code**                  | Move every key and password to environment variables. Scan the repository history. | AI scaffolds often hard-code credentials to make a demo work.                        |
| **Real authorization, not placeholder auth** | Test that user A cannot read user B's records by changing an ID in the URL.        | IDOR is the most common flaw in AI-generated apps.                                   |
| **Row-level security on**                    | Enable RLS in PostgreSQL or Supabase and write a policy for every table.           | Access rules then hold even when the app code has a bug.                             |
| **Input validation at the edge**             | Validate and size-limit every request body and query parameter on the server.      | The model writes the happy path first. Hostile input comes later.                    |
| **Dependency audit**                         | Run `npm audit`, `pip-audit`, or the equivalent, and pin versions.                 | AI suggests packages from training data, some of which are outdated or typosquatted. |
| **Rate limits and cost caps**                | Add rate limits on public endpoints and a hard spend cap on every AI API key.      | One public form plus one unmetered key equals a surprise bill.                       |
| **Agent QA pass**                            | Run an automated agent or a browser MCP against the deployed app before launch.    | Catches the flows nobody clicked through by hand.                                    |

### Security Tools

| Tool                                                                                                             | Pricing                                         | Best For                                            | Why It's Awesome                                                                                                                                                                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [gitleaks](https://github.com/gitleaks/gitleaks)                                                                 | Free                                            | Secret scanning                                     | Finds hard-coded secrets in code and Git history. 28k+ stars. Runs as a pre-commit hook or in CI.                                                                                                                                                                                                             |
| [Semgrep](https://github.com/semgrep/semgrep)                                                                    | Free tier                                       | Static analysis                                     | Fast, rule-based code scanning with thousands of community rules for injection, auth, and secrets.                                                                                                                                                                                                            |
| [Prbl](https://getprbl.com)                                                                                      | Free scan and free GitHub Action; paid rewriter | Scanning AI-built apps                              | Scans a live URL or repo for the flaws AI tools ship most: hardcoded keys, dashboards that render without login, open Supabase tables. 15 rules mapped to OWASP, built from scanning 2,148 AI-built repos; the dataset is public.                                                                             |
| [agent-qa](https://github.com/vostride/agent-qa)                                                                 | Free (source-available)                         | Automated QA                                        | Self-improving QA agent for natural-language web and mobile tests with memory, CLI, MCP, and skills.                                                                                                                                                                                                          |
| Chrome DevTools MCP                                                                                              | Free                                            | Agent verification                                  | Lets your coding agent open the deployed app in a real browser and check what it built.                                                                                                                                                                                                                       |
| [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Free                                            | Reference                                           | The standard list of risks for apps that call language models: prompt injection, insecure output handling, and more.                                                                                                                                                                                          |
| [VibeRaven](https://github.com/ohad6k/VibeRaven)                                                                 | Free tier                                       | PostgreSQL and Supabase launch checks               | Flags missing RLS, keys exposed to the browser and unverified Stripe webhooks in a repo, and replays two-user statement orders on an in-process PostgreSQL to prove race-condition bugs and their fixes.                                                                                                      |
| [Ironheights](https://github.com/Frank-Masciopinto/ironheights)                                                  | Free (Apache-2.0)                               | Vetting agent skills before install                 | Statically scans `SKILL.md` skill folders for prompt injection, hidden text, credential reads and remote-exec installs before you install them. `ironheights drift` flags later changes to skills and MCP servers that you approved, in any agent.                                                            |
| [Bossanova](https://bsnv.app)                                                                                    | Free tier                                       | Local credential use by AI                          | Proprietary Windows/macOS encrypted vault with optional MCP that separates per-item AI access from approvals to use credentials in HTTPS requests or program executions.                                                                                                                                      |
| [vibe-shield](https://github.com/avivgerz-hue/vibe-shield)                                                       | Free (MIT)                                      | Scanning AI-generated code                          | Static security scanner and MCP guard with 85+ rules for leaked client secrets, unauthenticated API routes, Supabase RLS gaps, prompt injection sinks, and SKILL.md or MCP poisoning.                                                                                                                         |
| [AsItIs](https://github.com/Katta041/asitis-agent-tools)                                                         | Free (MIT)                                      | Checking agent instruction files                    | Read-only linter for CLAUDE.md, AGENTS.md, SKILL.md, Cursor rules and Copilot instructions that flags text hidden in HTML comments or invisible characters, files the agent never loads, broken `@` imports and vendor size limits, and runs as a CLI (`npx -y asitis lint`), GitHub Action or MCP server.    |
| [Speakeasy Control Plane](https://www.speakeasy.com/product/ai-control-plane)                                    | Open source (AGPL-3.0), pay-as-you-go hosting   | MCP access governance                               | Governs which MCP tools coding agents can call, with permissions tied to your identity provider, a policy check on every action, and a searchable log of every tool call.                                                                                                                                     |
| [Greenlit](https://greenlit.priberry.com)                                                                        | Free (Apache-2.0)                               | Lovable, Bolt, v0 and Replit apps before launch     | Grades a deployed app A to F for secret keys in its JavaScript bundles, a Supabase service-role key in the browser, source maps and missing security headers, with a fix prompt to paste back into the builder.                                                                                               |
| [vetkit](https://vetkit.dev)                                                                                     | Free check and free Quick Scan; paid full scans | Lovable, Bolt and Cursor apps on Supabase           | Reads a GitHub repo without running it and flags server keys behind public `VITE_` variables, Supabase tables without RLS, policies that let users change their own role, committed secrets and vulnerable dependencies.                                                                                      |
| [DevLab MCP Scanner](https://github.com/devlab-group/mcp-scanner)                                                | Free (Apache-2.0)                               | Checking MCP servers before agents use them         | In an MCP server's source code or npm/PyPI package it traces tool inputs to command, file and network sinks; on a live endpoint it checks whether a login is enforced; it also reports what it could not check.                                                                                               |
| [Guardiano](https://glplabs.eu/en/guardiano/)                                                                    | Free; Pro €49 one-time                          | Running coding agents on a Mac without reading code | Native Mac menu bar app that logs every action of Claude Code, Codex, Cursor and Antigravity for free, and in Pro pauses risky actions, such as deleting outside the project or running a script from the internet, asks Allow or Block in plain words, and keeps a 7-day copy of the files an agent changes. |

---

## Prompt Engineering

Master the art of talking to AI. [AI Prompt Engineering Guide →](https://www.taskade.com/blog/ai-prompt-engineering)

### Guides & Courses

| Resource                                                                                                                                           | Type      | Why It's Awesome                                                                                                             |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| [AI Prompting Guide](https://www.taskade.com/blog/ai-prompting-guide)                                                                              | Guide     | Practical prompting techniques for vibe coding workflows.                                                                    |
| [Leaked AI Prompts Study](https://www.taskade.com/blog/leaked-ai-prompts-study)                                                                    | Analysis  | Learn from real-world system prompts. What makes them effective.                                                             |
| [Prompting Best Practices (Claude Docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Reference | Official prompt engineering guide for Claude models. Covers clarity, examples, XML structure, thinking, and agentic systems. |
| [OpenAI Cookbook](https://developers.openai.com/cookbook)                                                                                          | Tutorials | Practical examples from OpenAI.                                                                                              |
| [Learn Prompting](https://learnprompting.org/)                                                                                                     | Course    | Free course that covers the whole topic.                                                                                     |
| [Prompt Engineering Guide](https://www.promptingguide.ai/)                                                                                         | Guide     | Research-backed techniques.                                                                                                  |
| [Brex Prompt Engineering](https://github.com/brexhq/prompt-engineering)                                                                            | Guide     | Real-world production prompts.                                                                                               |

### Prompt Tools

| Tool                                            | Pricing     | Why It's Awesome                   |
| ----------------------------------------------- | ----------- | ---------------------------------- |
| [PromptPerfect](https://promptperfect.jina.ai/) | Free tier   | Automatically optimizes prompts.   |
| [Promptbase](https://promptbase.com/)           | Marketplace | Buy and sell proven prompts.       |
| [FlowGPT](https://flowgpt.com/)                 | Free        | Community prompt sharing.          |
| Dust                                            | Free tier   | Build prompt chains and workflows. |

---

## Vibe Coding Philosophies

### From Code to Outcomes

Traditional coding requires you to think in code — variables, functions, syntax, frameworks. Vibe coding inverts this: you think in outcomes, and AI handles the implementation.

#### Key Principles

1. Describe, don't code: natural language is the new programming language
2. Outcomes over output: focus on what you want, not how to build it
3. Iterate through conversation: refine with prompts, not debugging
4. Ship fast: minutes to deployment, not months
5. Trust the vibes: let AI make implementation decisions

#### The Evolution

| Generation         | Approach               | Who Can Build                |
| ------------------ | ---------------------- | ---------------------------- |
| Traditional Coding | Write code manually    | Developers only              |
| Low-Code           | Visual builders + code | Developers + technical users |
| No-Code            | Visual builders only   | Technical users              |
| **Vibe Coding**    | Natural language       | **Everyone**                 |

### Exploration and Production

The community uses two approaches. Each one fits a different situation.

| Approach             | When to Use                          | Mindset                                            | Outcome                                               |
| -------------------- | ------------------------------------ | -------------------------------------------------- | ----------------------------------------------------- |
| **Exploration Mode** | New projects, prototyping, learning  | "Let AI surprise me. I'll evaluate results."       | Fast iteration, creative solutions, rapid learning    |
| **Production Mode**  | Existing codebases, critical systems | "I know what I want. AI helps me build it faster." | Predictable output, maintainable code, team alignment |

**Key Insight:** The same tools work differently depending on your mode. In exploration, you give AI freedom to architect. In production, you provide constraints and specifications.

**Read more:**
- Two Kinds of Vibe Coding (HN Discussion)
- A Year of Vibes - Flask creator's reflection on production vibe coding.
- Build Without Permission - The philosophy behind rapid experimentation.

### Agentic Workflows

The evolution from code assistance to autonomous agents represents a fundamental shift in how we build software.

**The Spectrum:**
1. Code Completion (Copilot) — Suggests next lines
2. Code Generation (ChatGPT) — Writes functions from descriptions
3. Agentic Coding (Grok Build, Devin) — Plans, implements, and iterates

**Learn more:**
- Agentic AI Systems - How autonomous coding workflows operate.
- [Agentic Workflows for Startups](https://www.taskade.com/blog/agentic-workflows-startup-automation) - Practical automation patterns.
- [Single vs Multi-Agent Systems](https://www.taskade.com/blog/single-agent-systems-versus-multi-agent-ai-teams) - When to orchestrate multiple agents.

### The Middle Loop

A new category of engineering work is emerging between the inner loop (writing code) and the outer loop (shipping to users):

```
┌─────────────────────────────────────────────────────────┐
│  INNER LOOP        MIDDLE LOOP         OUTER LOOP       │
│  (Code)            (Orchestrate)       (Ship)           │
│                                                         │
│  Write code    →   Delegate to agents  →  Deploy        │
│  Debug         →   Evaluate output     →  Monitor       │
│  Test          →   Maintain coherence  →  Iterate       │
│                                                         │
│  Shrinking ←──    THE NEW WORK    ──→  Unchanged        │
└─────────────────────────────────────────────────────────┘
```

**Middle loop skills:** Decomposing tasks into agent-sized units, evaluating agent output quality, maintaining architectural coherence across parallel agents, and knowing when to intervene vs. let agents iterate.

---

## Learning Resources

### Essential Reading

Must-read articles from practitioners who shaped the vibe coding conversation.

| Article                                                                                                  | Author          | Why It's Awesome                                                                                                               |
| -------------------------------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [A Year of Vibes](https://lucumr.pocoo.org/2025/12/22/a-year-of-vibes/)                                  | Armin Ronacher  | Flask creator reflects on a full year of AI-assisted coding. Practical lessons on context rot, when to reset, and code review. |
| [Claude Code Session Logs](https://simonwillison.net/2025/Oct/22/claude-code-logs/)                      | Simon Willison  | How to preserve and analyze Claude Code JSONL logs. Session management as a superpower.                                        |
| [Claude Code for Web Video](https://simonwillison.net/2025/Oct/23/claude-code-for-web-video/#the-result) | Simon Willison  | Terminal-to-HTML workflow. Building a complete video tool through iterative vibe coding.                                       |
| [The Future of AI Programming](https://www.taskade.com/blog/ai-programming-future)                       | Taskade         | Where AI-assisted development is heading. Architecture and workflow predictions.                                               |
| [Software 2.0](https://karpathy.medium.com/software-2-0-a64152b37c35)                                    | Andrej Karpathy | The foundational essay on AI-first software.                                                                                   |

### HN Discussions

High-signal Hacker News threads where practitioners share real-world vibe coding experiences.

| Thread                                                                     | Topic          | Why It's Awesome                                                                                |
| -------------------------------------------------------------------------- | -------------- | ----------------------------------------------------------------------------------------------- |
| [Vibe Coding Tips & Tricks](https://news.ycombinator.com/item?id=43953633) | Techniques     | 500+ comments of battle-tested prompting tips. Pseudocode-first and function-signature methods. |
| [Two Kinds of Vibe Coding](https://news.ycombinator.com/item?id=43942792)  | Philosophy     | Exploration vs. production vibe coding. When to embrace vibes vs. when to be precise.           |
| [AI Coding Mega-Thread](https://news.ycombinator.com/item?id=46352875)     | Best Practices | DISCOVERIES.md pattern, test-first prompting, session management strategies.                    |

### Articles & Thought Pieces

| Article                                                                                               | Author  | Why It's Awesome                                                     |
| ----------------------------------------------------------------------------------------------------- | ------- | -------------------------------------------------------------------- |
| [What is Vibe Coding?](https://www.taskade.com/blog/what-is-vibe-coding)                              | Taskade | Workflow, best practices, and examples.                              |
| [Vibe Coding Tools 2026](https://www.taskade.com/blog/best-vibe-coding-tools)                         | Taskade | Seven platforms compared, with live cloneable Taskade Genesis apps.  |
| [Free AI App Builders](https://www.taskade.com/blog/free-ai-app-builders)                             | Taskade | Compares what the free plan of each AI app builder lets you publish. |
| [The Origin of Living Software](https://www.taskade.com/blog/origin-of-living-software)               | Taskade | How living software replaces static apps.                            |
| [Build Without Permission](https://www.taskade.com/blog/build-without-permission)                     | Taskade | The philosophy behind vibe coding.                                   |
| [How Workspace DNA Works](https://www.taskade.com/blog/how-workspace-dna-works)                       | Taskade | Architecture of workspace-powered apps.                              |
| [What Are AI Agents?](https://www.taskade.com/blog/what-are-ai-agents)                                | Taskade | Understanding autonomous AI.                                         |
| [Agentic AI Systems](https://www.taskade.com/blog/agentic-ai-systems)                                 | Taskade | How agentic workflows and multi-agent orchestration operate.         |
| [Multi-Agent Systems](https://www.taskade.com/blog/multi-agent-systems)                               | Taskade | How multiple AI agents coordinate to solve complex problems.         |
| [Open Source AI Agents](https://www.taskade.com/blog/open-source-ai-agents)                           | Taskade | A guide to open-source agent frameworks and tools.                   |
| [Vibe Coding for Non-Developers](https://www.taskade.com/blog/vibe-coding-for-non-developers)         | Taskade | How non-technical builders can ship software with AI.                |
| [Vibe Coding vs No-Code vs Low-Code](https://www.taskade.com/blog/vibe-coding-vs-no-code-vs-low-code) | Taskade | The key differences and when to use each approach.                   |
| [Will Vibe Coding Kill SaaS?](https://www.taskade.com/blog/will-vibe-coding-kill-saas)                | Taskade | Analysis of vibe coding's impact on the software industry.           |
| [What is Agentic Engineering?](https://www.taskade.com/blog/what-is-agentic-engineering)              | Taskade | The emerging discipline of engineering with autonomous agents.       |

### Tutorials

| Tutorial                                                                                                       | Difficulty   | Why It's Awesome                                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| [Taskade Genesis: Living Apps](https://www.taskade.com/blog/taskade-genesis-living-apps)                       | Beginner     | Build living apps with one prompt.                                                                                                  |
| [AI App Beginner Examples](https://www.taskade.com/blog/ai-app-beginner-examples)                              | Beginner     | Start simple, build confidence.                                                                                                     |
| [AI Dashboard Examples](https://www.taskade.com/blog/ai-dashboard-examples)                                    | Intermediate | Business intelligence with AI.                                                                                                      |
| [How to Build AI Agents](https://www.taskade.com/blog/how-to-build-ai-agents)                                  | Intermediate | Step-by-step agent creation guide.                                                                                                  |
| [Train AI Agents with Your Knowledge](https://www.taskade.com/blog/how-to-train-ai-agents-with-your-knowledge) | Intermediate | Custom knowledge bases for agents.                                                                                                  |
| [AI Automation Guide](https://www.taskade.com/blog/task-automation-guide)                                      | Beginner     | Automate workflows with AI.                                                                                                         |
| [Create Your First App](https://help.taskade.com/en/articles/11957643)                                         | Beginner     | Step-by-step Taskade Genesis tutorial.                                                                                              |
| [Learn Taskade](https://www.taskade.com/learn)                                                                 | Beginner     | First-party tutorials, guides, and docs for Taskade Genesis, agents, and automations.                                               |
| Create an app from a prompt                                                                                    | Beginner     | The live Taskade Genesis builder — one prompt to a running app.                                                                     |
| [Learn Magic](https://learnmagic.ai)                                                                           | Beginner     | Free beginner guide to Claude Code for people who have never coded, with a no-sign-up demo, short guides and copy-in build prompts. |

### YouTube & Video Tutorials

Channels that teach vibe coding.

| Channel/Creator                                                       | Focus                 | Why Watch                                                                                |
| --------------------------------------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------- |
| [Conner Ardman](https://www.youtube.com/@connerardman)                | Tool comparisons      | "Vibe Coding for 100 Hours" series. Compares Lovable, Bolt, Cursor, Claude Code, and V0. |
| [The AI Advantage](https://www.youtube.com/@aiadvantage)              | Practical workflows   | Igor Pogany teaches real-world AI automations and productivity workflows.                |
| [AI Foundations](https://www.youtube.com/@ai-foundations)             | Beginner-friendly     | Drake Surach simplifies AI for creators and entrepreneurs.                               |
| [Fireship](https://www.youtube.com/@Fireship)                         | Quick overviews       | Fast-paced 100-second explainers and JavaScript ecosystem coverage.                      |
| [Theo - t3.gg](https://www.youtube.com/@t3dotgg)                      | Developer perspective | Honest reviews of AI coding tools from a TypeScript/React expert.                        |
| [Builder.io](https://www.youtube.com/@builderio)                      | AI + design           | Visual development and AI-powered design-to-code workflows.                              |
| [Taskade](https://www.youtube.com/@taskade)                           | Workspace DNA         | Official tutorials for Taskade Genesis, AI Agents, and Automations.                      |
| [All About AI](https://www.youtube.com/@AllAboutAI)                   | Tutorials             | Practical AI coding tutorials. Shows building 10,000 lines in hours.                     |
| [Sentdex](https://www.youtube.com/@sentdex)                           | ML/AI                 | Hands-on ML and AI tutorials. Code-heavy, end-to-end systems.                            |
| [Two Minute Papers](https://www.youtube.com/@TwoMinutePapers)         | Research              | AI research explained in 2 minutes. Makes papers accessible.                             |
| [freeCodeCamp](https://www.youtube.com/@freecodecamp)                 | Education             | Free full courses including AI and ML. Democratizing education.                          |
| [Automata Learning Lab](https://www.youtube.com/@AutomataLearningLab) | AI Engineering        | Long tutorials on LangChain, agents, and AI engineering. O'Reilly author.                |
| [Code with Ania Kubów](https://www.youtube.com/@AniaKubow)            | Beginner-friendly     | Accessible AI coding tutorials for beginners.                                            |

**Tutorials and Free Courses:**
- [Claude Code in 15 Minutes](https://creatoreconomy.so/p/claude-code-beginners-tutorial-build-a-movie-app-in-15-minutes) - Build a movie app from scratch.
- [Learn Vibe Coding with AI Tools](https://www.mygreatlearning.com/academy/learn-for-free/courses/learn-vibe-coding-with-ai-tools) - Great Learning's free course.
- Learn Taskade - Official Taskade tutorials and guides.

### Podcasts

| Podcast                                                             | Focus          | Why It's Awesome                                                          |
| ------------------------------------------------------------------- | -------------- | ------------------------------------------------------------------------- |
| [Latent Space](https://www.latent.space/)                           | AI Engineering | Deep technical discussions with AI leaders. The podcast for AI engineers. |
| [Practical AI](https://practicalai.show)                            | Applied AI     | Real-world AI applications. Great for understanding practical use cases.  |
| [The AI Podcast (NVIDIA)](https://ai-podcast.nvidia.com/)           | Industry       | Interviews with AI pioneers and researchers.                              |
| [Lex Fridman Podcast](https://lexfridman.com/podcast/)              | Long-form      | Conversations with AI researchers and founders.                           |
| [The Changelog](https://changelog.com/podcast)                      | Open Source    | Open-source software and the people who make it. Long AI tool episodes.   |
| [Software Engineering Daily](https://softwareengineeringdaily.com/) | Engineering    | Technical interviews covering AI infrastructure and tools.                |

### Taskade Genesis Video Tutorials

| Resource                                                                                                      | Videos | What You'll Learn                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Taskade Genesis Official Playlist](https://www.youtube.com/playlist?list=PL6AK9nQTVp4rA4tpzXAifJ37-YuAuBAjs) | 11     | Complete walkthrough: [Workspace DNA explained](https://www.youtube.com/watch?v=pgMl8GY_6t4), [train AI on your data](https://www.youtube.com/watch?v=WwYePfEgVfw), [UI customization](https://www.youtube.com/watch?v=IjhYI6xKSIw), [model selection](https://www.youtube.com/watch?v=SB1NX8xgyGk), [clone & customize apps](https://www.youtube.com/watch?v=GZsJGDSqchs), and [multi-device building](https://www.youtube.com/watch?v=2tG-plwn-d8). |

### Books

| Book                                                                | Author       | Why It's Awesome                                                                                          |
| ------------------------------------------------------------------- | ------------ | --------------------------------------------------------------------------------------------------------- |
| *AI-Assisted Programming*                                           | Tom Taulli   | Practical guide to coding with AI.                                                                        |
| *Prompt Engineering for Developers*                                 | Various      | O'Reilly coverage of prompt techniques.                                                                   |
| [*Vibe Coding with Confidence*](https://zalt.me/guides/vibe-coding) | Mahmoud Zalt | Web handbook on shipping AI-built apps beyond the demo: plan, build, debug, harden, ship, operate, scale. |

---

## Communities

Where to learn, share, and get help.

### Official Communities

| Community                                                 | Platform | Focus                                                             |
| --------------------------------------------------------- | -------- | ----------------------------------------------------------------- |
| [Taskade App Factory](https://www.taskade.com/apps)       | Web      | Browse live Taskade Genesis apps and clone App Kits.              |
| [Taskade (@taskade)](https://www.taskade.com/@taskade)    | Web      | Official Taskade profile — published apps, agents, and templates. |
| [Claude Developers Discord](https://discord.gg/anthropic) | Discord  | Official Anthropic community. Claude Code help and discussion.    |
| [Cursor Discord](https://discord.gg/cursor)               | Discord  | Help for Cursor, now named Grok Build. 39k+ members.              |
| [Cline Discord](https://discord.gg/cline)                 | Discord  | Cline extension community. MCP discussions.                       |
| [Replit Community](https://replit.com/community)          | Web      | Share and fork Replit projects.                                   |

### Reddit Communities

| Community                                                  | Members | Focus                                    |
| ---------------------------------------------------------- | ------- | ---------------------------------------- |
| [r/ChatGPTCoding](https://www.reddit.com/r/ChatGPTCoding/) | 100k+   | AI-assisted coding tips and discussions. |
| [r/vibecoding](https://www.reddit.com/r/vibecoding/)       | Growing | Dedicated vibe coding community.         |
| [r/ChatGPT](https://www.reddit.com/r/ChatGPT/)             | 5M+     | General AI discussions.                  |
| [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/)       | 500k+   | Self-hosted AI and local models.         |
| [r/cursor](https://www.reddit.com/r/cursor/)               | Growing | Cursor IDE discussions.                  |

### Other Communities

| Community                                                                  | Platform | Focus                                            |
| -------------------------------------------------------------------------- | -------- | ------------------------------------------------ |
| [Hacker News](https://news.ycombinator.com/)                               | Web      | Tech community. Front page for AI tool launches. |
| [Vibehackers](https://vibehackers.io/)                                     | Web      | Community for vibe coding enthusiasts.           |
| [Indie Hackers](https://www.indiehackers.com/)                             | Web      | Founders using AI to build products.             |
| [Product Hunt](https://www.producthunt.com/topics/artificial-intelligence) | Web      | Discover new AI tools daily.                     |

---

## News & Media

Stay current with the rapidly evolving vibe coding landscape.

### Newsletters

Essential reading for vibe coders. Subscribe to stay ahead.

| Newsletter                                                            | Frequency | Why It's Awesome                                                                               |
| --------------------------------------------------------------------- | --------- | ---------------------------------------------------------------------------------------------- |
| [The Rundown AI](https://www.therundown.ai/)                          | Daily     | 1.75M+ readers. The industry standard for AI news. Major breakthroughs and tool launches.      |
| [TLDR AI](https://tldr.tech/ai)                                       | Daily     | 1.25M+ readers. Technical AI developments in 5-minute reads. Research papers, tools, and news. |
| [Ben's Bites](https://bensbites.com/)                                 | Daily     | Curated AI news for builders. Focused on practical applications.                               |
| [The Neuron](https://www.theneurondaily.com/)                         | Daily     | AI news explained in plain language, without the hype.                                         |
| [AlphaSignal](https://alphasignal.ai/)                                | Weekly    | AI breakthroughs + trending GitHub repos. Perfect for engineers.                               |
| [Superhuman AI](https://www.superhuman.ai/)                           | Daily     | AI tools and tutorials in 3-minute reads. Learn and master daily.                              |
| [Vibe Coding Newsletter](https://www.vibe-coding.academy/newsletter/) | Weekly    | Dedicated to vibe coding. AI tips and tools for the no-code revolution.                        |

### Blogs & Writers

Individual voices shaping the vibe coding narrative.

| Blog                                                            | Author          | Why It's Awesome                                                                                                                                              |
| --------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Simon Willison's Weblog](https://simonwillison.net/)           | Simon Willison  | Django co-creator. Best practical AI coding content. Hacker News favorite.                                                                                    |
| [Armin Ronacher's Thoughts](https://lucumr.pocoo.org/)          | Armin Ronacher  | Flask/Sentry creator. Deeply practical AI coding reflections.                                                                                                 |
| [Taskade Blog](https://www.taskade.com/blog)                    | Taskade Team    | Vibe coding tutorials, AI agents, workspace architecture.                                                                                                     |
| [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) | Gergely Orosz   | Senior engineering perspective on AI tools. [AI Tools Deep Dive →](https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison) |
| [Continue Blog](https://blog.continue.dev/)                     | Continue Team   | Open-source AI coding insights. [Chiseling: The Art of Polishing Vibe Code →](https://blog.continue.dev/chiseling-the-art-of-polishing-vibe-code)             |
| [Lenny's Newsletter](https://www.lennysnewsletter.com/)         | Lenny Rachitsky | Product management meets AI. Building with agents.                                                                                                            |

### News Sites

Where vibe coding news breaks first.

| Site                                                               | Focus         | Why It's Awesome                                                  |
| ------------------------------------------------------------------ | ------------- | ----------------------------------------------------------------- |
| Hacker News                                                        | Tech          | Where AI tools launch. Front page = instant visibility.           |
| Product Hunt                                                       | Launches      | Daily AI tool discoveries. Community voting surfaces the best.    |
| [GitHub Topic: vibe-coding](https://github.com/topics/vibe-coding) | Open source   | Track fresh launches and active open-source vibe coding projects. |
| [HackerNoon](https://hackernoon.com/tagged/ai)                     | Tech Stories  | Developer-written AI content. Long articles and tutorials.        |
| [Dev.to AI](https://dev.to/t/ai)                                   | Dev Community | Community tutorials and discussions on AI coding.                 |

---

## Showcases

Real-world examples of what you can build with vibe coding.

### Taskade App Factory

Real apps built by the community with one prompt. Clone an App Kit and make it yours. [How Taskade App Factory works →](https://www.taskade.com/blog/community-gallery-app-store)

#### What Should I Build? (Start by Role)

Not sure where to begin? Pick your role, clone a working app, and make it yours — every link below is a live Taskade Genesis app.

| You're a…        | Start with                                                                                  | What you get                                                           |
| ---------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Founder**      | [Investor Dashboard →](https://www.taskade.com/app/investor-dashboard-5q9h9ufuofnx1agv)     | Show investors your key numbers without rebuilding slides every time   |
| **Salesperson**  | [Sales Pipeline →](https://www.taskade.com/app/sales-pipeline-dashboard-j1n0746e1z0olf6r)   | Every deal and what stage it's at, so nothing slips through the cracks |
| **Marketer**     | [Content Calendar →](https://www.taskade.com/app/content-calendar-planner-ss76awzhp5pk9qfz) | Everything you're posting this month on one simple calendar            |
| **Ops / Admin**  | [Team Capacity →](https://www.taskade.com/app/team-capacity-planner-qttq6maivthotsm4)       | See who's busy and who has room before you hand out new work           |
| **Support lead** | [Support Workflow →](https://www.taskade.com/app/support-workflow-manager-s4pf46i9wi60h0rv) | Catch every customer question and make sure each one gets answered     |
| **People / HR**  | [Recruitment Workflow →](https://www.taskade.com/app/recruitment-workflow-b3by4yg754xrdjut) | Follow every candidate from application to offer in one place          |

#### Browse Taskade App Factory by Job

**Sales & CRM**

| App                                                                                                 | What it does                                                                |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [Neon CRM Dashboard](https://www.taskade.com/app/neon-crm-dashboard-nsrm12wns3e1cgni)               | Customer tracking, pipeline visualization, and agent-powered follow-ups.    |
| Sales Pipeline                                                                                      | See every deal and what stage it's at, so nothing slips through the cracks. |
| [Sales Agent Studio](https://www.taskade.com/app/sales-agent-studio-uo9fc7tfidydkdw9)               | An AI helper that drafts your sales replies and follow-ups for you.         |
| [Customer Health Dashboard](https://www.taskade.com/app/customer-health-dashboard-564685gvoq7j7oua) | Spot which customers are happy and which might leave before it's too late.  |
| [Client Portal Dashboard](https://www.taskade.com/app/client-portal-dashboard-a0x7katem0zdu8vb)     | Give each client their own login to check their progress and files.         |
| [Project Portal](https://www.taskade.com/app/project-portal-jxoj7dbpp8d2rqdo)                       | One shared space where clients follow every project from start to finish.   |

**Support & Success**

| App                                                                                                   | What it does                                                                  |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Support Workflow                                                                                      | Catch every customer question and make sure each one gets answered.           |
| [Support Rating Dashboard](https://www.taskade.com/app/support-rating-dashboard-app-f05weamthnc7akpx) | Track how happy people are with your support and fix what's dragging it down. |
| [Testimonial Portal](https://www.taskade.com/app/testimonial-portal-app-3htncuaiwhxiblzn)             | Collect glowing customer reviews in one place, ready to show off.             |

**Marketing & Content**

| App                                                                                               | What it does                                                               |
| ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [Multi-Platform Publisher](https://www.taskade.com/app/multi-platform-publisher-qngl9kn1vwun7bag) | Multi-channel content planning with AI suggestions and auto-publishing.    |
| [Event Management Portal](https://www.taskade.com/app/event-management-portal-scv62ou1yocu3sno)   | RSVPs, schedules, and vendor coordination — all from one prompt.           |
| [Campaign Planner](https://www.taskade.com/app/campaign-planning-portal-r6lxd31ymwsthdmn)         | Plan all your marketing campaigns so the team knows what's launching when. |
| [Content Workflow](https://www.taskade.com/app/content-workflow-hvu1z1ab0fyp9dkh)                 | Move every blog post or video from idea to published without losing track. |
| Content Calendar                                                                                  | See everything you're posting this month on one simple calendar.           |
| [Content Agent](https://www.taskade.com/app/content-agent-chatbot-cibvdbpnmfh8ql8k)               | An AI writer that drafts your posts and content for you.                   |
| [Research Bot](https://www.taskade.com/app/research-chat-bot-ckhj4d7yyntrkyb8)                    | Ask a question and get the research gathered and summarized for you.       |

**Operations & Projects**

| App                                                                                         | What it does                                                                     |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [Sprint Tracker](https://www.taskade.com/app/sprint-tracker-3ma7stybxdi5rck4)               | Keep the team's weekly to-dos visible so work actually ships on time.            |
| [Project Tracker](https://www.taskade.com/app/project-flow-tracker-qx6qx6vwcdjr8j8h)        | Watch every project's status at a glance and catch hold-ups early.               |
| Team Capacity                                                                               | See who's busy and who has room before you hand out new work.                    |
| [Fleet Management](https://www.taskade.com/app/fleet-management-dashboard-4q6dihgsjc5sttbr) | Keep tabs on every vehicle, its status, and when it's due for service.           |
| [Internal Docs](https://www.taskade.com/app/internal-docs-app-v2tnnxhuxrihssv8)             | One home for all your team's how-to guides and policies, easy to search.         |
| [License Manager](https://www.taskade.com/app/license-manager-dashboard-rlfk7lsd3kxtla1z)   | Track your software subscriptions so nothing expires or auto-renews by surprise. |

**People & HR**

| App                                                                                       | What it does                                                          |
| ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Recruitment Workflow                                                                      | Follow every job candidate from application to offer in one place.    |
| [Onboarding Portal](https://www.taskade.com/app/onboarding-guide-portal-cjom1t44r0lf9diu) | Walk new hires through their first-week steps so nothing gets missed. |
| [Team Mood Pulse](https://www.taskade.com/app/team-mood-pulse-f94okgmxbhz6n3yy)           | Check in on how your team is feeling and act before morale dips.      |

**Founder & Finance**

| App                                                                                                 | What it does                                                                    |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [Invoice Generator](https://www.taskade.com/app/invoice-generator-v71ywf2zs5bu9a5m)                 | Create, send, and track invoices with Stripe-ready payment flows.               |
| [Finance Tracker Dashboard](https://www.taskade.com/app/finance-tracker-dashboard-tmnju1vsp3ggajo7) | Real-time financial tracking with charts and AI-powered insights.               |
| Investor Dashboard                                                                                  | Show investors your key numbers and progress without building slides each time. |
| [Product Launch](https://www.taskade.com/app/product-launch-dashboard-q0o0x1v413818rkg)             | Line up every task for a launch so the big day goes off without a hitch.        |
| [Simple Store Manager](https://www.taskade.com/app/simple-store-manager-ujtqojrsimcct6io)           | Run a small online shop's products and orders without the headache.             |

**Commerce, Learning & Utilities**

| App                                                                                                   | What it does                                                        |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [Appointment Booking System](https://www.taskade.com/app/appointment-booking-system-te01cx15e4tv558x) | Calendar sync, auto-confirmations, and waitlist management.         |
| [Flash Deck Maker](https://www.taskade.com/app/flash-deck-maker-luyemdxzpu8lbftd)                     | Flashcard creation, study tracking, and AI-powered quiz generation. |
| [QR Code Studio](https://www.taskade.com/app/qr-code-studio-8wydzah8zexhv5ub)                         | Generate, customize, and manage QR codes instantly.                 |

> Hosting 150,000+ apps. Running 1M+ automations.

#### Apps by Category

Every App Kit is a working app built with Taskade Genesis. Pick a category to see its kits, then clone one and make it yours. A kit with no price clones on the Free plan unless it has a PRO badge.

| Category                                               | What you can clone                                                                                                                                                                                                                         |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [CRMs](https://www.taskade.com/apps/crms)              | Contacts, deals, and [sales](https://www.taskade.com/apps/sales) pipelines with lead capture and follow-up automations.                                                                                                                    |
| [Invoices](https://www.taskade.com/apps/invoices)      | Invoices with payment tracking and late-payment follow-ups, plus [finance](https://www.taskade.com/apps/finance) apps for expenses and budgets.                                                                                            |
| [Dashboards](https://www.taskade.com/apps/dashboards)  | Live dashboards and [reports](https://www.taskade.com/apps/reports) for KPIs, sales, fleet, inventory, or finance.                                                                                                                         |
| [Commerce](https://www.taskade.com/apps/commerce)      | Orders and customers of a small store, [retail](https://www.taskade.com/apps/retail) storefronts, and [inventory](https://www.taskade.com/apps/inventory) with reorder alerts.                                                             |
| [Client portals](https://www.taskade.com/apps/portals) | Client portals with sign-in, shared files, requests, and status updates.                                                                                                                                                                   |
| [Booking](https://www.taskade.com/apps/booking)        | Booking pages for appointments, classes, and calls.                                                                                                                                                                                        |
| [Operations](https://www.taskade.com/apps/operations)  | Inspection checklists, [project](https://www.taskade.com/apps/projects) plans, [trackers](https://www.taskade.com/apps/trackers) for time or sprints, and [workflows](https://www.taskade.com/apps/workflows) for approvals and hand-offs. |
| [Forms](https://www.taskade.com/apps/forms)            | Forms for bookings, surveys, intake, and lead capture.                                                                                                                                                                                     |
| [HR](https://www.taskade.com/apps/hr)                  | Onboarding, recruiting, team capacity, and timesheets.                                                                                                                                                                                     |
| [Helpdesks](https://www.taskade.com/apps/helpdesks)    | Support workflows, support chat portals, and IT helpdesks.                                                                                                                                                                                 |
| [Marketing](https://www.taskade.com/apps/marketing)    | Content calendars, campaign planners, and [websites](https://www.taskade.com/apps/websites) such as landing pages and portfolios.                                                                                                          |

More categories: [Support](https://www.taskade.com/apps/support) · [Content](https://www.taskade.com/apps/content) · [Recruiting](https://www.taskade.com/apps/recruiting) · [Chatbots](https://www.taskade.com/apps/chatbots) · [All categories →](https://www.taskade.com/apps/categories)

### Taskade Genesis Case Studies

Real examples of living systems built with Workspace DNA.

**Beginner-Friendly Tutorials:**
- [Build a Finance Dashboard](https://www.taskade.com/blog/build-finance-dashboard-tutorial) - Real-time financial tracking with charts.
- [Build a Room Booking System](https://www.taskade.com/blog/build-room-booking-tutorial) - Resource management with calendar integration.
- [Build a QR Code Generator](https://www.taskade.com/blog/build-qr-code-generator-tutorial) - Utility app with instant generation.

**Advanced Examples:**
- Taskade Genesis: Living Apps - Understanding the living software paradigm.
- AI App Examples for Beginners - Simple starter projects.
- AI Dashboard Examples - Business intelligence dashboards.

**From Prototype to Production:**
- [Taskade Genesis Preview](https://www.taskade.com/blog/taskade-genesis-preview) - What's possible in early access.
- [SaaS Evolved: Living Software](https://www.taskade.com/blog/saas-evolved-living-software) - Why this changes everything.

### Open Source Showcases

Notable projects built with vibe coding tools.

| Project                                                                           | Built With | Description                                                |
| --------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------- |
| [500 AI Agents Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects) | Various    | Curated collection of AI agent use cases across industries |
| [Awesome Agents](https://github.com/kyrolabs/awesome-agents)                      | Various    | Community list of AI agent projects and implementations    |
| Built with Replit                                                                 | Replit     | Community projects from the Replit platform                |
| [Supabase Projects Topic](https://github.com/topics/supabase)                     | Supabase   | Community projects and production apps built on Supabase.  |
| [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks)                | Claude     | Official examples and recipes from Anthropic.              |

### Building in Public

Follow builders sharing their vibe coding journeys.

| Platform  | What to Search                       | Why It's Valuable                   |
| --------- | ------------------------------------ | ----------------------------------- |
| X/Twitter | #vibecoding #buildinpublic           | Real-time progress updates and tips |
| YouTube   | "building with Cursor" "vibe coding" | Full build sessions and tutorials   |
| Reddit    | r/vibecoding r/ChatGPTCoding         | Community discussions and showcases |
| Threads   | #vibecoding                          | Visual build progress and demos     |

---

## Glossary

Key terms in the vibe coding ecosystem.

### Core Concepts

| Term                 | Definition                                                                                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vibe Coding**      | Building software by describing what you want in natural language, letting AI handle implementation. Coined by Andrej Karpathy.                                                  |
| **Living Systems**   | Applications that evolve with your data. Results write back to Memory, and the next run reads them. Memory, Intelligence, and Execution are wired as one system.                 |
| **Workspace DNA**    | The model behind every Taskade Genesis app. Projects are the Memory, AI agents are the Intelligence, and automations are the Execution. The workspace is the backend of the app. |
| **Prompt-to-App**    | The workflow of generating a complete application from a single natural language prompt.                                                                                         |
| **Prompt-to-System** | The next evolution beyond prompt-to-app: one prompt creates a complete system with backend, agents, and workflows — not just a UI. Used by Taskade Genesis.                      |
| **AI Agents**        | Autonomous AI systems that can understand context, make decisions, and execute tasks without human intervention.                                                                 |

### Taskade Genesis Terms

| Term                         | Definition                                                                                                                                                                                                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Taskade Genesis**          | The AI app builder from Taskade. It turns one prompt into a live, hosted app with its own data, AI agents, and automations.                                                                                                                 |
| **The Taskade Genesis Loop** | The self-reinforcing cycle of every Taskade Genesis app. Memory feeds Intelligence → Intelligence triggers Execution → results write back to Memory, and the next run reads them.                                                           |
| **Business-in-a-Box**        | A complete business system built from a single Taskade Genesis prompt: CRM + Finance + Support + Content + Client Portal, all interconnected through Workspace DNA.                                                                         |
| **Taskade EVE**              | The AI builder and meta-agent inside Taskade. It builds Taskade Genesis apps, creates projects and agents, connects automations, and manages the workspace from one chat.                                                                   |
| **Clone and Customize**      | The Taskade Genesis workflow: browse Taskade App Factory, clone an App Kit with one click, and customize it for your use case. Each clone copies the app, projects, agents, and automations. Connected accounts and secrets are not copied. |

### Development Terms

| Term                    | Definition                                                                                                                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agentic IDE**         | Development environment where AI acts as an autonomous collaborator, not just an assistant. Examples: Grok Build (formerly Cursor), Antigravity, Devin Desktop, Kiro.                    |
| **Agentic Workflow**    | Multi-step processes where AI agents coordinate to complete complex tasks.                                                                                                               |
| **Code Generation**     | AI producing actual source code that developers can modify and deploy.                                                                                                                   |
| **Context Window**      | The amount of text (measured in tokens) an AI can consider at once. Larger = better codebase understanding.                                                                              |
| **Human-in-the-Loop**   | AI workflow where humans approve or modify AI actions before execution. Common in Cline and Claude Code.                                                                                 |
| **Context Engineering** | The discipline of designing the information architecture around AI agents — steering files, progressive disclosure, and context budgeting. The 2026 evolution beyond prompt engineering. |
| **Harness Engineering** | Designing the scaffolding (tools, verification, memory) around AI models. The harness, not the model, is the 2026 bottleneck.                                                            |

### Architecture Terms

| Term                                     | Definition                                                                                         |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **MCP (Model Context Protocol)**         | Open standard for connecting AI tools to external data sources and services. Created by Anthropic. |
| **MCP Server**                           | A service that exposes data or functionality to AI tools via the Model Context Protocol.           |
| **Agent Memory**                         | Persistent storage that allows AI agents to remember context across sessions.                      |
| **RAG (Retrieval-Augmented Generation)** | Technique where AI retrieves relevant documents before generating responses.                       |
| **Embeddings**                           | Vector representations of text that enable semantic search and similarity matching.                |

### Workflow Terms

| Term                          | Definition                                                                                                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **No-Code**                   | Building software without writing traditional code, using visual builders or natural language.                                                                                 |
| **Low-Code**                  | Development approach combining visual builders with some traditional coding.                                                                                                   |
| **Multi-Agent Orchestration** | Coordinating multiple AI agents to work together on complex problems.                                                                                                          |
| **Spec-Driven Development**   | Writing specifications that AI uses to generate and maintain code. Used by Amazon Kiro.                                                                                        |
| **Steering Files**            | Configuration files (like .cursorrules or AGENTS.md) that guide AI behavior in a project.                                                                                      |
| **Workspace Backend**         | Using a collaborative workspace as the database and API layer for applications.                                                                                                |
| **The Middle Loop**           | The new category of engineering work between writing code (inner loop) and shipping to users (outer loop): delegating to agents, evaluating output, and maintaining coherence. |
| **Token Trap**                | A pricing model where each AI step costs tokens or credits, so the monthly cost is hard to predict.                                                                            |
| **llms.txt**                  | An emerging standard for making websites AI-friendly by providing structured context at a known URL path.                                                                      |

### Security & Cost Terms

The vocabulary every non-technical builder should know before shipping an AI-generated app.

| Term                                        | Definition                                                                                                                                                                                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Token Burn (Credit Burn)**                | The ongoing consumption of paid tokens or credits each time an AI tool generates, edits, or runs your app, which makes monthly costs hard to predict. Page visits on a published Taskade Genesis app use no credits. AI work that a visitor starts uses the credits of the app owner. |
| **IDOR (Insecure Direct Object Reference)** | A flaw where an app trusts a user-supplied ID (like `?id=123`) to fetch a record without checking the user is allowed to see it — so changing the number exposes other people's data. A common gap in AI-generated apps that skip authorization checks.                               |
| **RLS (Row-Level Security)**                | A database feature (notably in PostgreSQL and Supabase) that enforces which rows each user can read or write at the data layer, so access rules hold even if the app's own code has a bug. The safety net every AI-built app should enable.                                           |
| **Placeholder Auth**                        | Login or permission code an AI scaffolds as a stub or hard-coded shortcut to make a demo work — it looks like real security but verifies nothing, and must be replaced before shipping.                                                                                               |
| **Context Rot**                             | The gradual decline in an AI's output quality as a chat or codebase outgrows its context window, causing it to forget earlier decisions, contradict itself, or reintroduce bugs you already fixed.                                                                                    |
| **The Vibe Coding Gap**                     | The distance between an AI-generated app that demos beautifully and one that's actually production-ready — the security, error handling, edge cases, and maintenance the prompt-to-app moment leaves unfinished.                                                                      |
| **One-Shot vs Iterative Generation**        | Two ways to build with AI: one-shot produces a whole app from a single prompt (fast but rigid), while iterative generation refines it through back-and-forth (slower but easier to steer and correct).                                                                                |
| **BYOK (Bring Your Own Key)**               | You connect your own API key from an AI provider, and the provider bills the model use. Some tools still charge their own fee for each AI step. In Taskade, BYOK is on Pro and up, with more providers on Business and up.                                                            |

---

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open a pull request.

### Adding a Tool

1. Add one tool per pull request, as one table row at the bottom of the right table.
2. Fill the columns of that table. Most tables use Pricing, Best For, and one sentence on what the tool does.
3. Make sure that the tool does a job that no row in the table does today.

Every entry needs a live URL, a license and documentation for open-source projects, and a commit, release, or product update in the last 90 days. An open-source repository must be at least 30 days old. We close an entry that went to 5 or more curated lists in 30 days. A tool with 50 or more GitHub stars, or a user base that we can verify, is the exception.

### Star, share, and cite

[Star this repo](https://github.com/taskade/awesome-vibe-coding) if it helped you find a tool. Stars are how GitHub surfaces lists to the next builder.

- Canonical list URL: `https://github.com/taskade/awesome-vibe-coding`. Link here when you cite “awesome vibe coding”. Forks are not maintained as the index.
- Add a tool: read CONTRIBUTING.md. One row, one PR, live URL required.
- Taskade product: the official Taskade links are in the Workspace DNA section.

### Contributors

This awesome list is maintained by Taskade with contributions from:

<a href="https://github.com/taskade/awesome-vibe-coding/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=taskade/awesome-vibe-coding" />
</a>

Made with [contrib.rocks](https://contrib.rocks).
