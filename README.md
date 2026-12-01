<p align="center">
  <img src="./assets/logo.svg" alt="Pravin AI Portfolio" width="72%"/>
</p>

<h1 align="center">Salesforce Developer &middot; AI Product Builder</h1>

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
  <img src="./assets/hero.svg" alt="Hi, I am Pravin: Salesforce Developer, CPQ and Revenue Cloud, AI Product Builder" width="100%"/>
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

<p align="center">
  <img src="./assets/shift-v2.svg" alt="The shift. Old way to AI way: weeks to build an app becomes spec first with agents building in approved slices; digging through config by hand becomes agents reading the system and explaining with evidence; untraceable research becomes tagged findings and logged prompts; 'the AI said so' becomes evals, answer keys and a reviewer agent; AI as a black box becomes one job per AI with a human making the call" width="100%"/>
</p>

<p align="center">
  <img src="./assets/workflow-v2.svg" alt="How I build with AI: Intent, Spec, Agents build, Tests and evals, Human approves, Ship, with an iterate-until-green loop" width="100%"/>
</p>

<p align="center">
  <img src="./assets/impact-v2.svg" alt="Impact in numbers: 10 products built with AI, 3 AI agents for Salesforce CPQ, 380 automated tests, 100% precision and recall on the ParCare AI eval" width="100%"/>
</p>

---

## What I build with AI

<p align="center"><i>I love building with AI because it turns "what if…" into a working product.<br/>Every project below started with one clear idea. I designed the product and its guardrails, AI did the heavy lifting, and tests proved the result.</i></p>

<p align="center"><sub>Click <b>Explore</b> under any project to open the full story.</sub></p>

<a id="parcare"></a>
<p align="center"><img src="./assets/cards/card-parcare.svg" alt="Project 01 ParCare: an AI companion that connects families, without watching them" width="100%"/></p>

<details>
<summary><b>Explore ParCare</b> &nbsp;·&nbsp; the problem, the AI, the guardrails, the proof</summary>
<br/>

Families living apart worry about an ageing parent, and cameras and trackers feel like surveillance. ParCare gives the adult child and the parent each their own app. The child stays part of the parent's day, and the parent decides what is shared.

- **The AI:** Gemini reads a described day and turns it into check-ins. It also understands the parent's own replies, and 11 companion personas always say they are an AI.
- **The guardrails:** consent first, no diagnosis, and the app never calls anyone.
- **The proof:** 273 unit and 65 end-to-end tests, 100% precision and recall on the AI evaluation, WCAG 2.1 AA accessible.

**Open:** [Code](./parcare/app) · [README](./parcare/README2.0.md) · [Deck](./parcare/ParCare_Capstone_Deck_v3.pptx)
</details>

<a id="rule-doctor"></a>
<p align="center"><img src="./assets/cards/card-rule-doctor.svg" alt="Project 02 Product Rule Doctor: a team of AI agents that diagnoses Salesforce CPQ rules" width="100%"/></p>

<details>
<summary><b>Explore Product Rule Doctor</b> &nbsp;·&nbsp; how the agents work together</summary>
<br/>

When a CPQ product rule misbehaves, an admin has to check many connected records by hand. Type `/rule-doctor` and a rule name to get a plain-English diagnosis: what the rule does, what's broken, and how to fix it.

- **The AI:** one agent reads the rule and everything connected to it, Python runs 12 checks, and a second agent rejects any sentence the data doesn't prove.
- **The guardrails:** read only. Python makes the judgements, and the AI explains them.
- **The proof:** 15 of 15 test checks passed, and 3 out of 3 planted errors were caught.

**Open:** [Project](./product-rule-doctor)
</details>

<a id="wealthwise"></a>
<p align="center"><img src="./assets/cards/card-wealthwise.svg" alt="Project 03 WealthWise: an AI investment coach that knows its limits" width="100%"/></p>

<details>
<summary><b>Explore WealthWise</b> &nbsp;·&nbsp; responsible AI in personal finance</summary>
<br/>

An investor's goals, risk profile and portfolio usually sit in different places. WealthWise brings them together, and an AI Coach explains what they mean for that investor.

- **The AI:** the Coach gives personal, educational guidance from the investor's own data.
- **The guardrails:** a disclaimer on every answer, no product recommendations, and the Admin sees only aggregate data.

**Open:** [Process doc](./wealthwise/WealthWise%201%20Pager-process%20documents.docx) · [Prompts](./wealthwise/prompt%20document-group%206-wealthwise%20app.docx)
</details>

