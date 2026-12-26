# Webhooks

Webhook subscriptions, signature verification, delivery behavior, and polling webhooks for code without a public URL. Read it when events must reach a server or a job. Event names and payload shapes are in [events.md](events.md). Where only Python is shown, TypeScript uses camelCase names, takes IDs as positional arguments, and takes the rest as one object.

## Contents

- [Creating a subscription](#creating-a-subscription)
- [Verifying signatures](#verifying-signatures)
- [Delivery rules](#delivery-rules)
- [Updating a webhook](#updating-a-webhook)
- [Disabled webhooks](#disabled-webhooks)
- [Rotating the secret](#rotating-the-secret)
- [Catching up after an outage](#catching-up-after-an-outage)
- [Polling webhooks](#polling-webhooks)

## Creating a subscription

```python
webhook = client.webhooks.create(
    url="https://example.com/webhooks",
    event_types=["message.received", "message.bounced"],
    inbox_ids=["agent@agentmail.to"],
    client_id="support-webhook-v1",
)
print(webhook.webhook_id)  # Store webhook.secret in a secret manager.
```

- **`url` and `event_types` are required.** There is no "all events" default: a missing or empty list is a `400`. `client_id` makes create idempotent.
- **At most 10 pods and inboxes combined per webhook.** A listed pod already covers all its inboxes, so adding one of them does not narrow the webhook.
- **`list` items have no `secret`.** `create`, `get`, `update` and `rotate_secret` return it.
- `pod_id` and `inbox_id` on a webhook say who owns it. `pod_ids` and `inbox_ids` say what it listens to.
- A webhook can also belong to a pod or an inbox: `client.pods.webhooks` and `client.inboxes.webhooks` have the same methods with the scope ID first. **Pod-scoped and inbox-scoped [API keys](admin.md#api-keys-and-permissions) cannot see webhooks created with `client.webhooks`**, even ones that listen to their inboxes, so use the scoped clients with those keys.

## Verifying signatures

Install `svix` separately: `agentmail` does not depend on it. The secret starts with `whsec_`, and the headers are `svix-id`, `svix-timestamp` and `svix-signature`.

```python
import json
import os

from flask import Flask, request
from svix.webhooks import Webhook, WebhookVerificationError

app = Flask(__name__)
verifier = Webhook(os.environ["AGENTMAIL_WEBHOOK_SECRET"])


@app.post("/webhooks")
def receive_webhook():
    raw = request.get_data()
    try:
        verifier.verify(raw, dict(request.headers))
    except WebhookVerificationError:
        return "", 400

    event = json.loads(raw)
    print(event["event_id"], event["event_type"])  # Enqueue here, then return.
    return "", 204
```

```typescript
import express from "express";
import { Webhook } from "svix";

const secret = process.env.AGENTMAIL_WEBHOOK_SECRET;
if (!secret) throw new Error("AGENTMAIL_WEBHOOK_SECRET is required");
const verifier = new Webhook(secret);

const app = express();
app.post("/webhooks", express.raw({ type: "application/json" }), (req, res) => {
  try {
    verifier.verify(req.body, {
      "svix-id": req.header("svix-id") ?? "",
      "svix-timestamp": req.header("svix-timestamp") ?? "",
      "svix-signature": req.header("svix-signature") ?? "",
    });
  } catch {
    res.status(400).send();
    return;
  }
  const event = JSON.parse(req.body.toString("utf8"));
  console.log(event.event_id, event.event_type); // Enqueue here, then return.
  res.status(204).send();
});
```

- **`verify` returns nothing** in current `svix` versions. It only throws on failure. Parse the same raw bytes yourself afterwards.
- **Verify the raw body.** Parsing and re-serializing the JSON changes the bytes and breaks the signature. In Express, do not let a global `express.json()` run before this route.
- The signature proves AgentMail sent the event, not that the email inside is safe. Treat it as untrusted input.

## Delivery rules

- **Success is a `2xx` within 15 seconds.** Redirects count as failures. Enqueue the event and return.
- Failed deliveries are retried with backoff for about a day.
- **Delivery is at least once and unordered.** Order by the timestamps in the payload.
- **Deduplicate on `event_id` from the body, not on the `svix-id` header.** `svix-id` is stable across retries to one webhook, but differs between webhooks registered at different levels (organization, pod, inbox).

## Updating a webhook

```python
client.webhooks.update(webhook_id, event_types=["message.received", "message.bounced"], add_inbox_ids=["billing@example.com"])
```

- The ID and secret stay the same, so there is no need to delete and recreate.
- Which `add_*` and `remove_*` fields exist depends on the scope: organization webhooks take inboxes and pods, pod webhooks take inboxes, inbox webhooks take none.
- **`event_types` replaces the whole list.** Send every type you want. An empty list is a `400`.
- **`add_inbox_ids` never narrows.** To receive only some inboxes, create a webhook with `inbox_ids`.

## Disabled webhooks

`enabled` turns `false` when you set it, and **automatically after 5 days of failed deliveries, with no notification**. Check `enabled` on each item of `client.webhooks.list().webhooks` from your monitoring.

- Fix the endpoint, then re-enable with `client.webhooks.update(webhook_id, enabled=True)`. This needs the read permission of every restricted event type the webhook subscribes to.
- **Events that occur while a webhook is disabled are never redelivered.** See [Catching up after an outage](#catching-up-after-an-outage).

## Rotating the secret

`client.webhooks.rotate_secret(webhook_id, grace_period_seconds=3600).secret` is the new secret.

- The old secret also signs deliveries for `grace_period_seconds` (default 24 hours). The Svix library accepts either secret in that window, so deploy the new one before it ends.
- Pass `idempotency_key` to retry safely. Without it, a retry rotates again.

## Catching up after an outage

```python
from datetime import datetime, timedelta, timezone

last_processed = datetime.now(timezone.utc) - timedelta(hours=6)  # Load yours from storage.
token = None
while True:
    page = client.inboxes.messages.list(inbox_id, after=last_processed, ascending=True, page_token=token)
    for item in page.messages:
        print(item.inbox_id, item.message_id)  # Skip the pairs you already handled.
    token = page.next_page_token
    if not token:
        break
```

- Match on `inbox_id` plus `message_id`: one email sent to two of your inboxes is a separate message in each.
- Add `include_spam`, `include_blocked` or `include_unauthenticated` if you subscribe to those events.
- With Agent Armor (Labs) in Hold mode, skip messages labeled `agent-armor-held`: listing returns them before release.

## Polling webhooks

A queue of the same events that your code reads when it runs. Use it for cron jobs, serverless functions and agents that start and stop. US region only. The `svix` package reads it:

```python
import time

from svix import AutoConfigConsumer
from svix.models import SinkInCommon

subscription = client.webhooks.polling.create(
    client_id="support-agent",
    event_types=["message.received"],
    inbox_ids=["agent@agentmail.to"],
)
consumer = AutoConfigConsumer(subscription.token, SinkInCommon())

while True:
    page = consumer.receive("worker-1")
    for event in page.data:
        print(event.event_type, event.payload["event_id"])
        consumer.commit("worker-1", event.offset)
    if page.done:
        time.sleep(5)
```

- TypeScript: `import { AutoConfigConsumer } from "svix"`, then `new AutoConfigConsumer(subscription.token, {})`. `event.payload` stays snake_case.
- **`client_id` is required, and only `create` returns `token`.** Creating again with the same `client_id` returns the same subscription with a new token and stops the old token at once. Use one `client_id` per running worker.
- **Never call `consumer.subscribe()`.** It would replace the event types and inboxes.
- **`commit` acknowledges that event and everything before it.** Commit after processing: uncommitted events are returned again.
- Each consumer ID (`"worker-1"`) keeps its own position, so two IDs on one token each see every event.
- **Disabling keeps new events** (unlike a normal webhook) but revokes the token. While disabled, `create` with that `client_id` is a `409`: enable it, then create again for a new token.
