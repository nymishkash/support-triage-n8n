# Sample Inputs & Outputs

Send these as `POST` requests to the webhook URL (n8n gives you a Test URL and a Production URL).

```
POST https://nymish.app.n8n.cloud/webhook-test/support-ticket
Content-Type: application/json
```

---

## Sample 1 — Auto-Resolve (clear, low-risk)

**Input**

```json
{
  "email": "asha@example.com",
  "subject": "How do I reset my password?",
  "message": "Hi, I forgot my password and can't find the reset link. Can you point me to it?"
}
```

**Output (abridged)**

```json
{
  "ticket_id": "TKT-1717490000000",
  "intent": "account",
  "urgency": "low",
  "sentiment": "neutral",
  "confidence": 0.95,
  "route": "auto_resolve",
  "action": "Sent automated reply",
  "needs_human": false,
  "outgoing_reply": "Hi Asha, you can reset your password from the login page using the 'Forgot password?' link..."
}
```

---

## Sample 2 — Escalate to Human (critical urgency overrides confidence)

**Input**

```json
{
  "email": "rohan@bigco.com",
  "subject": "URGENT: production is down",
  "message": "Your API has been returning 500s for the last 30 minutes and our checkout is completely broken. This is costing us money right now."
}
```

**Output (abridged)**

```json
{
  "intent": "technical",
  "urgency": "critical",
  "sentiment": "angry",
  "confidence": 0.92,
  "route": "escalate_human",
  "action": "Flagged for human agent",
  "needs_human": true,
  "draft_for_agent": "Hi Rohan, I'm escalating this to our on-call engineer immediately..."
}
```

Note: confidence is high, but the **critical** urgency rule fires first in the router, so it goes to a human regardless.

---

## Sample 3 — Fallback (ambiguous, low confidence)

**Input**

```json
{
  "email": "sam@example.com",
  "subject": "thing",
  "message": "it doesn't work pls help"
}
```

**Output (abridged)**

```json
{
  "route": "fallback",
  "action": "Routed to general queue (low confidence / parse failure)",
  "needs_human": true,
  "confidence": 0.4
}
```

---

## Sample 4 — Rejected (missing message, deterministic guard)

**Input**

```json
{
  "email": "x@example.com",
  "subject": "no body here"
}
```

**Output**

```json
{
  "ticket_id": "N/A",
  "route": "rejected",
  "action": "Rejected — Missing message body",
  "needs_human": false
}
```