<a id="meri-kahani"></a>
<p align="center"><img src="./assets/cards/card-meri-kahani.svg" alt="Project 04 Meri Kahani: bedtime stories where your child is the hero, in your own language" width="100%"/></p>

<details>
<summary><b>Explore Meri Kahani</b> &nbsp;·&nbsp; GenAI stories in Indian languages</summary>
<br/>

Parents enter a few details and get a warm, personal story or rhyming poem in English, Hindi or Marathi, set in a familiar Indian world.

- **The AI:** Gemini writes a new story every night, which parents can read, listen to, or share on WhatsApp.
- **The guardrails:** no sign-up, API keys stay on the server, and there is a written safety and privacy plan.

**Open:** [Code](./meri-kahani) · [Product docs](./meri-kahani/docs)
</details>

<a id="feedback-wall"></a>
<p align="center"><img src="./assets/cards/card-feedback-wall.svg" alt="Project 05 Feedback Wall: a live feedback board, designed first and then built by AI" width="100%"/></p>

<details>
<summary><b>Explore Feedback Wall</b> &nbsp;·&nbsp; spec-first, built by AI</summary>
<br/>

Anyone can post a short note, and it appears instantly for everyone watching.

- **The AI:** I wrote the product spec, API contract and security rules, and Claude Code built the app from them.
- **The proof:** 42 automated tests, rate limiting and security headers.

**Open:** [Code](./feedback-wall) · [Docs](./feedback-wall/docs/PRODUCT_AND_TECHNICAL_DOCUMENTATION.md)
</details>

<a id="prototypes"></a>
<p align="center"><img src="./assets/cards/card-prototypes.svg" alt="Project 06 Five AI prototypes: five business problems, each solved with one well-designed prompt" width="100%"/></p>

<details>
<summary><b>Explore the five prototypes</b> &nbsp;·&nbsp; one prompt, one clear AI job each</summary>
<br/>

In each one, the AI has one clear job and a person makes the final call when the AI is unsure.

- **SunQuote AI:** instant solar installation quotes; unsure cases go to an engineer.
- **Ticket Triage:** sorts Salesforce support tickets and suggests the first step.
- **GradeX:** two AI graders and a moderator, with confidence for each answer point.
- **SparkBox:** turns rough employee ideas into clear proposals.
- **InvoiceIQ:** checks invoices against purchase orders and explains every flag.
</details>

---

## AI-powered research & strategy

<a id="persona"></a>
<p align="center"><img src="./assets/cards/card-persona.svg" alt="Project 07 Consumer Persona Research: flight booking on travel apps, analysed with Claude" width="100%"/></p>

<details>
<summary><b>Explore the persona research</b> &nbsp;·&nbsp; real vs AI-generated evidence</summary>
<br/>

A real user interview, analysed with Claude. Each insight is marked as real or inferred, and AI-made profiles are clearly labelled.

**Open:** [Persona report](./Assignment1_Consumer_Persona.docx)
</details>

<a id="market"></a>
<p align="center"><img src="./assets/cards/card-market.svg" alt="Project 08 Market Intelligence Lovable.dev: what is holding back a fast-growing AI app builder" width="100%"/></p>

<details>
<summary><b>Explore the market report</b> &nbsp;·&nbsp; one metric behind every recommendation</summary>
<br/>

Six AI-assisted research steps led to one key finding: about 8M users but only about 180K paying (under 3%). Every recommendation ties back to it.

**Open:** [Report](./MiniProject_FINAL_UPLOAD_Lovable_Report.pdf) · [Deck](./Lovable_Market_Intelligence_Presentation.pdf) · [Prompts](./MiniProject_AI_Prompts_Documentation.pdf)
</details>

---

## My AI toolkit

- **Agentic development**: Claude Code (skills, sub-agents), MCP servers, Salesforce DX MCP, Cursor, GitHub Copilot
- **Models & GenAI**: Claude, Google Gemini, Llama 3.1 (Groq) · prompt engineering, RAG, structured outputs
- **Quality & trust**: Eval sets with answer keys, reviewer agents, Vitest, Playwright, accessibility and security scans
- **Build & ship**: Next.js, React, TypeScript, Python, Supabase, Vercel, GitHub Actions, Base44
- **Enterprise**: Salesforce CPQ (bundles, product & price rules, lookup queries, quote templates), Apex, LWC, Flows, SOQL
- **Research**: Perplexity, SimilarWeb, SEMrush, Gamma, AI-assisted synthesis with evidence tagging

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
