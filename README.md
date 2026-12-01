<div align="center">

# Pravin Chandurkar

### Salesforce CPQ Developer · AI Product Management

Salesforce developer building **AI-assisted products and tools**, from research and product specs through to working, tested software.
AI-Powered Product Design and Management, **IIT Madras** · Salesforce Certified Administrator · Platform Developer I

[Salesforce Trailblazer](https://www.salesforce.com/trailblazer/pravin22)

</div>

---

## About

I work where enterprise technology meets AI-driven product strategy. Every project here follows the same discipline:

- **Spec before build.** I define scope, roles, guardrails and the data model before any code or prompt is written.
- **Real vs. synthetic data, always labelled.** Research findings are tagged by evidence level, and demo apps use only fictional data.
- **AI with a human in the loop.** AI features are scoped to one clear job, show when they are unsure, and leave the final decision to a person.
- **Tested and documented.** Automated tests, evaluation sets, prompt logs and honest notes on known limits.

---

## Projects at a glance

| # | Project | Type | Stack / tools | Folder |
|---|---|---|---|---|
| 1 | [**ParCare**](#1-parcare-parent-connect-app) | Capstone app (team) | Next.js, TypeScript, Supabase, Gemini, Claude Code | [`parcare/`](./parcare) |
| 2 | [**Product Rule Doctor**](#2-product-rule-doctor-ai-diagnostic-for-salesforce-cpq) | AI agent for Salesforce CPQ | Claude Code, Salesforce CLI, Python | [`product-rule-doctor/`](./product-rule-doctor) |
| 3 | [**WealthWise**](#3-wealthwise-ai-personal-investment-advisor) | AI product (team) | Base44, LLM | [`wealthwise/`](./wealthwise) |
| 4 | [**Meri Kahani**](#4-meri-kahani-personalised-bedtime-stories) | AI web app | Next.js, Gemini API, Vercel | [`meri-kahani/`](./meri-kahani) |
| 5 | [**Feedback Wall**](#5-feedback-wall-real-time-feedback-board) | Full-stack web app | React, Express, SSE, SQLite | [`feedback-wall/`](./feedback-wall) |
| 6 | [**Consumer Persona Research**](#6-consumer-persona-research) | Product research | Interview + Claude | [Report](./Assignment1_Consumer_Persona.docx) |
| 7 | [**Lovable.dev Market Intelligence**](#7-market-intelligence-report-lovabledev) | Market & competitive analysis | Perplexity, SimilarWeb, SEMrush, Gamma | [Report](./MiniProject_FINAL_UPLOAD_Lovable_Report.pdf) |
| 8 | [**AI Workflow Prototypes**](#8-ai-workflow-prototypes) | 5 rapid prototypes | Base44, Claude, Groq | – |

---

## Featured projects

### 1. ParCare: Parent-Connect App
**Capstone project, Product Management with AI (IIT Madras), Group 6**

> *Connect, don't monitor.*

**Problem.** Many Indian families live apart. Adult children worry about a parent living alone in another city. The tools available either feel like surveillance (cameras, trackers) or are built only for emergencies.

**Solution.** Two phone web apps, one for the child and one for the parent, built around the **parent's consent**:
- The parent chooses each check-in, its time, and whether the child sees the answer.
- The child gets a daily digest that quotes the parent's own words.
- If check-ins go unanswered, the child gets a factual alert. The app never calls anyone.

**Highlights**
- **AI day reader (Gemini):** turns a free-text description of the parent's day into a list of check-ins. On a 36-item evaluation set it scored **100% precision and 100% recall**, and a deterministic mock is used when no key is set.
- **AI companion:** 11 companion personas, each one stating that it is **an AI voice, not a person**.
- **Accessible design:** voice input, read-aloud, big buttons, and no password for the parent.
- **17 product guardrails**, such as consent first and no diagnosis, enforced through the build spec.
- **Quality:** 273 unit tests and 65 end-to-end tests (Playwright), a WCAG 2.1 AA accessibility scan, and a security and secrets audit.
- **Research base:** 11 primary interviews across 8 households, with anonymised respondent codes and every finding tagged Real / Inferred / Synthesized.

**Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS · Supabase (PostgreSQL, row-level security) · Google Gemini · Web Push · Vercel · GitHub Actions
**How it was built:** the team acted as product managers and Claude Code as the engineer. The work was split into small approved slices, and all prompts were logged with their decisions and test results.

📁 [Code](./parcare/app) · 📄 [Project README](./parcare/README2.0.md) · 📊 [Capstone deck](./parcare/ParCare_Capstone_Deck_v3.pptx) · 📄 [Marketing strategy](./parcare/ParCare_Marketing_Strategy_execution_plan_v4.pdf) · 📄 [Persona research](./parcare/Consumer_Segment_Analysis_Persona_v3.docx) · 🎬 [Demo video](./parcare/ParCare_demo_both_apps.mp4)

---

### 2. Product Rule Doctor: AI Diagnostic for Salesforce CPQ

**Problem.** When a Salesforce CPQ product rule misbehaves, an admin has to check the rule, its conditions, actions, configuration rules, options and features by hand. Many "rule errors" are actually caused by settings somewhere else.

**Solution.** A **read-only** diagnostic. You run `/rule-doctor <rule name>`, and it returns a plain-English report: what the rule does, what is fine, what is broken, the most likely cause and a suggested fix. It never changes anything in Salesforce.

**How it works**

| Step | Component | Output |
|---|---|---|
| Read | `rule-reader` agent + Python | Rule data, with API names checked by `describe` first |
| Check | Python script | **12 automated checks** from a signed-off checklist |
| Draft | Skill | Report in which every bullet cites its evidence |
| Review | `evidence-checker` agent | Hard stop: blocks any statement not backed by the data |

**Results:** the checks script passed 15 of 15 test assertions. The evidence checker blocked all 3 deliberately wrong drafts on the exact line that was wrong.
**Design principle:** calculations and judgements live in Python. The AI only reads data and explains the results.

**Stack:** Claude Code (skills + agents) · Salesforce CLI · Python · Salesforce CPQ. All data is synthetic, from a practice Developer Edition org.

📁 [Project folder and README](./product-rule-doctor)

---

### 3. WealthWise: AI Personal Investment Advisor
**Group project (Group 6)**

**Problem.** An investor's goals, risk profile and holdings usually live in separate apps, and the advice available is either too generic or too expensive.

**Solution.** An app that links the investor's risk profile, financial goals and portfolio, with an **AI Coach** that gives educational guidance based on that context.

**Highlights**
- **Two roles:** the Investor uses the full app, while the Admin sees only aggregate statistics, so individual investor data stays private.
- **Onboarding gate:** a 4-step onboarding (Profile → Risk & Investment → Goals → Existing Investments) must be completed before the dashboard opens.
- **Responsible AI:** the Coach is limited to education, adds a disclaimer to every answer, and never recommends specific products or securities.
- **Debugging:** found and fixed an onboarding redirect bug, caused by reading stale session state instead of the saved record.

**Stack:** Base44 (no-code) · LLM backend functions

📄 [Process document](./wealthwise/WealthWise%201%20Pager-process%20documents.docx) · 📄 [Prompt document](./wealthwise/prompt%20document-group%206-wealthwise%20app.docx) · 🎬 [App walkthrough (2 min)](./wealthwise/app%20screens-2min%20video-compressed.mp4) · 🎬 [Full demo](./wealthwise/wealthwise%20app-demo-5plus%20mis.mp4)

---

### 4. Meri Kahani: Personalised Bedtime Stories

**Problem.** Indian parents want short bedtime stories in their child's **mother tongue**, set in a familiar world and with the child as the hero. Stories like that are hard to find.

**Solution.** A mobile-first website. Parents enter a few details (name, age, favourite things, a value to teach) and get a personalised story or rhyming poem in **English, Hindi or Marathi**. They can read it, listen to it, or share it on WhatsApp.

**Highlights:** a full product document set (PRD with personas, user flow, technical design, safety and privacy, testing, roadmap, decisions log); no sign-up; API keys kept only on the server; friendly error handling when the free AI limit is reached.

**Stack:** Next.js · Google Gemini API · Vercel

📁 [Code](./meri-kahani) · 📄 [Product docs](./meri-kahani/docs)

---

### 5. Feedback Wall: Real-Time Feedback Board

**What it is.** A public "sticky-note board": anyone can post a short note with an optional 1–5 emoji rating, and it appears live for every viewer. No sign-up is needed.

**Highlights**
- Real-time updates with **Server-Sent Events**, including automatic reconnect.
- **Secure by default:** shared Zod validation, plain-text rendering, rate limiting and security headers.
- **42 automated tests** (Vitest + Supertest).
- Built **spec-first:** the PRD, API contract, data model and security rules were written before implementation with Claude Code.

**Stack:** TypeScript · React 19 · Vite · Tailwind CSS · Express 5 · SQLite (Drizzle ORM) · Zod

📁 [Code and README](./feedback-wall) · 📄 [Product & technical documentation](./feedback-wall/docs/PRODUCT_AND_TECHNICAL_DOCUMENTATION.md)

---

## Research & strategy

### 6. Consumer Persona Research
**Flight booking behaviour on OTA platforms (Goibibo / MakeMyTrip)**

- A real 45-minute structured interview was used as primary data.
- Claude extracted insights tagged **REAL vs. IMPLIED**. Two extra traveller profiles were added to stress-test the findings, clearly labelled as AI synthesis.
- The result is one evidence-based persona, with every prompt documented.

**Skill shown:** separating real user evidence from AI-generated extension.

📄 [Persona report](./Assignment1_Consumer_Persona.docx)

### 7. Market Intelligence Report: Lovable.dev
**AI app builder: market and competitive analysis**

The report has six independently sourced research phases: company background, product (jobs to be done), digital strategy (SimilarWeb), ecosystem, a 5-competitor analysis with a positioning map, and prioritised PM recommendations.

**Central finding:** about 8M users but about 180K paying subscribers, a **sub-3% free-to-paid conversion**. Every recommendation traces back to that one metric.

**Tools:** Perplexity · SimilarWeb · SEMrush · Claude · Gamma

📄 [Full report](./MiniProject_FINAL_UPLOAD_Lovable_Report.pdf) · 📊 [Presentation](./Lovable_Market_Intelligence_Presentation.pdf) · 📄 [AI prompt documentation](./MiniProject_AI_Prompts_Documentation.pdf)

---

## 8. AI Workflow Prototypes

Rapid prototypes built from structured prompts on Base44. Each one applies the same rules: role-based access designed first, AI given one clearly scoped job, and low-confidence results sent to a human.

| Prototype | Problem | AI design |
|---|---|---|
| **SunQuote AI** | Slow solar-installation quotes | Estimates system size, cost and feasibility. Low-confidence cases go to a Site Engineer. 3 roles (Sales, Engineer, Manager) |
| **Ticket Triage Assistant** | Inconsistent Salesforce support triage | Category, effort, priority, first step and draft reply, based on resolved-ticket patterns and checked against past tickets |
| **GradeX** | Single-model AI grading can't show uncertainty | Two independent evaluators plus a moderator, with per-checkpoint confidence. The limitation (same base model) is documented |
| **SparkBox** | Employee ideas go unread | AI turns raw ideas into structured proposals with a stated confidence level. Department-level data isolation was tested |
| **InvoiceIQ** | Manual invoice vs. purchase-order checks | PO matching and duplicate detection, with a plain-language reason for every flag. Finance Manager approves |

---

## Skills demonstrated

| Area | Evidence |
|---|---|
| **Product discovery & research** | ParCare (11 interviews, evidence tagging), Consumer Persona, Lovable.dev analysis |
| **Product specification** | Spec-first builds: PRDs, guardrails, data models, decision logs (ParCare, Meri Kahani, Feedback Wall) |
| **Responsible AI design** | Consent-first ParCare, education-only WealthWise Coach, confidence routing in the prototypes |
| **AI evaluation** | ParCare day reader eval set; Product Rule Doctor answer key and evidence checker |
| **Agentic AI & tooling** | Claude Code skills and agents, Salesforce CLI, MCP |
| **Salesforce CPQ** | Product Rule Doctor; bundles, product and price rules, lookup queries, quote templates |
| **Engineering quality** | Automated unit and end-to-end tests, accessibility and security checks, CI on every push |
| **Communication** | Capstone deck, marketing strategy, market intelligence report |

---

<div align="center">

**Note:** all demo applications use fictional or synthetic data only.
This portfolio is updated as new projects are completed.

</div>
