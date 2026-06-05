# Architecture Diagram

Paste the Mermaid code below into any of these tools:
- [mermaid.live](https://mermaid.live) — instant render, export PNG/SVG
- [draw.io](https://app.diagrams.net) → Extras → Edit Diagram → switch dropdown to "Mermaid"
- Notion → type `/mermaid`
- GitHub → any `.md` file inside a ```mermaid block

---

## Mermaid Source

```mermaid
flowchart TD

    WD["Workday HRIS - New hire status → Active"]
    WH["n8n Webhook / Cron Poll - Receives employee JSON payload"]

    subgraph VALIDATE["Data Validation Layer"]
        V1["Check required fields: email · department · startDate · employeeType"]
        V2["Normalise email format: first.last@helioshr.com"]
        V3["Duplicate check: Query Okta — does account already exist?"]
        VERR["Validation Failed: Notify HR via Slack · halt workflow"]
    end

    subgraph CLAUDE["LLM Decision Layer"]
        C1["Claude opus-4: Access Policy Decision - jobTitle + dept → structured JSON - groups · channels · projects · approval flag"]
        C2["Gemini Flash: Welcome Message Generation - fast · cheap · high-volume text task"]
        C3["Claude opus-4: Error Triage - classify failure → retry · escalate · skip"]
    end

    subgraph APPROVAL["Human Approval Gate"]
        APG["Elevated access detected? Senior · Manager · Director title"]
        WAIT["Slack DM to hiring manager: Approve / Deny"]
        DENY["Access denied: Log decision · provision baseline only"]
    end

    subgraph PROVISION["Provisioning Layer — dependency order"]
        OKTA["1 · Okta: SSO account · assign groups - All downstream depends on this"]
        GWS["2 · Google Workspace: Email account · shared drives - SCIM push from Okta"]
        SLACK["3 · Slack: SCIM invite · channel membership"]
        JIRA["4 · Jira: User account · project roles"]
        FS["5 · FreshService: Requester account"]
    end

    subgraph AUDIT["Audit and Observability"]
        LOG["PostgreSQL Audit Log: employee_id · system · action · status · timestamp · llm_reasoning"]
        ALERT["Slack #it-alerts: Provisioning complete OR failed summary"]
    end

    subgraph MCP_LAYER["MCP Server — AWS ECS"]
        MCP["Exposes 4 tools: trigger_onboarding · get_onboarding_status · approve_access_request · get_audit_log"]
        MCPAUTH["Auth: X-MCP-Token via AWS Secrets Manager"]
    end

    CLIENT["MCP Client: Claude Desktop · IT Admin · HR tooling"]

    WD -->|"webhook POST or 15-min poll"| WH
    WH --> V1 --> V2 --> V3
    V1 & V2 & V3 -->|"any field invalid"| VERR
    V3 -->|"all checks pass"| C1

    C1 -->|"requires_approval: true"| APG
    APG --> WAIT
    WAIT -->|"denied"| DENY
    DENY --> LOG
    WAIT -->|"approved"| OKTA
    C1 -->|"requires_approval: false"| OKTA

    OKTA -->|"SCIM cascade"| GWS
    OKTA --> SLACK
    OKTA --> JIRA
    OKTA --> FS

    OKTA & GWS & SLACK & JIRA & FS -->|"each step logs independently"| LOG
    LOG --> ALERT

    OKTA --> C2
    C2 -->|"send welcome DM"| SLACK

    OKTA & GWS & SLACK & JIRA & FS -->|"on failure"| C3
    C3 -->|"retry / escalate"| LOG

    CLIENT --> MCPAUTH --> MCP --> LOG
    MCP -->|"trigger"| WH
```

---

## Layer quick reference

| Layer | Purpose | Key decision |
|---|---|---|
| Workday Trigger | Detects new hire event | Webhook preferred; cron poll as fallback |
| Data Validation | Reject bad payloads early | Fail fast before touching any system |
| LLM Layer | Access policy + welcome + error triage | Claude for reasoning, Gemini for generation |
| Approval Gate | Human sign-off for elevated access | Never over-provisions unilaterally |
| Provisioning | Create accounts in 5 systems | Okta first — all others depend on SSO |
| Audit Log | Record every event with LLM reasoning | Append-only, used for compliance + debugging |
| MCP Server | Expose workflow to AI tooling | Policy-enforcing proxy — no direct credentials |
