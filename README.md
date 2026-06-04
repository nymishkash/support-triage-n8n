# Customer Support Escalation Triage — n8n Agentic Workflow

An agentic workflow that triages inbound customer support tickets: it classifies each ticket with an LLM, then uses **deterministic** logic to decide whether to auto-resolve it, escalate it to a human, or fall back to a general queue. Built in n8n.

The point of the design is the split: **AI does the reasoning (classification, summarization, drafting); deterministic code does the control (validation, routing, thresholds, fallback).** The LLM never decides what happens to a ticket — it only produces a structured opinion, and the workflow's rules act on it.

---

## Problem

Support teams dump every ticket into one queue and triage by hand — slow, inconsistent, and urgent issues get buried. This workflow auto-handles confident low-risk tickets and escalates risky ones, so a small team scales like a bigger one. Full write-up in [`PROBLEM_STATEMENT.md`](./PROBLEM_STATEMENT.md).

---

## Workflow Overview

```
Webhook (ticket intake)
      │
      ▼
Validate Input  ──(invalid)──► Reject Invalid Input ──► Respond
   (deterministic)
      │ (valid)
      ▼
AI Classifier  ── intent / urgency / sentiment / confidence / summary / draft reply  (JSON)
      │
      ▼
Parse + Validate AI  (deterministic schema check)
      │
      ▼
Confidence + Urgency Router  (Switch)
      ├─ urgency == critical ──────────► Escalate to Human (HITL)
      ├─ confidence >= 0.75 ───────────► Auto-Resolve (AI reply)
      ├─ AI output invalid ────────────► Fallback Handler
      └─ everything else ──────────────► Fallback Handler
                                              │
                          all branches ──► Build Log Record ──► Respond to Caller
```

---

## Nodes

| Node                        | Type                       | Role                                                                                                                      |
| --------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Ticket Intake (Webhook)     | Webhook                    | Entry point; accepts `POST` with `email`, `subject`, `message`.                                                           |
| Validate Input              | Code (**deterministic**)   | Guards against missing fields; assigns `ticket_id` and timestamp. Rejects bad input **before** any LLM call (saves cost). |
| Input Valid?                | IF (**deterministic**)     | Branches valid vs. invalid input.                                                                                         |
| AI Classifier               | OpenAI (**AI**)            | Role: triage classifier. Returns strict JSON: intent, urgency, sentiment, confidence, summary, suggested_reply.           |
| Parse + Validate AI         | Code (**deterministic**)   | Parses the LLM output and validates it against the expected schema. If it fails, forces the fallback route.               |
| Confidence + Urgency Router | Switch (**deterministic**) | The control core. Critical urgency → human; confidence ≥ 0.75 → auto-resolve; otherwise → fallback.                       |
| Auto-Resolve                | Code (**AI output used**)  | Packages the AI draft as the outgoing reply.                                                                              |
| Escalate to Human (HITL)    | Code (**deterministic**)   | Holds the ticket, attaches the draft for an agent to review. Human-in-the-loop for high-impact cases.                     |
| Fallback Handler            | Code (**deterministic**)   | Catches low-confidence and unparseable cases; routes to a human queue.                                                    |
| Build Log Record            | Code (**deterministic**)   | Normalizes all branches into one structured log record.                                                                   |
| Respond to Caller           | Respond to Webhook         | Returns the final JSON.                                                                                                   |

---

## Agentic Practices Demonstrated

- **Role definition** — the AI node has one explicit job (triage classifier), not a general chat.
- **Structured outputs** — strict JSON schema, validated downstream.
- **Task decomposition** — intake → classify → validate → route → act → log, each a discrete node.
- **Routing** — a Switch acts on AI output + business rules.
- **Deterministic control** — thresholds (confidence ≥ 0.75), the critical-urgency override, and schema validation are all code, not the model's discretion.
- **Human-in-the-loop** — critical tickets are held with a draft for agent review, never auto-sent.
- **Fallback / error handling** — invalid input is rejected pre-LLM; unparseable AI output is caught and routed to a human.

---

## Setup & Run

1. Import [`support_triage_workflow.json`](./support_triage_workflow.json) into n8n (**Workflows → ⋮ → Import from File**).
2. Open the **AI Classifier** node and select/create your **OpenAI credential**. (Model defaults to `gpt-4o-mini` — change if you like.)
3. Click **Listen for Test Event** on the webhook node (or activate the workflow for the production URL).
4. `POST` one of the samples in [`sample_io.md`](./sample_io.md) to the webhook URL, e.g.:

```bash
curl -X POST https://nymish.app.n8n.cloud/webhook-test/support-ticket \
  -H "Content-Type: application/json" \
  -d '{"email":"asha@example.com","subject":"reset password","message":"I forgot my password and cannot find the reset link."}'
```

5. Watch it route and return a structured JSON record.

> **Optional:** add a Google Sheets node after **Build Log Record** to append each row to a ticket log. The record fields map 1:1 to columns. Left out of the base workflow to keep import credential-free apart from OpenAI.

---

## Repo Contents

```
.
├── README.md                      # this file
├── PROBLEM_STATEMENT.md           # user, pain point, goal, output
├── support_triage_workflow.json   # importable n8n workflow
├── sample_io.md                   # 4 sample inputs + expected outputs
├── VIDEO_SCRIPT.md                # walkthrough script for the demo
└── screenshots/                   # add your n8n canvas + run screenshots here
```

---

## Limitations & Improvements

- The confidence threshold (0.75) is a fixed heuristic; in production you'd tune it against labeled outcomes.
- No retry/backoff on the LLM call — a real deployment would add a retry and a dead-letter path.
- The auto-resolve branch drafts a reply but doesn't actually send email; wire in a Gmail/SMTP node to close the loop.
- Single classifier; a stronger version would add a second "reviewer" agent to sanity-check high-impact replies before sending.
