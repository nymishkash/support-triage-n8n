# Problem Statement

**User:** Front-line support team at a small SaaS company (and the customers writing in).

**Pain point:** Every inbound support ticket lands in one undifferentiated queue. Agents manually read each one, guess its urgency, and decide whether it's a quick FAQ-style answer or something that needs a real human. This is slow, inconsistent, and the genuinely urgent tickets (production outages, angry churning customers) get buried behind trivial ones.

**Why it matters:** Response time on critical issues directly affects churn and revenue. Burning skilled agents on "how do I reset my password" is wasteful. A triage layer that auto-handles the easy, confident cases and escalates the risky ones lets a small team behave like a much larger one.

**Workflow goal:** Take a raw ticket, classify it (intent, urgency, sentiment, confidence), and route it deterministically:
- High-confidence + low-risk → auto-draft and send a reply.
- Critical urgency (regardless of confidence) → hold and flag for a human, with a draft ready.
- Low confidence or unparseable AI output → fallback to the general queue for a human.
- Missing/invalid input → reject before any AI is called (saves cost).

**Expected output:** A structured JSON record per ticket — ticket_id, intent, urgency, sentiment, confidence, the route taken, the action, whether a human is needed, and the outgoing or held reply. This record is what you'd log to a sheet/DB and what the webhook returns to the caller.
