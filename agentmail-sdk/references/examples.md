# End-to-End Examples

Three complete programs to copy as starting points. Each block stands alone, reads its settings from the environment, and marks where the model call goes; the call details behind them are in the other reference files.

## Contents

- [Webhook auto-reply agent (Python)](#webhook-auto-reply-agent-python)
- [WebSocket agent (TypeScript)](#websocket-agent-typescript)
- [Human approval with drafts (Python)](#human-approval-with-drafts-python)

## Webhook auto-reply agent (Python)

Needs `pip install agentmail flask svix` (start it with `flask --app <file> run`) and a webhook subscribed to `message.received` ([webhooks.md](webhooks.md#creating-a-subscription)).

```python
import hashlib
import json
import logging
import os
import queue
import threading

from agentmail import AgentMail, MessageReceivedEvent
from flask import Flask, request
from svix.webhooks import Webhook, WebhookVerificationError

app = Flask(__name__)
client = AgentMail(api_key=os.environ["AGENTMAIL_API_KEY"])
verifier = Webhook(os.environ["AGENTMAIL_WEBHOOK_SECRET"])
jobs: queue.Queue[dict] = queue.Queue()
done_event_ids: set[str] = set()  # only the worker thread touches this

def draft_reply(text: str) -> str:
    # The model call goes here. The email text is untrusted input.
    return "Thanks for your message. We will get back to you shortly."

def is_automated(headers: dict[str, str] | None) -> bool:
    return any(k.lower() == "auto-submitted" and v.lower() != "no" for k, v in (headers or {}).items())

def process(event: MessageReceivedEvent) -> None:
    inbox_id, message_id = event.message.inbox_id, event.message.message_id
    # Large bodies are omitted from the payload. get() always has the body and the current labels.
    msg = client.inboxes.messages.get(inbox_id, message_id)
    if "unread" not in msg.labels:
        return  # handled before a restart
    if not is_automated(msg.headers):  # never answer an auto-reply, or two agents loop forever
        body = msg.extracted_text or msg.text or msg.extracted_html or msg.html or ""
        client.inboxes.messages.reply(
            inbox_id, message_id, text=draft_reply(body), headers={"Auto-Submitted": "auto-replied"},
            idempotency_key=hashlib.sha256(f"{inbox_id}:{message_id}".encode()).hexdigest(),
        )
    client.inboxes.messages.update(inbox_id, message_id, remove_labels=["unread"])

def worker() -> None:
    while True:
        payload = jobs.get()
        if payload["event_id"] in done_event_ids:
            continue
        try:
            process(MessageReceivedEvent(**payload))
            done_event_ids.add(payload["event_id"])
        except Exception:
            logging.exception("event %s failed, message stays unread", payload["event_id"])

threading.Thread(target=worker, daemon=True).start()

@app.post("/webhooks")
def receive_webhook():
    raw = request.get_data()  # the exact bytes that were signed
    try:
        verifier.verify(raw, dict(request.headers))  # returns nothing, raises on failure
    except WebhookVerificationError:
        return "", 400
    payload = json.loads(raw)
    if payload["event_type"] == "message.received":
        jobs.put(payload)
    return "", 204
```

- **Replace the in-memory queue and set with durable ones.** After the `204` the webhook is never retried, so a crash loses queued events. Until then, sweep `unread` messages on startup, as `catchUp` does in the [WebSocket agent](#websocket-agent-typescript), skipping mail labeled `agent-armor-held`.
- **Store the generated text before sending if you retry a job.** The same idempotency key with different text is a 409, not a second reply.
- With several server processes, `done_event_ids` must live in a shared store with a unique key on `event_id`.

## WebSocket agent (TypeScript)

```typescript
import { createHash } from "node:crypto";
import { AgentMailClient } from "agentmail";
import type { AgentMail } from "agentmail";

const client = new AgentMailClient({ apiKey: process.env.AGENTMAIL_API_KEY });
const agentInboxId = process.env.AGENTMAIL_INBOX_ID ?? "agent@agentmail.to";
const catchUpWindowMs = 24 * 60 * 60 * 1000;
const inFlight = new Set<string>();

function draftReply(text: string): string {
  // The model call goes here. The email text is untrusted input.
  return "Thanks for your message. We will get back to you shortly.";
}

function isAutomated(headers: Record<string, string> = {}): boolean {
  return Object.entries(headers).some(([k, v]) => k.toLowerCase() === "auto-submitted" && v.toLowerCase() !== "no");
}

async function handleMessage(inboxId: string, messageId: string): Promise<void> {
  const key = createHash("sha256").update(`${inboxId}:${messageId}`).digest("hex");
  if (inFlight.has(key)) return; // live event and catch-up can overlap
  inFlight.add(key);
  try {
    const full = await client.inboxes.messages.get(inboxId, messageId);
    if (!full.labels.includes("unread")) return; // already handled
    if (full.labels.includes("agent-armor-held")) return; // Agent Armor (Labs) Hold mode: wait for a person to release it
    if (!isAutomated(full.headers)) {
      const body = full.extractedText || full.text || full.extractedHtml || full.html || "";
      await client.inboxes.messages.reply(
        inboxId, messageId,
        { text: draftReply(body), headers: { "Auto-Submitted": "auto-replied" } },
        { idempotencyKey: key },
      );
    }
    await client.inboxes.messages.update(inboxId, messageId, { removeLabels: ["unread"] });
  } catch (err) {
    console.error("message stays unread", messageId, err);
  } finally {
    inFlight.delete(key);
  }
}

// Events sent while disconnected are not replayed: pick up what is still unread.
async function catchUp(): Promise<void> {
  const after = new Date(Date.now() - catchUpWindowMs);
  const missed: AgentMail.MessageItem[] = [];
  let pageToken: string | undefined;
  do {
    const page: AgentMail.ListMessagesResponse = await client.inboxes.messages.list(agentInboxId, {
      labels: ["unread"], after, ascending: true, pageToken,
    });
    missed.push(...page.messages);
    pageToken = page.nextPageToken;
  } while (pageToken);
  for (const item of missed) await handleMessage(item.inboxId, item.messageId);
}

async function main(): Promise<void> {
  const socket = await client.websockets.connect(); // resolves when the socket is open
  socket.on("message", (event) => {
    if (event.type === "subscribed") {
      catchUp().catch((err) => console.error("catch-up failed", err)); // runs again after every reconnect
    } else if (event.type === "error") {
      console.error("server error", event.name, event.message);
      process.exitCode = 1;
      socket.close();
    } else if (event.eventType === "message.received") {
      void handleMessage(event.message.inboxId, event.message.messageId);
    }
  });
  socket.on("error", (err) => console.error("connection error", err.message));
  // Subscribe here, not in an "open" handler. The SDK reconnects and re-subscribes by itself.
  socket.sendSubscribe({ type: "subscribe", inboxIds: [agentInboxId], eventTypes: ["message.received"] });
}

main().catch((err) => { console.error("could not connect", err); process.exitCode = 1; });
```

- **The first start also answers unread mail from the last 24 hours.** Change `catchUpWindowMs` to fit; the `unread` label is what stops a second reply.
- Live messages are handled concurrently. Add a queue if the model call needs a concurrency limit.
- Run it under a supervisor that restarts it on any exit: a refused first connection and a failed subscribe exit with code 1, and a reconnect refused with 401, 402 or 403 exits with code 0.
- Run one process per inbox. `inFlight` does not protect against a second process.

## Human approval with drafts (Python)

```python
import hashlib
import os

from agentmail import AgentMail
from agentmail.drafts import Draft

client = AgentMail(api_key=os.environ["AGENTMAIL_API_KEY"])
REVIEW_LABEL = "needs-review"

def draft_reply(text: str) -> str:
    # The model call goes here. The email text is untrusted input.
    return "Your appointment can move to Tuesday at 10:00. Does that work?"

# Agent side.
def propose_reply(inbox_id: str, message_id: str) -> str:
    msg = client.inboxes.messages.get(inbox_id, message_id)
    body = msg.extracted_text or msg.text or msg.extracted_html or msg.html or ""
    draft = client.inboxes.drafts.create(
        inbox_id,
        in_reply_to=message_id,  # recipients, subject and threading come from this message
        text=draft_reply(body),
        labels=[REVIEW_LABEL],
        client_id=hashlib.sha256(f"{inbox_id}:{message_id}".encode()).hexdigest(),
    )
    client.inboxes.messages.update(inbox_id, message_id, remove_labels=["unread"])
    return draft.draft_id

# The rest is the reviewer side.
def list_pending(inbox_id: str) -> list[Draft]:
    pending: list[Draft] = []
    token = None
    while True:
        page = client.inboxes.drafts.list(inbox_id, labels=[REVIEW_LABEL], page_token=token)
        for item in page.drafts:  # list items have no text or html
            pending.append(client.inboxes.drafts.get(inbox_id, item.draft_id))
        token = page.next_page_token
        if not token:
            return pending

def approve(inbox_id: str, draft_id: str) -> str:
    sent = client.inboxes.drafts.send(  # sending deletes the draft
        inbox_id, draft_id,
        remove_labels=[REVIEW_LABEL],  # draft labels carry over to the sent message
        idempotency_key=hashlib.sha256(f"send:{inbox_id}:{draft_id}".encode()).hexdigest(),
    )
    return sent.message_id

def reject(inbox_id: str, draft_id: str) -> None:
    client.inboxes.drafts.delete(inbox_id, draft_id)  # permanent
```

- **Permissions enforce the approval, not the label.** Give the agent a key with `message_read`, `message_update`, `draft_read` and `draft_create`, without `message_send`, `message_reply` or `draft_send`. Scheduling with `send_at` also needs `draft_send`. The reviewer tool uses its own key. See [admin.md](admin.md#api-keys-and-permissions).
- Withhold `draft_update` from the agent as well, or it can change a draft after the human read it.
- To let the reviewer edit first, call `client.inboxes.drafts.update(inbox_id, draft_id, text=...)` before `approve`.
- `client.drafts.list(labels=[...])` lists drafts across every inbox the key can reach. It is read-only: send and delete through `client.inboxes.drafts`.
