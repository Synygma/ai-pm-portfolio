<p align="center">
  <img src="./assets/banner.svg" alt="Pravin Chandurkar: AI-native builder" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Agents_%26_Skills-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code"/>
  <img src="https://img.shields.io/badge/Google_Gemini-GenAI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/MCP-Tool_Use-7C3AED?style=for-the-badge" alt="MCP"/>
  <img src="https://img.shields.io/badge/Salesforce-CPQ-00A1E0?style=for-the-badge" alt="Salesforce CPQ"/>
  <img src="https://img.shields.io/badge/IIT_Madras-AI_Product_Mgmt-1F4E79?style=for-the-badge" alt="IIT Madras"/>
</p>

<p align="center">
  <a href="https://www.salesforce.com/trailblazer/pravin22"><b>Salesforce Trailblazer</b></a> ·
  Salesforce Certified Administrator · Platform Developer I
</p>

---

## ⚡ The shift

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

## 🧠 What I build

<table>
<tr>
<td width="50%" valign="top">

### 🤝 ParCare
**Consent-first AI companion for families living apart**

Two phone web apps, one for an adult child and one for an ageing parent. A **Gemini day reader** turns a description of the parent's day into check-ins. The parent stays in control of what is shared, and an **AI companion** always says it is an AI.

`Next.js` `Supabase` `Gemini` `Claude Code` `PWA`

**273** unit + **65** end-to-end tests · **100%** precision & recall on the AI eval · WCAG 2.1 AA

[Code](./parcare/app) · [README](./parcare/README2.0.md) · [Deck](./parcare/ParCare_Capstone_Deck_v3.pptx) · [Demo video](./parcare/ParCare_demo_both_apps.mp4)

</td>
<td width="50%" valign="top">

### 🩺 Product Rule Doctor
**Agentic diagnostic for Salesforce CPQ**

Type `/rule-doctor <rule>`. A **reader agent** pulls the rule and everything connected to it, Python runs **12 checks**, and an **evidence-checker agent** blocks any sentence the data doesn't support. Read only, with a plain-English diagnosis.

`Claude Code` `Sub-agents` `Salesforce CLI` `Python`

**15/15** test assertions · **3/3** planted errors caught

[Project](./product-rule-doctor)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💰 WealthWise
**AI investment coach with responsible-AI limits**

Connects an investor's risk profile, goals and portfolio. The **AI Coach** gives educational, context-aware guidance, adds a disclaimer every time, and never recommends a product. The Admin sees only aggregate data.

`Base44` `LLM functions` `RBAC`

[Process doc](./wealthwise/WealthWise%201%20Pager-process%20documents.docx) · [Prompts](./wealthwise/prompt%20document-group%206-wealthwise%20app.docx) · [Walkthrough](./wealthwise/app%20screens-2min%20video-compressed.mp4)

</td>
<td width="50%" valign="top">

### 🌙 Meri Kahani
**GenAI bedtime stories in a child's mother tongue**

Parents enter a few details and get a personalised story or rhyming poem in **English, Hindi or Marathi**, with the child as the hero. They can listen to it or share it on WhatsApp. No sign-up, and keys stay on the server.

`Next.js` `Gemini API` `Vercel`

Full PRD, safety & privacy and testing docs

[Code](./meri-kahani) · [Product docs](./meri-kahani/docs)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📌 Feedback Wall
**Real-time feedback board, built spec-first with AI**

Anyone can post a note and it appears live for every viewer. The PRD, API contract and security rules were written first, then implemented with Claude Code.

`React 19` `Express 5` `SSE` `SQLite` `Zod`

**42** automated tests · rate limiting · security headers

[Code](./feedback-wall) · [Docs](./feedback-wall/docs/PRODUCT_AND_TECHNICAL_DOCUMENTATION.md)

</td>
<td width="50%" valign="top">

### ⚙️ AI Workflow Prototypes
**Five AI products, each built from one structured prompt**

| | |
|---|---|
| **SunQuote AI** | Solar quotes; low-confidence cases go to an engineer |
| **Ticket Triage** | Salesforce tickets: category, effort, first step |
| **GradeX** | 2 AI evaluators + a moderator, confidence per checkpoint |
| **SparkBox** | Raw ideas turned into structured proposals |
| **InvoiceIQ** | PO matching with explained flags |

`Base44` `Claude` `Groq · Llama 3.1`

</td>
</tr>
</table>

---

## 🔍 AI-powered research & strategy

<table>
<tr>
<td width="50%" valign="top">

### Consumer Persona Research
**Flight booking on OTA platforms**

A real 45-minute interview was used as primary data. Claude extracted the insights, tagged **REAL vs. IMPLIED**, and AI-synthesised profiles were added to stress-test them, clearly labelled.

[Persona report](./Assignment1_Consumer_Persona.docx)

</td>
<td width="50%" valign="top">

### Market Intelligence: Lovable.dev
**Competitive analysis of an AI app builder**

Six AI-assisted research phases. Central finding: about 8M users but about 180K paying, a **sub-3% conversion**. Every recommendation traces back to that one metric.

[Report](./MiniProject_FINAL_UPLOAD_Lovable_Report.pdf) · [Deck](./Lovable_Market_Intelligence_Presentation.pdf) · [Prompts](./MiniProject_AI_Prompts_Documentation.pdf)

</td>
</tr>
</table>

---

## 🛠️ My AI toolkit

| Layer | What I use |
|---|---|
| **Agentic development** | Claude Code (skills, sub-agents), MCP servers, Salesforce DX MCP, Cursor, GitHub Copilot |
| **Models & GenAI** | Claude, Google Gemini, Llama 3.1 (Groq) · prompt engineering, RAG, structured outputs |
| **Quality & trust** | Eval sets with answer keys, reviewer agents, Vitest, Playwright, accessibility and security scans |
| **Build & ship** | Next.js, React, TypeScript, Python, Supabase, Vercel, GitHub Actions, Base44 |
| **Enterprise** | Salesforce CPQ (bundles, product & price rules, lookup queries, quote templates), Apex, LWC, Flows, SOQL |
| **Research** | Perplexity, SimilarWeb, SEMrush, Gamma, AI-assisted synthesis with evidence tagging |

## 🧭 Principles I build by

1. **Spec before prompt.** Clear scope, roles and guardrails come before any code.
2. **AI does one job well.** It has a narrow scope and shows when it is unsure.
3. **Evidence over eloquence.** Every claim traces back to data, a test or an eval.
4. **Humans stay in control.** Consent first, approval gates, and read-only by default.
5. **Honest about limits.** Known gaps are documented, not hidden.

---

<p align="center">
  <sub>All demo applications use fictional or synthetic data only · This portfolio grows with every project</sub>
</p>
