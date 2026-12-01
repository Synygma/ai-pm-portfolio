<p align="center">
  <img src="./assets/logo.svg" alt="Pravin AI Portfolio" width="72%"/>
</p>

<h1 align="center">Salesforce CPQ Developer &middot; AI Product Builder</h1>

<hr/>

<h3 align="center">Building real products with Generative and Agentic AI,<br/>from a clear idea to tested, working software.</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-111111?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code"/>
  <img src="https://img.shields.io/badge/Gemini-111111?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/MCP-111111?style=flat-square" alt="MCP"/>
  <img src="https://img.shields.io/badge/Salesforce_CPQ-111111?style=flat-square" alt="Salesforce CPQ"/>
  <img src="https://img.shields.io/badge/IIT_Madras-111111?style=flat-square" alt="IIT Madras"/>
</p>

<p align="center">
  <a href="https://www.salesforce.com/trailblazer/pravin22"><b>Salesforce Trailblazer</b></a> ·
  Salesforce Certified Administrator · Platform Developer I · AI-Powered Product Design and Management, IIT Madras
</p>

<p align="center">
  <img src="./assets/hero.svg" alt="Hi, I am Pravin: Salesforce Developer, Salesforce CPQ Developer, AI Product Builder" width="100%"/>
</p>

## Sections

- [x] The shift: how AI is changing the way software is built
- [x] How I build with AI
- [x] Impact in numbers
- [x] Products I built with AI (6 projects)
- [x] AI-powered research and strategy (2 projects)
- [x] My AI toolkit
- [x] Principles I build by

## Table of Contents

