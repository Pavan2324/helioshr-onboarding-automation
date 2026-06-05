# AI Usage Statement

## Tools Used

- **Claude (claude.ai)** — primary tool throughout
- **Gemini Flash** — researched as an alternative model for high-volume generation tasks; included in the architecture as the welcome message generator

---

## What I Used AI For

**Architecture brainstorming**
Used Claude to pressure-test the dependency ordering logic — asking "what breaks if Okta provisioning is async and Google Workspace tries to create before SSO exists?" This revealed the SCIM cascade dependency that shaped the provisioning order.

**Drafting the technical writeup and implementation spec**
Used Claude to generate first drafts of the API call shapes and MCP server definitions, then revised heavily. The validation logic, audit schema, and LLM selection rationale were rewritten substantially because the first draft was too generic.

**Identifying edge cases**
Asked Claude: "what are the failure modes I haven't thought of?" This surfaced the rehire case (DEPROVISIONED Okta account), the far-future start date scenario, and the contractor provisioning scope difference.

**Gemini research**
Used Claude to compare Claude vs Gemini vs GPT-4 for the two distinct LLM tasks in this workflow. The conclusion — Claude for structured reasoning, Gemini Flash for high-volume generation — came from reasoning through the actual task requirements.

---

## How I Validated the Outputs

- Cross-checked all API references against actual documentation: Okta SCIM API, Atlassian REST API v3, Slack SCIM v2, Google Directory API
- Rewrote the data validation section entirely — the first draft was correct but didn't explain *why* each check exists
- Added `idempotency_key` and `llm_prompt_hash` to the audit schema after thinking through what a compliance audit would actually need (both were missed in Claude's first draft)

---

## Where I Chose NOT to Use AI

**Dependency ordering** — worked this out manually. Okta must come first because every other system uses Okta SSO. Creating a Slack account before Okta exists means the SSO link never forms — you get a legacy auth account instead of an SSO-connected one. I needed to understand this, not just have an answer.

**LLM selection decision** — didn't ask Claude "which LLM should I use?" (circular). Reasoned through task requirements first: structured output reliability, reasoning quality, speed, cost, existing vendor relationships. Then used Claude to write the rationale clearly.

**Audit schema design** — drafted the fields on paper first. The key insight — that `llm_reasoning` must be stored as a first-class field alongside every access decision — came from thinking about what a compliance auditor would actually ask.

---

## What This Means for the Debrief

Every design decision in this submission has a reason I can explain without looking at the documents. The AI accelerated the writing and helped surface edge cases — but the engineering judgment is mine to defend.
