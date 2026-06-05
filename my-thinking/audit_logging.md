# Audit Logging — What Gets Logged, When, and Why

## The Core Principle

**Log everything. Assume nothing.**

Automation without observability is a black box. When something goes wrong at 11pm on a Sunday before a new hire's Monday start, the audit log is the only thing that tells you exactly what happened, which system failed, and why the AI made the access decision it did.

Every provisioning step writes a log record — not just at the end, but at each individual action. This means a partial failure is recoverable: you can see exactly which systems succeeded and which need to be retried.

---

## The Audit Log Schema

```sql
CREATE TABLE onboarding_audit_log (
  id              BIGSERIAL PRIMARY KEY,

  -- Who
  employee_id     VARCHAR(20)   NOT NULL,   -- e.g. EMP-00442
  employee_email  VARCHAR(255)  NOT NULL,

  -- What
  system          VARCHAR(50)   NOT NULL,   -- okta | google | slack | jira | freshservice | workflow
  action          VARCHAR(100)  NOT NULL,   -- user_created | group_assigned | channel_invited | approval_requested | etc
  status          VARCHAR(20)   NOT NULL,   -- success | failed | pending | skipped | retrying

  -- When
  timestamp       TIMESTAMPTZ   NOT NULL DEFAULT NOW(),

  -- Detail
  request_payload JSONB,                    -- what we sent to the system
  response_data   JSONB,                    -- what the system returned
  error_message   TEXT,                     -- if status = failed

  -- AI reasoning (critical for auditability)
  llm_model       VARCHAR(50),              -- claude-opus-4 | gemini-flash
  llm_reasoning   TEXT,                     -- Claude's explanation of why this access was assigned
  llm_prompt_hash VARCHAR(64),              -- SHA256 of the prompt — for reproducibility audits

  -- Traceability
  workflow_run_id VARCHAR(100)  NOT NULL,   -- n8n execution ID
  triggered_by    VARCHAR(100)  NOT NULL,   -- workday-webhook | manual | mcp-trigger
  idempotency_key VARCHAR(100)  UNIQUE      -- prevents duplicate writes on retry
);

-- Immutability: no UPDATE or DELETE permissions granted to the app user
-- All changes must be new INSERT rows (e.g., status correction = new row with action = 'status_correction')
```

---

## What Gets Logged at Each Step

### Step 1 — Workflow triggered

```json
{
  "employee_id": "EMP-00442",
  "system": "workflow",
  "action": "trigger_received",
  "status": "success",
  "request_payload": {
    "source": "workday-webhook",
    "employeeId": "EMP-00442",
    "email": "jordan.lee@helioshr.com",
    "jobTitle": "Senior Software Engineer",
    "department": "Engineering"
  },
  "triggered_by": "workday-webhook",
  "workflow_run_id": "n8n_exec_20250915_0047"
}
```

### Step 2 — Validation result

```json
{
  "system": "workflow",
  "action": "validation_passed",
  "status": "success",
  "request_payload": { "checks_run": ["required_fields", "email_format", "duplicate_check", "employee_type"] },
  "response_data": { "all_passed": true, "warnings": ["start_date_in_past"] }
}
```

### Step 3 — Claude access policy decision

```json
{
  "system": "workflow",
  "action": "llm_access_policy_decision",
  "status": "success",
  "llm_model": "claude-opus-4",
  "llm_reasoning": "Job title 'Senior Software Engineer' in Engineering department. Senior prefix indicates prod-read access appropriate. Full-Time employee type triggers full provisioning scope. Manager approval required for prod-read group per HeliosHR access policy.",
  "response_data": {
    "groups": ["eng-all", "backend-team", "prod-read"],
    "slack_channels": ["#eng-general", "#backend-team", "#deploys"],
    "jira_projects": ["ENG", "INFRA"],
    "requires_approval": true,
    "approval_reason": "prod-read group requires manager sign-off"
  }
}
```

