# LLM Selection Rationale — Why Claude + Gemini, Not Just One Model

## The Core Question

Why use two different LLMs instead of one?

Because different tasks inside this workflow have different requirements. Choosing the right model for each task is the same engineering judgment you'd apply to choosing the right database or the right messaging queue — it depends on what the task actually needs.

---

## The Two Models and What They Do

| Task | Model | Why |
|---|---|---|
| Access policy decision | Claude (claude-opus-4) | Needs structured JSON output, nuanced reasoning about ambiguous titles, and reliable instruction-following |
| Error triage and classification | Claude (claude-opus-4) | Needs to reason about failure context and output an actionable decision |
| Welcome message generation | Gemini Flash (gemini-1.5-flash) | High-volume text generation, speed matters, cost matters, no complex reasoning needed |

---

## Why Claude for Access Policy Decisions

The access policy decision is the most consequential call in the entire workflow. Claude is chosen here for three specific reasons:

**1. Structured output reliability**

Claude consistently returns valid JSON when asked. This matters because the output of this call directly drives system API calls — if the JSON is malformed, the entire provisioning run fails. Claude's instruction-following on output format is more reliable than general-purpose models for structured generation tasks.

The prompt explicitly specifies:
```
Return ONLY valid JSON. No prose. No markdown. No explanation outside the JSON object.
```

Claude honours this reliably even at scale.

**2. Nuanced reasoning about ambiguous inputs**

Job titles at real companies are not clean. "Senior Product Manager, Growth & Lifecycle" is not in any lookup table. Claude reasons about this correctly:
- "Senior" → prod-read flag, manager approval required
- "Product Manager" → PM Jira projects, product Slack channels
- "Growth & Lifecycle" → Marketing adjacency, not Engineering

A rule-based system would either miss the nuance or require someone to manually maintain an ever-growing mapping table. Claude handles novel titles without needing a table update.

**3. The reasoning field in the audit log**

Claude is prompted to include a `reasoning` field in its JSON output — a plain English explanation of why it made the access decision it did. This field is stored in the audit log and is readable by compliance reviewers. Gemini Flash can do this too, but Claude's explanations are more consistently detailed and accurate for access governance purposes.

---

## Why Gemini Flash for Welcome Message Generation

**1. Speed**

Gemini Flash is significantly faster than Claude Opus for text generation tasks. The welcome message is sent after all provisioning is complete — but the new hire's first impression of HeliosHR's responsiveness matters. Shaving 2–3 seconds off the message generation step is worth it.

**2. Cost**

Gemini Flash is substantially cheaper per token than Claude Opus. Welcome messages are generated for every single new hire — this is the highest-volume LLM call in the workflow. At 600 employees per year with an average growth rate, optimising this call matters at scale.

**3. The task doesn't require deep reasoning**

Writing a warm, personalised Slack welcome message is a text generation task, not a reasoning task. The inputs are structured (name, role, department, start date, systems provisioned) and the output format is simple (a few sentences of natural language). Gemini Flash handles this excellently — using Claude Opus here would be like using a sledgehammer for a nail.

---

## Why Not GPT-4?

The assignment specifies HeliosHR has already adopted Claude as the LLM provider across internal workflows. Introducing a third LLM provider (OpenAI) would:
- Add another vendor relationship and API key to manage
- Create inconsistency in the AI tooling stack
- Add cost without adding capability beyond what Claude + Gemini already provide

Gemini is included specifically because HeliosHR is on Google Workspace — a Google Cloud relationship likely already exists, making Gemini a natural second provider for cost-optimised generation tasks.

---

## How Each Model Is Called

### Claude — Access Policy Decision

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
    system: `You are an access provisioning agent for HeliosHR, a 600-person B2B SaaS company.

Given a new employee's job title, department, and employment type, return a JSON object
specifying exactly what system access they should receive.

ACCESS RULES:
- All Full-Time employees: Okta account, Google Workspace, Slack, Jira (viewer), FreshService
- Engineering roles: add eng-all group, relevant team group, INFRA+ENG Jira projects
- Sales roles: add sales-team group, SALES Jira project
- "Senior", "Staff", "Principal" in title: add prod-read Okta group, set requires_approval: true
- "Manager", "Director", "VP", "Head of": add dept-leads group, set requires_approval: true
- Contractors: Slack and Jira only — no Google Workspace, no Okta SSO groups
- Unknown department: provision baseline, set flag_for_review: true

Return ONLY valid JSON with this exact shape:
{
  "okta_groups": [],
  "slack_channels": [],
  "jira_projects": [],
  "google_shared_drives": [],
  "requires_approval": false,
  "approval_reason": "",
  "flag_for_review": false,
  "reasoning": ""
}`,
    messages: [{
      role: 'user',
      content: JSON.stringify({
        jobTitle: employee.jobTitle,
        department: employee.department,
        employeeType: employee.employeeType
      })
    }]
  })
});

const policy = JSON.parse(response.content[0].text);
```

### Gemini Flash — Welcome Message

```javascript
const response = await fetch(
  `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${process.env.GEMINI_API_KEY}`,
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      contents: [{
        parts: [{
          text: `Write a warm, professional Slack welcome message for a new employee at HeliosHR.

New hire: ${employee.firstName} ${employee.lastName}
Role: ${employee.jobTitle}
Department: ${employee.department}
Start date: ${employee.startDate}
Tools they now have access to: ${provisionedSystems.join(', ')}

Keep it under 120 words. Be specific to their role. End with one practical first-day tip.
Do not use generic phrases like "excited to have you" or "hit the ground running".`
        }]
      }],
      generationConfig: {
        maxOutputTokens: 256,
        temperature: 0.7
      }
    })
  }
);

const message = response.candidates[0].content.parts[0].text;
```

---

## If We Could Only Use One Model

If the constraint was one LLM provider only, Claude would be the choice. It handles both structured reasoning (access policy) and natural language generation (welcome message) well. Gemini Flash is an optimisation — Claude Haiku could serve the same role at a lower cost tier within the Anthropic ecosystem.
