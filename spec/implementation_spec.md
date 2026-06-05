# Implementation Spec: HeliosHR Onboarding Automation

## Core Workflow — Step-by-Step

### Step 1: Workday Trigger

**Trigger mechanism:** Workday Prism Analytics outbound notification OR scheduled REST poll

**Workday API endpoint (polling fallback):**
```
GET https://wd2-impl-services1.workday.com/ccx/api/v1/{tenant}/workers
  ?includeSubordinateOrganizations=true
  &status=Active
  &effectiveDate={today}
```

**Authentication:** OAuth 2.0 Client Credentials flow
```javascript
const token = await fetch('https://wd2-impl-services1.workday.com/ccx/oauth2/{tenant}/token', {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: new URLSearchParams({
    grant_type: 'client_credentials',
    client_id: process.env.WORKDAY_CLIENT_ID,
    client_secret: process.env.WORKDAY_CLIENT_SECRET
  })
});
```

**Expected payload shape:**
```json
{
  "employeeId": "EMP-00442",
  "firstName": "Jordan",
  "lastName": "Lee",
  "email": "jordan.lee@helioshr.com",
  "jobTitle": "Senior Software Engineer",
  "department": "Engineering",
  "costCenter": "CC-1020",
  "employeeType": "Full-Time",
  "managerId": "EMP-00105",
  "startDate": "2025-09-15",
  "location": "Remote - US"
}
```

---

### Step 2: Claude Access Policy Decision

**Anthropic API call:**
```javascript
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'x-api-key': process.env.ANTHROPIC_API_KEY,
    'anthropic-version': '2023-06-01',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'claude-opus-4-5',
    max_tokens: 1024,
    system: `You are an access provisioning agent for HeliosHR. 
Given a new employee record, return a JSON object with their required system access.
Base your decisions on the role context table below.

ROLE CONTEXT:
- Engineering roles: eng-all Slack group, INFRA+ENG Jira projects, Engineering shared drive
- Sales roles: sales-team Slack, SALES Jira project, no production system access
- People Ops: hr-team Slack, HR Jira project, Workday read-only
- Manager titles: add "-leads" Slack channel variant for their department

ELEVATED ACCESS (requires manager approval):
- "Senior" or "Staff" in title: prod-read Okta group
- "Manager", "Director", "VP": dept admin groups

Return ONLY valid JSON. No prose.`,
    messages: [{
      role: 'user',
      content: JSON.stringify({
        jobTitle: employee.jobTitle,
        department: employee.department,
        employeeType: employee.employeeType,
        location: employee.location
      })
    }]
  })
});

const accessPolicy = JSON.parse(response.content[0].text);
// Shape: { groups, jira_projects, slack_channels, google_shared_drives, 
//          requires_approval: bool, approval_reason: string, notes: string }
```

---

### Step 3: Okta Provisioning

**API endpoint:** `POST https://{okta-domain}/api/v1/users?activate=true`

**Authentication:** API token via `Authorization: SSWS {token}` header