**Why log llm_reasoning?** This is the most important field in the entire schema. When a compliance reviewer asks "why does Jordan Lee have prod-read access?", the answer is in this field — in plain English, timestamped, and tied to the specific model version that made the decision. Without this, the access assignment is unauditable.

### Step 4 — Approval gate

```json
{
  "system": "workflow",
  "action": "approval_requested",
  "status": "pending",
  "request_payload": {
    "approver_id": "EMP-00105",
    "approver_email": "sarah.chen@helioshr.com",
    "access_requested": "prod-read group",
    "slack_message_ts": "1694782345.000100"
  }
}

// After manager responds:
{
  "system": "workflow",
  "action": "approval_received",
  "status": "success",
  "response_data": {
    "decision": "approved",
    "approver_id": "EMP-00105",
    "decision_timestamp": "2025-09-15T09:47:22Z"
  }
}
```

### Step 5 — Each provisioning action

```json
{
  "system": "okta",
  "action": "user_created",
  "status": "success",
  "request_payload": { "email": "jordan.lee@helioshr.com", "groups": ["eng-all", "backend-team"] },
  "response_data": { "okta_user_id": "00u8x2kljd82hGa4X1d7", "status": "ACTIVE" },
  "idempotency_key": "EMP-00442-okta-user_created"
}

{
  "system": "okta",
  "action": "group_assigned",
  "status": "success",
  "request_payload": { "group": "prod-read", "okta_user_id": "00u8x2kljd82hGa4X1d7" },
  "response_data": { "assigned": true }
}

{
  "system": "slack",
  "action": "channel_invited",
  "status": "failed",
  "request_payload": { "channel": "#deploys", "user": "jordan.lee@helioshr.com" },
  "error_message": "Slack API 429: rate limit exceeded. Retry after 30s.",
  "llm_reasoning": "Transient rate limit error. Safe to retry after backoff. No human escalation needed."
}

// After retry:
{
  "system": "slack",
  "action": "channel_invited",
  "status": "success",
  "request_payload": { "channel": "#deploys", "user": "jordan.lee@helioshr.com" },
  "response_data": { "ok": true }
}
```

---

## Reading the Audit Log — Common Queries

### "Did Jordan Lee get fully provisioned?"

```sql
SELECT system, action, status, timestamp
FROM onboarding_audit_log
WHERE employee_id = 'EMP-00442'
ORDER BY timestamp ASC;
```

### "Why does this person have access to prod-read?"

```sql
SELECT llm_reasoning, llm_model, timestamp
FROM onboarding_audit_log
WHERE employee_id = 'EMP-00442'
  AND action = 'llm_access_policy_decision';
```

### "Which onboardings failed in the last 7 days?"

```sql
SELECT employee_id, system, action, error_message, timestamp
FROM onboarding_audit_log
WHERE status = 'failed'
  AND timestamp > NOW() - INTERVAL '7 days'
ORDER BY timestamp DESC;
```

### "Who approved this access and when?"

```sql
SELECT response_data->>'approver_id' AS approver,
       response_data->>'decision_timestamp' AS approved_at
FROM onboarding_audit_log
WHERE employee_id = 'EMP-00442'
  AND action = 'approval_received';
```

---

## Why Append-Only Matters

The audit log is append-only by design. The application database user has `INSERT` permission only — no `UPDATE`, no `DELETE`.

**Why:** If a provisioning step is retried, a new row is written with the retry result. The original failed attempt is never deleted. This means:

- You always know the full history, including failures and retries
- You can prove to a compliance auditor that the record has not been tampered with
- You can reconstruct exactly what state the system was in at any point in time

If a mistake is found (e.g., Claude assigned the wrong group), the correction is a new row with `action = 'access_corrected'` — not an edit to the original row.

---

## Retention and Access

- Audit logs are retained for **3 years** (standard for SOC 2 Type II compliance)
- Read access is restricted to: IT Admins, HR Business Partners, Security team, and the MCP server
- The MCP server's `get_audit_log` tool only returns records for the employee_id specified in the request — no bulk exports via AI tooling
- Log data is backed up nightly to AWS S3 with server-side encryption
