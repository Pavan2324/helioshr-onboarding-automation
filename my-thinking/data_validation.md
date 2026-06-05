# Data Validation — Why It Comes First

## The Core Principle

**Validate before you touch anything.**

Every provisioning action is a write operation against a production system. A bad write is worse than no write — it creates orphaned accounts, inconsistent state across systems, and support tickets that take longer to debug than the original provisioning would have taken manually.

The validation layer is the first thing that runs after the Workday payload arrives. If validation fails, the workflow halts immediately and HR is notified. Nothing else runs.

---

## What We Validate and Why

### 1. Required field presence

```javascript
const REQUIRED_FIELDS = [
  'employeeId',
  'firstName',
  'lastName',
  'email',
  'department',
  'jobTitle',
  'employeeType',  // Full-Time vs Contractor changes provisioning scope
  'startDate',
  'managerId'      // Needed for the approval gate
];

function validateRequiredFields(payload) {
  const missing = REQUIRED_FIELDS.filter(f => !payload[f] || payload[f].toString().trim() === '');
  if (missing.length > 0) {
    throw new ValidationError(`Missing required fields: ${missing.join(', ')}`);
  }
}
```

**Why managerId specifically?** If the new hire needs elevated access (Senior, Manager, Director title), the workflow sends an approval request to their manager. Without managerId, the approval gate has nobody to ask — and we can't auto-approve elevated access. The workflow halts and waits for HR to fix the record.

---

### 2. Email format normalisation

```javascript
function validateAndNormaliseEmail(email) {
  const trimmed = email.trim().toLowerCase();

  // Must match company domain
  if (!trimmed.endsWith('@helioshr.com')) {
    throw new ValidationError(`Email domain unexpected: ${trimmed}. Expected @helioshr.com`);
  }

  // Must match first.last pattern
  const localPart = trimmed.split('@')[0];
  if (!/^[a-z]+\.[a-z]+$/.test(localPart)) {
    throw new ValidationError(`Email format unexpected: ${trimmed}. Expected first.last@helioshr.com`);
  }

  return trimmed;
}
```

**Why this matters:** Every downstream system uses the email as the primary identifier. Okta, Slack SCIM, Jira, and FreshService all expect the same email format. An uppercase letter or trailing space in Workday can create a `Jordan.Lee@helioshr.com` account in Okta and a `jordan.lee@helioshr.com` account in Slack — two separate identities that will never link correctly under SSO.

---

### 3. Duplicate account check (idempotency)

```javascript
async function checkForDuplicateInOkta(email) {
  const res = await fetch(
    `https://${OKTA_DOMAIN}/api/v1/users?filter=profile.email eq "${email}"`,
    { headers: { Authorization: `SSWS ${OKTA_API_TOKEN}` } }
  );
  const users = await res.json();

  if (users.length > 0) {
    // User already exists — this may be a re-trigger or a rehire
    const existing = users[0];
    if (existing.status === 'ACTIVE') {
      throw new DuplicateError(`Active Okta account already exists for ${email}. Skipping provisioning.`);
    }
    if (existing.status === 'DEPROVISIONED') {
      // Rehire case — reactivate instead of creating new
      return { action: 'reactivate', oktaId: existing.id };
    }
  }

  return { action: 'create' };
}
```

**Why this matters:** n8n workflows can re-trigger on the same employee (Workday sends the event twice, or someone manually re-runs the workflow). Without this check, you create duplicate accounts in every system. Okta will return a 409 Conflict on the second attempt — but Slack and FreshService may silently create a second account with the same email.

**The rehire edge case:** If someone was previously at HeliosHR, their Okta account exists but is DEPROVISIONED. We reactivate it rather than create a new one — preserving group history and audit trail.

---

### 4. Department and employeeType normalisation

```javascript
const KNOWN_DEPARTMENTS = [
  'Engineering', 'Sales', 'Marketing', 'People Ops',
  'Finance', 'Legal', 'Product', 'Design', 'IT'
];

const KNOWN_EMPLOYEE_TYPES = ['Full-Time', 'Part-Time', 'Contractor', 'Intern'];

function validateEnumeratedFields(payload) {
  if (!KNOWN_DEPARTMENTS.includes(payload.department)) {
    // Don't hard-fail — flag for Claude to handle, but log the anomaly
    logWarning(`Unrecognised department: ${payload.department}. Claude will attempt to map it.`);
  }

  if (!KNOWN_EMPLOYEE_TYPES.includes(payload.employeeType)) {
    throw new ValidationError(`Unknown employeeType: ${payload.employeeType}`);
  }
}
```

**Why employeeType is a hard failure but department is a warning:** `employeeType` directly controls provisioning scope — a Contractor should NOT get a Google Workspace account, only Slack and Jira. Getting this wrong has real cost and security implications. An unknown department is softer — Claude can reason about it ("Growth & Lifecycle" is clearly a Marketing sub-team).

---

### 5. Start date sanity check

```javascript
function validateStartDate(startDate) {
  const start = new Date(startDate);
  const today = new Date();
  const daysUntilStart = (start - today) / (1000 * 60 * 60 * 24);

  if (daysUntilStart < 0) {
    logWarning(`Start date ${startDate} is in the past. Provisioning immediately.`);
  }

  if (daysUntilStart > 90) {
    logWarning(`Start date ${startDate} is more than 90 days away. Consider scheduling provisioning closer to start.`);
    // Optional: pause workflow and schedule resumption 5 days before startDate
  }
}
```

**Why:** A new hire record created 3 months early shouldn't trigger immediate provisioning — the account sits idle, accumulates in access reviews, and confuses IT dashboards. Flagging far-future start dates lets the team decide whether to provision now or schedule it.

---

## Validation Flow Summary

```
Workday payload arrives
        │
        ▼
Required fields present? ──NO──► halt + notify HR
        │
       YES
        │
        ▼
Email format valid? ──NO──► halt + notify HR
        │
       YES
        │
        ▼
Duplicate in Okta? ──ACTIVE──► halt + log (already provisioned)
        │           DEPROVISIONED──► reactivate flow
       NONE
        │
        ▼
employeeType known? ──NO──► halt + notify HR
        │
       YES
        │
        ▼
Start date check ──► log warning if past or >90 days out
        │
        ▼
   Pass to Claude for access policy decision
```

---

## What a validation failure notification looks like

When validation fails, the workflow posts to `#hr-it-alerts` in Slack:

```
⚠️ Onboarding halted — validation failed

Employee:   Jordan Lee (EMP-00442)
Trigger:    Workday status change at 09:14 UTC
Issue:      Missing required field: managerId
Action needed: Update the Workday record and re-save.
              The workflow will re-trigger automatically.

Workflow ID: wf_20250915_00442
```

HR can fix the record in Workday, and the next poll or webhook push re-triggers the workflow cleanly — no manual intervention from IT needed.