```javascript
async function createOktaUser(employee, accessPolicy) {
  const payload = {
    profile: {
      firstName: employee.firstName,
      lastName: employee.lastName,
      email: employee.email,
      login: employee.email,
      department: employee.department,
      title: employee.jobTitle,
      employeeNumber: employee.employeeId
    },
    groupIds: accessPolicy.groups.map(g => OKTA_GROUP_MAP[g])
  };

  const res = await fetch(`https://${OKTA_DOMAIN}/api/v1/users?activate=true`, {
    method: 'POST',
    headers: {
      'Authorization': `SSWS ${process.env.OKTA_API_TOKEN}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(payload)
  });

  if (!res.ok) {
    const err = await res.json();
    // Idempotency check: if 409 (user exists), fetch existing and update
    if (res.status === 409) {
      return await getExistingOktaUser(employee.email);
    }
    throw new Error(`Okta provisioning failed: ${JSON.stringify(err)}`);
  }

  return await res.json(); // { id: "00u...", status: "ACTIVE", ... }
}
```

---

### Step 4: Google Workspace (via Directory API)

```javascript
async function createGoogleUser(employee, oktaUserId) {
  // Prefer SCIM push from Okta if configured
  // Fallback: direct Directory API call
  const payload = {
    name: { givenName: employee.firstName, familyName: employee.lastName },
    primaryEmail: employee.email,
    password: generateTempPassword(), // Force reset on first login
    changePasswordAtNextLogin: true,
    orgUnitPath: `/HeliosHR/${employee.department}`,
    externalIds: [{ type: 'organization', value: employee.employeeId }]
  };

  const res = await googleAdminClient.users.insert({ requestBody: payload });
  return res.data; // { id, primaryEmail, ... }
}
```

---

### Step 5: Slack SCIM Provisioning

```javascript
async function createSlackUser(employee, channels) {
  // Create user via SCIM
  const scimRes = await fetch('https://api.slack.com/scim/v2/Users', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.SLACK_SCIM_TOKEN}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      schemas: ['urn:ietf:params:scim:schemas:core:2.0:User'],
      userName: employee.email,
      name: { givenName: employee.firstName, familyName: employee.lastName },
      emails: [{ value: employee.email, primary: true }],
      active: true
    })
  });

  const slackUser = await scimRes.json();

  // Add to channels via Web API
  for (const channel of channels) {
    await fetch('https://slack.com/api/conversations.invite', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.SLACK_BOT_TOKEN}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        channel: SLACK_CHANNEL_MAP[channel],
        users: slackUser.id
      })
    });
  }

  return slackUser;
}
```

---

### Step 6: Jira User Creation

```javascript
async function createJiraUser(employee, projects) {
  // Create user account
  const res = await fetch('https://helioshr.atlassian.net/rest/api/3/user', {
    method: 'POST',
    headers: {
      'Authorization': `Basic ${Buffer.from(`${JIRA_EMAIL}:${JIRA_API_TOKEN}`).toString('base64')}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      emailAddress: employee.email,
      displayName: `${employee.firstName} ${employee.lastName}`,
      products: ['jira-software']
    })
  });

  const jiraUser = await res.json();

  // Add to project roles
  for (const project of projects) {
    await addUserToJiraProject(jiraUser.accountId, project, 'Developers');
  }

  return jiraUser;
}
```

---

### Step 7: Audit Log Write

Every provisioning action writes a record:

```javascript
async function writeAuditLog(event) {
  await db.query(`
    INSERT INTO onboarding_audit_log 
    (employee_id, system, action, status, response_data, claude_reasoning, triggered_by, timestamp)
    VALUES ($1, $2, $3, $4, $5, $6, $7, NOW())
  `, [
    event.employeeId,
    event.system,         // 'okta', 'google', 'slack', 'jira', 'freshservice'
    event.action,         // 'user_created', 'group_assigned', 'channel_invited'
    event.status,         // 'success', 'failed', 'pending_approval'
    JSON.stringify(event.responseData),
    event.claudeReasoning,
    'n8n-onboarding-workflow'
  ]);
}
```

---

### Step 8: Welcome Message via Claude

```javascript
async function sendWelcomeMessage(employee, provisionedSystems, slackUserId) {
  const msgResponse = await anthropic.messages.create({
    model: 'claude-opus-4-5',
    max_tokens: 512,
    system: 'You write warm, professional onboarding welcome messages for a B2B SaaS company called HeliosHR. Keep it under 150 words. Be specific to their role. End with one practical first-day tip.',
    messages: [{
      role: 'user',
      content: `New hire: ${employee.firstName} ${employee.lastName}, ${employee.jobTitle} in ${employee.department}. 
Start date: ${employee.startDate}. 
Systems provisioned: ${provisionedSystems.join(', ')}.
Write a DM welcome message.`
    }]
  });

  await slack.chat.postMessage({
    channel: slackUserId,
    text: msgResponse.content[0].text
  });
}
```

---

## MCP Server Definition

**Server:** Node.js + Express, deployed on AWS ECS (or Lambda with API Gateway)

**Transport:** HTTP/SSE (Server-Sent Events) for streaming support

```javascript
// mcp-server/index.js
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new McpServer({
  name: 'helioshr-onboarding',
  version: '1.0.0'
});

