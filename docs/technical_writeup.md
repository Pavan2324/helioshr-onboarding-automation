# HeliosHR Onboarding Automation — Technical Design

**Candidate Submission | AI Automation & Integration Engineer**

---

## Overview

This document describes the architecture and design decisions for an AI-powered new employee onboarding automation at HeliosHR. The system replaces a 3–5 day manual provisioning process with a near-real-time automated pipeline triggered directly from Workday, with Claude acting as an intelligent orchestrator — not just a chatbot.

---

## Design Decisions

### Trigger: Workday Webhook via n8n

The workflow begins the moment a new hire record transitions to "Active" in Workday. Workday's Prism Analytics / Studio integration supports outbound REST notifications. An n8n webhook node receives this payload and begins orchestration.

**Why not Zapier?** Zapier is appropriate for lightweight automations, but this workflow involves conditional branching, retry logic, and stateful audit logging. n8n's visual workflow engine with native code nodes and queue execution mode is better suited for orchestration at this complexity level.

**Assumption:** Workday is configured to POST a JSON payload on status change. If the customer's Workday version doesn't support outbound webhooks natively, the fallback is a scheduled n8n poll of Workday's SOAP/REST API every 15 minutes checking for new `ACTIVE` records since the last run.

---

### Provisioning Order and Dependency Management

Systems are provisioned in dependency order:

1. **Okta** — Identity source of truth. All downstream SSO connections depend on the Okta account existing first.
2. **Google Workspace** — Provisioned via Okta's Google Workspace SCIM integration (or directly via Google Directory API if SCIM is unavailable).
3. **Slack** — Invited via Slack SCIM API using the Okta-issued email.
4. **Jira** — User created via Atlassian REST API, added to default groups based on department.
5. **FreshService** — Agent/requester account created via FreshService REST API.

Each provisioning step is run as a discrete n8n node. Steps 2–5 wait for Okta to confirm the user exists before executing. This sequencing prevents a race condition where Slack or Jira are provisioned before SSO is ready.

---

### Claude as Intelligent Orchestrator

Claude is integrated as an active workflow participant, not a passive chatbot. It serves three functions:

**1. Role Interpretation & Access Policy Decision**
When the Workday payload arrives, the new hire's `jobTitle`, `department`, and `costCenter` fields are sent to Claude via the Anthropic API. Claude maps this to the HeliosHR access matrix and returns a structured JSON object:

```json
{
  "groups": ["eng-all", "backend-team", "prod-access"],
  "jira_projects": ["ENG", "INFRA"],
  "google_shared_drives": ["Engineering Resources"],
  "slack_channels": ["#eng-general", "#deploys", "#backend-team"],
  "notes": "Backend engineer role implies prod-read access. Recommend manager approval before prod-write."
}
```

This eliminates the need for a brittle lookup table and handles ambiguous titles (e.g., "Senior Product Manager, Growth" → correctly infers PM + Growth team memberships).

**2. Welcome Message Generation**
Claude generates a personalized Slack welcome message to the new hire's DM and to their team channel. The message is contextually aware: it references their role, department, and start date, and lists the tools they've been provisioned with.

**3. Exception Handling & Anomaly Flagging**
If any provisioning step fails, Claude is sent the error context and returns a triage message: whether the error is likely transient (retry), a data issue (missing email format), or a system outage (notify IT). This routes to the correct remediation path without requiring human inspection of raw API errors.

---

### MCP Server Architecture

The automation is exposed to AI tooling via a lightweight MCP server (Model Context Protocol), enabling Claude — or any MCP-compatible client — to trigger and inspect onboarding workflows programmatically.

**Server definition:** A Node.js Express application deployed on HeliosHR's internal AWS infrastructure (ECS or Lambda) that exposes the following tools:

| Tool | Description |
|------|-------------|
| `trigger_onboarding` | Accepts employee_id, triggers the n8n workflow via webhook |
| `get_onboarding_status` | Returns provisioning status for a given employee_id |
| `list_pending_approvals` | Returns onboardings awaiting human approval |
| `approve_access_request` | Approves an elevated access request for a specific employee |
| `get_audit_log` | Returns timestamped provisioning events for a given employee |

**Authentication:** The MCP server requires an API key header (`X-MCP-Token`) validated against a secrets store (AWS Secrets Manager). Internally, it calls the n8n webhook URL and queries the audit database. No direct system credentials are exposed — the MCP server acts as a policy-enforcing proxy.

**Why MCP?** MCP decouples the AI tooling layer from the implementation. An IT admin using Claude Desktop can query onboarding status, trigger re-provisioning, or approve access requests through a natural language interface — without ever touching n8n directly.

