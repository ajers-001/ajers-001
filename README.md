# Hi, I'm Ajer 👋

I research and build across healthcare, AI, and financial markets.

### Current research

- **Point-in-time LLMs.** Look-ahead-free language models and a backtesting environment for AI-driven trading strategies, designed to keep post-cutoff information from leaking into results.
- **AI strategy research.** A multi-agent research harness that surfaces fundamental long/short ideas from contested news and reasoning across market, filing, and alternative data.
- **Prediction and agentic tooling for healthcare.** Predictive models and AI agents for hospital operations and care coordination.

### Selected work

*Most source is kept private; happy to walk through it or share access on request.*

- **event-engine.** An AI-automated, event-driven research engine that powers my mid-cap special-situations trading strategy. It maintains a tracked stock universe and runs a scheduled daily pipeline: ingesting SEC/EDGAR filings plus market, macro, news, and regulatory data, enriching it with an LLM, and publishing a curated research digest straight into Notion, where the trade analysis lives. *Python · SQLite · GitHub Actions · 161 tests.*
- **market-briefings.** Automated twice-daily market-intelligence emails. A multi-source data bundle (Yahoo / FRED / Finnhub / CNN) is synthesized by an LLM and delivered via SendGrid on a GitHub Actions schedule. *Python · serverless.*
- **granola-sync.** A local web app that turns Granola meeting notes into a lightweight CRM. It syncs each call to a Google Sheet, tracks multi-stage follow-ups, auto-detects replies in Gmail, and sends scheduled email reminders so nothing slips. *Python · Flask · Google APIs.*
- **availability-extension.** Chrome extension (Manifest V3) that turns your Google Calendar into one-click shareable weekly availability, backed by a serverless Vercel API. *JavaScript.*

### Stack

Python · JavaScript · LLM application development · point-in-time modeling & backtesting · FHIR / healthcare data · serverless & GitHub Actions automation

📫 ajersher61@gmail.com · UChicago