server.tool('trigger_onboarding', {
  description: 'Trigger onboarding workflow for a new employee by employee ID',
  inputSchema: {
    type: 'object',
    properties: {
      employee_id: { type: 'string', description: 'Workday employee ID (e.g. EMP-00442)' },
      override_access_level: { 
        type: 'string', 
        enum: ['standard', 'elevated', 'contractor'],
        description: 'Optional access level override (default: auto-detect from role)' 
      }
    },
    required: ['employee_id']
  }
}, async ({ employee_id, override_access_level }) => {
  // Validate API key from request context
  // Fetch employee from Workday
  // POST to n8n webhook with idempotency key
  // Return tracking ID
  return { content: [{ type: 'text', text: JSON.stringify({ trackingId, status: 'triggered' }) }] };
});

server.tool('get_onboarding_status', {
  description: 'Get real-time provisioning status for a given employee',
  inputSchema: {
    type: 'object',
    properties: {
      employee_id: { type: 'string' }
    },
    required: ['employee_id']
  }
}, async ({ employee_id }) => {
  const rows = await db.query(
    'SELECT system, action, status, timestamp FROM onboarding_audit_log WHERE employee_id = $1 ORDER BY timestamp DESC',
    [employee_id]
  );
  return { content: [{ type: 'text', text: JSON.stringify(rows) }] };
});

server.tool('approve_access_request', {
  description: 'Approve a pending elevated access request for a new hire',
  inputSchema: {
    type: 'object',
    properties: {
      employee_id: { type: 'string' },
      approver_id: { type: 'string', description: 'Okta ID of the approving manager' },
      approved: { type: 'boolean' }
    },
    required: ['employee_id', 'approver_id', 'approved']
  }
}, async ({ employee_id, approver_id, approved }) => {
  // Write approval decision to DB
  // If approved: resume paused n8n workflow via callback URL
  // If denied: send Slack notification to IT and HR, log decision
  return { content: [{ type: 'text', text: JSON.stringify({ recorded: true, decision: approved ? 'approved' : 'denied' }) }] };
});

// Auth middleware
app.use('/mcp', (req, res, next) => {
  const token = req.headers['x-mcp-token'];
  if (!token || !validateToken(token)) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  next();
});
```

---

## n8n Workflow Structure (Node Map)

```
[Webhook: Workday Trigger]
         │
[Function: Validate Payload]
         │
[HTTP: Claude — Access Policy Decision]
         │
    [If: requires_approval?]
         │                    │
    [YES: Slack DM Manager]  [NO: continue]
    [Wait for approval]       │
         │                    │
         └────────────────────┘
                   │
    [HTTP: Create Okta User]
         │
    [HTTP: Create Google User]  ← parallel with ↓
    [HTTP: Create Slack User]
    [HTTP: Create Jira User]
    [HTTP: Create FreshService User]
         │
    [Function: Collect results]
         │
    [HTTP: Claude — Generate Welcome Message]
         │
    [Slack: Send Welcome DM]
         │
    [Postgres: Write Final Audit Summary]
         │
    [Slack: Notify IT Channel — Provisioning Complete]
```

---

## Environment Variables Required

```bash
WORKDAY_CLIENT_ID=
WORKDAY_CLIENT_SECRET=
WORKDAY_TENANT=
OKTA_DOMAIN=
OKTA_API_TOKEN=
SLACK_SCIM_TOKEN=
SLACK_BOT_TOKEN=
JIRA_EMAIL=
JIRA_API_TOKEN=
FRESHSERVICE_DOMAIN=
FRESHSERVICE_API_KEY=
ANTHROPIC_API_KEY=
MCP_SECRET_TOKEN=
DATABASE_URL=
N8N_WEBHOOK_SECRET=
```