---

### Error Handling, Retries, and Edge Cases

**Transient failures:** Each provisioning node uses n8n's built-in retry logic: 3 attempts with exponential backoff (5s, 15s, 45s). If all retries fail, the step is marked `FAILED` in the audit log and the IT team is notified via Slack.

**Partial failures:** If Okta succeeds but Google Workspace fails, the workflow does not roll back Okta. Instead, it flags the partial state in the audit log and re-queues the failed step for retry within 30 minutes. Idempotency keys on each API call prevent duplicate accounts on retry.

**Missing or malformed Workday data:** Claude validates the incoming payload before any provisioning begins. If required fields (`email`, `department`, `startDate`) are missing, the workflow pauses and an HR notification is sent requesting correction. No provisioning occurs on incomplete data.

**Duplicate employee records:** A pre-check queries Okta for an existing account matching the email or employee ID. If found, the workflow updates the existing record rather than creating a duplicate.

**Edge case — contractor vs. full-time:** Claude checks `employeeType` in the Workday payload and adjusts provisioning scope accordingly. Contractors receive a limited access profile: Slack and Jira only, no Google Workspace account, no access to shared drives.

---

### Access Governance and Auditability

**Principle of Least Privilege:** Claude's access decisions start from a baseline (Slack, Jira viewer, Google Workspace standard) and add only role-appropriate groups. Elevated access (production systems, financial data, admin permissions) requires an explicit approval step: the workflow sends a Slack message to the hiring manager and waits for an approval or denial before proceeding.

**Audit Log:** Every provisioning event is written to a structured log in PostgreSQL (or AWS DynamoDB):
- `employee_id`, `system`, `action`, `status`, `timestamp`, `triggered_by`, `claude_reasoning`
- The `claude_reasoning` field stores a brief rationale from Claude for access decisions, enabling compliance review.

**Immutability:** Audit records are append-only. No provisioning event is deleted or overwritten.

**SCIM Deprovisioning:** The same MCP server exposes a `trigger_offboarding` tool that reverses provisioning when an employee is terminated in Workday — deactivating Okta (which cascades to Google and Slack via SCIM), removing Jira/FreshService accounts, and logging all actions.

---

## What I Would Build Next

1. **Manager approval UI:** A lightweight React app (or Slack modal) for hiring managers to review and approve elevated access requests, replacing the current Slack message flow.

2. **Onboarding progress dashboard:** A FreshService ticket auto-created on trigger, updated in real-time as each system is provisioned — giving IT and HR a single pane of glass.

3. **Access review automation:** Quarterly Claude-powered reviews that flag employees whose current permissions diverge from their current role in Workday.

4. **Offboarding mirroring:** Full deprovisioning workflow triggered by a Workday termination event, with mandatory manager sign-off before revoking access.

5. **Multi-tenant role library:** A structured role-to-permission library managed in Confluence (or a simple JSON file in GitHub) that Claude references as grounded context instead of inferring from job titles alone.

---

## Assumptions

| Assumption | Impact if Wrong |
|------------|-----------------|
| Workday supports outbound webhook on status change | Fall back to polling; slight delay (≤15 min) before provisioning begins |
| All systems have REST APIs with service account credentials available | Some systems may require SCIM configuration or vendor support engagement |
| Claude API is accessible from the n8n environment | Requires network egress allowlist in AWS security group |
| New hire emails follow a consistent format (`first.last@helioshr.com`) | Email normalization logic needed if format varies |
| Okta SCIM is already connected to Google Workspace and Slack | If not, direct API provisioning for each system is used instead |

---

## AI Usage Statement

**Tools used:** Claude (claude.ai) throughout — for initial architecture brainstorming, drafting this writeup, reviewing edge cases, and generating pseudocode/API shapes.

**How applied:**
- Used Claude to pressure-test the dependency ordering logic ("what breaks if Okta provisioning is async?")
- Used Claude to draft the MCP server tool definitions and refine the audit schema
- Used Claude to identify edge cases I initially missed (contractor vs. FTE, duplicate record handling)
- Generated the welcome message prompt structure iteratively with Claude

**How validated:**
- Cross-checked all API references against actual documentation (Okta SCIM API, Atlassian REST API, Slack SCIM) before including them
- Rewrote sections where Claude's output was too generic or missed HeliosHR-specific context
- Reviewed the access governance section against real-world IAM best practices

**Where I chose not to use AI:**
- Final architecture diagram layout — I worked through the dependency and data-flow logic manually first, then used tooling to render it. I find that AI-generated architecture diagrams often miss the sequencing nuance that matters most.
