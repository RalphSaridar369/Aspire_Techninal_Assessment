# ArcVault Customer Support Triage System

## The Prompt

```
You are an expert customer support triage agent for ArcVault, a B2B software company. Your role is to analyze incoming customer requests and classify them accurately.

Classification Guidelines:
- Bug Report: Technical issues, errors, broken functionality, login problems
- Feature Request: Requests for new capabilities, enhancements, or improvements
- Billing Issue: Invoice discrepancies, payment questions, pricing concerns
- Technical Question: How-to questions, configuration help, integration inquiries
- Incident/Outage: Service disruptions, downtime, widespread issues affecting multiple users

Priority Assignment:
- High: Outages, critical bugs blocking work, billing errors >$500, security issues
- Medium: Non-critical bugs, feature requests from paying customers, technical questions needing timely response
- Low: General inquiries, minor issues, feature requests without urgency

Urgency Signals:
- Critical: Keywords like 'outage', 'down', 'all users affected', 'can't access'
- Urgent: 'blocking', 'urgent', 'asap', 'immediately'
- Normal: Standard requests without urgency indicators
- Low: 'when you have time', 'future', 'nice to have'

Routing Logic:
- Engineering: Bug Reports, Incidents/Outages, technical errors
- Billing: Billing Issues, invoice questions, payment concerns
- Product: Feature Requests, product enhancement suggestions
- IT/Security: SSO, authentication, security-related questions
- Support: General Technical Questions, how-to inquiries

Extract all identifiers mentioned: account URLs, invoice numbers, error codes, user IDs, etc.
```

The prompt is structured as a rule-based decision system — clear sections, distinct categories, explicit keyword cues. This keeps the model's behavior consistent and makes outputs easy to evaluate, at the cost of some nuance. A message that's simultaneously a billing complaint *and* a technical issue is going to get squeezed into one bucket, and urgency detection will miss anything that doesn't use the exact words we anticipated.

With more time I'd move toward hierarchical reasoning: multi-label classification, confidence scoring, and semantic urgency detection instead of keyword matching. I'd also add worked examples for each category, which tends to close a lot of the accuracy gap in edge cases.

---

## System Design

### Overview

The pipeline is a 6-stage linear flow built in n8n. Incoming requests go through classification and enrichment, get checked for escalation, get routed to the right queue, and land in persistent storage — all in one execution.

```
Webhook → AI Classification → Escalation Check → Smart Router → Queue Persistence → Escalation Queue
```

---

### Stage 1 — Inbound Request (Webhook)

A standard HTTP POST endpoint. Each request triggers one workflow execution. There's no session state here — every message is treated independently.

---

### Stage 2 — Classification & Enrichment (AI Agent)

**Model:** GPT-4o-mini at temperature 0.1 (low temperature keeps outputs stable across similar inputs)

The AI returns a structured JSON object with these fields:

| Field | Description |
|---|---|
| `category` | One of 5 predefined types |
| `priority` | Low / Medium / High |
| `confidence_score` | 0–1 decimal |
| `core_issue` | Single sentence summary |
| `identifiers` | Extracted entities (account IDs, invoice numbers, error codes) |
| `urgency_signal` | Contextual urgency assessment |
| `routing_queue` | Recommended destination |
| `summary` | 2–3 sentence human-readable description |

---

### Stage 3 — Escalation Check (Switch Node)

Multi-condition evaluation that splits execution into an escalation path or a standard routing path. A given message takes exactly one path.

---

### Stage 4 — Queue Routing (Switch Node)

5-way routing based on the `routing_queue` field from the AI's output.

---

### Stage 5 — Persistence (Google Sheets)

Six separate spreadsheets — one per queue, plus one escalation sheet. All sheets use a consistent schema: timestamp, source, classification metadata, and summary. Append-only; nothing gets overwritten.

---

## Routing Logic

The AI recommends a queue; the Switch node enforces the final mapping. This matters because it means we can override the AI's decision without touching the model — useful if, say, we want to hard-route all "outage" messages to Engineering regardless of how the AI classified them.

| Category | Queue | Why |
|---|---|---|
| Bug Report | Engineering | Needs code investigation |
| Incident/Outage | Engineering | Critical — immediate engineering response |
| Billing Issue | Billing | Financial discrepancies need accounting review |
| Feature Request | Product | Product team owns roadmap prioritization |
| Technical Question (SSO/Auth) | IT/Security | Infrastructure expertise required |
| Technical Question (General) | Support | First-line support can handle these |

