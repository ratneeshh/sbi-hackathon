<div align="center">

# 🛡️ Raksha

### A Risk-Gated Agentic Banking Copilot for SBI

*An agent that can act on your account — only once it has earned the right to.*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-sbi--hackathon--ratnesh.vercel.app-028090?style=for-the-badge&logo=vercel&logoColor=white)](https://sbi-hackathon-ratnesh.vercel.app/)
[![Hackathon](https://img.shields.io/badge/SBI%20Hackathon-GFF%202026-0B2027?style=for-the-badge)](https://www.globalfintechfest.com/)
[![Status](https://img.shields.io/badge/Status-Concept%20Demo-00A896?style=for-the-badge)]()

**[🚀 Try the live demo](https://sbi-hackathon-ratnesh.vercel.app/)**

</div>

---

## Table of Contents

- [The Problem](#the-problem)
- [The Idea](#the-idea)
- [Live Demo Walkthrough](#live-demo-walkthrough)
- [The Risk Gate, in One Scale](#the-risk-gate-in-one-scale)
- [Proposed Architecture](#proposed-architecture)
- [Tech Stack](#tech-stack)
- [Running Locally](#running-locally)
- [Repository Structure](#repository-structure)
- [Rollout Plan](#rollout-plan)
- [About](#about)

---

## The Problem

Digital banking today is reactive. Customers download an app, open an account, and stop — never activating the SIPs, insurance, or credit products that actually fit their financial behavior. Conversational banking tools only respond when asked; they don't notice a surplus balance or a life-stage signal on their own.

The technology to fix this already exists. **Agentic AI can observe, reason, and act.** What's missing isn't intelligence — it's trust. A bank cannot let an AI agent autonomously execute transfers, SIPs, or policy purchases without a way to bound the risk of a wrong, manipulated, or fraudulent action.

**Raksha is built around that one question:** if an agent can act on its own, how does a bank trust what it does?

## The Idea

Raksha is two coupled layers, not one.

| | Growth Layer | Trust Layer |
|---|---|---|
| **Does** | Continuously scores each customer against adoption gaps — SIP, insurance, UPI, credit | Risk-scores every proposed action before it's allowed to execute |
| **Reads** | Surplus, spend, and life-stage signals to find the right moment | Behavioral and anomaly signals — the same logic banks use for fraud detection |
| **Surfaces** | One prioritized recommendation at a time, never a wall of suggestions | A clear decision: auto-execute, step-up verify, or escalate to a human |

Most agentic banking pitches stop at "observe → recommend → auto-execute." Raksha inserts a gate between recommendation and action, so autonomy is something the system earns case-by-case — not something it's handed by default.

## Live Demo Walkthrough

The [interactive demo](https://sbi-hackathon-ratnesh.vercel.app/) runs three customer scenarios through the full pipeline — observe, recommend, risk-score, decide — and lands in a different outcome zone each time:

| Scenario | What the agent sees | Risk score | Outcome |
|---|---|---|---|
| **Steady salary surplus** | Four months of consistent surplus, no active SIP | 18 | ✅ Auto-executed instantly |
| **Sudden spend-pattern shift** | A life-event inference from a single large transaction | 52 | ⚠️ Held for step-up confirmation |
| **Login + transfer velocity spike** | New-device logins seconds before a high-value transfer | 89 | 🛑 Escalated for human review |

Click **Run agent** on any scenario to watch the pipeline animate end-to-end, including the live risk dial and the decision card.

## The Risk Gate, in One Scale

Every proposed action gets a single 0–100 trust score. The score — not a fixed rule per product — decides what happens next.

| Score | Zone | What happens |
|---|---|---|
| **0 – 34** | Auto-execute | Reaches the customer instantly. One tap to confirm — nothing held back. |
| **35 – 64** | Step-up verify | Still autonomous, but the customer is asked to explicitly re-confirm before it fires. |
| **65 – 100** | Human review | Held back entirely. Routed to a reviewer; never auto-executes. |

Outcomes feed back into the scoring model over time, so thresholds tighten or relax as real behavior is observed — autonomy is earned, not assumed.

## Proposed Architecture

```mermaid
flowchart LR
    A[Transaction Stream<br/>& Feature Store] --> B[Behavioral &<br/>Adoption Scoring]
    B --> C[Opportunity<br/>Ranking]
    C --> D[Agentic<br/>Recommendation - LLM]
    D --> E{Risk Gate}
    E -->|Score 0-34| F[Auto-Execute]
    E -->|Score 35-64| G[Step-Up Verify]
    E -->|Score 65-100| H[Human Review]
    F --> I[Feedback Loop]
    G --> I
    H --> I
    I -.recalibrates.-> B
```

## Tech Stack

**This demo** is a single static page — vanilla HTML, CSS, and JavaScript, no build step or framework, deployed on Vercel.

| | |
|---|---|
| Markup & styling | HTML5, CSS (custom properties, no framework) |
| Interaction | Vanilla JavaScript |
| Typography | Fraunces, Inter, IBM Plex Mono (Google Fonts) |
| Hosting | Vercel |

**Proposed production stack**, as scoped for the full prototype phase:

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Agent orchestration | LangGraph |
| AI layer | GPT-4o-mini / Gemini |
| Risk engine | Extended Isolation Forest + rule-based behavioral & velocity thresholds |
| Data | PostgreSQL + Redis (real-time scoring cache) |
| Security | OAuth2, JWT, encryption at rest & in transit |


## Rollout Plan

Raksha is designed for a phased rollout rather than full autonomy on day one — the same framing a bank's risk committee would expect:

1. **Shadow Mode** — the agent recommends only, with no execution. This is where SIP conversion, YONO MAU, insurance cross-sell, and retention get instrumented and measured against a real baseline.
2. **Low-Risk Autonomy** — auto-executes only actions that score below the defined risk threshold.
3. **Expanded Autonomy** — thresholds widen as the risk model is validated against real, measured outcomes.

## About

Built by **Ratnesh Anand**, B.Tech/M.Tech (Integrated) CSE, NIT Patna, as a solo submission for the **SBI Hackathon @ GFF 2026** (Agentic AI & Emerging Tech track).

Per the hackathon's stated rules, intellectual property in this submission remains with the participant; SBI may explore future collaboration for deployment or commercialization of selected solutions.
