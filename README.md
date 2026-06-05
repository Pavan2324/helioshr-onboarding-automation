# HeliosHR — AI-Powered Employee Onboarding Automation

**Take-Home Assignment | AI Automation & Integration Engineer**  
Submitted to: jameelah.hunter@betterup.co

---

## The Problem

When a new employee is hired at HeliosHR, IT receives a Slack message from HR and manually
provisions accounts across Okta, Google Workspace, Slack, Jira, and FreshService. This takes
**3–5 business days**, is error-prone, and leaves new hires without access on Day 1.

## The Solution

An event-driven, AI-powered automation that:
- Triggers automatically when a new hire record goes Active in Workday
- Validates the incoming data before any provisioning begins
- Uses an LLM to make intelligent access policy decisions based on role context
- Provisions accounts across 5 systems in dependency order
- Logs every single action with full auditability
- Exposes the workflow to AI tooling via an MCP server

---

## Repo Structure

```
helioshr-onboarding/
│
├── README.md
│
├── diagram/
│   └── architecture.md           ← Mermaid diagram — paste into draw.io or mermaid.live
│
├── docs/                         ← Required deliverables
│   ├── technical_writeup.md      ← Design decisions, failure handling, governance
│   └── ai_usage_statement.md     ← How AI was used throughout this submission
│
├── spec/
│   └── implementation_spec.md    ← API endpoints, auth, pseudocode, MCP definition
│
├── my-thinking/                  ← Areas I independently identified as critical
│   ├── data_validation.md        ← Why validate first, and what every check does
│   ├── audit_logging.md          ← Schema, what gets logged at each step, compliance queries
│   ├── llm_selection_rationale.md← Claude vs Gemini — which model does what and why
│   └── security_and_guardrails.md← Prompt injection, indirect injection, credential security
│
└── assets/
    └── executive_summary.pptx    ← 5-slide deck for Head of People Ops
```

---

## Deliverables Map

| Assignment Requirement | File |
|---|---|
| 1. Architecture Diagram | `diagram/architecture.md` |
| 2. Technical Writeup | `docs/technical_writeup.md` |
| 3. Implementation Spec (Option B) | `spec/implementation_spec.md` |
| 4. Executive Summary | `assets/executive_summary.pptx` |
| 5. AI Usage Statement | `docs/ai_usage_statement.md` |

---

## My Thinking — What I Independently Identified

Beyond what the assignment explicitly asked for, I identified four areas that I felt were
critical to making this system trustworthy and production-ready. These are documented
separately in the `my-thinking/` folder:

**1. Data Validation (`my-thinking/data_validation.md`)**  
The most overlooked part of any automation that touches production systems.
If the Workday payload is malformed, everything downstream breaks — often silently.
I designed a validation layer that runs before any API call is made, covering required
fields, email format, duplicate accounts, employee type, and start date sanity.

**2. Audit Logging (`my-thinking/audit_logging.md`)**  
Not just "did it work?" but what happened at every single step, why the AI made the
decision it did, and who approved what and when. The `llm_reasoning` field in the
audit schema is the key insight — it makes the AI's access decisions auditable by
a compliance reviewer in plain English.

**3. LLM Selection Rationale (`my-thinking/llm_selection_rationale.md`)**  
Why Claude for access policy decisions and error triage, why Gemini Flash for welcome
message generation. Two different models because the tasks have fundamentally different
requirements — reasoning vs generation, accuracy vs speed vs cost.

**4. Security & Guardrails (`my-thinking/security_and_guardrails.md`)**  
Covers 10 specific threats including direct prompt injection via payload fields,
indirect prompt injection via external API error messages, LLM over-provisioning,
credential exposure, webhook spoofing, and what happens when the LLM call fails entirely.
The three-layer fallback (Claude → rule-based → baseline) is the key pattern here.

---

## Core Design Principles

**Validate before you touch anything**  
Bad data in = broken accounts out. The validation layer is the first thing that runs.

**Log everything, assume nothing**  
Every step writes a record — including the AI's reasoning for access decisions.

**LLM as a reasoning engine, not a content generator**  
Claude interprets ambiguous job titles into structured JSON access policies that drive
real API calls. It is not bolted on to write emails.

**The workflow never stops**  
At worst, a new hire gets baseline access on Day 1 and an IT ticket is auto-created.
Partial access on time beats perfect access three days late.

**Dependency order is not optional**  
Okta first — always. Every other system in this stack depends on SSO existing.
