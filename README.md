<p align="center">
  <img src="./assets/banner.svg" alt="Pravin Chandurkar: AI-native builder" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-111111?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code"/>
  <img src="https://img.shields.io/badge/Gemini-111111?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/MCP-111111?style=flat-square" alt="MCP"/>
  <img src="https://img.shields.io/badge/Salesforce_CPQ-111111?style=flat-square" alt="Salesforce CPQ"/>
  <img src="https://img.shields.io/badge/IIT_Madras-111111?style=flat-square" alt="IIT Madras"/>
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

## 🧠 What I build with AI

> I love building with AI because it turns *"what if…"* into a working product in days.
> Each project below started as one clear intent. I wrote the spec and guardrails, AI agents and models did the heavy lifting, and tests and evals proved the result.

---

### 🤝 ParCare: an AI companion that connects, not monitors

```text
intent   › help an adult child stay part of an ageing parent's day, without surveillance
model    › Gemini reads the parent's described day and turns it into check-ins
agent    › Claude Code built both apps in small slices, each approved by a human
verdict  › 273 unit + 65 end-to-end tests · 100% precision & recall on the AI eval · WCAG 2.1 AA
```

- **Where the AI works:** reads free-text days into check-ins, understands the parent's own replies, and powers 11 companion personas.
- **Guardrails I designed:** consent first, the parent controls what is shared, and the companion always says it is an AI. It never diagnoses and never calls anyone.
- **Built with:** Next.js · Supabase · Gemini · Claude Code · PWA

📁 [Code](./parcare/app) · 📄 [README](./parcare/README2.0.md) · 📊 [Deck](./parcare/ParCare_Capstone_Deck_v3.pptx) · 🎬 [Demo video](./parcare/ParCare_demo_both_apps.mp4)

---

### 🩺 Product Rule Doctor: a multi-agent diagnostic for Salesforce CPQ

```text
intent   › /rule-doctor <rule>  →  "why is this CPQ rule misbehaving?"
agent 1  › rule-reader pulls the rule and everything connected to it (read only)
python   › 12 deterministic checks from a signed-off checklist
agent 2  › evidence-checker blocks any sentence the data doesn't support
verdict  › 15/15 test assertions · 3/3 planted errors caught
```

- **Why it's agentic:** two specialised agents with separate jobs, a human-written answer key, and a hard-stop reviewer.
- **Design rule:** Python makes the judgements, and the AI only reads data and explains them. Results are grounded, not guessed.
- **Built with:** Claude Code skills & sub-agents · Salesforce CLI · Python

📁 [Project](./product-rule-doctor)

---

### 💰 WealthWise: an AI investment coach with responsible-AI limits

```text
intent   › one place for an investor's goals, risk profile and portfolio
model    › the AI Coach gives educational, context-aware guidance
guard    › a disclaimer on every answer · never recommends a product · the Admin sees only aggregates
```

- **AI product thinking:** the Coach is useful because it knows the investor's context, and safe because its scope is narrow.
- **Built with:** Base44 · LLM backend functions · role-based access

📄 [Process doc](./wealthwise/WealthWise%201%20Pager-process%20documents.docx) · 📄 [Prompts](./wealthwise/prompt%20document-group%206-wealthwise%20app.docx) · 🎬 [Walkthrough](./wealthwise/app%20screens-2min%20video-compressed.mp4)

---

### 🌙 Meri Kahani: GenAI bedtime stories in a child's mother tongue

```text
intent   › a warm bedtime story in which my child is the hero, in our own language
model    › Gemini writes a personalised story or rhyming poem in English, Hindi or Marathi
output   › read it, listen to it, or share it on WhatsApp · no sign-up · keys stay on the server
```

- **GenAI done right:** a full PRD, a safety and privacy plan, testing docs, and friendly handling when the free AI limit is reached.
- **Built with:** Next.js · Gemini API · Vercel

📁 [Code](./meri-kahani) · 📄 [Product docs](./meri-kahani/docs)

---

### 📌 Feedback Wall: a real-time app, spec first and built by AI

```text
spec     › PRD, API contract, data model and security rules written first
agent    › Claude Code implemented it against the spec, keeping the docs in sync
verdict  › 42 automated tests · rate limiting · security headers
```

- **Built with:** React 19 · Express 5 · Server-Sent Events · SQLite · Zod

📁 [Code](./feedback-wall) · 📄 [Docs](./feedback-wall/docs/PRODUCT_AND_TECHNICAL_DOCUMENTATION.md)

---

### ⚙️ AI workflow prototypes: five products from one structured prompt each

Each one gives the AI a single job, designs role-based access first, and sends low-confidence results to a human.

- **SunQuote AI:** sizes and prices solar installations, and passes uncertain cases to a site engineer.
- **Ticket Triage:** reads a Salesforce support ticket and returns its category, effort, priority, first step and a draft reply.
- **GradeX:** two AI evaluators and a moderator grade an answer, with a confidence level for each checkpoint.
- **SparkBox:** turns an employee's raw idea into a structured proposal and moves it through a review workflow.
- **InvoiceIQ:** matches invoices to purchase orders, catches duplicates, and explains every flag in plain language.

**Built with:** Base44 · Claude · Groq (Llama 3.1)

---

## 🔍 AI-powered research & strategy

### 🧭 Consumer Persona Research: flight booking on OTA platforms

```text
input    › a real 45-minute user interview
model    › Claude extracts the insights, tagged REAL vs IMPLIED
check    › AI-synthesised profiles stress-test the findings, clearly labelled
```

📄 [Persona report](./Assignment1_Consumer_Persona.docx)

### 📈 Market Intelligence: Lovable.dev

```text
input    › six AI-assisted research phases (Perplexity · SimilarWeb · SEMrush · Claude)
insight  › about 8M users but about 180K paying: a sub-3% conversion
output   › every recommendation traces back to that one metric
```

📄 [Report](./MiniProject_FINAL_UPLOAD_Lovable_Report.pdf) · 📊 [Deck](./Lovable_Market_Intelligence_Presentation.pdf) · 📄 [Prompts](./MiniProject_AI_Prompts_Documentation.pdf)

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