- [The shift](#the-shift)
- [What I build with AI](#what-i-build-with-ai)
  - [01 / ParCare](#parcare)
  - [02 / Product Rule Doctor](#rule-doctor)
  - [03 / WealthWise](#wealthwise)
  - [04 / Meri Kahani](#meri-kahani)
  - [05 / Feedback Wall](#feedback-wall)
  - [06 / Five AI prototypes](#prototypes)
- [AI-powered research & strategy](#ai-powered-research--strategy)
- [My AI toolkit](#my-ai-toolkit)
- [Principles I build by](#principles-i-build-by)

---

## The shift

> **Software used to be written line by line. Now it is described, built by AI agents, and verified by tests and evals.**
> The scarce skill is no longer typing code. It is **knowing exactly what to build, setting the guardrails, and proving the result is right.**

That is how I work. I turn a business problem into a clear spec, let AI agents do the heavy lifting, and keep humans and evidence in control.

| The old way | How I work with AI |
|---|---|
| Weeks to turn an idea into a working app | **A written spec, then Claude Code builds** it in small, approved, tested slices |
| Manually digging through config to find why something broke | **AI agents read the system and explain it with evidence**, read only |
| Research summaries nobody can trace | **Every finding tagged** Real / Inferred / Synthesized, every prompt logged |
| "The AI said so" | **Evals, answer keys and a reviewer agent** that blocks unsupported claims |
| AI as a black box | **AI scoped to one job**, with confidence shown and a person making the final call |

<p align="center">
  <img src="./assets/workflow.svg" alt="My AI-native workflow: Intent, Spec, Agents build, Tests and evals, Human approves, Ship" width="100%"/>
</p>

<p align="center">
  <img src="./assets/impact.svg" alt="10 products built with AI, 3 CPQ AI agents, 380 automated tests, 100% precision and recall on the ParCare AI eval" width="100%"/>
</p>

---

## What I build with AI

*I love building with AI because it turns "what if…" into a working product. Every project below started with one clear idea. I designed the product and its guardrails, AI did the heavy lifting, and tests proved the result.*

<br/>

<a id="parcare"></a>

*An AI companion that connects families, without watching them.*

Families living apart worry about an ageing parent, and cameras and trackers feel like surveillance. ParCare gives the adult child and the parent each their own app. The child stays part of the parent's day, and the parent decides what is shared.

> **The AI** &nbsp;—&nbsp; Gemini reads a described day and turns it into check-ins. It also understands the parent's own replies, and 11 companion personas always say they are an AI.  
> **The guardrails** &nbsp;—&nbsp; Consent first, no diagnosis, and the app never calls anyone.  
> **The proof** &nbsp;—&nbsp; 273 unit and 65 end-to-end tests, 100% precision and recall on the AI evaluation, WCAG 2.1 AA accessible.

`Next.js` `Supabase` `Gemini` `Claude Code`

[Code](./parcare/app) &nbsp;·&nbsp; [README](./parcare/README2.0.md) &nbsp;·&nbsp; [Deck](./parcare/ParCare_Capstone_Deck_v3.pptx)

<br/>

<a id="rule-doctor"></a>

*A team of AI agents that diagnoses Salesforce CPQ rules.*

When a CPQ product rule misbehaves, an admin has to check many connected records by hand. Type `/rule-doctor` and a rule name to get a plain-English diagnosis: what the rule does, what's broken, and how to fix it.

> **The AI** &nbsp;—&nbsp; One agent reads the rule and everything connected to it, Python runs 12 checks, and a second agent rejects any sentence the data doesn't prove.  
> **The guardrails** &nbsp;—&nbsp; Read only. Python makes the judgements, and the AI explains them.  
> **The proof** &nbsp;—&nbsp; 15/15 test checks passed, and 3 out of 3 planted errors were caught.

`Claude Code` `Sub-agents` `Salesforce CLI` `Python`

[Project](./product-rule-doctor)

<br/>

<a id="wealthwise"></a>

*An AI investment coach that knows its limits.*

An investor's goals, risk profile and portfolio usually sit in different places. WealthWise brings them together, and an AI Coach explains what they mean for that investor.

> **The AI** &nbsp;—&nbsp; The Coach gives personal, educational guidance from the investor's own data.  
> **The guardrails** &nbsp;—&nbsp; A disclaimer on every answer, no product recommendations, and the Admin sees only aggregate data.

`Base44` `LLM functions` `Role-based access`

[Process doc](./wealthwise/WealthWise%201%20Pager-process%20documents.docx) &nbsp;·&nbsp; [Prompts](./wealthwise/prompt%20document-group%206-wealthwise%20app.docx)

<br/>

<a id="meri-kahani"></a>

*Bedtime stories where your child is the hero, in your own language.*

Parents enter a few details and get a warm, personal story or rhyming poem in English, Hindi or Marathi, set in a familiar Indian world.

> **The AI** &nbsp;—&nbsp; Gemini writes a new story every night, which parents can read, listen to, or share on WhatsApp.  
> **The guardrails** &nbsp;—&nbsp; No sign-up, API keys stay on the server, and a safety and privacy plan is written down.

`Next.js` `Gemini API` `Vercel`

[Code](./meri-kahani) &nbsp;·&nbsp; [Product docs](./meri-kahani/docs)

<br/>

<a id="feedback-wall"></a>

*A live feedback board, designed first and then built by AI.*

Anyone can post a short note, and it appears instantly for everyone watching.

> **The AI** &nbsp;—&nbsp; I wrote the product spec, API contract and security rules, and Claude Code built the app from them.  
> **The proof** &nbsp;—&nbsp; 42 automated tests, rate limiting and security headers.

`React` `Express` `Server-Sent Events` `SQLite`

[Code](./feedback-wall) &nbsp;·&nbsp; [Docs](./feedback-wall/docs/PRODUCT_AND_TECHNICAL_DOCUMENTATION.md)

<br/>

<a id="prototypes"></a>

*Five business problems, each solved with one well-designed prompt.*

In each one, the AI has one clear job and a person makes the final call when the AI is unsure.

> **SunQuote AI** &nbsp;—&nbsp; Instant solar installation quotes; unsure cases go to an engineer.  
> **Ticket Triage** &nbsp;—&nbsp; Sorts Salesforce support tickets and suggests the first step.  
> **GradeX** &nbsp;—&nbsp; Two AI graders and a moderator, with confidence for each answer point.  
> **SparkBox** &nbsp;—&nbsp; Turns rough employee ideas into clear proposals.  
> **InvoiceIQ** &nbsp;—&nbsp; Checks invoices against purchase orders and explains every flag.

`Base44` `Claude` `Llama 3.1 (Groq)`

---

## AI-powered research & strategy

### 07 &nbsp;/&nbsp; Consumer Persona Research
*Flight booking on travel apps.*

A real user interview, analysed with Claude. Each insight is marked as real or inferred, and AI-made profiles are clearly labelled.

[Persona report](./Assignment1_Consumer_Persona.docx)

<br/>

### 08 &nbsp;/&nbsp; Market Intelligence: Lovable.dev
*What's holding back a fast-growing AI app builder?*

Six AI-assisted research steps led to one key finding: about 8M users but only about 180K paying (under 3%). Every recommendation ties back to it.

[Report](./MiniProject_FINAL_UPLOAD_Lovable_Report.pdf) &nbsp;·&nbsp; [Deck](./Lovable_Market_Intelligence_Presentation.pdf) &nbsp;·&nbsp; [Prompts](./MiniProject_AI_Prompts_Documentation.pdf)

---

## My AI toolkit

| Layer | What I use |
|---|---|
| **Agentic development** | Claude Code (skills, sub-agents), MCP servers, Salesforce DX MCP, Cursor, GitHub Copilot |
| **Models & GenAI** | Claude, Google Gemini, Llama 3.1 (Groq) · prompt engineering, RAG, structured outputs |
| **Quality & trust** | Eval sets with answer keys, reviewer agents, Vitest, Playwright, accessibility and security scans |
| **Build & ship** | Next.js, React, TypeScript, Python, Supabase, Vercel, GitHub Actions, Base44 |
| **Enterprise** | Salesforce CPQ (bundles, product & price rules, lookup queries, quote templates), Apex, LWC, Flows, SOQL |
| **Research** | Perplexity, SimilarWeb, SEMrush, Gamma, AI-assisted synthesis with evidence tagging |

## Principles I build by

1. **Spec before prompt.** Clear scope, roles and guardrails come before any code.
2. **AI does one job well.** It has a narrow scope and shows when it is unsure.
3. **Evidence over eloquence.** Every claim traces back to data, a test or an eval.
4. **Humans stay in control.** Consent first, approval gates, and read-only by default.
5. **Honest about limits.** Known gaps are documented, not hidden.

---

<p align="center">
  <sub>All demo applications use fictional or synthetic data only · This portfolio grows with every project</sub>
</p>