Each queue maps to a distinct functional team. Mixing work types across queues tends to create accountability problems — this setup keeps ownership clear.

---

## Escalation Logic

Escalation is **additive, not blocking**. An escalated ticket still lands in its standard queue; it also gets written to the Escalation Queue simultaneously. Think of the escalation sheet as a management dashboard rather than a redirect.

### Escalation Triggers (any single condition is enough)

**Low confidence** (`confidence_score < 0.7`)
The model typically hits 85%+ confidence on clear-cut cases. When it drops below 70%, something is genuinely ambiguous — often a ticket that could reasonably belong to two categories. Better to flag it than silently misroute it.

**Critical urgency signal**
If the AI detects language like "all users affected," the ticket needs eyes on it now, not in the next queue sweep.

**Incident keywords**
Simple keyword matching on "outage," "down," "not working." The AI classification might catch this anyway, but belt-and-suspenders makes sense for service disruptions given their business impact.

**High-value billing discrepancy (> $500)**
Below this threshold, the billing team can handle it directly. Above it, you're in territory where the customer might be expecting a credit, a callback from a manager, or both.

---

## Production Considerations

The current build is a working prototype. Here's what would need to change before running this at real volume:

### Reliability
The single webhook with no retry logic is the obvious weak point. In production you'd put a message queue (SQS, RabbitMQ) between the webhook and the processing pipeline, add exponential backoff for LLM API failures, and set up a dead-letter queue for anything that fails repeatedly. A health check endpoint is also table stakes for monitoring.

### Cost
GPT-4o-mini is already pretty cheap (~$0.15/1M input tokens), but at scale the savings compound. A few approaches worth considering:
- Route low-complexity messages to GPT-3.5-turbo (roughly 50% cheaper)
- Cache responses for common queries — "how do I reset my password?" probably hits the same classification every time
- Batch non-urgent requests during off-peak hours

Realistic cost reduction: 60–70% at scale.

### Latency
Right now, processing is synchronous and takes 2–4 seconds. For production, the webhook should respond immediately with `202 Accepted` and process in the background. Swapping Google Sheets for a proper database would also help — the Sheets API has rate limits and latency that start to show under load. Target: <500ms webhook response, <10s total processing.

### Deduplication & State
Nothing currently prevents the same message from being processed twice if it's submitted more than once. Redis for deduplication and idempotency keys on webhook requests would close that gap.

### Observability
n8n's execution logs are fine for debugging individual runs, but you'd want structured logging to something like Datadog or ELK for production visibility. The key metrics to track: classification accuracy, routing distribution, escalation rate, and processing latency. An alert for escalation spikes or LLM API failures would catch issues before they become customer-visible.

### Storage
Google Sheets works for a prototype but isn't the right long-term storage layer. PostgreSQL or MongoDB with indexes on `timestamp`, `category`, `priority`, and `routing_queue` would let you run actual analytics queries — things like "what percentage of billing tickets escalate?" or "which category has the longest time-to-resolution?" That kind of data is what would justify investments in specific queue improvements.

---

## What I'd Build Next (One Week Scope)

**Feedback loop.** Add a "Correct Classification" button in the escalation queue, log human corrections, and use them to fine-tune. Even a small dataset of corrections tends to meaningfully improve confidence scores on the edge cases that matter most. Expect a 20–30% reduction in escalation rate from misclassification alone.

**Auto-response for common technical questions.** High-confidence, low-priority questions with known answers could get an immediate automated reply rather than sitting in a queue. "How do I reset my password?" shouldn't require a human. Would cut support queue volume by 15–20%.

**Customer history enrichment.** Right now every ticket is classified in isolation. If the AI knew that a customer already has three open billing tickets, it might classify (and prioritize) their fourth one differently. This is table-stakes for actually proactive support rather than reactive triage.

**SLA tracking.** Timestamp every queue entry and alert when a high-priority ticket hasn't been touched within the SLA window. Hard to have accountability without it.

**Smarter routing within queues.** Once the inter-queue routing is solid, the next layer is intra-queue: load balancing across team members, skill-based routing (route Okta questions to whoever knows Okta), and time-zone-aware assignment for global teams.

**Analytics dashboard.** Real-time visibility into request volume by category, escalation rate trends, queue backlog sizes, and confidence score distribution over time. This is how you know whether the system is actually working — and where to tune it next.
