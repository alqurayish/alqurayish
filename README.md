<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/alqurayish/alqurayish/main/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/alqurayish/alqurayish/main/banner-light.svg" width="100%" alt="Md Alqurayish Sharkar, AI Product Engineer. Problem, Prototype, Evals, Production.">
</picture>

<p align="center">
  <a href="https://alqurayish.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/alqurayishsharkar/">LinkedIn</a> ·
  <a href="https://d-sai.com">D-SAi</a> ·
  <a href="mailto:alqurayish@gmail.com">Email</a>
</p>

I build products people can trust, and I use AI where it genuinely helps.

7+ years across data, product management and AI. I lead an 8-person team at [D-SAi](https://d-sai.com), where we've built five products, four of them live. Before that, I took a B2B SaaS live in three countries as a Product Manager, and evaluated frontier LLM outputs for hallucinations at Turing.

### How I build

**Problem → Prototype → Evals → Production.** I start from real user data, ship a first version fast, test it on real cases before trusting it, and send anything uncertain to a human. AI only where it beats a simpler solution.

---

### Featured work

**AI attendance agent** · client work · n8n, Gemini, Google Sheets
<br>Turns messy WhatsApp shift messages into payroll-ready rows for a London staffing company, matched against 1,400 staff and 183 sites.

<img src="https://raw.githubusercontent.com/alqurayish/alqurayish/main/attendance-workflow.gif" width="100%" alt="Animated demo: messy WhatsApp messages flow through an n8n workflow and become clean attendance rows, with unclear ones flagged for review.">

- **The decision:** the LLM picks names from the real list instead of writing them, and a spelling check must confirm its choice. It can't invent a person.
- **What broke, and the fix:** spelling similarity alone failed on real messages ("Spagnalotti" scored 0.60), sister sites tied, and short names beat full ones. Fixed with list-constrained picks, staff-assignment tie-breaks and Jaro-Winkler token scoring.
- **Result:** 95 to 97% of messages with complete details matched correctly. Unclear ones go to human review, never into payroll. Every real failure became one of 12 regression tests.

**[ChemReady](https://github.com/alqurayish/chemready)** · [live demo](https://chemready-d-sai.streamlit.app) · Python, Ollama or Gemini, Streamlit, Docker
<br>Turns chemical safety data sheet PDFs into an audit-ready inventory for textile factories.

- **The decision:** grounded extraction over free-form answers. Every value must cite its source page and quote, and code checks CAS check digits and H codes.
- **Quality gate:** eval tooling for field accuracy, recall, hallucination rate and calibration, enforced in CI, with 115 tests.

**[ScanRoster](https://www.scanroster.com) and [ShiftTracker](https://shifttracker.scanroster.com)** · workforce management for hospitality
<br>Fraud-proof attendance (rotating QR, geofence, registered device), a shift cover engine and multi-country payroll. In daily use across about 30 restaurants and 500 staff. ShiftTracker extends it for staffing agencies placing staff across many client venues.

---

### Products

| Product | What it does | Status |
|---|---|---|
| [ScanRoster](https://www.scanroster.com) | Workforce management for hospitality | Live · ~30 restaurants |
| [ShiftTracker](https://shifttracker.scanroster.com) | Real-time attendance for staffing agencies | Live |
| [InboxPulse](https://inboxpulse.d-sai.com) | AI team inbox for WhatsApp, Messenger, Instagram and web chat | Live · 3 businesses |
| [AI Studio](https://aistudio.d-sai.com) | Multi-model AI workspace with RAG over private documents | Live · 100+ users |
| [Career+](https://careerplas.com) | AI CV review against a target role | Live · new |
| [Shabdo](https://shabdo.d-sai.com) | Walkie-talkie voice messaging, Bengali and English | Live |
| [RetainCLM](https://retainclm.com) | Churn prediction and retention campaigns with A/B testing | Demo |

---

### Experience

| | |
|---|---|
| **D-SAi** · Founder and AI Product Engineer | 2025 to now |
| **Analytic Company GmbH** · Data Analyst, automotive market research | 2022 to now |
| **Turing** · LLM Evaluator and Business Analyst | 2026 |
| **Plagit** · Product Manager, B2B SaaS live in the UK, UAE and Italy | 2023 to 2025 |
| **MH Premier Staffing** · Data Analyst, 45+ dashboards, 25% fewer payroll errors | 2022 to 2023 |
| **Sheba Platform** · Reporting Analyst, 1M+ user events, +15% retention ROI | 2021 to 2022 |
| **bKash** · Officer, Customer Profile Management | 2018 to 2021 |

---

### Stack

**AI:** LLM applications, RAG, AI agents, evals, prompt and context engineering · Claude, OpenAI, Gemini, LangChain
<br>**Engineering:** Python, REST APIs, system design, n8n, Supabase, AWS, Claude Code
<br>**Data and ML:** SQL, Pandas, scikit-learn, LightGBM, Power BI, Looker Studio
<br>**Product:** discovery, PRDs, roadmaps, success metrics, A/B testing, pricing, go-to-market

---

<sub>Open to AI Product Engineer and AI Product Manager roles, and to AI automation projects through D-SAi. Based in Dhaka, Bangladesh, working with teams worldwide.</sub>
